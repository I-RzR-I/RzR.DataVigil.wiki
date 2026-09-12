# GDPR Compliance

DataVigil has built-in support for GDPR at the field level. You pick which properties on which entities need protection, and the library handles the transformations automatically. There are two independent layers - storage policies and retrieval policies - plus a right-to-erasure mechanism for Article 17 requests.

---

## Storage policies

Storage policies transform data *before* it reaches the database. The original value is never persisted, so these transformations are permanent and irreversible.

### Configuring storage rules

```csharp
builder.Services.AddAuditTrail(options =>
{
    options.Gdpr.ForEntity<Customer>(e =>
    {
        e.ExcludeOnStorage(c => c.CreditCard);
        e.MaskOnStorage(c => c.Email);
        e.AnonymizeOnStorage(c => c.FullName);
        e.HashOnStorage(c => c.Ssn);
        e.TransformOnStorage(c => c.Phone, val => $"+***-***-{val[^4..]}");
    });
});
```

### Available actions

| Action | Method | What happens | Example |
|--------|--------|-------------|---------|
| Exclude | `ExcludeOnStorage(field)` | Property removed from the audit entry entirely | `CreditCard` property is gone |
| Mask | `MaskOnStorage(field)` | First char + asterisks + last char. Values of 5 characters or more keep their length; 3-4 character values get three asterisks and grow to 5; 2 characters or fewer become `***` | `"alice@mail.com"` -> `"a************m"` |
| Anonymize | `AnonymizeOnStorage(field)` | Replaced with a fixed marker | `"Alice Smith"` -> `"[ANONYMIZED]"` |
| Hash | `HashOnStorage(field)` | SHA-256 hex digest (64 characters) | `"123-45-6789"` -> `"a1b2c3...f6"` |
| Custom | `TransformOnStorage(field, func)` | Your own `Func<string, string>` | Whatever you write |

Null values are never transformed. If the field value is null going in, it stays null.

