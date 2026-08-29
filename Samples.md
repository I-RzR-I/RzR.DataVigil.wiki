# Samples

The repository includes several sample projects covering different .NET versions, storage backends, and hosting models. They're all under the `samples/` directory and demonstrate real-world registration patterns.

---

## Web API samples

All web API samples follow the same domain model: a blog with `Post` and `Comment` entities. They include CRUD controllers plus an `AuditController` that queries the audit store so you can see what got logged.

### EF Core + PostgreSQL

| Project | .NET Version | Pattern |
|---------|-------------|---------|
| `WebApiEfPostgreSqlNet5` | .NET 5.0 | `Startup.cs` (classic) |
| `WebApiEfPostgreSqlNet6` | .NET 6.0 | Minimal API |
| `WebApiEfPostgreSqlNet7` | .NET 7.0 | Minimal API |
| `WebApiEfPostgreSqlNet8` | .NET 8.0 | Minimal API |
| `WebApiEfPostgreSqlNet9` | .NET 9.0 | Minimal API |

The .NET 5 sample uses `Startup.ConfigureServices` / `Startup.Configure`. The rest use the minimal hosting model in `Program.cs`.

Each sample includes:
- `AuditSourceResolver` - returns a custom application identifier
- `BlogDbContext` with `Post` and `Comment` entities marked `IAuditable`
- GDPR policy configuration (in the .NET 6+ variants)
- Controllers for `Posts`, `Comments`, and `Audit`

`WebApiEfPostgreSqlNet9` additionally demonstrates the route-accessor overload of
`AddAuditTrailAspNetCore()`, so its audit transactions carry the matched route template as well as the
request method:

```csharp
serviceCollection.AddAuditTrailAspNetCore(ResolveRouteTemplate);

private static string ResolveRouteTemplate(HttpContext httpContext)
    => (httpContext.GetEndpoint() as RouteEndpoint)?.RoutePattern?.RawText;
```

The other web API samples call the parameterless overload and record the method only. See
[ASP.NET Core Integration](ASP.NET-Core-Integration#recording-the-http-operation) for why the accessor is
supplied by the application rather than the library.

### EF Core + SQL Server

| Project | .NET Version | Pattern |
|---------|-------------|---------|
| `WebApiEfSqlServerNet5` | .NET 5.0 | `Startup.cs` (classic) |
| `WebApiEfSqlServerNet6` | .NET 6.0 | Minimal API |

Same blog domain. The .NET 6 variant has a more complete setup with full CRUD controllers and an `AuditController` for browsing audit records.

### EF Core + MongoDB

| Project | .NET Version |
|---------|-------------|
| `WebApiEfMongoDbNet8` | .NET 8.0 |

This one shows the MongoDB-specific setup: `UseMongoDb(connStr, dbName)`, `AddAuditTrailMongoDb()`, `AddAuditReadInterceptor(sp)`, and `UseAuditReadFlush()`. No migration step needed.

---

## Worker service sample

| Project | Description |
|---------|-------------|
| `SampleWorkerService` | Background service with no HTTP pipeline |

Demonstrates:
- Custom `WorkerSourceResolver` returning `"OrderProcessingService"`
- Using `IAuditScopeContext.SetUser()` to manually set audit user identity
- Building `AuditTransaction` objects by hand
- Calling `AuditPipeline.ProcessAsync()` directly

This is the reference implementation for non-web scenarios.

---

## Running a sample

1. Make sure the target database is accessible (update the connection string in `appsettings.json`)
2. `cd src/samples/ef/WebApiEfSqlServerNet6` (or whichever sample)
3. `dotnet run`
4. Create a post: `POST /api/posts` with a JSON body
5. Check audit records: `GET /api/audit`

For the MongoDB sample, you need a MongoDB instance running on `localhost:27017` (or update the connection string).

For the worker sample, it runs as a background service and logs audit events periodically. Just `dotnet run` and watch the console output (or check the audit store).

---

Hitting something unexpected while running a sample? See [FAQ & Troubleshooting](FAQ-and-Troubleshooting).
