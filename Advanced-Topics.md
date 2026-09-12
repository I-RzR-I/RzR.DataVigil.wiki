# Advanced Topics

This page covers scenarios beyond the basic web API setup: worker services, manual audit entries, custom resolvers, querying, data retention, index upgrades, and other less common configuration paths.

---

## Worker services and console apps

No `HttpContext` exists in background services or console applications, so the ASP.NET Core package doesn't apply here. You set the user identity yourself and push audit transactions through the pipeline by hand.

### Package selection

```xml
<PackageReference Include="RzR.DataVigil.Core" />
<PackageReference Include="RzR.DataVigil.Storage.File" />
<!-- or any other storage package -->
```

Don't install `RzR.DataVigil.AspNetCore` - it depends on `HttpContext`.

### DI registration

```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddAuditTrail(options =>
        {
            options.UseSourceResolver<WorkerSourceResolver>();
            options.Storage
                .UseFile(Path.Combine(Directory.GetCurrentDirectory(), "audit-logs"))
                .WithRetention(30);
        });

        services.AddAuditTrailFileStorage();
        services.AddAuditRetentionService();
        services.AddHostedService<MyWorker>();
    });
```

### Setting the user

In each scope, grab `IAuditScopeContext` and call `SetUser()`:

```csharp
using var scope = _scopeFactory.CreateScope();
var scopeContext = scope.ServiceProvider.GetRequiredService<IAuditScopeContext>();

scopeContext.SetUser(new AuditUserInfo
{
    UserId = "worker-batch-job",
    UserName = "BatchProcessor",
    IpAddress = "127.0.0.1"
});
```

The `IAuditScopeContext` is scoped, so the user identity is tied to the DI scope lifetime. A fresh DI scope gives you a fresh context with nothing set.

`Dispose()` does **not** clear the values. It is deliberately a no-op. Work started inside a request and still running after the request scope is torn down would otherwise read back "nothing was ever set" and silently inherit the ambient request's identity and correlation id, so a background job that had declared its own would be recorded under an unrelated end user. To clear a value explicitly, call `SetUser(null)` or `SetCorrelationId(null)`.

### Pushing transactions manually

```csharp
var pipeline = scope.ServiceProvider.GetRequiredService<AuditPipeline>();

var transaction = new AuditTransaction
{
    Id = Guid.NewGuid(),
    Timestamp = DateTimeOffset.UtcNow,
    Entries = new List<AuditEntry>
    {
        new AuditEntry
        {
            Id = Guid.NewGuid(),
            EntityName = "Order",
            EntityId = "42",
            Action = AuditAction.Update,
            Properties = new List<AuditEntryProperty>
            {
                new AuditEntryProperty
                {
                    PropertyName = "Status",
                    PropertyType = "System.String",
                    OldValue = "Pending",
                    NewValue = "Shipped"
                }
            }
        }
    }
};

await pipeline.ProcessAsync(transaction, cancellationToken);
```

`ProcessAsync` enriches the transaction with user/source/correlation info, runs GDPR rules, and persists through `IAuditStore`.

---

## Manual audit entries (without EF Core)

Even in a web app, sometimes you need to audit something that doesn't go through `SaveChanges`. Maybe it's a stored procedure call, an external API request, or a business event. The approach is the same as in a worker - build an `AuditTransaction` and hand it to `AuditPipeline`:

```csharp
var pipeline = serviceProvider.GetRequiredService<AuditPipeline>();

var transaction = new AuditTransaction
{
    Id = Guid.NewGuid(),
    Timestamp = DateTimeOffset.UtcNow,
    Entries = new List<AuditEntry>
    {
        new AuditEntry
        {
            Id = Guid.NewGuid(),
            EntityName = "Payment",
            EntityId = "PAY-001",
            Action = AuditAction.Create,
            Properties = new List<AuditEntryProperty>
            {
                new AuditEntryProperty
                {
                    PropertyName = "Amount",
                    PropertyType = "System.Decimal",
                    OldValue = null,
                    NewValue = "250.00"
                }
            }
        }
    }
};

var result = await pipeline.ProcessAsync(transaction, cancellationToken);
```

In an ASP.NET Core context, the pipeline will still pick up user identity from `HttpContext` and correlation IDs from headers - you just skip the EF interceptor part.

---

## Recorded values and converters

