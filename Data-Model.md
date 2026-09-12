# Data Model

This page documents the audit data model - the objects that get persisted and the database schema they map to.

---

## Object model

### AuditTransaction

The top-level record. One transaction per `SaveChanges` call (or per manual pipeline push).

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `Guid` | Unique identifier |
| `Timestamp` | `DateTimeOffset` | When the operation happened (UTC) |
| `UserId` | `string` | Who performed the action |
| `UserName` | `string` | Display name of the user |
| `IpAddress` | `string` | Client IP address |
| `CorrelationId` | `string` | Request correlation ID for distributed tracing |
| `TraceId` | `string` | Distributed trace ID |
| `Source` | `string` | Application or service name |
| `GdprState` | `GdprStorageState` | GDPR processing state of this transaction |
| `Metadata` | `IDictionary<string, string>` | Custom key-value pairs (serialized as JSON). Always contains the reserved key `__datavigil.user.source` - see [Data provenance](#audit-identity-provenance). May contain `__datavigil.oversize` - see [Column length guards](#column-length-guards) |
| `Entries` | `ICollection<AuditEntry>` | The individual entity changes in this transaction |

All six string properties are bounded in storage, and the pipeline brings each value inside its bound before
the write. See [Column length guards](#column-length-guards) for the limits and what happens on overflow.

### AuditEntry

One entry per entity that was changed (or read) within the transaction.

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `Guid` | Unique identifier |
| `TransactionId` | `Guid` | FK to parent transaction |
| `Action` | `AuditAction` | `Create` (1), `Read` (2), `Update` (3), `Delete` (4) |
| `EntityName` | `string` | Entity class name (e.g., `"Order"`) |
| `EntityId` | `string` | Primary key value(s), converter applied. `byte[]` keys as lowercase hex, composite keys joined with `,`, a `null` part as `null`. See [How values are recorded](EF-Core-Integration#how-values-are-recorded) |
| `EntityTypeName` | `string` | Full CLR type name |
| `Properties` | `ICollection<AuditEntryProperty>` | Property-level changes |

### AuditEntryProperty

One property per field that changed (or was captured for reads).

| Property | Type | Description |
|----------|------|-------------|
| `PropertyName` | `string` | Property/column name |
| `PropertyType` | `string` | CLR type name (e.g., `"System.String"`) |
| `OldValue` | `string` | Previous value, formatted (null for Create) |
| `NewValue` | `string` | New value, formatted (null for Delete) |

Both value columns hold the formatted form of the property, not a plain `ToString()`. The full precedence is in [How values are recorded](EF-Core-Integration#how-values-are-recorded); the short version is that enums record their name, converter-mapped properties record the provider value, a `byte[]` records `byte[N]`, and collections and complex types record JSON.

The column is `NVARCHAR(MAX)` (`text` on PostgreSQL) and is not the limit on what fits. The only cap is the 8000-character budget on JSON the library generates itself: past it the JSON is cut and ends with `...[truncated, full length N, sha256 <16 hex>]`. A long `string` property is stored whole. A value reading `[unrecordable: converter threw <ExceptionType>]` or `[unrecordable: <ExceptionType>]` is deliberate - read it as "this value was not recorded".

---

## Audit identity provenance

Every transaction records **how** its actor was determined, in `Metadata` under the reserved key
`__datavigil.user.source`. The value is the `AuditUserSource` member name.

| Value | Meaning |
|-------|---------|
| `ScopeContext` | Set explicitly via `IAuditScopeContext.SetUser()` |
| `HttpContext` | Taken from the authenticated `HttpContext.User` |
| `ThreadPrincipal` | Taken from `Thread.CurrentPrincipal` |
| `Anonymous` | Resolution succeeded and there genuinely was no user |
| `Unresolved` | Resolution failed - the missing user proves nothing about the action |
| `Unspecified` | A resolver returned a real user but did not declare where it came from |

This needs no schema change - `Metadata` was already persisted. It does mean `Metadata` now carries at
least one entry on every transaction, where it was often `NULL` before.

---

## Column length guards

Every string column on `AuditTransaction` has a bounded length, and the pipeline brings each resolved value
inside that bound *before* the write. The limits live in one place, `AuditColumnLengths`, which both the EF
Core mapping and the pre-write guard read from, so the two can never disagree.

| Property | Limit | On overflow |
|----------|-------|-------------|
| `UserId` | 256 | Truncated |
| `UserName` | 256 | Truncated |
| `IpAddress` | 64 | Truncated |
| `Source` | 512 | Truncated |
| `CorrelationId` | 256 | Rejected to `null` |
| `TraceId` | 256 | Rejected to `null` |

### Why the guard exists

Before the guard, an over-long value simply failed the INSERT. The store returned a failure, the business
write committed anyway, and the outcome was the worst available one: **the change happened and no audit
record existed**. The guard trades a degraded audit record for a missing one.

It lives in `AuditPipeline.GuardColumnLength` rather than in the resolvers, because the resolvers are public
extension points. A guard placed there would be bypassed by any third-party implementation, and the
over-long value would reach the insert again.

### Why some fields are truncated and others rejected

`UserId`, `UserName`, `IpAddress` and `Source` describe the actor. A truncated actor identifier is still an
investigative lead. Nulling one turns "wrong actor" into *no* actor, and an unattributed audit record is
worse than a partially attributed one.

`CorrelationId` and `TraceId` are machine join keys. A truncated key still looks valid and joins to nothing,
which is false evidence rather than degraded evidence. Rejecting the value to `null` is honest about the
loss.

### Truncation is surrogate-safe

`AuditColumnValue.TruncateToColumnLength` never cuts between the halves of a surrogate pair. If the
character at the cut point is a high surrogate, it drops one more character. A lone high surrogate is not
encodable as valid UTF-8, so on PostgreSQL it either fails the insert or is silently replaced with U+FFFD -
reintroducing the very failure the guard exists to prevent.

### The `__datavigil.oversize` metadata key

When any field was guarded, the pipeline records the affected property names in `Metadata` under the
reserved key `__datavigil.oversize` (`AuditMetadataKeys.Oversize`). The value is comma separated with no
spaces, in the fixed order `UserId,UserName,IpAddress,Source,CorrelationId,TraceId`.

```json
"Metadata": {
  "__datavigil.user.source": "HttpContext",
  "__datavigil.oversize": "UserId,CorrelationId"
}
```

Read that record as: the stored `UserId` is the first 256 characters of the real one, and `CorrelationId` is
`null` because the real value did not fit.

When nothing was guarded, the key is **removed** rather than left alone. `Metadata` is public and
consumer-writable, so a clean record must not be able to carry a truncation marker it did not earn, whether
the marker came from a consumer or from an earlier pass over the same dictionary.

The pipeline also logs each guard, without ever logging the values themselves - only the field names and the
observed length against the column maximum. Truncated actor attributes on an `HttpContext` actor log at
Debug, since an over-long claim is a plausible client condition. Everything else logs at Warning: a guarded
join key, or an over-long actor value from a resolver that is expected to control its own output.

---

## Database schema (SQL Server / PostgreSQL)

All tables live in the `audit` schema. The packaged migrations do not follow `options.Storage.Schema`; see [Advanced Topics](Advanced-Topics#schema-configuration-sql-server--postgresql).

### audit.AuditTransactions

```sql
CREATE TABLE [audit].[AuditTransactions] (
    [Id]            UNIQUEIDENTIFIER   NOT NULL  PRIMARY KEY,
    [Timestamp]     DATETIMEOFFSET     NOT NULL,
    [UserId]        NVARCHAR(256)      NULL,
    [UserName]      NVARCHAR(256)      NULL,
    [IpAddress]     NVARCHAR(64)       NULL,
    [CorrelationId] NVARCHAR(256)      NULL,
    [TraceId]       NVARCHAR(256)      NULL,
    [Source]        NVARCHAR(512)      NULL,
    [GdprState]     INT                NOT NULL  DEFAULT 0,
    [Metadata]      NVARCHAR(MAX)      NULL      -- JSON
);

CREATE INDEX [IX_AuditTransactions_Timestamp_Id]
    ON [audit].[AuditTransactions] ([Timestamp], [Id]);
CREATE INDEX [IX_AuditTransactions_UserId_Timestamp_Id]
    ON [audit].[AuditTransactions] ([UserId], [Timestamp], [Id]);
CREATE INDEX [IX_AuditTransactions_CorrelationId_Timestamp_Id]
    ON [audit].[AuditTransactions] ([CorrelationId], [Timestamp], [Id]);
CREATE INDEX [IX_AuditTransactions_GdprState_Timestamp_Id]
    ON [audit].[AuditTransactions] ([GdprState], [Timestamp], [Id]);
```

The column lengths are the ones in `AuditColumnLengths` - the mapping and the pre-write guard read the same
constants.

Every index is a composite ending in `Id`. Queries filter on one of the four leading columns and then order
by `Timestamp` descending with `Id` as the tie-break, so this shape lets the server satisfy the filter, the
sort and the paging key from the index alone. `Id` matters because `Timestamp` is not unique: without it,
two rows sharing a timestamp can straddle a page boundary and be returned twice or skipped.

The earlier single-column indexes (`IX_AuditTransactions_Timestamp`, `_UserId`, `_CorrelationId`, and
`IX_AuditTransactions_GdprState_Timestamp`) are dropped by migration. The new indexes are created first, in
a separate migration, so a rollback never leaves the table unindexed.

### audit.AuditEntries

```sql
CREATE TABLE [audit].[AuditEntries] (
    [Id]             UNIQUEIDENTIFIER   NOT NULL  PRIMARY KEY,
    [TransactionId]  UNIQUEIDENTIFIER   NOT NULL,
    [Action]         INT                NOT NULL,
    [EntityName]     NVARCHAR(256)      NULL,
    [EntityId]       NVARCHAR(256)      NULL,
    [EntityTypeName] NVARCHAR(512)      NULL,

    CONSTRAINT [FK_AuditEntries_AuditTransactions_TransactionId]
        FOREIGN KEY ([TransactionId])
        REFERENCES [audit].[AuditTransactions] ([Id])
        ON DELETE CASCADE
);

CREATE INDEX [IX_AuditEntries_TransactionId] ON [audit].[AuditEntries] ([TransactionId], [Action]);
CREATE INDEX [IX_AuditEntries_EntityName]    ON [audit].[AuditEntries] ([EntityName], [Action]);
```

Both entry indexes carry `Action` as a second column so that filtering by action does not fall back to a
lookup. The index names are unchanged from the single-column versions.

`EntityId` has no pre-write guard. The 256 limit is real, and a formatted key longer than that - a wide
composite key, or a key type that serialises to JSON - fails the insert. The [column length guards](#column-length-guards)
cover the transaction columns only.

### audit.AuditEntryProperties

```sql
CREATE TABLE [audit].[AuditEntryProperties] (
    [Id]            UNIQUEIDENTIFIER   NOT NULL  PRIMARY KEY  DEFAULT NEWSEQUENTIALID(),
    [AuditEntryId]  UNIQUEIDENTIFIER   NOT NULL,
    [PropertyName]  NVARCHAR(256)      NULL,
    [PropertyType]  NVARCHAR(256)      NULL,
    [OldValue]      NVARCHAR(MAX)      NULL,
    [NewValue]      NVARCHAR(MAX)      NULL,

    CONSTRAINT [FK_AuditEntryProperties_AuditEntries_AuditEntryId]
        FOREIGN KEY ([AuditEntryId])
        REFERENCES [audit].[AuditEntries] ([Id])
        ON DELETE CASCADE
);

CREATE INDEX [IX_AuditEntryProperties_AuditEntryId] ON [audit].[AuditEntryProperties] ([AuditEntryId]);
```

### Cascade deletes

Deleting an `AuditTransaction` cascades to its `AuditEntries`, and deleting an `AuditEntry` cascades to its `AuditEntryProperties`. This means `PurgeBeforeAsync` only needs to delete transactions - entries and properties go with them.

### Reference tables

`MigrateAuditSqlServerDb()` and `MigrateAuditPostgreSqlDb()` also create four reference tables and seed them,
one row per enum member. They exist so that a report or a query written in SQL can join an integer column
to a readable name without the C# enum to hand. The audit tables carry no foreign keys to them, and no
store queries them - `AuditDbContextBase` exposes each as a `DbSet`, nothing more.

| Table | Seeded from | Rows |
|-------|-------------|------|
| `audit.RefAuditActions` | `AuditAction` | `Create`, `Read`, `Update`, `Delete` |
| `audit.RefAuditUserSources` | `AuditUserSource` | `Unspecified`, `Unresolved`, `Anonymous`, `ScopeContext`, `HttpContext`, `ThreadPrincipal` |
| `audit.RefGdprFieldActions` | `GdprFieldAction` | `Exclude`, `Mask`, `Anonymize`, `Hash`, `Custom` |
| `audit.RefGdprStorageStates` | `GdprStorageState` | `Original`, `PartiallyProcessed`, `FullyAnonymized`, `Erased` |

All four share one shape:

```sql
CREATE TABLE [audit].[RefAuditActions] (
    [Id]          INT             NOT NULL  PRIMARY KEY,
    [Name]        NVARCHAR(64)    NOT NULL,
    [Description] NVARCHAR(512)   NULL
);

CREATE UNIQUE INDEX [IX_RefAuditActions_Name] ON [audit].[RefAuditActions] ([Name]);
```

`Id` is the enum's numeric value, so `AuditEntries.Action = 3` joins to `Update` and `AuditTransactions.GdprState = 3`
joins to `Erased`. The unique index on `Name` is `IX_<Table>_Name` for each table.

---

## MongoDB document structure

In MongoDB, each `AuditTransaction` is a single document in the `audit_transactions` collection. Entries and properties are embedded arrays:

```json
{
  "_id": "550e8400-e29b-41d4-a716-446655440000",
  "Timestamp": "2026-04-16T10:30:00+00:00",
  "UserId": "user-42",
  "UserName": "Alice",
  "IpAddress": "192.168.1.10",
  "CorrelationId": "abc-123",
  "TraceId": "def-456",
  "Source": "OrderService",
  "GdprState": 0,
  "Metadata": { "RequestPath": "/api/orders" },
  "Entries": [
    {
      "Id": "660e8400-e29b-41d4-a716-446655440001",
      "Action": 3,
      "EntityName": "Order",
      "EntityId": "42",
      "EntityTypeName": "MyApp.Entities.Order",
      "Properties": [
        {
          "PropertyName": "Status",
          "PropertyType": "System.String",
          "OldValue": "Pending",
          "NewValue": "Shipped"
        }
      ]
    }
  ]
}
```

No joins are needed - the entire audit trail for one operation is in a single document.

---

## File storage format

Each daily JSON file (`audit-2026-04-16.json`) contains a JSON array of transaction objects using the same structure as the object model above. The format is identical to what `System.Text.Json` serializes from `AuditTransaction`.
