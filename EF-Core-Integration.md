# EF Core Integration

DataVigil hooks into EF Core through interceptors. This page covers how the interceptors work, how to mark entities for auditing, and how to control what gets tracked.

---

## How interception works

When you call `AddAuditInterceptors(sp)` on your `DbContextOptionsBuilder`, two interceptors get registered:

1. **`AuditSaveChangesInterceptor`** - the main CUD (create, update, delete) auditing path. It works in two phases: it collects the changed entries on `SavingChanges` / `SavingChangesAsync` (while `EntityState` and original values are still intact), then patches store-generated values and persists on `SavedChanges` / `SavedChangesAsync`, once the write has actually succeeded.
2. **`AuditCommandInterceptor`** - fires after SELECT queries complete (relational databases only). This is opt-in and only active when `IncludeReads()` is enabled.

Both interceptors have safety guards built in:
- They skip `AuditDbContextBase` descendants, so writing audit records doesn't trigger more audit records (infinite recursion prevention).
- They only process `DbContext` types that were registered via `Intercept<TContext>()`.
- They only look at entities that implement `IAuditable`.

> **The `DbContext` must implement `IAuditableContext`.** Both interceptors check for it and return immediately when it is missing, so without it *nothing is audited at all* - no matter how the entities are marked. `GetExcludedEntityTypes()` can simply return an empty sequence if you have no exclusions.

### Timing and failed saves

Because records are persisted after the write succeeds:

- Entities with database-generated keys (`int` IDENTITY, PostgreSQL `serial`) record the **real** primary key. Before, the audit row captured EF's temporary placeholder - a large negative number that matched no row in the table.
- A `SaveChanges` that **throws produces no audit record**. The collected transaction is discarded in `SaveChangesFailed`, so a failed write no longer leaves behind a record describing a change that never happened.
- Entities with client-generated keys (for example `Guid`) are unaffected either way.

### Cancellation

`AuditPipeline.ProcessAsync` takes a `CancellationToken`. When **your own** token is cancelled while the pipeline is working, it returns a failure carrying the message key `AuditResultCodes.OperationCanceled` (`"DATAVIGIL.AUDIT.CANCELED"`) instead of letting the `OperationCanceledException` escape. Test for it with the `IsAuditCanceled()` extension on `IResult`:

```csharp
using RzR.DataVigil.Abstractions.Extensions;

var result = await pipeline.ProcessAsync(transaction, stoppingToken);

if (result.IsSuccess)
    return;

if (result.IsAuditCanceled())
{
    // Shutdown or an aborted request. Expected, so demote it.
    _logger.LogDebug("Audit write abandoned because the host is shutting down.");
    return;
}

_logger.LogError("Audit write failed: {Reason}",
    string.Join("; ", result.Messages.Select(m => m.Message)));
```

Two things to be clear about:

- **It is still a failure, and no record was written.** `IsAuditCanceled()` does not turn the result into a success. The record is genuinely missing. The flag only tells you *why* - an expected shutdown rather than a defect - so you can keep it out of error reporting without pretending the write happened. An audit library must never report a write it did not make.
- **Match on the key, not on the message text.** The text comes from an exception the library doesn't own and is culture dependent. `AuditResultCodes.OperationCanceled` is the stable identifier.

The classification is narrow on purpose. The pipeline only maps to this code when `cancellationToken.IsCancellationRequested` is true, so a cancellation raised by something else - a command timeout inside the store, say - stays an ordinary failure.

> **The `SaveChanges` interceptor passes `CancellationToken.None` deliberately**, not the token given to `SaveChangesAsync`. By the time `SavedChanges` / `SavedChangesAsync` runs, the business write has already committed. Abandoning the audit at that point would leave a committed change with nothing describing it, which is the worse trade. So the EF Core CUD path never reports cancellation - you see it on paths where you supply the token yourself, such as manual transactions in a worker service.

---

## Marking entities for auditing

### Simple marker - `IAuditable`

The most basic approach. Every create, update, and delete gets logged:

```csharp
using RzR.DataVigil.Abstractions.Contracts;

public class Order : IAuditable
{
    public int Id { get; set; }
    public string Status { get; set; }
    public decimal TotalAmount { get; set; }
}
```

### Granular control with `IAuditableEntity`

When you want to pick which actions to audit or exclude certain properties:

```csharp
using RzR.DataVigil.Abstractions.Contracts;
using RzR.DataVigil.Abstractions.Enums;

public class SensitiveDocument : IAuditableEntity
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string InternalNotes { get; set; }
    public string Body { get; set; }

    // Only audit Create and Delete, skip Update
    public bool ShouldAudit(AuditAction action)
        => action != AuditAction.Update;

    // Keep InternalNotes out of audit records
    public IEnumerable<string> GetExcludedFields()
        => new[] { nameof(InternalNotes) };
}
```

`IAuditableEntity` extends `IAuditable`, so you get the marker interface for free. The interceptor calls `ShouldAudit()` for each detected change and `GetExcludedFields()` when building the audit entry.

---

