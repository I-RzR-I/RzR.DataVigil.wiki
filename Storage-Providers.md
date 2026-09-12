# Storage Providers

DataVigil ships with four storage backends. Pick the one that fits your infrastructure. They all implement `IAuditStore` and are interchangeable - the rest of your code doesn't know or care which one you're using.

---

## Paging is bounded in every store

All four stores now clamp the `Skip` and `Take` on the `AuditTransactionQuery` you hand to `QueryAsync`, using the shared `AuditQueryLimits` constants. The bounds are identical everywhere, so swapping backends cannot change which page you get back.

| You request | The store executes | What you see |
|-------------|--------------------|--------------|
| `Take` above `MaxTake` (500) | `Take = 500` | 500 records and a `Warning` in your logs |
| `Take = 0` | Nothing at all | An empty successful result. No query is sent to the backend. |
| `Take` negative | `Take = 10` (`DefaultTake`) | 10 records and a `Debug` trace |
| `Skip` negative | `Skip = 0` (`MinSkip`) | The first page and a `Debug` trace |

Results are ordered `Timestamp` descending, then `Id` descending, in every store. The tiebreaker on `Id` is what makes the offset stable: without it, two transactions sharing a timestamp can swap places between page 1 and page 2, so a record is served twice and another is never served at all.

> WARNING: a short page no longer means the data ran out. This is the change most likely to break code written against an earlier version.

A loop like this used to terminate correctly and now stops early:

```csharp
// BROKEN once a request exceeds MaxTake.
// Ask for 1000, get 500, 500 != 1000, the loop exits with 500 of 40,000 records
// and no exception to tell you the export is incomplete.
var pageSize = 1000;
var skip = 0;
List<AuditTransaction> page;

do
{
    var result = await store.QueryAsync(
        new AuditTransactionQuery { Skip = skip, Take = pageSize });

    page = result.Response.ToList();
    Process(page);
    skip += pageSize;   // also wrong: advances by the requested size, not the served size
}
while (page.Count == pageSize);
```

Page against what the store returned, not against what you asked for:

```csharp
// Correct. Stays right whether or not the request was capped.
var skip = 0;
const int pageSize = 500;   // at MaxTake, so nothing is capped
int served;

do
{
    var result = await store.QueryAsync(
        new AuditTransactionQuery { Skip = skip, Take = pageSize });

    if (!result.IsSuccess)
        throw new InvalidOperationException("Audit export failed, page is incomplete.");

    var page = result.Response.ToList();
    served = page.Count;

    Process(page);
    skip += served;         // advance by what came back
}
while (served > 0);         // an empty page is the only reliable end signal
```

The values are documented in [Configuration Reference](Configuration-Reference#auditquerylimits).

---

## SQL Server

### Packages

```xml
<PackageReference Include="RzR.DataVigil.EFCore" />
<PackageReference Include="RzR.DataVigil.Storage.EfSqlServer" />
```

### Setup

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.EfCore.Intercept<AppDbContext>();
    options.Storage.UseSqlServer(
        builder.Configuration.GetConnectionString("AuditDb"));
    options.Storage.Schema = "audit"; // default is "audit"
});

builder.Services.AddAuditTrailEfCore();
builder.Services.AddAuditTrailSqlServer();

