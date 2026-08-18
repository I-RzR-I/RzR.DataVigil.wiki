# Architecture

This page explains how the DataVigil packages relate to each other and how data flows from an EF Core `SaveChanges` call all the way to the audit store.

---

## Package Dependency Graph

```
RzR.DataVigil.Abstractions          (interfaces, enums, models)
        │
        ▼
RzR.DataVigil.Core                  (pipeline, GDPR, options, resolvers)
        │
   ┌────┼──────────────┐
   │    │              │
   ▼    ▼              ▼
EFCore  AspNetCore    Storage.File
   │
   ├── Storage.EfSqlServer
   ├── Storage.EfPostgreSql
   └── Storage.EfMongoDb
```

Everything depends on **Core**, which pulls in **Abstractions** transitively. The EF-based storage packages reference **EFCore** for the shared `AuditDbContextBase`. The file storage provider talks directly to Core since it doesn't use Entity Framework at all.

**AspNetCore** is completely optional. It exists to resolve user identity and correlation IDs from `HttpContext`. Without it, the library falls back to `Thread.CurrentPrincipal` and `System.Diagnostics.Activity`.

---

## CUD Audit Flow (SaveChanges)

Here's what happens when your application calls `SaveChangesAsync()` on an intercepted `DbContext`:

```
  DbContext.SaveChangesAsync()
        │
        ▼
  AuditSaveChangesInterceptor.SavingChangesAsync()   [PHASE 1 - collect]
        │
        │   Collection must happen here: EF resets EntityState and refreshes
        │   original values once the write completes.
        │
        ├── Filters ChangeTracker entries:
        │     - Must implement IAuditable
        │     - Entity state must be Added, Modified, or Deleted
        │     - Not in global exclusions
        │     - Not in context-level exclusions (IAuditableContext)
        │     - Passes IAuditableEntity.ShouldAudit() if applicable
        │
        ├── ChangeTrackerEntryBuilder.Build() for each entry
        │     - Create: all current values (OldValue = null)
        │     - Update: only changed properties (old != new)
        │     - Delete: all original values (NewValue = null)
        │     - Extracts primary key (single or composite)
        │     - Removes excluded fields (IAuditableEntity.GetExcludedFields())
        │
        ▼
  Transaction stashed per DbContext, then the real database write runs
        │
        ▼
  AuditSaveChangesInterceptor.SavedChangesAsync()    [PHASE 2 - persist]
        │
        ├── Patches store-generated values now that the write has succeeded:
        │     - Database-generated keys (int IDENTITY, serial) replace EF's
        │       temporary placeholders on EntityId and on the key property row
        │
        ▼
  AuditPipeline.ProcessAsync(AuditTransaction)
        │
        ├── 1. Enriches transaction:
        │       UserId, UserName, IpAddress   <- IAuditUserResolver
        │       Source                        <- IAuditSourceResolver
        │       CorrelationId, TraceId        <- IAuditCorrelationProvider
        │       Metadata["__datavigil.user.source"] <- how the actor was resolved
        │
        ├── 2. GDPR storage policies:
        │       GdprProcessor.ApplyStoragePolicies(entry)
        │         → Exclude: removes property entirely
        │         → Mask:    "alice@mail.com" → "a************m"
        │         → Anonymize: "[ANONYMIZED]"
        │         → Hash:   SHA-256 hex
        │         → Custom: your Func<string,string>
        │       Sets GdprStorageState on the transaction
        │
        ├── 3. Persists:
        │       IAuditStore.SaveAsync(transaction)
        │
        ▼
  SaveChanges returns to the caller
```

Audit records are persisted *after* the database write has succeeded, not before it is attempted. Two consequences:

- Entities with database-generated keys record the **real** key, not EF's temporary placeholder.
- A `SaveChanges` call that **throws produces no audit record** - the collected transaction is discarded in `SaveChangesFailed`. An audit trail should describe what happened, not what was attempted.

If the audit pipeline itself fails, the business write still stands; the failure is logged as a warning rather than propagated.

---

