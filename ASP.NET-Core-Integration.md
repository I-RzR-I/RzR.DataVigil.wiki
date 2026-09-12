# ASP.NET Core Integration

The `RzR.DataVigil.AspNetCore` package plugs into the HTTP pipeline to automatically resolve user identity and request correlation information. Without it, the library falls back to `Thread.CurrentPrincipal` and `System.Diagnostics.Activity`, which works fine for workers and console apps but misses the richer context available in a web request.

---

## What it registers

```csharp
builder.Services.AddAuditTrailAspNetCore();
```

This single call registers five things (six when you pass a route accessor - see below):

| Registration | Lifetime | What it does |
|-------------|----------|-------------|
| `IHttpContextAccessor` | Singleton | Needed to access `HttpContext` outside of controllers. Added with `TryAdd`, so an accessor you already registered is left alone |
| `AspNetCoreUserResolver` | Scoped | Takes over from `DefaultUserResolver`. Reads identity from `HttpContext.User` |
| `AspNetCoreCorrelationProvider` | Scoped | Takes over from `DefaultCorrelationProvider`. Reads correlation IDs from request headers |
| `HttpOperationMetadataEnricher` | Scoped | Stamps the request method and matched route template onto each transaction, as an `IAuditMetadataEnricher` |
| `AuditIdentityResolutionDiagnostic` | Singleton (`IHostedService`) | At startup, warns if `IAuditUserResolver` still resolves to `DefaultUserResolver`. Warns only, never fails startup |

Both resolver registrations use a take-over rule rather than a blind replace: the ASP.NET Core
implementation is installed only when the contract slot is empty or still holds the built-in default. A
resolver you registered yourself is never displaced.

The last two registrations use `TryAddEnumerable`, so calling `AddAuditTrailAspNetCore()` more than once
does not register the enricher or the diagnostic twice.

---

## Recording the HTTP operation

`HttpOperationMetadataEnricher` writes two metadata keys onto the audit transaction:

| Key | Value |
|-----|-------|
| `__datavigil.http.method` | The request method, accepted only when it is 24 characters or fewer and all ASCII letters |
| `__datavigil.http.route` | The matched route template, trimmed and capped at 512 characters |

The method is stamped out of the box. The route template is not, because reading it means referencing the
ASP.NET Core routing packages, whose surface differs between versions. Supply an accessor instead:

```csharp
builder.Services.AddAuditTrailAspNetCore(ResolveRouteTemplate);

static string ResolveRouteTemplate(HttpContext httpContext)
    => (httpContext.GetEndpoint() as RouteEndpoint)?.RoutePattern?.RawText;
```

The enricher stamps nothing when `IAuditScopeContext` carries a user. Work that set its own identity is no
longer the ambient request, so tagging it with the request's method and route would be misleading.

Accessor installation is last-non-null-wins. Each call that passes an accessor replaces the previous one; a
parameterless call installs none and leaves any accessor already installed in place. Calling the
parameterless overload after the accessor overload therefore does not silently drop route stamping.