var app = builder.Build();
app.Services.MigrateAuditSqlServerDb(); // creates tables if they don't exist
```

The migrations are authored against EF Core 5.0 and build their index operations from `MigrationOperation` objects directly, so the one package applies unchanged on EF Core 5 through 9.

### What gets created

Seven tables in the `audit` schema - the packaged migrations do not follow `options.Storage.Schema` (see [Advanced Topics](Advanced-Topics#schema-configuration-sql-server--postgresql)) - three that hold the audit trail and four seeded reference tables:

| Table | Columns | Indexes |
|-------|---------|---------|
| `audit.AuditTransactions` | Id (PK), Timestamp, UserId, UserName, IpAddress, CorrelationId, TraceId, Source, GdprState, Metadata (JSON) | (Timestamp, Id), (UserId, Timestamp, Id), (CorrelationId, Timestamp, Id), (GdprState, Timestamp, Id) |
| `audit.AuditEntries` | Id (PK), TransactionId (FK), Action, EntityName, EntityId, EntityTypeName | (TransactionId, Action), (EntityName, Action) |
| `audit.AuditEntryProperties` | Id (PK, auto-generated), AuditEntryId (FK), PropertyName, PropertyType, OldValue, NewValue | AuditEntryId |
| `audit.RefAuditActions` | Id (PK), Name, Description | Name (unique) |
| `audit.RefAuditUserSources` | Id (PK), Name, Description | Name (unique) |
| `audit.RefGdprFieldActions` | Id (PK), Name, Description | Name (unique) |
| `audit.RefGdprStorageStates` | Id (PK), Name, Description | Name (unique) |

The `Ref*` tables hold one row per member of the matching enum, so SQL written against the audit tables can join an integer column to its name. Columns and seed rows are in [Data Model](Data-Model#reference-tables).

Cascade delete is configured: removing a transaction removes its entries and properties.

### Why every transaction index ends in Id

There are still four secondary indexes on `AuditTransactions`, the same four columns as before, but each is now a composite ending in `Id`:

```text
(Timestamp, Id)
(UserId, Timestamp, Id)
(CorrelationId, Timestamp, Id)
(GdprState, Timestamp, Id)
```

They match the sort that paging executes, `ORDER BY Timestamp DESC, Id DESC`. A single-column index on `Timestamp` left the database re-sorting every filtered set before it could apply `OFFSET`, and on a table with millions of rows that sort is the query. Carrying `Id` in the index means the engine walks it in order and stops at the page boundary.

The widths of the indexed string columns (`UserId` and `CorrelationId`, 256 each) come from shared constants rather than per-provider settings, so the index key size is the same on every relational backend. See [AuditColumnLengths](Configuration-Reference#auditcolumnlengths).

### Implementation details

`SqlServerAuditStore` uses `AuditSqlServerDbContext` (inherits `AuditDbContextBase`) for all operations. Queries use `AsNoTracking()` for performance and include `Entries` -> `Properties` via eager loading. The right-to-erasure call (`AnonymizeByUserAsync`) loads matching transactions, replaces `UserId`, `UserName`, `IpAddress` with `[ERASED]`, and sets `GdprState = Erased`.

---

## PostgreSQL

### Packages

```xml
<PackageReference Include="RzR.DataVigil.EFCore" />
<PackageReference Include="RzR.DataVigil.Storage.EfPostgreSql" />
```

### Setup

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.EfCore.Intercept<AppDbContext>();
    options.Storage.UsePostgreSql(
        builder.Configuration.GetConnectionString("AuditDb"));
});

builder.Services.AddAuditTrailEfCore();
builder.Services.AddAuditTrailPostgreSqlServer();

var app = builder.Build();
app.Services.MigrateAuditPostgreSqlDb();
```

The table structure, the indexes and the paging behavior are identical to SQL Server. The differences are the underlying EF Core provider (`Npgsql`) and one extra step in the migration call.

### Server version check

`MigrateAuditPostgreSqlDb()` reads the server's major version. PostgreSQL 13 is the lowest version this library is tested against, and 12 is end of life.

By default an older server produces a `Warning` after the migration has been applied, and startup continues. Set `StorageOptions.ThrowOnUnsupportedPostgreSqlVersion` to `true` and the check moves ahead of `Migrate()`, throwing `NotSupportedException` before any DDL runs so the audit database is never left half-migrated. Full behavior table in [Configuration Reference](Configuration-Reference#unsupported-postgresql-versions).

If the version cannot be read, the check does nothing and the advisory drops to `Debug`. It never fails a startup on a question it could not answer.

> NOTE: this provider has no test project of its own. It shares the `AuditTransactionConfiguration` mapping and the paging code with SQL Server, and those are covered by `RzR.DataVigil.Storage.EfSqlServer.Tests`, but the Npgsql-specific paths (the version diagnostic, migrations against a real server) are not exercised by automated tests. Verify against your own server before rolling out.

---

## MongoDB

### Packages

```xml
<PackageReference Include="RzR.DataVigil.EFCore" />
<PackageReference Include="RzR.DataVigil.Storage.EfMongoDb" />
```

> Note: the MongoDB package targets **net8.0** (not netstandard2.1) because `MongoDB.EntityFrameworkCore` requires it.

### Setup

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.EfCore.Intercept<AppDbContext>();
    options.Storage.UseMongoDb(
        builder.Configuration.GetConnectionString("AuditDb"),
        builder.Configuration["DatabaseNames:AuditDb"]);
});

builder.Services.AddAuditTrailEfCore();
builder.Services.AddAuditTrailMongoDb();

