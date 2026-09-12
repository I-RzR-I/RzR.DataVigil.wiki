# FAQ and Troubleshooting

Common questions, then the symptoms people actually hit, with the cause and the fix for each.

---

## Common questions

### Do I need all the packages?

No. `RzR.DataVigil.Core` is the only mandatory one. Add `EFCore` if you want automatic interception, `AspNetCore` if you're in a web app, and one storage package. See the [Package Reference Summary](Home#packages-at-a-glance).

### Can I audit multiple DbContexts?

Yes. Call `options.EfCore.Intercept<T>()` for each context, and make sure each context registration includes `opts.AddAuditInterceptors(sp)`.

### What .NET versions are supported?

The library targets **.NET Standard 2.1**, which means .NET Core 3.0+, .NET 5+, .NET 6+, etc. The MongoDB storage package targets **net8.0** specifically because the MongoDB EF Core provider requires it. The sample projects demonstrate usage across .NET 5 through .NET 9.

### What database versions are supported?

For PostgreSQL, **13** is the tested minimum major version. Nothing blocks an older server: after the migration succeeds, `MigrateAuditPostgreSqlDb()` reads the server version and logs a Warning naming it when it is below 13, and Debug otherwise. PostgreSQL 12 has reached end of life.

### Can I use a different database for the audit store vs. my app?

Yes, and it's recommended. The `AuditDb` connection string points to the audit database, while your app's `DbContext` uses its own connection string. They're completely independent.

### What happens if the audit store fails?

The main `SaveChanges` still goes through. Audit failures are handled within the pipeline and don't block or roll back the application's database operations.

Read that the other way round too: because audit persistence happens after your business write has committed, a lost audit record does not roll anything back. That is the trade-off behind the length guards described below.

### Does read auditing affect performance?

It adds overhead because the interceptor fires on every SELECT. For high-throughput read scenarios, test the impact before enabling it in production. Consider enabling it only on specific contexts or using manual read logging (`AuditReadService`) for targeted auditing.

---

## Querying and paging

### My query returns 500 rows when I asked for more

**Symptom.** You pass `Take = 1000` (or 5000, or `int.MaxValue`) and get exactly 500 records back.

**Cause.** Every audit store caps the page size at `AuditQueryLimits.MaxTake`, which is 500. The request is capped, never rejected, and the store logs a Warning naming the requested size.

**Fix.** Page with `Skip`. The remaining records are still there.

```csharp
var skip = 0;
while (true)
{
    var page = await store.QueryAsync(new AuditTransactionQuery { Skip = skip, Take = 500 });
    var batch = page.Response?.ToList() ?? new List<AuditTransaction>();
    if (batch.Count == 0)
        break;

    Process(batch);
    skip += batch.Count;
}
```

**Validation.** Check your logs for `The requested audit query page size ... exceeds the maximum`. If that line is there, the cap fired.

### My paging loop stops early now

**Symptom.** A loop that used to walk the whole audit trail now stops after the first iteration, or after a few, and reports fewer records than the store holds.

**Cause.** Same cap. The loop almost certainly breaks on `batch.Count < requestedTake`, which used to be a safe end-of-data test. It is not one any more: a page can be short because it was capped, not because the data ran out.

**Fix.** Break on `batch.Count == 0`, and advance `skip` by the number of records you actually received, as in the loop above. Never advance by the number you requested.

### Take = 0 returns nothing at all

That is deliberate, not a bug. `Take = 0` means "no record was asked for", so the store returns an empty result without querying. A negative `Take` normalises to the default of 10, and a negative `Skip` normalises to 0; both log at Debug.

---

## Missing or wrong audit data

### Audit records stopped appearing for one user

**Symptom.** Every other user is audited normally. One user's changes commit to the business tables but produce no audit record at all.

**Cause.** That user has an unusually long identity value. Before the length guards, an over-long `UserName` or `UserId` overflowed its column and failed the audit INSERT. Because audit persistence runs after the business write has committed, the business change survived and the audit record was silently lost.

**Fix.** Upgrade. The pipeline now guards every bounded column before the write:

