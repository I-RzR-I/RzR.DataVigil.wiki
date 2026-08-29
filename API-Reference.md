# API Reference

Complete reference of all public types in the DataVigil packages. Organized by assembly.

---

## RzR.DataVigil.Abstractions

### Contracts

#### `IAuditable`

```csharp
namespace RzR.DataVigil.Abstractions.Contracts;

public interface IAuditable { }
```

Marker interface. Add to any entity that should participate in CUD auditing.

#### `IAuditableEntity : IAuditable`

```csharp
public interface IAuditableEntity : IAuditable
{
    bool ShouldAudit(AuditAction action);
    IEnumerable<string> GetExcludedFields();
}
```

Granular control over which actions are audited and which fields are excluded.

#### `IAuditableContext`

```csharp
public interface IAuditableContext
{
    IEnumerable<Type> GetExcludedEntityTypes();
}
```

Implement on `DbContext` to exclude entity types from auditing in that context.

---

### Services

#### `IAuditStore`

```csharp
namespace RzR.DataVigil.Abstractions.Services;

public interface IAuditStore
{
    Task<IResult> SaveAsync(
        AuditTransaction transaction,
        CancellationToken cancellationToken = default);

    Task<IResult<IEnumerable<AuditTransaction>>> QueryAsync(
        AuditTransactionQuery filters,
        GdprRetrievalContext gdprRetrievalContext = null,
        CancellationToken cancellationToken = default);

    Task<IResult> AnonymizeByUserAsync(
        string userId,
        CancellationToken cancellationToken = default);

    Task<IResult> PurgeBeforeAsync(
        DateTimeOffset before,
        CancellationToken cancellationToken = default);
}
```

`QueryAsync` carries an implementer contract. A custom store must resolve the paging values through
`AuditTransactionQueryExtensions.GetEffectivePaging(...)` rather than reading `Skip` and `Take` directly,
and must apply every populated filter on `AuditTransactionQuery`. Both exist so the same query produces the
same page whichever backend serves it. All four shipped stores do this.

#### `IAuditUserResolver`

```csharp
public interface IAuditUserResolver
{
    IResult<AuditUserInfo> Resolve();
}
```

Return a success result carrying a **null response** for a genuinely anonymous action, and a **failure
result** only when resolution actually broke down - the pipeline records those as `Anonymous` and
`Unresolved` respectively, overriding any `Source` stamped on the response. Never return a bare `null`.

#### `IAuditSourceResolver`

```csharp
public interface IAuditSourceResolver
{
    IResult<string> Resolve();
}
```

#### `IAuditCorrelationProvider`

```csharp
public interface IAuditCorrelationProvider
{
    IResult<string> GetCorrelationId();
    IResult<string> GetTraceId();
}
```

#### `IAuditScopeContext : IDisposable`

```csharp
public interface IAuditScopeContext : IDisposable
{
    IResult SetUser(AuditUserInfo user);
    IResult<AuditUserInfo> GetCurrentUser();

    IResult SetCorrelationId(string correlationId);
    IResult<string> GetCurrentCorrelationId();
}
```

`SetCorrelationId` overrides whatever the ambient environment would supply, for hosts that have no
`HttpContext` - a worker can pass the correlation id carried on the queue message it is handling. Pass
`null` to clear it. `GetCurrentCorrelationId` returns a success result carrying `null` when nothing was set.

---

### Enums

#### `AuditAction`

```csharp
namespace RzR.DataVigil.Abstractions.Enums;

public enum AuditAction
{
    Create = 1,
    Read = 2,
    Update = 3,
    Delete = 4
}
```

#### `GdprFieldAction`

```csharp
public enum GdprFieldAction
{
    Exclude = 0,
    Mask = 1,
    Anonymize = 2,
    Hash = 3,
    Custom = 4
}
```

#### `GdprStorageState`

```csharp
public enum GdprStorageState
{
    Original = 0,
    PartiallyProcessed = 1,
    FullyAnonymized = 2,
    Erased = 3
}
```

#### `AuditUserSource`

Records how the actor on a transaction was determined. Written by `AuditPipeline` into
`AuditTransaction.Metadata` under `AuditMetadataKeys.UserSource`, as the member **name**.

