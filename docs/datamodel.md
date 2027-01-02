# Data model (v1)

This page pulls together the schema that the ADRs decide. The ADRs are the source of truth: each rule below names the ADR it comes from.

## Diagram

Solid lines are references inside `inventory.db`. Dotted lines cross from `sync.db` to `inventory.db`: no transaction or foreign key spans the two files (009).

```mermaid
erDiagram
    %% inventory.db (SQLite adapter)
    LOCATION |o--o{ ITEM : "holds"

    ITEM {
        Guid Id PK "UUIDv7"
        string Name
        string NameKey "derived, local only"
        double Amount "may go below 0, shown clamped"
        string Unit "nullable, label only"
        DateOnly ExpiresOn "nullable, yyyy-MM-dd"
        string Barcode "nullable, spaces removed"
        Guid LocationId FK "nullable"
        json Tags "list of strings"
        json TagKeys "derived, local only"
        double PendingAmountDelta "local only"
        DateTime ModifiedAt "UTC, device time, LWW"
        string ModifiedBy "nullable, PocketBase user id"
        bool Deleted "tombstone"
        bool IsDirty "local only"
    }

    LOCATION {
        Guid Id PK "UUIDv7"
        string Name
        string NameKey "derived, local only"
        string Icon "Material Symbols name"
        DateTime ModifiedAt
        string ModifiedBy
        bool Deleted
        bool IsDirty
    }

    %% sync.db (PocketBase adapter)
    REMOTE_ID {
        string Collection PK "items, locations"
        Guid ClientId PK "app UUID"
        string RemoteId "PocketBase id"
    }

    PULL_CURSOR {
        string Collection PK
        string Cursor "server updated"
    }

    ITEM ||..o| REMOTE_ID : "mapped by"
    LOCATION ||..o| REMOTE_ID : "mapped by"
```

## Entities

There are two synced entities. Both carry the sync fields listed at the end of this section.

### Item: one purchase batch (014)

| Field | Type | Notes |
| --- | --- | --- |
| `Id` | `Guid` | UUIDv7, generated on the device (008). |
| `Name` | `string` | As the user typed it (016). |
| `NameKey` | `string` | Derived from `Name`: lowercase, no diacritics (016). Indexed. Local only. |
| `Amount` | `double` | A count. May go below 0 through concurrent deltas. Shown clamped at 0 (014). |
| `Unit` | `string?` | A free-text label, such as "pcs", "kg" or "150g cup". Never converted (014). |
| `ExpiresOn` | `DateOnly?` | Stored and synced as `yyyy-MM-dd` text, with no time zone (014). Indexed. |
| `Barcode` | `string?` | Trimmed, with spaces removed. Holds a barcode or a QR payload (014). Indexed. |
| `LocationId` | `Guid?` | Refers to `Location`. Indexed. |
| `Tags` | `List<string>` | Free text, stored as a JSON column. The only classification: there is no type entity (014). |
| `TagKeys` | `List<string>` | Derived from `Tags` with the name key. JSON. Local only (016). |
| `PendingAmountDelta` | `double` | The amount change not yet pushed (007, 009). Local only. |

### Location (015)

| Field | Type | Notes |
| --- | --- | --- |
| `Id` | `Guid` | UUIDv7. |
| `Name` | `string` | |
| `NameKey` | `string` | Derived. Local only. |
| `Icon` | `string` | Required. A Material Symbols name from a fixed set in the UI. |

### Sync fields (every entity, 009)

| Field | Type | Notes |
| --- | --- | --- |
| `ModifiedAt` | `DateTime` (UTC) | Device time, used for LWW (007). |
| `ModifiedBy` | `string?` | The PocketBase `users` id (011). Null in local-only use. |
| `Deleted` | `bool` | Tombstone. Tombstones are never purged. |
| `IsDirty` | `bool` | Has a local change not yet pushed. Indexed. Local only. |

`LocationId` is a plain UUID without a foreign-key constraint. A reference to a tombstoned or not-yet-pulled location is shown as "no location" (015).

## Files and owners (004, 013)

### `inventory.db`

Owned by the SQLite adapter through `InventoryDbContext`. It holds the two entities above.

### `sync.db`

Owned by the PocketBase adapter through `SyncDbContext`. It is only created once sync is set up.

| Table | Columns | Notes |
| --- | --- | --- |
| `RemoteId` | `Collection`, `ClientId` (`Guid`), `RemoteId` (`string`) | Primary key is `(Collection, ClientId)`. A cache, rebuildable from the server (008). |
| `PullCursor` | `Collection` (PK), `Cursor` (server `updated`) | Advanced only after the pulled records are written (009). |

## Server collections (PocketBase, 008, 011)

The collections are `items` and `locations`. Each one has:

- its own PocketBase `id`;
- `clientId`, a text field with a unique index;
- the synced fields of its entity. References are plain text fields, not relation fields.

The server has no derived or local-only fields: no `nameKey`, `tagKeys`, `isDirty` or `pendingAmountDelta`.

| Field | PocketBase type | Notes |
| --- | --- | --- |
| `name`, `unit`, `barcode`, `locationId`, `icon` | text | |
| `expiresOn` | text | `yyyy-MM-dd`. Not a PocketBase date field, because that field stores a UTC instant. |
| `amount` | number | Changed with `amount+` / `amount-` (007). Not marked required, because PocketBase treats 0 as empty. |
| `tags` | json | |
| `modifiedAt` | date | |
| `modifiedBy` | text | The API rules require it to equal `@request.auth.id`. |
| `deleted` | bool | Not marked required, because PocketBase treats `false` as empty. |

## Rules that live in Core

- **Grouping (014):** batches are grouped by `NameKey`. Within a group, batches that share a unit form a package row, such as "150g cup (3)". Both are computed on read, in C#.
- **Filtering (014):**
  - Location chips combine with OR, and tag chips with AND. The two kinds combine with AND.
  - A tag chip matches a `TagKeys` entry exactly, through `json_each`. In EF Core this is one `.Where(i => i.TagKeys.Contains(key))` per selected tag.
  - The search box matches a substring of `NameKey`, of `TagKeys`, and of the location's `NameKey`.
  - A group is shown if any of its batches matches. Its package rows show only the matching batches.
- **Group edits (014):** changing the location or tags of a group writes every batch in it.
- **Used up (014):** a batch at 0 stays an ordinary row. A group hides its batches at 0. If every batch in a group is at 0, the group is shown once with a count of 0.
- **Barcode scan (014):** the newest batch with that barcode, used-up and deleted ones included, provides the name, unit, location and tags for the new batch.
- **Expiring soon (012):** batches with `ExpiresOn` within the threshold and an amount above 0. The threshold is a per-device preference, 3 days by default.
- **Local-only use (009, 011):** every row stays dirty. The first push after sign-in creates every row and sets `ModifiedBy` to the signed-in account.

## Not in v1

- Low-stock alerts and the per-location low-stock toggle (014).
- Photos of locations or packages (014, 015).
- Climate or zone and per-location expiry alerts on locations (012, 015).
- Usage history or stock movements (007).