// No migration step needed - MongoDB creates collections on first write
```

### Data model

MongoDB uses a document model instead of relational tables. Each `AuditTransaction` is a single document in the `audit_transactions` collection, with `Entries` and their `Properties` embedded as nested arrays. No joins, no foreign keys.

The `AuditMongoDbContext` uses `OwnsMany` to map entries and properties as owned types within the transaction document.

What lands in `OldValue`, `NewValue` and `EntityId` is decided before the store sees it, so the document holds the same shapes as a relational row: a `byte[]` property as `byte[16]`, a `byte[]` key as lowercase hex, a complex or collection property as JSON, a converter-mapped property as the provider value. The rules are in [How values are recorded](EF-Core-Integration#how-values-are-recorded).

### Read auditing with MongoDB

MongoDB doesn't use `DbCommand`, so the relational `AuditCommandInterceptor` won't fire. Instead, MongoDB uses `AuditMaterializationInterceptor`:

```csharp
builder.Services.AddDbContext<AppDbContext>((sp, opts) =>
{
    opts.UseMongoDB(connectionString, databaseName);
    opts.AddAuditInterceptors(sp);        // SaveChanges interceptor
    opts.AddAuditReadInterceptor(sp);     // Materialization interceptor
});
```

And don't forget the flush middleware:

```csharp
app.UseAuditReadFlush();
```

The `EntityId` on a read entry is formatted as on the write path; the one enum divergence is described under [Read auditing](EF-Core-Integration#mongodb). Read entries carry property names, never values.

### Paging

`MongoDbAuditStore` applies the same `AuditQueryLimits` bounds and the same `Timestamp DESC, Id DESC` ordering as the relational stores, so a paged export behaves identically here. The composite indexes described under SQL Server are a relational concept and do not apply; indexing is whatever you have defined on the MongoDB collection.

> NOTE: this provider has no test project of its own. The paging bounds it applies come from the shared `AuditTransactionQueryExtensions` helper, which is covered by tests, but the MongoDB store itself is not.

---

## File Storage

### Packages

```xml
<PackageReference Include="RzR.DataVigil.Storage.File" />
```

No `EFCore` package needed - file storage talks directly to the filesystem.

### Setup

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.EfCore.Intercept<AppDbContext>();
    options.Storage.UseFile(
        Path.Combine(Directory.GetCurrentDirectory(), "audit-logs"));
});

builder.Services.AddAuditTrailEfCore();
builder.Services.AddAuditTrailFileStorage();
```

### How it stores data

One JSON file per day: `audit-2026-04-16.json`. Each file contains a JSON array of `AuditTransaction` objects. The directory is created automatically if it doesn't exist.

Writes are thread-safe (protected by `lock`). The store reads the current file, deserializes, appends the new transaction, and rewrites the file. For high-throughput scenarios, consider one of the database-backed providers instead.

### Querying

`QueryAsync` reads all `audit-*.json` files in the directory, deserializes them, applies GDPR retrieval policies, and returns paginated results. There's no indexing - it's a linear scan. Fine for dev/testing or low-volume scenarios, not ideal for production systems with millions of records.

Paging is bounded exactly as it is in the database-backed stores: `Take` above 500 is capped, `Take = 0` returns an empty successful result without touching the disk, and results are ordered `Timestamp` descending then `Id` descending.

### Constructors

`FileAuditStore` has two public constructors. The three-argument one is new. Use it unless you have a reason not to:

```csharp
// Preferred. The page-size cap is reported.
new FileAuditStore(storageOptions, gdprProcessor, logger);

// Still supported. Falls back to NullLogger<FileAuditStore>.
new FileAuditStore(storageOptions, gdprProcessor);
```

`AddAuditTrailFileStorage()` already resolves `ILogger<FileAuditStore>` from the container, so a normal DI setup gets the logging behavior with no extra work. The two-argument overload matters if you construct the store by hand, in a test, or in a console tool without logging configured.

Without a logger the store still caps the page at 500 records, it just does so silently. That is the one case where a truncated audit export gives you no signal at all, which is why the overload exists.

### Right-to-erasure and purge

Both operations work by reading all files, filtering/transforming in memory, and rewriting the files. The purge operation removes transactions older than the cutoff date and rewrites each affected file.

---

## Comparison table

| Feature | SQL Server | PostgreSQL | MongoDB | File |
|---------|-----------|------------|---------|------|
| Target framework | netstandard2.1 | netstandard2.1 | net8.0 | netstandard2.1 |
| Migrations required | Yes | Yes | No | No |
| Schema support | Yes | Yes | N/A | N/A |
| Read audit mechanism | `AuditCommandInterceptor` | `AuditCommandInterceptor` | `AuditMaterializationInterceptor` | N/A |
| Indexing | Database indexes | Database indexes | MongoDB indexes | None (linear scan) |
| Page size cap | 500 (`MaxTake`) | 500 (`MaxTake`) | 500 (`MaxTake`) | 500 (`MaxTake`) |
| Cap is logged | Yes | Yes | Yes | Yes, if a logger was supplied |
| Has a test project | Yes | No | No | Yes |
| Thread safety | EF Core handles it | EF Core handles it | EF Core handles it | `lock` on writes |
| Good for production | Yes | Yes | Yes | Low-volume only |
| DI registration | `AddAuditTrailSqlServer()` | `AddAuditTrailPostgreSqlServer()` | `AddAuditTrailMongoDb()` | `AddAuditTrailFileStorage()` |
| Migration call | `MigrateAuditSqlServerDb()` | `MigrateAuditPostgreSqlDb()` | N/A | N/A |