| Field | Limit | On overflow |
|-------|-------|-------------|
| `UserId` | 256 | Truncated |
| `UserName` | 256 | Truncated |
| `IpAddress` | 64 | Truncated |
| `Source` | 512 | Truncated |
| `CorrelationId` | 256 | Dropped to null |
| `TraceId` | 256 | Dropped to null |

`CorrelationId` and `TraceId` are dropped rather than truncated, because a truncated correlation ID silently joins the wrong traces, which is worse than having none.

**Diagnosis.** Look for `__datavigil.oversize` in the transaction `Metadata`. It holds the guarded field names, comma separated, in the fixed order `UserId,UserName,IpAddress,Source,CorrelationId,TraceId`. The pipeline also logs when it fires. See [Advanced Topics](Advanced-Topics#transaction-metadata).

```csharp
if (transaction.Metadata.TryGetValue("__datavigil.oversize", out var guarded))
    logger.LogWarning("Audit fields guarded for length: {Fields}", guarded);
```

Finding the key means the record was written but a value was shortened or dropped. Fix the upstream identity value if you need the full one.

### My background job's audit records show the wrong user

**Symptom.** Work kicked off from a request, or a job that sets its own identity and then does more work, produces audit records attributed to the wrong actor, often the HTTP user who triggered it.

**Cause.** `IAuditScopeContext.Dispose()` does not clear the user. It is a deliberate no-op. Disposing the context object does not reset the identity; only a fresh DI scope gives you a fresh, empty context. Code that assumed `Dispose()` clears leaves the identity set for everything that follows in the same scope.

The earlier clearing behaviour caused the opposite defect. In-flight work that ran after the dispose read back "nothing set", fell through to the next resolver, and inherited the ambient request identity, so the record was attributed to whoever happened to be in `HttpContext` at that moment.

**Fix.** Reset explicitly.

```csharp
scopeContext.SetUser(new AuditUserInfo { UserId = "batch-job", UserName = "BatchProcessor" });
try
{
    await DoWorkAsync();
}
finally
{
    scopeContext.SetUser(null);   // explicit reset, Dispose() will not do it for you
}
```

> **WARNING - in a web host, `SetUser(null)` does not mean "no user".**
>
> It clears the override and lets the chain fall through to `HttpContext.User`. If you want the work
> attributed to a service identity rather than the caller, keep the override set for the whole job rather
> than resetting mid-way.

The cleanest option for background work is a dedicated DI scope: create it, set the user, do the work, dispose the scope. A new scope always starts with an empty context. See [Advanced Topics](Advanced-Topics#worker-services-and-console-apps).

### UserId is null in audit records

In ASP.NET Core: make sure `AddAuditTrailAspNetCore()` is called and the request has an authenticated user. Check that your auth middleware runs before the controller.

If the call is there and identity is still missing, check the startup log. `AuditIdentityResolutionDiagnostic` logs a Warning when `IAuditUserResolver` still resolves to `DefaultUserResolver`, which means another registration claimed the contract outright. It warns only and never fails startup. See [ASP.NET Core Integration](ASP.NET-Core-Integration#registration-order).

In a worker/console: you need to call `IAuditScopeContext.SetUser()` explicitly before pushing transactions.

### CorrelationId is null even though I sent a header

The value was refused by validation. A correlation ID is accepted only when it is 256 characters or fewer and contains nothing outside `A-Z a-z 0-9 . _ : -`. A refused value falls through to the next source rather than failing the write.

Refused headers log at Debug, because a caller can drive them at will. A refused value you set through `IAuditScopeContext.SetCorrelationId()` logs at Warning, because that one is your defect. The rejected value itself is never logged, since it is unvalidated input that may carry control characters or a secret. See [ASP.NET Core Integration](ASP.NET-Core-Integration#correlation-and-trace-ids).

### Audit records aren't being created

Check these in order:
1. Is your entity marked with `IAuditable`?
2. Did you call `options.EfCore.Intercept<YourDbContext>()`?
3. Did you call `opts.AddAuditInterceptors(sp)` in your `AddDbContext` registration?
4. Did you call `AddAuditTrailEfCore()`?
5. Did you register a storage provider (`AddAuditTrailSqlServer()`, etc.)?
6. For SQL-based stores: did you run the migration (`MigrateAuditSqlServerDb()`)?

### "No service for type 'IAuditStore'" exception

You forgot to register a storage provider. Add one of:
- `services.AddAuditTrailSqlServer()`
- `services.AddAuditTrailPostgreSqlServer()`
- `services.AddAuditTrailMongoDb()`
- `services.AddAuditTrailFileStorage()`

### GDPR policies aren't being applied

**Symptom.** A rule is configured, the entity is audited, and the stored `OldValue`/`NewValue` still hold the raw value. If no rule on the entity matched, `GdprState` on the transaction is `Original`.

**Cause.** The rule never matched a property. A rule is looked up by exact, case-sensitive comparison against the `PropertyName` the interceptor recorded, and the builder keeps only the last member of the expression you give it. `c => c.Profile.Email` compiles, produces a rule named `Email`, and matches nothing, because the interceptor records `Profile` as one JSON property. Unmatched rules are not logged.

**Fix.** Check these in order:

1. The type in `ForEntity<T>()` is the entity being audited, so `EntityName` matches exactly.
2. The rule name matches the recorded `PropertyName` exactly, case included. Open a stored record and compare its property list with what you configured.
3. Complex, owned and collection properties are one JSON property. Target the container - `c => c.Profile`, not `c => c.Profile.Email`. See [GDPR Compliance](GDPR-Compliance#rules-match-the-recorded-property-name-not-fields-inside-a-value).
4. The entity implements `IAuditable`; policies only run on audited entities.
5. The property is not excluded from auditing. An excluded property never reaches the processor, so no rule can touch it.

**Validation.** `GdprState` is the reliable check. `Original` means no rule on that entity matched; `PartiallyProcessed` or `FullyAnonymized` means at least one did.

### Read entries show up but are empty

Make sure you called `IncludeReadProperties()` on the EF Core options. Without it, only entity names and IDs are captured - no property details.

### A property value reads `[unrecordable: ...]`

**Symptom.** `OldValue` or `NewValue` holds `[unrecordable: converter threw CryptographicException]` or `[unrecordable: JsonException]` instead of a value.

**Cause.** Deliberate. The first form means the property's EF `ValueConverter` threw while producing the provider value; the second means System.Text.Json failed to serialise a complex value. In both cases the library writes the marker and nothing else; it does not fall back to the CLR value, the previous value or `null`, so a value it could not capture cannot pass for one it did. The business write was unaffected; only the audit record carries the marker.

**Fix.** Look at the converter or the object graph on the entity and fix whichever threw. Records already written keep their marker. See [EF Core Integration](EF-Core-Integration#how-values-are-recorded).

### Values changed form after upgrading to 2.1.0

**Symptom.** The same property records differently before and after the upgrade. A complex type that used to record its type name now records JSON; a `byte[]` records `byte[16]`; an encrypted property records ciphertext; an enum records its member name even when it is mapped through a converter; a `byte[]` key shows up in `EntityId` as lowercase hex (32 characters for a 16-byte key); a large JSON value ends in `...[truncated, full length N, sha256 ...]`.

**Cause.** 2.1.0 changed how values are recorded. The full precedence is in [EF Core Integration](EF-Core-Integration#how-values-are-recorded).

**Fix.** Nothing to repair. Old rows are not rewritten, so a store that spans the upgrade holds both shapes, and anything that parses `OldValue`/`NewValue` has to accept both. Review two kinds of GDPR rule: a rule on an encrypted property now transforms ciphertext (`HashOnStorage` under a non-deterministic converter no longer gives a stable digest), and a rule for a field inside a JSON container has to target the container. See [GDPR Compliance](GDPR-Compliance#rules-match-the-recorded-property-name-not-fields-inside-a-value).

### A same-length `byte[]` edit is missing, or an encrypted property changes on every save

**Symptom.** Editing a `byte[]` property to a different value of the same length produces no property on the Update entry. Or the opposite: every save records a change on a property with an encrypting converter, with different ciphertext on each side, although the plaintext never changed.

**Cause.** Before 2.1.0 the Update path did not compare model values the way EF does. That is what let a `byte[]` edit slip through and made a converter with per-call output look like a change on every save.

**Fix.** Upgrade. The Update path compares model values - the property's EF `ValueComparer`, then `SequenceEqual` for `byte[]`, then `Equals` - before formatting anything, so a same-length `byte[]` edit is recorded and a non-deterministic converter no longer produces phantom changes. If you still see either, confirm which version of `RzR.DataVigil.EFCore` is actually loaded.

---

## Startup and migrations

### Startup takes hours after upgrading

**Symptom.** The first start after an upgrade hangs for a long time before the app serves traffic. Nothing has failed; nothing is progressing either.

**Cause.** Two index migrations, `WidenAuditTransactionQueryIndexes` and `DropLegacyAuditTransactionIndexes`, are rebuilding every secondary index on `AuditTransactions` as a composite ending in `Id`. On a production-sized audit table that is a long build. `MigrateAuditSqlServerDb()` and `MigrateAuditPostgreSqlDb()` raise the command timeout to six hours for the migration scope precisely because the thirty-second provider default would abort it.

**Fix.**

1. **Run migrations from exactly one process.** EF Core 5 takes no migration lock, so every replica that starts at once will start its own index build against the same table. The DDL is idempotent, so nothing corrupts, but concurrent builds on a large table are a bad place to be. Migrate from a single instance, a release job, or a deployment step - not from every replica's startup path.
2. **Check free space.** Old and new indexes coexist between the two migrations, so you need at least the current total index size of `AuditTransactions` available on top of what you already use.
3. **Expect slower audit inserts during the window.** With both sets present, each insert maintains eight secondary indexes instead of four.
4. **On SQL Server Standard, Web or Express, use a maintenance window.** The build goes offline on those editions and holds a lock; audit inserts queue behind it. Enterprise, Developer, Evaluation, Azure SQL Database and Azure SQL Managed Instance build online.

A fresh installation runs both migrations against an empty table and can ignore all of this.

Full guidance, including how to pre-create the indexes by hand, is in [`docs/using.md`](https://github.com/I-RzR-I/RzR.DataVigil/blob/main/docs/using.md) under "Upgrading: The Audit Index Migrations". See also [Storage Providers](Storage-Providers).

### PostgreSQL: "CREATE INDEX CONCURRENTLY cannot run inside a transaction block"

**Symptom.** The index migration fails immediately with that message.

**Cause.** You applied a generated SQL script inside a transaction. Both migrations use `CREATE INDEX CONCURRENTLY` and `DROP INDEX CONCURRENTLY`, which PostgreSQL refuses to run in a transaction block.

**Fix.** Use `MigrateAuditPostgreSqlDb()`, which calls `Database.Migrate()`. The migrations declare `suppressTransaction: true`, so EF Core executes them outside a transaction.

```bash
# WRONG - -1 wraps the whole script in a single transaction and the CONCURRENTLY statements fail.
psql -1 -f audit-migration.sql
```

If you must run a generated script, run it with no wrapping transaction at all: no `-1`, no `--single-transaction`, and no `BEGIN` of your own.

**After a failed build, check for INVALID indexes.** PostgreSQL leaves a failed concurrent build behind as an INVALID index, and `CREATE INDEX CONCURRENTLY IF NOT EXISTS` will then skip it forever because something with that name already exists. `DropLegacyAuditTransactionIndexes` checks for exactly this: if any replacement index is missing or invalid it raises an error naming them and leaves the legacy indexes in place, so you are never left without an index behind a filter. Recover with `REINDEX INDEX CONCURRENTLY`, or `DROP INDEX CONCURRENTLY` and re-apply `WidenAuditTransactionQueryIndexes`, then run the drop migration again.

---

## Other

### Infinite recursion / stack overflow on SaveChanges

This shouldn't happen if you're using the library correctly. The interceptor has a built-in guard that skips any `DbContext` inheriting from `AuditDbContextBase`. If you're seeing this, make sure your audit `DbContext` extends `AuditDbContextBase` (the storage packages handle this automatically).

### File storage: "file is in use" errors

`FileAuditStore` uses `lock` for thread safety, but it won't protect against multiple processes writing to the same directory. If you have multiple app instances, use a database-backed store instead of file storage.

---

## Where to get help

- [Source Code](https://github.com/I-RzR-I/RzR.DataVigil) - open an issue with the failing registration and the relevant log lines
- [Changelog](https://github.com/I-RzR-I/RzR.DataVigil/blob/main/docs/CHANGELOG.md) - check whether the behaviour you hit changed in a release