A property mapped through an EF `ValueConverter` is transformed after conversion, on the provider value, because that is what the audit trail records. Masking an encrypted `Email` masks the ciphertext, not the address. `HashOnStorage` under a converter that is not deterministic - one that picks a fresh IV on every write - no longer gives you a stable digest, so the hash cannot correlate one subject across records; use `Exclude` or `Anonymize` on those properties instead. Ciphertext is still personal data for as long as the key exists, so a converter is not a substitute for a rule. See [EF Core Integration](EF-Core-Integration#how-values-are-recorded) for the full recording precedence.

### Rules match the recorded property name, not fields inside a value

A rule matches when its name equals the `PropertyName` on the audit entry, compared ordinally - exact case, no paths. The name is the last member of the expression you hand to the builder, so `c => c.Email` yields a rule named `Email`.

That matters for anything the interceptor records as JSON. A complex, owned or collection property is one audit property whose value is the whole document; there is no separate property for the fields inside it. So the rule has to sit on the container:

```csharp
options.Gdpr.ForEntity<Customer>(e =>
{
    e.MaskOnStorage(c => c.Profile.Email);   // compiles, yields a rule named "Email", matches nothing
    e.MaskOnStorage(c => c.Profile);         // matches "Profile" and masks the whole JSON document
});
```

The rule then applies to the document as one string. `Mask` turns `{"Email":"alice@mail.com"}` into `{` + asterisks + `}`, `Hash` hashes the JSON, `Exclude` drops the property from the entry, `Anonymize` replaces it with `[ANONYMIZED]`. Retrieval rules resolve names the same way.

An unmatched rule is not reported anywhere. If a rule seems to do nothing, open a real record and compare its `PropertyName` list with the names you configured. A transaction whose `GdprState` is still `Original` when you expected a rule to fire is the usual symptom.

### How the processor works

`GdprProcessor.ApplyStoragePolicies(AuditEntry)` iterates through each property on the entry, checks if there's a matching storage rule in the `GdprPolicyRegistry`, and applies the transformation. For `Exclude`, the property is removed from the collection entirely. For everything else, the `OldValue` and `NewValue` are both transformed.

The method returns a tuple: `(AuditEntry entry, bool applied, bool fullyAnonymized)`. The `fullyAnonymized` flag is true only when every applied rule is either `Anonymize` or `Exclude`. If any `Mask`, `Hash`, or `Custom` rule was used, it's false. This is how the pipeline decides whether to set `GdprStorageState.FullyAnonymized` vs `PartiallyProcessed`.

Three values the interceptor writes are markers rather than data: `[unrecordable: converter threw <ExceptionType>]` when a converter failed, `[unrecordable: <ExceptionType>]` when JSON serialisation failed, and a JSON document cut at 8000 characters that ends in `...[truncated, full length N, sha256 <16 hex>]`. The processor does not know they are markers. `Mask`, `Hash` and `Custom` transform them like any other text; `Exclude` and `Anonymize` remove them. Read an `[unrecordable]` marker as "this value was not recorded". A truncated document is recorded up to the cut.

---

## Retrieval policies

Retrieval policies don't change stored data. They're applied when querying audit records, and they control what the caller sees based on their roles and claims.

### Configuring retrieval rules

```csharp
options.Gdpr.ForEntity<Order>(e =>
{
    e.MaskOnRetrieval(o => o.CustomerEmail, access => access
        .AllowRoles("Admin", "Auditor"));

    e.AnonymizeOnRetrieval(o => o.CustomerPhone, access => access
        .AllowClaim("gdpr", "full"));
});
```

### Access evaluation

When a query comes in with a `GdprRetrievalContext`, the processor checks each retrieval rule:

1. Does the caller have any of the `AllowedRoles`? -> show raw value
2. Does the caller have any of the `AllowedClaims`? -> show raw value
3. Neither? -> apply mask or anonymize

The logic is **OR-based**. One matching role or one matching claim is enough to grant access. You don't need both.

### GdprRetrievalContext

When calling `IAuditStore.QueryAsync()`, pass a context describing the current user:

```csharp
var context = new GdprRetrievalContext
{
    UserRoles = new[] { "Admin" },
    UserClaims = new Dictionary<string, string> { ["gdpr"] = "full" }
};

var result = await store.QueryAsync(
    new AuditTransactionQuery { Skip = 0, Take = 50 },
    gdprRetrievalContext: context);
```

If you pass `null` (or don't provide a context), every retrieval policy applies and all sensitive fields come back masked or anonymized. This is the safe default.

In an ASP.NET Core controller, you'd typically build the context from the current user's claims:

```csharp
var context = new GdprRetrievalContext
{
    UserRoles = User.Claims
        .Where(c => c.Type == ClaimTypes.Role)
        .Select(c => c.Value),
    UserClaims = User.Claims
        .ToDictionary(c => c.Type, c => c.Value)
};
```

---

## Combining both layers

You can apply storage and retrieval policies to the same field for layered protection:

```csharp
options.Gdpr.ForEntity<Order>(e =>
{
    // Layer 1: mask before writing
    e.MaskOnStorage(o => o.CustomerEmail);

    // Layer 2: mask again on read (unless Admin)
    e.MaskOnRetrieval(o => o.CustomerEmail, a => a.AllowRoles("Admin"));
});
```

With this configuration:
- The raw email is *never* stored (only the masked version `"a************m"`)
- When an Admin queries, they see `"a************m"` (the stored masked value)
- When a non-Admin queries, they see `"a************m"` masked again -> `"a************m"` (re-masking an already-masked value of 5+ characters is a no-op)

This matters more with different action types. For example, you might hash on storage but anonymize on retrieval for non-privileged users - so they see `[ANONYMIZED]` instead of the hash.

---

## GdprStorageState

Every `AuditTransaction` has a `GdprState` field that tracks what happened to its data:

| Value | Meaning |
|-------|---------|
| `Original` (0) | No GDPR policies were applied. Data is stored as-is. |
| `PartiallyProcessed` (1) | Some fields were transformed, but at least one used Mask, Hash, or Custom (not fully anonymized). |
| `FullyAnonymized` (2) | Every field with a GDPR rule was either Anonymized or Excluded. No identifying data remains. |
| `Erased` (3) | Right-to-erasure was invoked. User identity fields have been replaced with `[ERASED]`. |

The pipeline sets this automatically based on what `GdprProcessor` reports. If multiple entries are in a single transaction, all of them must be fully anonymized for the transaction to get the `FullyAnonymized` state. One partially-processed entry downgrades the whole transaction to `PartiallyProcessed`.

Entries without any GDPR rules don't affect the determination - they're considered "clean" and don't prevent a `FullyAnonymized` state.

---

## Right-to-erasure (Article 17)

When a user invokes their right to be forgotten, call:

```csharp
var store = serviceProvider.GetRequiredService<IAuditStore>();
await store.AnonymizeByUserAsync("user-123");
```

This walks through every `AuditTransaction` where `UserId == "user-123"` and replaces:

| Field | Before | After |
|-------|--------|-------|
| `UserId` | `"user-123"` | `"[ERASED]"` |
| `UserName` | `"Alice Smith"` | `"[ERASED]"` |
| `IpAddress` | `"192.168.1.42"` | `"[ERASED]"` |
| `GdprState` | whatever it was | `Erased` |

The three identity fields become `[ERASED]` even when they were null. Nothing else is touched. Entity changes, timestamps, actions, `EntityId` and `Metadata` stay as written, and so do `OldValue` and `NewValue`. That last point matters: if the subject's own entity was audited - their `Customer` row, say - whatever personal data sat in those payloads is still there unless a storage rule transformed it at write time. Erasure removes the actor's identity from the transaction; covering the payloads is the job of your storage rules, not of `AnonymizeByUserAsync`.

### Over-long user identifiers

`AnonymizeByUserAsync` truncates the `userId` argument to the storage column length before it looks anything up. All four stores do this - SQL Server, PostgreSQL, MongoDB and file - through the same `AuditColumnValue.TruncateToColumnLength` the write path uses, so the argument is shortened exactly the way the stored value was.

This is not a detail. The audit pipeline truncates an over-long `UserId` on the way in, so what is stored is a 256-character prefix. An erasure request carrying the full identifier would match nothing, report success, and leave every one of that user's transactions in place. Every later request would fail the same way, so those records would survive Article 17 forever. Truncating the argument makes the lookup compare like with like.

```csharp
// Both calls erase the same records: the stored UserId is the first 256
// characters of whatever the identity provider issued.
await store.AnonymizeByUserAsync(subjectId);
await store.AnonymizeByUserAsync(subjectId.Substring(0, 256));
```

The same applies to a subject-access request: look the subject up by the truncated identifier, or you will report that no records exist when they do.

### Reading a truncated identifier

If a transaction's `Metadata` contains the reserved key `__datavigil.oversize`, the listed fields were shortened or dropped before the write. The value is a comma-separated list of property names in the fixed order `UserId,UserName,IpAddress,Source,CorrelationId,TraceId`.

- `UserId`, `UserName`, `IpAddress` and `Source` hold a prefix of the original value, not the original.
- `CorrelationId` and `TraceId` are stored as `null`, because a truncated join key would be false evidence.

When the key is absent, nothing was guarded - the pipeline removes it rather than leaving a stale marker behind, so its presence is always a live statement about that record.

Treat a listed `UserId` as identifying the actor only as far as the prefix goes, both when answering a subject-access request and when scoping an erasure. See [Data Model - Column length guards](Data-Model#column-length-guards) for the limits and the reasoning behind them.

---

## GDPR policy registry

Policies are stored in `GdprPolicyRegistry`, a singleton that gets populated during startup from your `GdprOptions.ForEntity<T>()` calls. The registry supports lookup by both `Type` and entity name (string), which is important because EF Core interceptors sometimes only know the entity name from SQL metadata, not the CLR type.

Each entity's policy (`EntityGdprPolicy`) contains two separate lists of `FieldGdprRule` - one for storage, one for retrieval. The `GdprProcessor` consults these lists at the appropriate moment.