```csharp
namespace RzR.DataVigil.Abstractions.Enums;

public enum AuditUserSource
{
    Unspecified = 0,   // a resolver returned a real user but did not declare where it came from
    Unresolved = 1,   // resolution failed - absence of a user proves nothing about the action
    Anonymous = 2,   // resolution succeeded and there genuinely was no user
    ScopeContext = 3,   // set explicitly via IAuditScopeContext.SetUser()
    HttpContext = 4,   // taken from the authenticated HttpContext.User
    ThreadPrincipal = 5    // taken from Thread.CurrentPrincipal
}
```

`Anonymous` and `Unresolved` are the distinction that matters: without it, an audit record with no
`UserId` is ambiguous between "nobody was signed in" and "identity resolution broke down".

---

### Constants

#### `AuditMetadataKeys`

```csharp
namespace RzR.DataVigil.Abstractions.Constants;

public static class AuditMetadataKeys
{
    public const string UserSource = "__datavigil.user.source";
    public const string HttpMethod = "__datavigil.http.method";
    public const string HttpRoute = "__datavigil.http.route";
    public const string Oversize = "__datavigil.oversize";
}
```

Keys prefixed `__datavigil.` are reserved by the library and overwritten on every transaction.

`HttpMethod` and `HttpRoute` are absent when the change did not arrive over HTTP, such as in a worker or a
background task. `HttpRoute` holds the matched route **template**, for example `/orders/{id}`, not the
requested path.

`Oversize` lists the names of the transaction fields that exceeded their storage column length, comma
separated with no spaces, in the fixed order `UserId,UserName,IpAddress,Source,CorrelationId,TraceId`. The
key is absent when nothing was too long.

#### `AuditColumnLengths`

```csharp
public static class AuditColumnLengths
{
    public static readonly int CorrelationId = 256;
    public static readonly int UserId = 256;
    public static readonly int UserName = 256;
    public static readonly int TraceId = 256;
    public static readonly int IpAddress = 64;
    public static readonly int Source = 512;
}
```