The interceptor decides what goes into `OldValue` and `NewValue` by a fixed precedence, described once on [How values are recorded](EF-Core-Integration#how-values-are-recorded). Two consequences of it belong on this page.

A property with an EF `ValueConverter` records the provider value, not the CLR value. An encrypting converter records ciphertext. A converter that throws records `[unrecordable: converter threw <ExceptionType>]` - read it as "this value was not recorded".

A collection, owned type or value object is recorded as one audit property holding JSON. GDPR rules match the recorded property name, so a rule has to target the container (`c => c.Profile`), not a member inside it - `c => c.Profile.Email` compiles and matches nothing. [GDPR Compliance](GDPR-Compliance#rules-match-the-recorded-property-name-not-fields-inside-a-value) has the details.

`AuditValueFormatter.Format` and `AuditValueFormatter.FormatKey` are public in `RzR.DataVigil.Core.Helpers`. When you build entries by hand, as in the examples above, pass your values through them and the record has the same shape the interceptor would have produced:

```csharp
new AuditEntry
{
    Id = Guid.NewGuid(),
    EntityName = "Customer",
    EntityId = AuditValueFormatter.FormatKey(customer.Id),   // Guid -> "3f2504e0-...", byte[] -> lowercase hex
    Action = AuditAction.Update,
    Properties = new List<AuditEntryProperty>
    {
        new AuditEntryProperty
        {
            PropertyName = "Address",
            PropertyType = "MyApp.Address",
            OldValue = AuditValueFormatter.Format(before.Address),   // JSON, capped at 8000 characters
            NewValue = AuditValueFormatter.Format(customer.Address)
        }
    }
}
```

Neither method applies an EF value converter. On the interceptor path the converter runs first and the formatter sees the provider value; when you call the formatter yourself, convert first if you want the same result.

---

## Custom resolvers

### User resolver

The default resolver (`DefaultUserResolver`) uses `IAuditScopeContext` -> `Thread.CurrentPrincipal` -> anonymous. With `AddAuditTrailAspNetCore()`, it gets replaced by `AspNetCoreUserResolver` which reads from `HttpContext.User`.

If neither fits your needs, write your own:

```csharp
public class MyUserResolver : IAuditUserResolver
{
    private readonly ICurrentUserService _currentUser;

    public MyUserResolver(ICurrentUserService currentUser)
        => _currentUser = currentUser;

    public IResult<AuditUserInfo> Resolve()
    {
        return Result<AuditUserInfo>.Success(new AuditUserInfo
        {
            UserId = _currentUser.Id,
            UserName = _currentUser.DisplayName,
            Roles = _currentUser.Roles
        });
    }
}
```

Register it:

```csharp
services.AddAuditTrail(options =>
{
    options.UseUserResolver<MyUserResolver>();
});
```

### Source resolver

The default returns `"Unknown"`. In most cases you'll want to override this with your application name:

```csharp
public class ApiSourceResolver : IAuditSourceResolver
{
    public IResult<string> Resolve()
        => Result<string>.Success("OrderService-v2");
}

services.AddAuditTrail(options =>
{
    options.UseSourceResolver<ApiSourceResolver>();
});
```

### Correlation provider

There's no `UseCorrelationProvider<T>()` shortcut on `AuditTrailOptions`. The AspNetCore package handles this by registering `AspNetCoreCorrelationProvider`. For custom scenarios, register your implementation directly:

```csharp
services.AddScoped<IAuditCorrelationProvider, MyCorrelationProvider>();
```

### Default behavior summary

| Resolver | Without AspNetCore | With AspNetCore |
|----------|-------------------|-----------------|
| User | `IAuditScopeContext` -> `Thread.CurrentPrincipal` -> anonymous | `IAuditScopeContext` -> `HttpContext.User` |
| Correlation | `IAuditScopeContext` -> `Activity.Current.TraceId` | `IAuditScopeContext` -> `X-Correlation-Id` -> `X-Request-Id` -> `HttpContext.TraceIdentifier` -> `Activity.Current.TraceId` |
| Trace | `Activity.Current.TraceId` | `Activity.Current.TraceId` |
| Source | `"Unknown"` | `"Unknown"` (override recommended) |

`Activity.Current.TraceId` is the 32-character lowercase W3C trace ID, never `Activity.Current.Id`. `HttpContext.TraceIdentifier` is a per-request identifier rather than a distributed trace ID, so it feeds the correlation chain and not the trace one. Every correlation candidate is validated before it is accepted; [ASP.NET Core Integration](ASP.NET-Core-Integration#correlation-and-trace-ids) has the rules.

---

## Querying the audit trail

`IAuditStore.QueryAsync()` reads records back out. Pass an `AuditTransactionQuery` to filter and page; every store returns transactions newest first, ordered by `Timestamp` descending then `Id` descending.

```csharp
var store = serviceProvider.GetRequiredService<IAuditStore>();

var result = await store.QueryAsync(new AuditTransactionQuery
{
    UserId = "alice@contoso.com",
    FromUtc = DateTimeOffset.UtcNow.AddDays(-7),
    Skip = 0,
    Take = 200
}, cancellationToken: cancellationToken);
```

### Paging bounds

Paging values are bounded identically by every store (SQL Server, PostgreSQL, MongoDB and File), so the same request produces the same page whichever backend serves it. The bounds live in `AuditQueryLimits`:

| Value | Constant | Behavior |
|-------|----------|----------|
| `Take` above 500 | `AuditQueryLimits.MaxTake` | Capped to 500 and logged at **Warning**. The request is never rejected. |
| `Take` = 0 | - | Returns an empty result without touching the database. |
| `Take` below 0 | `AuditQueryLimits.DefaultTake` | Normalized to 10 and logged at Debug. |
| `Skip` below 0 | `AuditQueryLimits.MinSkip` | Normalized to 0 and logged at Debug. |

> **A short page no longer means "no more records".** If you asked for more than 500 you got 500, and the rest are still reachable by advancing `Skip`. Treating a short page as the end of the trail is the mistake this cap makes possible, which is why the cap is logged at Warning rather than silently.

Loop until a page comes back with fewer rows than the cap you actually got, not fewer than the count you asked for:

```csharp
const int pageSize = 500;       // AuditQueryLimits.MaxTake
var skip = 0;

while (true)
{
    var page = await store.QueryAsync(
        new AuditTransactionQuery { Skip = skip, Take = pageSize }, cancellationToken: cancellationToken);

    var batch = page.Response?.ToList() ?? new List<AuditTransaction>();
    if (batch.Count == 0)
        break;

    Process(batch);

    skip += batch.Count;
}
```

---

## Data retention

Audit tables grow over time. The retention feature lets you cap how long records are kept.

### Configure

```csharp
services.AddAuditTrail(options =>
{
    options.Storage
        .UseSqlServer(connectionString)
        .WithRetention(90); // keep 90 days
});

services.AddAuditRetentionService();
```

### How it works

`AuditRetentionService` is a `BackgroundService` that:

- Purges once at host startup, then every 24 hours
- Creates a DI scope, resolves `IAuditStore`
- Calls `PurgeBeforeAsync(DateTimeOffset.UtcNow - RetentionDays)`
- If `RetentionDays` is null, does nothing
- Catches exceptions internally so it never crashes the host

### Manual purge

You can also trigger a purge yourself at any time:

```csharp
var store = serviceProvider.GetRequiredService<IAuditStore>();
await store.PurgeBeforeAsync(DateTimeOffset.UtcNow.AddDays(-30));
```

This deletes all transactions (and their entries/properties via cascade) older than the cutoff.

---

## Transaction metadata

Each `AuditTransaction` has a `Metadata` property (`IDictionary<string, string>`) for custom key-value pairs. When building transactions manually, you can attach any extra context:

```csharp
var transaction = new AuditTransaction
{
    Id = Guid.NewGuid(),
    Timestamp = DateTimeOffset.UtcNow,
    Metadata = new Dictionary<string, string>
    {
        ["RequestPath"] = "/api/orders",
        ["BatchId"] = "BATCH-2026-04-16"
    },
    Entries = { ... }
};
```

In EF-backed storage, the `Metadata` dictionary is serialized as JSON in a single column.

> **Reserved keys.** Everything under the `__datavigil.` prefix belongs to the library. Four keys exist today: `__datavigil.user.source` (how the actor was resolved, written on every transaction and overwritten unconditionally), `__datavigil.http.method` and `__datavigil.http.route` (stamped by the ASP.NET Core package), and `__datavigil.oversize` (the names of any column-guarded fields). Do not use them for your own data. Any key outside that prefix is yours.

---

## Schema configuration (SQL Server / PostgreSQL)

By default, audit tables live under the `audit` schema. `options.Storage.Schema` changes the schema the runtime model uses:

```csharp
options.Storage.Schema = "my_audit_schema";
```

It does not change the packaged migrations. Every migration shipped in the SQL Server and PostgreSQL packages names the `audit` schema literally, so `MigrateAuditSqlServerDb()` and `MigrateAuditPostgreSqlDb()` build all seven tables in `audit` whatever you set. The model then queries `my_audit_schema.AuditTransactions`, which does not exist, and every audit write fails - logged as a warning, the business write itself unaffected, nothing recorded.

If the tables have to live somewhere other than `audit`, either author your own migrations against the custom schema and apply those instead of the packaged ones, or run `Migrate()` once and move the seven tables, with their indexes and foreign keys, into the custom schema before the application starts writing. Leaving `Schema` at its default is the only path the packaged migrations support.

---

## Upgrading the AuditTransactions indexes

Two new migrations per relational provider rebuild every secondary index on `AuditTransactions` into a composite ending in `Id`. The trailing `Id` matches the sort every store executes (`Timestamp` descending, then `Id` descending), so a paged query can walk the index instead of sorting the matched rows.

| Legacy index | Replacement |
|--------------|-------------|
| `IX_AuditTransactions_Timestamp` | `IX_AuditTransactions_Timestamp_Id` |
| `IX_AuditTransactions_UserId` | `IX_AuditTransactions_UserId_Timestamp_Id` |
| `IX_AuditTransactions_CorrelationId` | `IX_AuditTransactions_CorrelationId_Timestamp_Id` |
| `IX_AuditTransactions_GdprState_Timestamp` | `IX_AuditTransactions_GdprState_Timestamp_Id` |

The work is split across two migrations, in this order:

1. `WidenAuditTransactionQueryIndexes` - creates the four replacements.
2. `DropLegacyAuditTransactionIndexes` - removes the four legacy indexes.

On an empty or small audit database this is uneventful. On a production-sized one, read the rest of this section before you deploy.

### Before you deploy

- **Run migrations from one process.** EF Core 5 has no migration lock, and PostgreSQL allows only one concurrent index build per table. Two instances racing on startup will collide. Run the migration from a single deployment step or a single instance, not from every replica.
- **Have free space for the current total index size.** Both index sets exist at once between the two migrations, so plan for roughly double the current secondary index footprint on `AuditTransactions`.
- **Run the two migrations close together.** While both sets exist, every audit insert maintains eight indexes instead of four. That is a write-throughput cost you pay for as long as you leave the pair half-applied.
- **The six-hour command timeout is already handled.** `MigrateAuditSqlServerDb()` and `MigrateAuditPostgreSqlDb()` both call `SetCommandTimeout` with six hours before `Database.Migrate()`. The provider default is thirty seconds, which a real index build exceeds. If you run migrations some other way, set the timeout yourself - a build cancelled by a timeout leaves behind an index the migration's own existence guard will then skip forever.

### SQL Server

`ONLINE` is decided at runtime from `SERVERPROPERTY('EngineEdition')`:

| EngineEdition | Edition | Index build |
|---------------|---------|-------------|
| 3, 5, 8 | Enterprise, Azure SQL Database, Azure SQL Managed Instance | `ONLINE = ON` |
| anything else | Standard, Express, and the rest | `OFFLINE` |

> **WARNING.** On an edition that does not support online index builds, the rebuild takes a table lock and **blocks audit writes for its whole duration**. Audit writes are a side effect of your application's own `SaveChanges` calls, so this shows up as application latency, not as an isolated audit problem. Schedule the deployment for a quiet window and size the window against your actual table.

### PostgreSQL

Every index statement uses `CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY`, which **cannot run inside a transaction block**.

> **WARNING.** Do not apply the generated SQL script with `psql -1` (or `psql --single-transaction`). It will fail. Apply these two migrations through `Database.Migrate()`, that is, through `MigrateAuditPostgreSqlDb()`, which is what the `suppressTransaction` flag on each statement is there to support.

`DropLegacyAuditTransactionIndexes` refuses to run unless all four replacement indexes exist **and** are valid. A `CREATE INDEX CONCURRENTLY` that is interrupted leaves an index behind that PostgreSQL marks `indisvalid = false`, and the planner will not use it - dropping the legacy indexes at that point would leave the table with no usable index at all. The migration raises an exception naming the offending index and leaves the legacy indexes in place. To recover, rebuild the named index with `REINDEX INDEX CONCURRENTLY`, or drop it with `DROP INDEX CONCURRENTLY` and re-apply `WidenAuditTransactionQueryIndexes`, then run the drop migration again.

### Pre-creating the indexes yourself

Both migrations are idempotent - each statement is guarded by an existence check. A large installation can therefore build the four replacement indexes by hand, in its own maintenance window and with its own tooling, and let the migration no-op when it later runs.

> **The names must match exactly.** The migrations recognise the replacements by name only. An index with identical columns under a different name will not be seen, the migration will build a duplicate, and on PostgreSQL the drop migration's validity check will still fail.

Use the exact names from the table above.

> **These two migrations write raw SQL against the `audit` schema literally.** Like every packaged migration, they are not rebuilt from `options.Storage.Schema`. If you moved the audit tables to a custom schema, adapt the statements before applying them.