## Entity exclusions

There are multiple levels where you can exclude entities from auditing.

### Context-level (`IAuditableContext`)

Implement this on your `DbContext` to exclude entire entity types from auditing within that specific context:

```csharp
using RzR.DataVigil.Abstractions.Contracts;

public class AppDbContext : DbContext, IAuditableContext
{
    public IEnumerable<Type> GetExcludedEntityTypes()
        => new[] { typeof(AuditLog), typeof(MigrationHistory) };
}
```

### Global exclusions (options)

Exclude types across all contexts:

```csharp
services.AddAuditTrail(options =>
{
    options.Exclude<HealthCheckResult>();
    options.Exclude<TempData>();
});
```

### Priority order

The interceptor checks in this order and skips the entity if any check says "no":

1. Is the entity type in `GlobalExclusions`? -> skip
2. Does the `DbContext` implement `IAuditableContext` and list this type? -> skip
3. Does the entity implement `IAuditableEntity` and `ShouldAudit()` returns false? -> skip
4. Otherwise -> audit it

---

## What gets captured

The `ChangeTrackerEntryBuilder` handles the mapping from EF's `EntityEntry` to an `AuditEntry`:

| Entity State | OldValue | NewValue | Properties captured |
|-------------|----------|----------|-------------------|
| `Added` | null | current value | All properties |
| `Modified` | original value | current value | Only properties whose model value changed |
| `Deleted` | original value | null | All properties |

"Changed" is decided on the model values, before anything is formatted. The builder asks the property's EF `ValueComparer` first, falls back to `SequenceEqual` for `byte[]`, and to `Equals` for everything else. Two things follow from that. A `byte[]` edit that keeps the same length is recorded, where comparing the formatted `byte[16]` strings would have hidden it. And a converter that produces different output on every call - a random-IV encryptor, say - no longer reports a change for a property nobody touched.

Primary keys are extracted automatically, single and composite. The key goes through the property's converter and then a key-specific formatter, so a converted key records the provider value and a `byte[]` key records hex rather than `byte[N]`. Composite keys are joined with `,`. The full rules, including the 256-character column limit, are in [How values are recorded](#how-values-are-recorded).

Fields listed in `IAuditableEntity.GetExcludedFields()` are skipped while building, so they never show up in the audit entry.

---

## How values are recorded

`OldValue` and `NewValue` are string columns. The property behind them can be an enum, a converter-mapped column, a `byte[]`, an owned type, a list. Every captured value goes through one fixed precedence, and the first rule that fits decides what is written:

1. `null` records `null`.
2. An enum records its member name - `Status = "Shipped"`, not `"2"`. This runs before the converter, so `HasConversion<int>()` still records the name.
3. A property with an EF `ValueConverter` records the provider value. An encrypting converter records ciphertext; the plaintext never reaches the record. A converter that throws records `[unrecordable: converter threw CryptographicException]` (whatever type was thrown) and nothing else.
4. Simple types - primitives, `string`, `decimal`, `Guid`, `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`, `Uri`, `Version` - record `ToString()`.
5. A `byte[]` records its length as `byte[16]`, never the bytes.
6. A type that does not override `ToString()` - collections, owned and complex types, value objects - is serialised to JSON, so a `ShippingAddress` records `{"Street":"1 High St","City":"Leeds"}` rather than `MyApp.ShippingAddress`.
7. Anything else records `ToString()`. A C# `record` overrides it, so it lands here, not in JSON.

The converter branch is the change that matters if you are upgrading. Before 2.1.0 the CLR value was recorded even when a converter was configured, so an encrypted column was logged in plaintext. New records use the provider value; rows written before the upgrade are not rewritten.

### `EntityId`

