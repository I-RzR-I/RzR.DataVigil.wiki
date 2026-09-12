# Architecture

This page explains how the DataVigil packages relate to each other and how data flows from an EF Core `SaveChanges` call all the way to the audit store.

---

## Package Dependency Graph

```
RzR.DataVigil.Abstractions          (interfaces, enums, models)
        │
        ▼
RzR.DataVigil.Core                  (pipeline, GDPR, options, resolvers, AuditValueFormatter)
        │
   ┌────┼──────────────┬───────────────┐
   │    │              │               │
   ▼    ▼              ▼               ▼
EFCore  AspNetCore    Storage.File    Storage.EfMongoDb
   │
   ├── Storage.EfSqlServer
   └── Storage.EfPostgreSql
```

Everything depends on **Core**, which pulls in **Abstractions** transitively. The two relational storage packages reference **EFCore** for the shared `AuditDbContextBase`. The MongoDB package does not - it references Core only and ships its own `AuditMongoDbContext : DbContext`. The file storage provider talks directly to Core since it doesn't use Entity Framework at all.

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
        │     - Update: only properties whose model values differ, compared
        │       before formatting (EF ValueComparer, then SequenceEqual for
        │       byte[], then Equals)
        │     - Delete: all original values (NewValue = null)
        │     - Extracts primary key (single or composite)
        │     - Skips excluded fields (IAuditableEntity.GetExcludedFields())
        │     - Records each value: enum -> member name; otherwise the EF
        │       ValueConverter runs first and AuditValueFormatter.Format takes
        │       the provider value (ToString() for simple types, "byte[N]",
        │       JSON for anything that does not override ToString())
        │     - Records the key the same way through FormatKey: byte[] -> hex,
        │       composite parts joined with ","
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
        │       Metadata[...]                 <- every registered IAuditMetadataEnricher
        │       Metadata["__datavigil.user.source"] <- how the actor was resolved
        │
        ├── 2. Guards column lengths (AuditColumnValue.TruncateToColumnLength):
        │       UserId, UserName, IpAddress, Source  -> truncated to fit
        │       CorrelationId, TraceId               -> rejected to null
        │       Metadata["__datavigil.oversize"]     <- names any guarded field
        │
        ├── 3. GDPR storage policies:
        │       GdprProcessor.ApplyStoragePolicies(entry)
        │         → Exclude: removes property entirely
        │         → Mask:    "alice@mail.com" → "a************m"
        │         → Anonymize: "[ANONYMIZED]"
        │         → Hash:   SHA-256 hex
        │         → Custom: your Func<string,string>
        │       Sets GdprStorageState on the transaction
        │
        ├── 4. Persists:
        │       IAuditStore.SaveAsync(transaction)
        │
        ▼
  SaveChanges returns to the caller