## Read Audit Flow (SELECT)

Read auditing is opt-in. There are two mechanisms, one for relational databases and one for MongoDB.

### Relational (SQL Server, PostgreSQL)

The `AuditCommandInterceptor` hooks into `ReaderExecutedAsync`. After a SELECT completes:

1. Parses table names from the SQL text (FROM / JOIN clauses)
2. Resolves each table to an `IEntityType` via EF Core metadata
3. Skips anything that doesn't implement `IAuditable`
4. Extracts entity IDs from WHERE clause parameters
5. Optionally captures column names and values
6. Adds `AuditEntry` objects to the scoped `AuditReadCollector`

### MongoDB

MongoDB doesn't go through `DbCommand`, so it uses an `AuditMaterializationInterceptor` (implements `IMaterializationInterceptor`). This fires every time EF Core materializes an entity instance. If the entity is `IAuditable`, a read entry gets collected.

### Flushing

In ASP.NET Core, the `UseAuditReadFlush()` middleware runs after the response completes. It grabs the `AuditReadCollector` from DI, wraps all collected entries into a single `AuditTransaction`, and sends it through `AuditPipeline.ProcessAsync()`.

In non-web scenarios, you'd flush manually or use `AuditReadService.LogReadAsync()`.

---

## GDPR Processing Layers

GDPR has two independent layers that operate at different points in the lifecycle:

```
  ┌──────────────────────────────────┐
  │         STORAGE POLICIES         │
  │  (applied BEFORE persistence)    │
  │                                  │
  │  Raw value -> Transformed value  │
  │  Original data never stored      │
  └──────────────────────────────────┘
                  │
                  ▼
            IAuditStore
           (data at rest)
                  │
                  ▼
  ┌──────────────────────────────────┐
  │        RETRIEVAL POLICIES        │
  │   (applied WHEN querying)        │
  │                                  │
  │  Stored value -> Visible value   │
  │  Role/claim gated per field      │
  └──────────────────────────────────┘
```

Storage policies are irreversible. The raw data is gone after transformation. Retrieval policies are dynamic - the same stored value shows up differently depending on who's asking.

---

## DI Registration Order

`AddAuditTrail()` must come first, because it creates the `AuditTrailOptions` object every later call depends on. Beyond that, **resolver precedence no longer depends on call order** - an explicitly configured resolver wins over the ASP.NET Core one, which wins over the built-in default, whichever order you register them in.

```
1. AddAuditTrail(options => { ... })     <- creates AuditTrailOptions, registers core services
2. AddAuditTrailEfCore()                 <- registers interceptors (needs options from step 1)
3. AddAuditTrailSqlServer()              <- registers IAuditStore (needs options from step 1)
   AddAuditTrailPostgreSqlServer()
   AddAuditTrailMongoDb()
   AddAuditTrailFileStorage()
4. AddAuditTrailAspNetCore()             <- replaces default resolvers with HttpContext-aware ones
5. AddAuditRetentionService()            ← optional background purge
```

Internally, `AddAuditTrail` calls `AuditTrailBuilder.Build()` which registers:
- `AuditTrailOptions` as singleton
- `GdprPolicyRegistry` and `GdprProcessor` as singletons
- `AuditPipeline` as scoped (one per request/scope)
- `IAuditScopeContext` as scoped
- Default resolvers (replaced if you call `UseUserResolver<T>()` or `UseSourceResolver<T>()`, or by AspNetCore)

---

## Threading and Scope Model

- **`AuditPipeline`** is scoped - each HTTP request or DI scope gets its own instance
- **`AuditReadCollector`** is scoped - read entries accumulate per-request, then flush
- **`IAuditScopeContext`** is scoped - allows setting user identity for non-web scenarios
- **`GdprProcessor`** and **`GdprPolicyRegistry`** are singletons - GDPR rules don't change at runtime
- **`FileAuditStore`** uses `lock` for thread-safe file writes
- **`AuditReadCollector.Collect()`** is thread-safe (concurrent read interceptors can fire in parallel)