The key follows the same converter step, then a key-specific formatter with two differences. A `byte[]` key is written as lowercase hex with no separators - a `Guid` key converted to `byte[16]` records as `3fa85f6457174562b3fc2c963f66afa6`, 32 characters - because `byte[16]` would give every row the same `EntityId` and make the trail unqueryable by entity. And a key that serialises to JSON is never truncated. Composite keys are joined with `,`, and a `null` part is written as the literal `null`, so a `(TenantId, OrderId)` key of `(7, null)` records as `7,null`. The same rules apply on the `SaveChanges` path, in `AuditReadService`, and in the MongoDB materialization interceptor, with one enum divergence on the MongoDB side described under [Read auditing](#mongodb).

Nothing guards `EntityId`. The column is `nvarchar(256)` and a formatted key longer than that fails the insert on SQL Server and PostgreSQL.

### The JSON budget

JSON the library generates is capped at 8000 characters. Past the cap the value is cut and a marker is appended, and the stored string comes out at 8000 characters, marker included:

```
...[truncated, full length 41213, sha256 9f86d081884c7d65]
```

The marker carries the full length and the first 16 hex characters of the SHA-256 of the whole JSON, so two values that differ only past the cut are still told apart. The cap applies to that JSON and to nothing else. A 50 KB `string` property is stored in full; `OldValue` and `NewValue` are `nvarchar(max)` on SQL Server and `text` on PostgreSQL. Serialisation is System.Text.Json with `MaxDepth = 8` and `ReferenceHandler.IgnoreCycles`; when it fails anyway, the property records `[unrecordable: JsonException]`, again with the real exception type. Neither marker falls back to the CLR value, the previous value, or `null`. Read one as "this value was not recorded" - the business write itself was unaffected.

### GDPR rules and JSON values

A complex property is recorded as one audit property holding JSON, and a GDPR rule matches the recorded `PropertyName` by exact ordinal compare. So the rule goes on the container: `MaskOnStorage(c => c.Profile)` masks the whole JSON and `ExcludeOnStorage(c => c.Profile)` drops it. `c => c.Profile.Email` compiles, produces a rule named `Email`, matches nothing and logs nothing. See [GDPR Compliance](GDPR-Compliance#rules-match-the-recorded-property-name-not-fields-inside-a-value).

---

## Read auditing

Read auditing is off by default. Turn it on when you need to track who queried what data.

### Enable it

```csharp
options.EfCore
    .Intercept<AppDbContext>()
    .IncludeReads()
    .IncludeReadProperties();        // optional: also log column names
```

### Relational databases (SQL Server, PostgreSQL)

The `AuditCommandInterceptor` fires after `ReaderExecutedAsync`. It:

1. Parses table names from the SQL (FROM and JOIN clauses, regex-based)
2. Maps table names back to entity types via EF Core metadata
3. Skips non-`IAuditable` entities
4. Extracts entity IDs from WHERE clause parameters when possible
5. Optionally captures selected column names
6. Wraps the entries in one `AuditTransaction` and sends it straight through `AuditPipeline.ProcessAsync()`

The entity ID on this path is the raw `DbParameter.Value.ToString()`, not the formatted `EntityId` the write path produces. For an `int` or `Guid` key the two agree. For a `byte[]` key they do not - a SELECT by such a key records `System.Byte[]`. Treat the read-path ID on relational stores as best effort.

### MongoDB

MongoDB uses a different mechanism because queries don't go through `DbCommand`. Instead, `AuditMaterializationInterceptor` (an `IMaterializationInterceptor`) fires every time EF Core materializes an entity. If it's `IAuditable`, a read entry gets collected in the scoped `AuditReadCollector`.

The `EntityId` on these entries follows [How values are recorded](#how-values-are-recorded): converter first, then the key formatter, so a converted or `byte[]` key matches what the write path recorded. One divergence: this interceptor applies the converter before the enum check, so an enum key mapped with `HasConversion<int>()` records the number here and the name on the EF paths. Property values are never recorded on read entries; with `IncludeReadProperties()` you get property names, nothing more.

### Flushing read entries (MongoDB)

Only the MongoDB interceptor collects. Read entries accumulate during a request, and in ASP.NET Core you call `UseAuditReadFlush()` in your middleware pipeline to write them out:

```csharp
app.UseRouting();
app.UseAuditReadFlush();    // flushes after downstream completes
app.MapControllers();
```

The middleware resolves `AuditReadCollector`, wraps all collected entries into an `AuditTransaction`, and sends it through `AuditPipeline.ProcessAsync()`. The collector is registered by `AddAuditTrailMongoDb()` alone. On SQL Server and PostgreSQL each SELECT is written as it happens, so the middleware finds no collector and does nothing - harmless to leave in, but not doing any work.

### Manual read logging

If you want to explicitly log a read (bypassing the interceptor), use `AuditReadService`:

```csharp
var readService = serviceProvider.GetRequiredService<AuditReadService>();
var order = await dbContext.Orders.FindAsync(42);

await readService.LogReadAsync<Order>(dbContext, order);

// Or for collections:
var orders = await dbContext.Orders.Where(o => o.Status == "Active").ToListAsync();
await readService.LogReadAsync<Order>(dbContext, orders);
```

---

## Registering interceptors on your DbContext

The `AddAuditInterceptors` extension method wires both interceptors into your `DbContextOptionsBuilder`:

```csharp
builder.Services.AddDbContext<AppDbContext>((sp, opts) =>
{
    opts.UseSqlServer(connectionString);
    opts.AddAuditInterceptors(sp);   // adds SaveChanges + Command interceptors
});
```

For MongoDB, there's a separate extension for the materialization interceptor:

```csharp
builder.Services.AddDbContext<AppDbContext>((sp, opts) =>
{
    opts.UseMongoDB(connectionString, databaseName);
    opts.AddAuditInterceptors(sp);       // SaveChanges interceptor
    opts.AddAuditReadInterceptor(sp);    // Materialization interceptor for reads
});
```

---

## Multiple DbContexts

You can intercept more than one `DbContext`. Just call `Intercept<T>()` for each:

```csharp
options.EfCore
    .Intercept<OrderDbContext>()
    .Intercept<InventoryDbContext>();
```

Each context still needs `AddAuditInterceptors(sp)` in its own registration. The interceptor checks at runtime whether the context type is in the list and skips those that aren't registered.
