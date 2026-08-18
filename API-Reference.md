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
    Task<IResult> SaveAsync(AuditTransaction transaction, CancellationToken ct = default);

    Task<IResult<IEnumerable<AuditTransaction>>> QueryAsync(
        AuditTransactionQuery query,
        GdprRetrievalContext gdprRetrievalContext = null,
        CancellationToken ct = default);

    Task<IResult> AnonymizeByUserAsync(string userId, CancellationToken ct = default);

    Task<IResult> PurgeBeforeAsync(DateTimeOffset cutoff, CancellationToken ct = default);
}
```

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
    IResult SetUser(AuditUserInfo userInfo);
    IResult<AuditUserInfo> GetCurrentUser();
}
```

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
    Unspecified     = 0,   // a resolver returned a real user but did not declare where it came from
    Unresolved      = 1,   // resolution failed - absence of a user proves nothing about the action
    Anonymous       = 2,   // resolution succeeded and there genuinely was no user
    ScopeContext    = 3,   // set explicitly via IAuditScopeContext.SetUser()
    HttpContext     = 4,   // taken from the authenticated HttpContext.User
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
}
```

Keys prefixed `__datavigil.` are reserved by the library and overwritten on every transaction.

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
}
```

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
    public Task<IResult> ProcessAsync(
        AuditTransaction transaction,
        CancellationToken ct = default);
}
```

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

---

## Storage provider extension methods

### SQL Server

```csharp
namespace RzR.DataVigil.Storage.EfSqlServer.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseSqlServer(this StorageOptions options, string connectionString);
}

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailSqlServer(this IServiceCollection services);
}

public static class ServiceProviderExtensions
{
    public static void MigrateAuditSqlServerDb(this IServiceProvider serviceProvider);
}
```

### PostgreSQL

```csharp
namespace RzR.DataVigil.Storage.EfPostgreSql.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UsePostgreSql(this StorageOptions options, string connectionString);
}

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailPostgreSqlServer(this IServiceCollection services);
}

public static class ServiceProviderExtensions
{
    public static void MigrateAuditPostgreSqlDb(this IServiceProvider serviceProvider);
}
```

### MongoDB

```csharp
namespace RzR.DataVigil.Storage.EfMongoDb.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseMongoDb(
        this StorageOptions options, string connectionString, string databaseName);
}

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailMongoDb(this IServiceCollection services);
}

public static class DbContextOptionsExtensions
{
    public static DbContextOptionsBuilder AddAuditReadInterceptor(
        this DbContextOptionsBuilder builder, IServiceProvider sp);
}
```

### File

```csharp
namespace RzR.DataVigil.Storage.File.Extensions;

public static class StorageOptionsExtensions
{
    public static StorageOptions UseFile(this StorageOptions options, string directoryPath);
}

public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddAuditTrailFileStorage(this IServiceCollection services);
}
```