See [Advanced Topics](Advanced-Topics#transaction-metadata) for how these keys sit alongside the rest of the
transaction metadata.

---

## User resolution

`AspNetCoreUserResolver` implements `IAuditUserResolver`. It uses a fallback chain:

1. **`IAuditScopeContext`** - if someone manually set the user (via `SetUser()`), that takes priority. This is how you override the HTTP identity in special cases.
2. **`HttpContext.User`** - the normal path for web requests.

When reading from `HttpContext.User`, it extracts:

| Field | Source |
|-------|--------|
| `UserId` | `NameIdentifier` claim -> `sub` claim -> `Identity.Name` (first match wins) |
| `UserName` | `Identity.Name` |
| `IpAddress` | `HttpContext.Connection.RemoteIpAddress` |
| `Roles` | All claims of type `ClaimTypes.Role` or `"role"`, plus whatever each identity declares as its `ClaimsIdentity.RoleClaimType` |
| `Claims` | All other claims as a `Dictionary<string, string>` |

If there's no authenticated user (anonymous request), the resolver returns null values and the audit record will have empty user fields.

---

## Correlation and trace IDs

`AspNetCoreCorrelationProvider` implements `IAuditCorrelationProvider`. It takes an explicit override first, then well-known headers, then framework-level identifiers.

### Correlation ID resolution

| Priority | Source |
|----------|--------|
| 1 | `IAuditScopeContext.SetCorrelationId()` |
| 2 | `X-Correlation-Id` request header |
| 3 | `X-Request-Id` request header |
| 4 | `HttpContext.TraceIdentifier` |
| 5 | `Activity.Current.TraceId`, as a 32-character lowercase W3C hex string |

The last step is the W3C **trace ID**, not `Activity.Current.Id`. It is produced only when `Activity.Current`
exists and uses the W3C ID format; otherwise the correlation ID is null.

Every candidate is validated before it is accepted. A value is refused when it is longer than 256 characters
or contains anything outside `A-Z a-z 0-9 . _ : -`. A refused value falls through to the next source rather
than failing the write, so an audit record is always produced. A refused scope value logs a Warning, because
you set it; refused header and `TraceIdentifier` values log at Debug, because a caller can drive those at
will. The rejected value itself is never logged.

### Trace ID resolution

| Priority | Source |
|----------|--------|
| 1 | `Activity.Current.TraceId`, as a 32-character lowercase W3C hex string |

`GetTraceId()` reads the distributed trace context only. `HttpContext.TraceIdentifier` is a per-connection
request identifier, not a distributed trace ID, so it feeds the correlation chain and not this one.

If your API gateway or load balancer injects `X-Correlation-Id`, it'll flow through to every audit record automatically. This is helpful for tracing a single user action across multiple services.

---

## Read-flush middleware

This middleware is for MongoDB. With `AddAuditTrailMongoDb()` and read auditing enabled, every entity EF Core materializes during the request adds an entry to a scoped `AuditReadCollector`, and the middleware flushes them after the response:

```csharp
var app = builder.Build();

app.UseRouting();
app.UseAuthorization();
app.UseAuditReadFlush();   // place after routing/auth, before MapControllers
app.MapControllers();
```

Under the hood it's a simple inline middleware:

1. Calls `next()` - lets the rest of the pipeline run
2. Resolves `AuditReadCollector` from the request scope
3. If `HasEntries` is true, calls `FlushAsync()` which wraps all collected read entries into an `AuditTransaction` and pushes it through `AuditPipeline.ProcessAsync()`

SQL Server and PostgreSQL do not use the collector. There, each SELECT's read transaction goes to the pipeline the moment the command completes, and `AddAuditTrailMongoDb()` is the only call that registers `AuditReadCollector` at all. On a relational store the middleware resolves nothing and does nothing; leaving it in is harmless. The same applies when there were no reads during the request or read auditing is off.

The `EntityId` on a Mongo read entry is formatted the same way as on the write path, with one enum caveat described under [Read auditing](EF-Core-Integration#mongodb). Read entries carry property names, never values.

---

## Comparison: with vs. without AspNetCore

| Behavior | Without `AddAuditTrailAspNetCore()` | With `AddAuditTrailAspNetCore()` |
|----------|--------------------------------------|----------------------------------|
| User resolution | `IAuditScopeContext` -> `Thread.CurrentPrincipal` -> anonymous | `IAuditScopeContext` -> `HttpContext.User` |
| Correlation ID | `IAuditScopeContext` -> `Activity.Current.TraceId` | `IAuditScopeContext` -> `X-Correlation-Id` -> `X-Request-Id` -> `HttpContext.TraceIdentifier` -> `Activity.Current.TraceId` |
| Trace ID | `Activity.Current.TraceId` | `Activity.Current.TraceId` (unchanged) |
| IP address | Not available | `HttpContext.Connection.RemoteIpAddress` |
| Roles/Claims | Not extracted | Extracted from `HttpContext.User.Claims`, honouring each identity's configured `ClaimsIdentity.RoleClaimType` |
| HTTP method / route metadata | Not recorded | `__datavigil.http.method`, plus `__datavigil.http.route` when you supply a route accessor |
| Provenance recorded | `ScopeContext` / `ThreadPrincipal` / `Anonymous` | `ScopeContext` / `HttpContext` / `Anonymous` |

### Registration order

Registration is **order-independent**. `AddAuditTrailAspNetCore()` may be called before or after
`AddAuditTrail()`, and resolver precedence is the same either way:

```
explicitly configured resolver  >  AspNetCoreUserResolver  >  DefaultUserResolver
```

A resolver you register through `options.UseUserResolver<T>()` always wins, in either order, because
`AddAuditTrailAspNetCore()` only takes over a slot that is empty or still holds the built-in default.

Repeat calls are safe:

- The enricher and the startup diagnostic are registered once, no matter how many calls you make.
- The route accessor is last-non-null-wins. A parameterless call never clears an accessor installed by an
  earlier call.

If an ASP.NET Core host still ends up on the non-HTTP `DefaultUserResolver` - for instance because a later
registration claimed `IAuditUserResolver` outright - `AuditIdentityResolutionDiagnostic` logs a warning at
startup so it does not go unnoticed. It warns only; it never fails startup, since a host may legitimately
run a custom resolver.

For worker services and console apps, don't install this package. Use `IAuditScopeContext.SetUser()` instead - see [Advanced Topics](Advanced-Topics#worker-services-and-console-apps).
