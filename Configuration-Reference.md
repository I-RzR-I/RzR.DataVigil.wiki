# Configuration Reference

Every configurable option lives under `AuditTrailOptions`, which you set up inside `AddAuditTrail(options => { ... })`. This page documents all of them.

Three sets of fixed constants also shape what the library stores and returns: [AuditQueryLimits](#auditquerylimits), [AuditColumnLengths](#auditcolumnlengths) and [AuditValueFormatter.MaxJsonValueLength](#auditvalueformattermaxjsonvaluelength). You cannot change them, but you need their values to use the library correctly.

---

## AuditTrailOptions

The root configuration object. You get it in the `AddAuditTrail` callback.

```csharp
builder.Services.AddAuditTrail(options =>
{
    // EF Core settings
    options.EfCore.Intercept<AppDbContext>();

    // Storage settings
    options.Storage.UseSqlServer(connectionString);

    // GDPR settings
    options.Gdpr.ForEntity<Customer>(e => { ... });

    // Global entity exclusions
    options.Exclude<HealthCheckResult>();
    options.Exclude<TempData>();

    // Custom resolvers
    options.UseUserResolver<MyUserResolver>();
    options.UseSourceResolver<MySourceResolver>();
});
```

### Properties and methods

| Member | Type | Description |
|--------|------|-------------|
| `EfCore` | `EfCoreAuditOptions` | EF Core interception settings |
| `Storage` | `StorageOptions` | Storage backend connection and behavior |
| `Gdpr` | `GdprOptions` | GDPR field-level policies |
| `GlobalExclusions` | `ICollection<Type>` | Entity types excluded from auditing everywhere |
| `Exclude<TEntity>()` | fluent | Adds a type to global exclusions |
| `UseUserResolver<T>()` | fluent | Registers a custom `IAuditUserResolver` implementation |
| `UseSourceResolver<T>()` | fluent | Registers a custom `IAuditSourceResolver` implementation (Scoped) |
| `UseSourceResolver<T>(ServiceLifetime)` | fluent | Same, with an explicit lifetime. The built-in default resolver is a Singleton; pass `ServiceLifetime.Singleton` if your resolver is stateless and must be injectable into a singleton |

---

## EfCoreAuditOptions

Controls which `DbContext` types get intercepted and whether read auditing is turned on.

```csharp
options.EfCore
    .Intercept<AppDbContext>()
    .Intercept<SecondDbContext>()   // multiple contexts supported
    .IncludeReads()                 // log SELECT queries
    .IncludeReadProperties()        // also capture which columns were queried
```

| Method | What it does |
|--------|-------------|
| `Intercept<TContext>()` | Registers a `DbContext` type for audit interception. You can call this multiple times for different contexts. |
| `IncludeReads()` | Turns on read (SELECT) auditing. Off by default. |
| `IncludeReadProperties()` | When read auditing is on, also captures the column names that appeared in the SELECT clause. |

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ContextTypes` | `IList<Type>` | empty | (internal) Registered DbContext types |
| `IncludeReadsEnabled` | `bool` | `false` | Whether read auditing is active |
| `IncludeReadPropertiesEnabled` | `bool` | `false` | Whether to capture read property names |
| `IncludeReadPropertiesValueEnabled` | `bool` | `false` | Reserved. Always `false` in this release; no method sets it. Read entries carry property names and a formatted `EntityId`, never property values |

---

## StorageOptions

Tells the library where to put audit records.

```csharp
// SQL Server
options.Storage.UseSqlServer("Server=.;Database=Audit;...");

// PostgreSQL
options.Storage.UsePostgreSql("Host=localhost;Database=audit;...");

// MongoDB (needs both connection string and database name)
options.Storage.UseMongoDb("mongodb://localhost:27017", "audit_db");

// File
options.Storage.UseFile("/var/audit-logs");
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ConnectionString` | `string` | `null` | Database connection string (SQL Server, PostgreSQL, MongoDB) |
| `DatabaseName` | `string` | `null` | MongoDB database name |
| `FilePath` | `string` | `null` | Directory path for JSON file storage |
| `Schema` | `string` | `"audit"` | Schema the runtime model uses for SQL Server / PostgreSQL tables. The packaged migrations hard-code `audit`, so changing this needs your own migrations - see [Advanced Topics](Advanced-Topics#schema-configuration-sql-server--postgresql) |
| `RetentionDays` | `int?` | `null` | If set, records older than this many days can be purged |
| `ThrowOnUnsupportedPostgreSqlVersion` | `bool` | `false` | Fail startup instead of warning when the PostgreSQL server is older than the tested minimum. PostgreSQL only, the other providers ignore it. |

The four `Use*` methods are extension methods, each defined in its own storage package rather than on `StorageOptions`. `UseSqlServer` needs `RzR.DataVigil.Storage.EfSqlServer` referenced, `UsePostgreSql` needs `Storage.EfPostgreSql`, `UseMongoDb` needs `Storage.EfMongoDb` and `UseFile` needs `Storage.File`; without the package the call does not compile. `WithRetention` is a member of `StorageOptions` itself.

| Method | What it does |
|--------|-------------|
| `UseSqlServer(string connStr)` | Sets `ConnectionString` for SQL Server |
| `UsePostgreSql(string connStr)` | Sets `ConnectionString` for PostgreSQL |
| `UseMongoDb(string connStr, string dbName)` | Sets `ConnectionString` and `DatabaseName` for MongoDB |
| `UseFile(string dirPath)` | Sets `FilePath` for file-based storage |
| `WithRetention(int days)` | Sets `RetentionDays`. Pair with `AddAuditRetentionService()` for automatic background purge. |

### Unsupported PostgreSQL versions

PostgreSQL 13 is the lowest major version this library is tested against. PostgreSQL 12 is end of life, so nothing below 13 carries a tested claim.

`MigrateAuditPostgreSqlDb()` reads the server version either way. What it does with the answer is what this flag controls:

| `ThrowOnUnsupportedPostgreSqlVersion` | Behavior when the server is below major 13 |
|--------|-------------|
| `false` (default) | `Migrate()` runs first. Once it succeeds, `AuditPostgreSqlServerVersionDiagnostic` logs the version at `Warning`. Startup continues. |
| `true` | The version check runs **before** `Migrate()`. It throws `NotSupportedException` and no migration is applied, so the audit database is never left half-migrated. |

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.Storage.UsePostgreSql(
        builder.Configuration.GetConnectionString("AuditDb"));

    // Refuse to start against an untested server instead of warning about it.
    options.Storage.ThrowOnUnsupportedPostgreSqlVersion = true;
});
```

If the version cannot be read at all (the connection fails, or the provider is not Npgsql), neither path fires. The strict check returns without throwing, and the advisory logs at `Debug` instead of `Warning`. A diagnostic never blocks a startup it could not evaluate.

> NOTE: turn this on in environments where you control the server version, such as CI and production. Leaving it off is the safer default for a library that may be dropped into an estate you do not own.

---

## GdprOptions

Where you define field-level GDPR transformation rules. See the full [GDPR Compliance](GDPR-Compliance) page for detailed examples.

```csharp
options.Gdpr.ForEntity<Customer>(entity =>
{
    // Storage rules (before write)
    entity.ExcludeOnStorage(c => c.CreditCard);
    entity.MaskOnStorage(c => c.Email);
    entity.AnonymizeOnStorage(c => c.FullName);
    entity.HashOnStorage(c => c.Ssn);
    entity.TransformOnStorage(c => c.Phone, val => $"+***-***-{val[^4..]}");

    // Retrieval rules (on read, role/claim gated)
    entity.MaskOnRetrieval(c => c.Email, access => access.AllowRoles("Admin"));
    entity.AnonymizeOnRetrieval(c => c.Phone, access => access.AllowClaim("gdpr", "full"));
});
```

`ForEntity<T>()` takes a lambda that receives an `EntityGdprPolicyBuilder<T>`. The `T` constraint is `class, IAuditable` - you can only set GDPR rules for auditable entities.

### EntityGdprPolicyBuilder methods

**Storage** (irreversible, applied before persistence):

| Method | Result |
|--------|--------|
| `ExcludeOnStorage(field)` | Property removed from audit entry entirely |
| `MaskOnStorage(field)` | `"alice@mail.com"` -> `"a************m"`. Values of 5+ characters keep their length; shorter ones do not (see [GDPR Compliance](GDPR-Compliance#available-actions)) |
| `AnonymizeOnStorage(field)` | Replaced with `"[ANONYMIZED]"` |
| `HashOnStorage(field)` | SHA-256 hex digest (64 characters) |
| `TransformOnStorage(field, Func<string,string>)` | Your custom transformation function |

**Retrieval** (dynamic, applied when querying):

| Method | Result |
|--------|--------|
| `MaskOnRetrieval(field, accessConfig?)` | Masks unless caller has matching role/claim |
| `AnonymizeOnRetrieval(field, accessConfig?)` | Anonymizes unless caller has matching role/claim |

### GdprAccessBuilder

Used inside retrieval rule configuration to define who bypasses the masking:

```csharp
entity.MaskOnRetrieval(c => c.Email, access =>
{
    access.AllowRoles("Admin", "Auditor");
    access.AllowClaim("gdpr", "full");
});
```

| Method | Description |
|--------|-------------|
| `AllowRoles(params string[])` | Users with any of these roles see the raw value |
| `AllowClaim(string type, string value)` | Users with this specific claim see the raw value |

Access evaluation is OR-based. Any single matching role or claim grants access.

---

## AuditQueryLimits

`RzR.DataVigil.Abstractions.Constants.AuditQueryLimits`. Fixed paging bounds, not options. Every store applies them to the `Skip` and `Take` carried by the `AuditTransactionQuery` you pass to `QueryAsync`, so the same request produces the same page whichever backend serves it.

| Constant | Value | Meaning |
|----------|-------|---------|
| `DefaultTake` | `10` | The page size substituted when a caller asks for a negative `Take` |
| `MaxTake` | `500` | The largest page any store will serve. A larger request is capped, never rejected |
| `MinSkip` | `0` | The smallest offset any store will accept |

`AuditTransactionQuery` itself defaults to `Skip = 0` and `Take = 10`, so a query you never touch is already inside the bounds.

### What each store does with your paging values

| You request | The store executes | What you see |
|-------------|--------------------|--------------|
| `Skip = -5` | `Skip = 0` | A `Debug` trace. Nothing else changes. |
| `Take = -1` | `Take = 10` | A `Debug` trace. Nothing else changes. |
| `Take = 0` | Nothing | An empty successful result. The store returns without querying at all. |
| `Take = 1000` | `Take = 500` | A `Warning`. You get 500 records, the rest stay reachable through `Skip`. |

> WARNING: a capped page is a short page. If your code pages with `while (page.Count == pageSize)`, a request above `MaxTake` will stop the loop on the first iteration and silently truncate an audit export. See [Storage Providers](Storage-Providers#paging-is-bounded-in-every-store) for how to page correctly.

---

## AuditColumnLengths

`RzR.DataVigil.Abstractions.Constants.AuditColumnLengths`. The six audit column widths. Two places read these same constants: the EF Core mapping (`HasMaxLength` on `AuditTransactions`) and the length guard that runs in the audit pipeline before anything is written. Sharing one source is the point, because a validation rule that disagrees with the schema turns an oversize value into a write failure at the database.

| Constant | Length | Column | If the value is longer |
|----------|--------|--------|------------------------|
| `UserId` | 256 | `AuditTransactions.UserId` | Truncated |
| `UserName` | 256 | `AuditTransactions.UserName` | Truncated |
| `IpAddress` | 64 | `AuditTransactions.IpAddress` | Truncated |
| `Source` | 512 | `AuditTransactions.Source` | Truncated |
| `CorrelationId` | 256 | `AuditTransactions.CorrelationId` | Dropped, stored as `null` |
| `TraceId` | 256 | `AuditTransactions.TraceId` | Dropped, stored as `null` |

Identity and origin fields are truncated because a shortened value still carries evidence. `CorrelationId` and `TraceId` are dropped instead, because a truncated correlation key is worse than an absent one: it joins to the wrong request.

Either way the transaction is still written, and the guard leaves a trail:

- The affected field names go into transaction metadata under the key `__datavigil.oversize`.
- The field names and their sizes are logged.

If you see that metadata key appearing, the usual cause is a custom `IAuditUserResolver` or `IAuditSourceResolver` returning something larger than expected.

---

## AuditValueFormatter.MaxJsonValueLength

`RzR.DataVigil.Core.Helpers.AuditValueFormatter.MaxJsonValueLength`, fixed at `8000`. It caps the JSON the library generates for a complex property value - a collection, an owned type, a value object, anything whose type does not override `ToString()` - on its way into `OldValue` or `NewValue`.

It caps nothing else. A 50 KB `string` property is stored in full; the columns are `nvarchar(max)` / `text` and are not the limit. JSON generated for `EntityId` is never cut either, and a formatted key longer than 256 characters then fails the insert.

When generated JSON runs past 8000 characters it is cut and ends with `...[truncated, full length N, sha256 <16 hex>]`, where `N` is the length before the cut and the hash prefix lets you tell two truncated values apart. The stored value is exactly 8000 characters. A value the library could not capture reads `[unrecordable: <ExceptionType>]` or `[unrecordable: converter threw <ExceptionType>]`; read either as "this value was not recorded".

None of it is configurable. The full precedence is on [How values are recorded](EF-Core-Integration#how-values-are-recorded).

---

## Connection strings in appsettings.json

A typical setup with separate databases for app data and audit data:

```json
{
  "ConnectionStrings": {
    "AppDb": "Server=.;Database=MyApp;Trusted_Connection=true;",
    "AuditDb": "Server=.;Database=MyApp_Audit;Trusted_Connection=true;"
  }
}
```

For MongoDB, you also need the database name in a separate config key:

```json
{
  "ConnectionStrings": {
    "AuditDb": "mongodb://localhost:27017"
  },
  "DatabaseNames": {
    "AuditDb": "audit_db"
  }
}
```