```

Audit records are persisted *after* the database write has succeeded, not before it is attempted. Two consequences:

- Entities with database-generated keys record the **real** key, not EF's temporary placeholder.
- A `SaveChanges` call that **throws produces no audit record** - the collected transaction is discarded in `SaveChangesFailed`. An audit trail should describe what happened, not what was attempted.

If the audit pipeline itself fails, the business write still stands; the failure is logged as a warning rather than propagated.

The Build step above is the short version of what ends up in `OldValue`, `NewValue` and `EntityId`. The full precedence, the 8000-character budget on generated JSON and the `[unrecordable: ...]` markers are on [How values are recorded](EF-Core-Integration#how-values-are-recorded).

### One truncation rule, shared by two paths

The pipeline brings resolved values within their storage column length before persisting, rather than leaving it to the store. The guard sits in the pipeline because resolvers are public extension points: a third-party `IAuditUserResolver` returning an over-long value would bypass a guard placed in the resolver layer, and the over-long value would fail the insert and lose the entire audit record.

Truncation itself has exactly one definition, `RzR.DataVigil.Core.Helpers.AuditColumnValue.TruncateToColumnLength`. Two different paths call it:

- The **write path** (`AuditPipeline`), shortening a value on its way into storage.
- The **erasure lookup** in every store (`AnonymizeByUserAsync`), shortening the `userId` it was asked to erase before matching it against stored rows.

These two are bound by a correctness invariant. A stored `UserId` was truncated on the way in, so the lookup has to shorten its argument the same way to find it. A lookup that shortened differently - or not at all - would match nothing, and a GDPR erasure request would silently succeed while erasing no record. That is why the rule is one shared helper rather than a duplicated `Substring` at each call site.

The helper also never splits a surrogate pair. A lone high surrogate is not encodable as valid UTF-8; on PostgreSQL it either fails the insert or is silently replaced with U+FFFD, which would reintroduce the failure the truncation exists to prevent, and would make the two paths disagree.

The rule covers the six `AuditTransactions` columns and nothing else. Property values are not guarded: `OldValue` and `NewValue` are `nvarchar(max)` / `text`, and the only cap on them is the 8000-character budget on JSON the library generates itself, which ends a cut value with a marker rather than dropping it. `EntityId` is `nvarchar(256)` and has no guard at all - a formatted key longer than that fails the insert.

---

## Read Audit Flow (SELECT)

Read auditing is opt-in. There are two mechanisms, one for relational databases and one for MongoDB, and they differ in when the record is written.

### Relational (SQL Server, PostgreSQL)

The `AuditCommandInterceptor` hooks into `ReaderExecutedAsync`. After a SELECT completes:

1. Parses table names from the SQL text (FROM / JOIN clauses)
2. Resolves each table to an `IEntityType` via EF Core metadata
3. Skips anything that doesn't implement `IAuditable`
4. Extracts entity IDs from WHERE clause parameters
5. Optionally captures column names (never values)
6. Wraps the entries in one `AuditTransaction` and hands it to `AuditPipeline.ProcessAsync()` before the command returns

There is no collector on this path. Every SELECT is its own transaction, written immediately.

### MongoDB

MongoDB doesn't go through `DbCommand`, so it uses an `AuditMaterializationInterceptor` (implements `IMaterializationInterceptor`). This fires every time EF Core materializes an entity instance. If the entity is `IAuditable`, a read entry goes into the scoped `AuditReadCollector`, which `AddAuditTrailMongoDb()` registers along with the interceptor.

### Flushing (MongoDB only)

In ASP.NET Core, the `UseAuditReadFlush()` middleware runs after the response completes. It takes the `AuditReadCollector` from the request scope, wraps everything it collected into a single `AuditTransaction`, and sends it through `AuditPipeline.ProcessAsync()`. On SQL Server and PostgreSQL the collector is never registered, so the middleware finds nothing and does nothing - harmless, but not needed.

In non-web scenarios, you'd flush the collector yourself or use `AuditReadService.LogReadAsync()`.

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
- `AuditTrailOptions`, `EfCoreAuditOptions` and `StorageOptions` as singletons
- `GdprPolicyRegistry` and `GdprProcessor` as singletons
- `AuditPipeline` as scoped (one per request/scope)
- `IAuditScopeContext` as scoped
- Default resolvers (replaced if you call `UseUserResolver<T>()` or `UseSourceResolver<T>()`, or by AspNetCore)
- `IAuditCorrelationProvider` -> `DefaultCorrelationProvider`, scoped, via `TryAdd` - a provider you registered before `AddAuditTrail()` stays

---

## Threading and Scope Model

- **`AuditPipeline`** is scoped - each HTTP request or DI scope gets its own instance
- **`AuditReadCollector`** is scoped and registered only by `AddAuditTrailMongoDb()` - read entries accumulate per-request, then flush
- **`IAuditScopeContext`** is scoped - allows setting user identity for non-web scenarios
- **`GdprProcessor`** and **`GdprPolicyRegistry`** are singletons - GDPR rules don't change at runtime
- **`FileAuditStore`** uses `lock` for thread-safe file writes
- **`AuditReadCollector.Collect()`** is thread-safe (concurrent read interceptors can fire in parallel)