The column lengths that the persistence mapping and the length checks performed before persistence both
read from. A custom store that defines its own schema should map these columns to these lengths, otherwise
a value the library considers acceptable can still overflow the column. Shorten values with
[`AuditColumnValue.TruncateToColumnLength`](#auditcolumnvalue), and see `AuditMetadataKeys.Oversize` for how
an over-length value is reported.

#### `AuditQueryLimits`

```csharp
public static class AuditQueryLimits
{
    public static readonly int DefaultTake = 10;
    public static readonly int MaxTake = 500;
    public static readonly int MinSkip = 0;
}
```

Paging bounds every audit store applies to an `AuditTransactionQuery`. `DefaultTake` is substituted for a
negative page size. A page size above `MaxTake` is capped, never rejected, and the remaining records stay
reachable through the offset. Apply them with
[`GetEffectivePaging`](#audittransactionqueryextensions) rather than re-implementing them.

#### `AuditResultCodes`

```csharp
public static class AuditResultCodes
{
    public const string OperationCanceled = "DATAVIGIL.AUDIT.CANCELED";
}
```

Stable message keys the library puts on the results it returns, so a caller can tell one failure from
another without matching on failure text, which is culture dependent and often comes from an exception the
library does not own. Match on the key rather than the text. `IsAuditCanceled()` does this for you.

---

### Models

#### `AuditTransaction`

```csharp
namespace RzR.DataVigil.Abstractions.Models.Entries;

public class AuditTransaction
{
    public Guid Id { get; set; }
    public DateTimeOffset Timestamp { get; set; }
    public string UserId { get; set; }
    public string UserName { get; set; }
    public string IpAddress { get; set; }
    public string CorrelationId { get; set; }
    public string TraceId { get; set; }
    public string Source { get; set; }
    public GdprStorageState GdprState { get; set; }
    public IDictionary<string, string> Metadata { get; set; }
    public ICollection<AuditEntry> Entries { get; set; }
}
```

#### `AuditEntry`

```csharp
public class AuditEntry
{
    public Guid Id { get; set; }
    public Guid TransactionId { get; set; }
    public AuditAction Action { get; set; }
    public string EntityName { get; set; }
    public string EntityId { get; set; }
    public string EntityTypeName { get; set; }
    public ICollection<AuditEntryProperty> Properties { get; set; }
}
```

#### `AuditEntryProperty`

```csharp
public class AuditEntryProperty
{
    public string PropertyName { get; set; }
    public string PropertyType { get; set; }
    public string OldValue { get; set; }
    public string NewValue { get; set; }
}
```

#### `AuditUserInfo`

```csharp
namespace RzR.DataVigil.Abstractions.Models.Identity;

public class AuditUserInfo
{
    public string UserId { get; set; }
    public string UserName { get; set; }
    public string IpAddress { get; set; }
    public IEnumerable<string> Roles { get; set; }
    public IDictionary<string, string> Claims { get; set; }
    public AuditUserSource Source { get; set; }
}
```

`Roles` and `Claims` are resolved for use at retrieval time and are **not persisted** - `AuditTransaction`
has no corresponding columns. Only `UserId`, `UserName` and `IpAddress` reach storage.

Custom `IAuditUserResolver` implementations should set `Source`. Leaving it unset records
`AuditUserSource.Unspecified`.

#### `AuditTransactionQuery`

```csharp
namespace RzR.DataVigil.Abstractions.Models.Query;

public class AuditTransactionQuery
{
    public int Skip { get; set; } = 0;
    public int Take { get; set; } = 10;

    public DateTimeOffset? FromUtc { get; set; }
    public DateTimeOffset? ToUtc { get; set; }
    public string UserId { get; set; }
    public string CorrelationId { get; set; }
    public GdprStorageState? GdprState { get; set; }
}
```

The five filter properties are all optional and combine with AND. An unset property applies no filter:
`null` for the nullable ones, `null` or whitespace for the two strings.

`FromUtc` is the **inclusive** lower bound of the timestamp range and `ToUtc` is the **exclusive** upper
bound, so adjacent ranges tile without overlapping or dropping a record on the boundary.

`Skip` and `Take` are what the caller requests, not necessarily what the store executes. See
[`AuditQueryLimits`](#auditquerylimits) and [`GetEffectivePaging`](#audittransactionqueryextensions).

#### `GdprRetrievalContext`

```csharp
namespace RzR.DataVigil.Abstractions.Models.Gdpr;

public class GdprRetrievalContext
{
    public IEnumerable<string> UserRoles { get; set; }
    public IDictionary<string, string> UserClaims { get; set; }

    public bool CanAccess(FieldGdprRule rule);
}
```

#### `FieldGdprRule`

```csharp
public class FieldGdprRule
{
    public string FieldName { get; set; }
    public GdprFieldAction Action { get; set; }
    public Func<string, string> CustomTransformer { get; set; }
    public IEnumerable<string> AllowedRoles { get; set; }
    public IEnumerable<KeyValuePair<string, string>> AllowedClaims { get; set; }
}
```

---

### Extensions

#### `AuditResultExtensions`

```csharp
namespace RzR.DataVigil.Abstractions.Extensions;

public static class AuditResultExtensions
{
    public static bool IsAuditCanceled(this IResult result);
}
```

Returns `true` when the result carries `AuditResultCodes.OperationCanceled`, meaning the audit work was
abandoned because the caller's own cancellation token was canceled. A null result, or one with no messages,
returns `false`.

Use it to keep a shutdown or an aborted request out of failure reporting. The audit record is genuinely
missing, but nothing went wrong:

```csharp
var result = await auditStore.SaveAsync(transaction, cancellationToken);

if (result.IsSuccess)
    return;

if (result.IsAuditCanceled())
    logger.LogDebug("Audit save abandoned: the request was aborted.");
else
    logger.LogError("Audit save failed: {Reason}",
        string.Join("; ", result.Messages.Select(m => m.Message)));
```

#### `AuditTransactionQueryExtensions`

```csharp
public static class AuditTransactionQueryExtensions
{
    public static void GetEffectivePaging(
        this AuditTransactionQuery filters,
        out int skip,
        out int take,
        out bool pagingWasNormalized,
        out bool takeWasCapped);
}
```

Resolves the paging values a store will actually execute with, bounded by
[`AuditQueryLimits`](#auditquerylimits). Throws `ArgumentNullException` when `filters` is null.

| Out parameter | Meaning |
| --- | --- |
| `skip` | The offset to execute with. |
| `take` | The page size to execute with. Zero means no record was asked for. |
| `pagingWasNormalized` | A negative offset or a negative page size was replaced by a usable value. A caller mistake, worth a debug trace and nothing more. |
| `takeWasCapped` | The requested page size exceeded `MaxTake` and was capped. Worth a warning: an auditor who asked for more records than a store will serve must not read the short page as "no further records exist". |

The two flags are separate because they need different reactions. Only a custom `IAuditStore` needs to call
this; the shipped stores already do.

```csharp
filters.GetEffectivePaging(out var skip, out var take, out var normalized, out var capped);

if (normalized)
    logger.LogDebug("Audit query paging normalized: a negative Skip or Take was supplied.");

if (capped)
    logger.LogWarning(
        "Audit query page size capped to {MaxTake}. More records may exist beyond this page.",
        AuditQueryLimits.MaxTake);

return await source.Skip(skip).Take(take).ToListAsync(cancellationToken);
```

---

## RzR.DataVigil.Core

### Extension methods (DI entry points)

```csharp
namespace RzR.DataVigil.Core.Extensions;

public static class ServiceCollectionExtensions
{
    // Main entry point - always call first
    public static AuditTrailBuilder AddAuditTrail(
        this IServiceCollection services,
        Action<AuditTrailOptions> configure);

    // Background retention service
    public static IServiceCollection AddAuditRetentionService(
        this IServiceCollection services);
}
```

### AuditPipeline

```csharp
namespace RzR.DataVigil.Core.Pipeline;

public class AuditPipeline
{
    public AuditPipeline(
        IAuditUserResolver userResolver,
        IAuditSourceResolver sourceResolver,
        IAuditCorrelationProvider correlationProvider,
        GdprProcessor gdprProcessor,
        IAuditStore auditStore);

    public AuditPipeline(
        IAuditUserResolver userResolver,
        IAuditSourceResolver sourceResolver,
        IAuditCorrelationProvider correlationProvider,
        GdprProcessor gdprProcessor,
        IAuditStore auditStore,
        IEnumerable<IAuditMetadataEnricher> metadataEnrichers);

    public AuditPipeline(
        IAuditUserResolver userResolver,
        IAuditSourceResolver sourceResolver,
        IAuditCorrelationProvider correlationProvider,
        GdprProcessor gdprProcessor,
        IAuditStore auditStore,
        IEnumerable<IAuditMetadataEnricher> metadataEnrichers,
        ILogger<AuditPipeline> logger);

    public Task<IResult> ProcessAsync(
        AuditTransaction transaction,
        CancellationToken cancellationToken = default);
}
```

The shorter constructors chain into the longest one, so the only difference is what you have to supply.
`metadataEnrichers` may be null or empty; `logger` may be null and falls back to a no-op logger. A DI
container resolves the longest constructor it can satisfy, which in a normal host is the one taking
`ILogger<AuditPipeline>`. Manual construction against either shorter overload keeps working unchanged.

### AuditReadCollector

```csharp
namespace RzR.DataVigil.Core.Pipeline;

public class AuditReadCollector
{
    public void Collect(AuditEntry entry);
    public Task FlushAsync(CancellationToken ct = default);
    public bool HasEntries { get; }
}
```

### GdprProcessor

```csharp
namespace RzR.DataVigil.Core.Gdpr;

public class GdprProcessor
{
    public (AuditEntry entry, bool applied, bool fullyAnonymized)
        ApplyStoragePolicies(AuditEntry entry);

    public AuditEntry ApplyRetrievalPolicies(
        AuditEntry entry,
        GdprRetrievalContext context);
}
```

### AuditScopeContext

```csharp
namespace RzR.DataVigil.Core.Resolvers;

public class AuditScopeContext : IAuditScopeContext
{
    public IResult SetUser(AuditUserInfo user);
    public IResult<AuditUserInfo> GetCurrentUser();

    public IResult SetCorrelationId(string correlationId);
    public IResult<string> GetCurrentCorrelationId();

    public void Dispose();
}
```

The default `IAuditScopeContext`, registered as scoped. It holds the user and the correlation id for the
current scope in memory.

`Dispose()` is a no-op. It exists only because `IAuditScopeContext` inherits `IDisposable`, and the
interface inherits it so that a custom implementation backed by something that does need releasing has
somewhere to release it. Disposing this implementation does not clear the user or the correlation id, and
nothing else observes the call. The scope's own lifetime is what ends the scope; the container disposes the
instance for you, so do not call `Dispose()` to reset state between operations. Call `SetUser(null)` or
`SetCorrelationId(null)` for that.

### DefaultCorrelationProvider

```csharp
namespace RzR.DataVigil.Core.Resolvers;

public class DefaultCorrelationProvider : IAuditCorrelationProvider
{
    public DefaultCorrelationProvider();

    public DefaultCorrelationProvider(IAuditScopeContext scopeContext);

    public DefaultCorrelationProvider(
        IAuditScopeContext scopeContext,
        ILogger<DefaultCorrelationProvider> logger);

    public IResult<string> GetCorrelationId();
    public IResult<string> GetTraceId();
}
```

The non-HTTP correlation provider. `scopeContext` supplies a manual correlation id override; `logger` is
optional and falls back to a no-op logger when null. As with `AuditPipeline`, a container picks the longest
constructor it can satisfy, and the shorter ones still work for manual construction.

### AuditColumnValue

```csharp
namespace RzR.DataVigil.Core.Helpers;

public static class AuditColumnValue
{
    public static string TruncateToColumnLength(string value, int max);
}
```

The single definition of how a value is shortened to fit an audit storage column. Returns `value` unchanged
when it already fits, when it is null or empty, or when `max` is zero or negative.

The shortening never splits a surrogate pair: if the character at the cut boundary is a high surrogate, the
cut moves back by one. A lone high surrogate is not encodable as valid UTF-8, and on PostgreSQL that either
fails the insert or is silently replaced with U+FFFD, which is the failure the shortening exists to prevent.

Pair it with [`AuditColumnLengths`](#auditcolumnlengths) in a custom store:

```csharp
transaction.UserId = AuditColumnValue.TruncateToColumnLength(
    transaction.UserId, AuditColumnLengths.UserId);
```

### StorageOptions

```csharp
namespace RzR.DataVigil.Core.Options;

public sealed class StorageOptions
{
    public string Schema { get; set; } = "audit";
    public string ConnectionString { get; set; }
    public string DatabaseName { get; set; }
    public string FilePath { get; set; }
    public int? RetentionDays { get; private set; }
    public bool ThrowOnUnsupportedPostgreSqlVersion { get; set; }

    public StorageOptions WithRetention(int days);
}
```

`RetentionDays` is set through `WithRetention(days)`, which returns the same instance so it chains. Null
means no auto-purge.

`ThrowOnUnsupportedPostgreSqlVersion` controls how an unsupported PostgreSQL server version is handled when
the audit migrations are applied. Default `false`, which warns and continues. Set it to `true` to fail
fast, before any migration runs, rather than leave the audit database half-migrated. It is ignored by every
other storage provider. See
[`AuditPostgreSqlServerVersionDiagnostic`](#auditpostgresqlserverversiondiagnostic).

---

## RzR.DataVigil.EFCore

### Extension methods

```csharp
namespace RzR.DataVigil.EFCore.Extensions;

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailEfCore(
        this IServiceCollection services);
}

public static class DbContextOptionsExtensions
{
    public static DbContextOptionsBuilder AddAuditInterceptors(
        this DbContextOptionsBuilder builder,
        IServiceProvider serviceProvider);
}
```

### AuditReadService

```csharp
namespace RzR.DataVigil.EFCore.Services;

public class AuditReadService
{
    public Task LogReadAsync<TEntity>(
        DbContext context, TEntity entity,
        CancellationToken ct = default);

    public Task LogReadAsync<TEntity>(
        DbContext context, IEnumerable<TEntity> entities,
        CancellationToken ct = default);
}
```

---

## RzR.DataVigil.AspNetCore

### Extension methods

```csharp
namespace RzR.DataVigil.AspNetCore.Extensions;

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailAspNetCore(
        this IServiceCollection services);
}

public static class ApplicationBuilderExtensions
{
    public static IApplicationBuilder UseAuditReadFlush(
        this IApplicationBuilder app);
}
```

### AspNetCoreCorrelationProvider

```csharp
namespace RzR.DataVigil.AspNetCore.Resolvers;

public class AspNetCoreCorrelationProvider : IAuditCorrelationProvider
{
    public AspNetCoreCorrelationProvider(IHttpContextAccessor httpContextAccessor);

    public AspNetCoreCorrelationProvider(
        IHttpContextAccessor httpContextAccessor,
        IAuditScopeContext scopeContext);

    public AspNetCoreCorrelationProvider(
        IHttpContextAccessor httpContextAccessor,
        IAuditScopeContext scopeContext,
        ILogger<AspNetCoreCorrelationProvider> logger);

    public IResult<string> GetCorrelationId();
    public IResult<string> GetTraceId();
}
```

Reads correlation and trace ids from the request headers, falling back to `Activity.Current`
(OpenTelemetry). `scopeContext` supplies a manual override for work that continues outside the request;
`logger` is optional and falls back to a no-op logger when null. The shorter constructors chain into the
longest one and still work for manual construction.

---

## Storage provider extension methods

### SQL Server

```csharp
namespace RzR.DataVigil.Storage.EfSqlServer.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseSqlServer(this StorageOptions options, string connectionString);

    public static IServiceCollection AddAuditTrailSqlServer(this IServiceCollection services);

    public static void MigrateAuditSqlServerDb(this IServiceProvider serviceProvider);
}
```

### PostgreSQL

```csharp
namespace RzR.DataVigil.Storage.EfPostgreSql.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UsePostgreSql(this StorageOptions options, string connectionString);

    public static IServiceCollection AddAuditTrailPostgreSqlServer(this IServiceCollection services);

    public static void MigrateAuditPostgreSqlDb(this IServiceProvider serviceProvider);
}
```

`MigrateAuditPostgreSqlDb` throws `NotSupportedException` only when
`StorageOptions.ThrowOnUnsupportedPostgreSqlVersion` is set and the server's major version is below the
minimum tested version. Nothing is migrated in that case.

#### `AuditPostgreSqlServerVersionDiagnostic`

```csharp
namespace RzR.DataVigil.Storage.EfPostgreSql.Diagnostics;

public static class AuditPostgreSqlServerVersionDiagnostic
{
    public static void ThrowIfServerVersionUnsupported(
        AuditPostgreSqlDbContext context);

    public static void LogServerVersionCompatibility(
        AuditPostgreSqlDbContext context,
        ILoggerFactory loggerFactory);
}
```

Reports whether the PostgreSQL server backing the audit database is a version the library is tested
against. The minimum tested major version is 13. `MigrateAuditPostgreSqlDb` already calls
`LogServerVersionCompatibility` on every run, and `ThrowIfServerVersionUnsupported` when the option is set.
Both are public so a host that runs its own migration routine can keep the same checks.

`ThrowIfServerVersionUnsupported` throws `NotSupportedException` when the server's major version is below
the minimum. Run it **before** any migration, so an unsupported server fails fast instead of leaving the
audit database half-migrated. A null `context` is a no-op, as is a server version that cannot be read.

`LogServerVersionCompatibility` logs the same finding instead of throwing: a warning below the minimum, a
debug trace at or above it, and a debug trace when the version cannot be determined. Run it as the final
step, after `Migrate()` has succeeded. A null `context` or a null `loggerFactory` is a no-op, and the
method swallows any failure of its own so an advisory can never break startup.

Which one the shipped migration routine calls is decided by
[`StorageOptions.ThrowOnUnsupportedPostgreSqlVersion`](#storageoptions).

Both read the version from the context's own connection, opening it only if it is not already open and
closing it again only in that case, so an ambient connection owned by the caller is left as it was found.

### MongoDB

```csharp
namespace RzR.DataVigil.Storage.EfMongoDb.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseMongoDb(
        this StorageOptions options, string connectionString, string databaseName);

    public static IServiceCollection AddAuditTrailMongoDb(this IServiceCollection services);
}

public static class DbContextOptionsBuilderExtensions
{
    public static DbContextOptionsBuilder AddAuditReadInterceptor(
        this DbContextOptionsBuilder optionsBuilder, IServiceProvider serviceProvider);
}
```

### File

```csharp
namespace RzR.DataVigil.Storage.File.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseFile(
        this StorageOptions options, string directoryPath = null);

    public static IServiceCollection AddAuditTrailFileStorage(this IServiceCollection services);
}
```

#### `FileAuditStore`

```csharp
namespace RzR.DataVigil.Storage.File;

public class FileAuditStore : IAuditStore
{
    public FileAuditStore(StorageOptions options, GdprProcessor gdprProcessor);

    public FileAuditStore(
        StorageOptions options,
        GdprProcessor gdprProcessor,
        ILogger<FileAuditStore> logger);
}
```

`AddAuditTrailFileStorage` registers this for you; construct it directly only in a test or a host without a
container. The two-argument constructor chains into the three-argument one and still works unchanged.

`logger` may be null and falls back to a no-op logger. It reports a capped page size, so without it a
caller who asks for more records than a page will serve gets no signal that the page was shortened. Supply
it in anything that serves audit queries to a human.

Both constructors create the directory named by `StorageOptions.FilePath` when that path is set and does
not yet exist.
