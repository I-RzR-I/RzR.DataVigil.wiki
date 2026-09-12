# RzR.DataVigil Wiki

Welcome to the DataVigil wiki. This is a .NET audit trail library that plugs into Entity Framework Core and tracks who changed what, when, and why - with built-in GDPR support.

If you're just getting started, the [Getting Started](Getting-Started) page is the fastest path to a working setup. For everyone else, here's what this wiki covers.

---

## What is DataVigil?

DataVigil is a set of NuGet packages that automatically capture create, update, and delete operations from EF Core's change tracker. You can also opt in to read (SELECT) auditing if your compliance requirements call for it. Every audit record gets enriched with user identity, IP address, correlation/trace IDs, and a timestamp - then persisted to whichever storage backend you pick.

On the GDPR side, you can define field-level rules that mask, hash, anonymize, or exclude sensitive properties before they're ever written. There's a separate retrieval layer too, so different users see different levels of detail based on their roles and claims. And when somebody invokes their right-to-erasure, one call replaces their identity on every transaction they performed - the entries themselves stay as written, so payload fields still need storage rules.

---

## Wiki Pages

| Page | What's in it |
|------|-------------|
| [Getting Started](Getting-Started) | Install the packages, wire up DI, see audit records flowing in under 5 minutes |
| [Architecture](Architecture) | How the pieces fit together - package dependency graph, data flow, interceptor pipeline |
| [Configuration Reference](Configuration-Reference) | Every option on `AuditTrailOptions`, `EfCoreAuditOptions`, `StorageOptions`, `GdprOptions` |
| [EF Core Integration](EF-Core-Integration) | Interceptors, change tracker, read auditing, entity marking with `IAuditable` / `IAuditableEntity`, how property values are formatted and serialised |
| [ASP.NET Core Integration](ASP.NET-Core-Integration) | User resolution from `HttpContext`, correlation headers, read-flush middleware |
| [Storage Providers](Storage-Providers) | SQL Server, PostgreSQL, MongoDB, File - setup, migrations, differences |
| [GDPR Compliance](GDPR-Compliance) | Storage policies, retrieval policies, right-to-erasure, `GdprStorageState` lifecycle |
| [Advanced Topics](Advanced-Topics) | Worker services, manual audit entries, custom resolvers, data retention, entity exclusions |
| [Data Model](Data-Model) | `AuditTransaction`, `AuditEntry`, `AuditEntryProperty` - schema, relationships, indexes |
| [API Reference](API-Reference) | Public interfaces, enums, models, extension methods - the full surface area |
| [Samples](Samples) | Walk-through of the included sample projects |
| [FAQ & Troubleshooting](FAQ-and-Troubleshooting) | Common issues and how to fix them |

---

## Packages at a Glance

| Package | Purpose | Required? |
|---------|---------|-----------|
| `RzR.DataVigil.Abstractions` | Interfaces, enums, models | Pulled in by Core |
| `RzR.DataVigil.Core` | Pipeline, GDPR processor, options, resolvers | Always |
| `RzR.DataVigil.EFCore` | SaveChanges + command interceptors | If using EF Core |
| `RzR.DataVigil.AspNetCore` | HttpContext-based user/correlation resolvers | If hosting in ASP.NET Core |
| `RzR.DataVigil.Storage.EfSqlServer` | SQL Server audit store | Pick one storage |
| `RzR.DataVigil.Storage.EfPostgreSql` | PostgreSQL audit store | Pick one storage |
| `RzR.DataVigil.Storage.EfMongoDb` | MongoDB audit store | Pick one storage |
| `RzR.DataVigil.Storage.File` | JSON file audit store | Pick one storage |

All library packages target **.NET Standard 2.1** (except MongoDB which targets **net8.0**). EF Core 5.0+ is the minimum for the interceptor layer. For PostgreSQL, **13** is the tested minimum major version.

---

## Behaviour worth knowing up front

Four defaults surprise people often enough to belong on the front page.

- **Query paging is bounded.** `Take` is capped at 500, `Take = 0` returns nothing, and negatives normalise. A short page is the cap, not the end of the data - page with `Skip`. See [Getting Started](Getting-Started).
- **Audit columns are length-guarded before the write.** An over-long user name or correlation ID is truncated or dropped and noted in the transaction metadata, instead of failing the insert and losing the whole audit record. See [Advanced Topics](Advanced-Topics#transaction-metadata).
- **`AddAuditTrailAspNetCore()` is order-independent.** It never displaces a resolver you registered yourself, and a startup diagnostic warns if HTTP identity is not going to reach your audit records. See [ASP.NET Core Integration](ASP.NET-Core-Integration).
- **Converter-mapped properties record the provider value, and complex ones record JSON.** An encrypting converter records ciphertext, not the plaintext you set on the entity. A collection or owned type is stored as one JSON document. See [How values are recorded](EF-Core-Integration#how-values-are-recorded).

If something is not behaving the way you expect, start at [FAQ & Troubleshooting](FAQ-and-Troubleshooting).

---

## Quick Links

- [NuGet Packages](https://www.nuget.org/profiles/RzR) - published packages
- [Source Code](https://github.com/I-RzR-I/RzR.DataVigil) - GitHub repository
- [Changelog](https://github.com/I-RzR-I/RzR.DataVigil/blob/main/docs/CHANGELOG.md) - release history
