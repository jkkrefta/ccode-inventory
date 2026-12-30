# Any Decision Record

## Decisions Table

| Id | Name | Short Description | Status | Date |
| --- | --- | --- | --- | --- |
| 001 | Architecture | Hexagonal Architecture | Accepted | 2026-12-30 |
| 002 | Tech Stack | .NET 10, C#, MAUI, Blazor | Accepted | 2026-12-30 |
| 003 | Target Platform | Android | Accepted | 2026-12-30 |
| 004 | Local Persistence | SQLite | Accepted | 2026-12-30 |
| 005 | Sync Server | PocketBase | Accepted | 2026-12-30 |
| 006 | Application Default Operating Mode | Offline First | Accepted | 2026-12-30 |
| 007 | Sync Conflict Resolution | Last-write-wins per record | Proposed | 2026-12-30 |
| 008 | Record Identifiers | Client-generated, PocketBase-compatible IDs | Proposed | 2026-12-30 |
| 009 | Change Tracking | Dirty flag + tombstones + server-time pull cursor | Proposed | 2026-12-30 |
| 010 | Sync Triggers | Foreground sync only (start, resume, change, manual) | Proposed | 2026-12-30 |
| 011 | Authentication | One PocketBase account per household | Proposed | 2026-12-30 |
| 012 | Alerts | Local notifications from a daily on-device check | Proposed | 2026-12-30 |
| 013 | Data Access Library | sqlite-net-pcl + versioned SQL migrations | Proposed | 2026-12-30 |

Each record below uses the same layout: **Context** (what forces a decision), **Decision**, **Alternatives** (what was rejected and why), **Consequences** (what we accept by choosing this).

---

### 001 Architecture

**Status:** Accepted · 2026-12-30

**Context**
The app talks to three outside things that are likely to change or be faked in tests: local storage (SQLite), the sync server (PocketBase) and the Android platform (notifications, background work). The business rules (items, amounts, expiry, locations, filtering) are small but must stay correct regardless of which of those is present or online.

**Decision**
Use hexagonal architecture (ports and adapters).

- **Core** holds the domain model and application use cases (commands and queries). It has no reference to MAUI, Blazor, SQLite or PocketBase.
- **Ports** are interfaces defined in Core:
  - driving: the use-case API the UI calls;
  - driven: `IItemRepository`, `ILocationRepository`, `ISyncGateway`, `INotificationScheduler`, `IClock`.
- **Adapters** implement the driven ports, or call the driving ports:
  - Blazor UI (driving);
  - SQLite repositories, PocketBase sync client, Android notifications (driven).
- **App host** (the MAUI project) is the composition root: it wires adapters to ports via DI and contains nothing else.

Suggested solution layout:

```
src/
  Inventory.Core/                 domain, use cases, port interfaces
  Inventory.Adapters.Sqlite/      repositories, migrations
  Inventory.Adapters.PocketBase/  sync gateway (HttpClient)
  Inventory.App/                  MAUI Blazor host, UI, Android platform code, DI wiring
tests/
  Inventory.Core.Tests/           use cases against in-memory fakes
  Inventory.Adapters.Sqlite.Tests/
```

Dependency rule: arrows point inward only. Adapters reference Core; Core references nothing of ours.

**Alternatives**
- *Layered (UI → Service → Data):* simpler, but the data layer leaks into services, and faking sync/notifications in tests is awkward.
- *Plain MVVM inside the MAUI project:* fastest start, but business logic ends up in view models tied to the UI framework.
- *Clean Architecture:* essentially the same idea with more layers. Not worth the extra ceremony at this size.

**Consequences**
- Core is testable with in-memory fakes and needs no device or emulator.
- More projects and some mapping code (domain ↔ SQLite rows ↔ PocketBase JSON).
- Swapping PocketBase or adding another UI later touches one adapter, not the core.

---

### 002 Tech Stack

**Status:** Accepted · 2026-12-30

**Context**
One developer and one codebase. The author is fluent in C#/.NET and wants a web-style UI (HTML/CSS) rather than XAML.

**Decision**
- .NET 10 (LTS, supported until November 2028), C# 14.
- .NET MAUI as the native host, with a Blazor Hybrid UI (`BlazorWebView`).
- Plain CSS, no heavy component library, to keep the UI minimal.

**Alternatives**
- *Kotlin + Jetpack Compose:* best Android integration, smallest APK, but a new language and ecosystem for the author.
- *Flutter / React Native:* mature cross-platform options, but again a different language, and they bring no reuse of .NET skills.
- *MAUI with XAML:* native controls and a lighter runtime, but the author prefers HTML/CSS for fast UI iteration.
- *PWA:* no install friction, but weak background work and notification support on Android, and offline storage limits.

**Consequences**
- The APK is larger (tens of MB) and cold start is slower than native, because the .NET runtime and WebView must load. This is accepted despite the "minimalistic" goal: minimalism here means the UX, not the binary.
- Android-specific features (notifications, background work, permissions) need platform code under `Platforms/Android` or a NuGet plugin, hidden behind ports (see 001).
- Upgrades follow the yearly .NET release train; stay on LTS releases.

---

### 003 Target Platform

**Status:** Accepted · 2026-12-30

**Context**
The app is used on the owner's phone(s), which run Android.

**Decision**
- Android is the only supported and tested platform.
- Minimum API level: TBD. Pick the lowest level .NET 10 MAUI supports that all household phones meet.
- Core and adapters stay platform-neutral so another platform remains possible, but no work is spent on one.

**Alternatives**
- *Android + iOS:* doubles testing and needs Apple hardware and a developer account, for no current user.
- *Android + Windows desktop:* handy for data entry, but not needed now. It can be added later because MAUI supports it.

**Consequences**
- Only the Android target framework is built (`net10.0-android`). This keeps build time and CI simple.
- Android rules apply:
  - Android 13+ needs the runtime `POST_NOTIFICATIONS` permission (see 012);
  - background work is restricted, so use WorkManager or inexact alarms rather than long-running services;
  - since Android 12, exact alarms need special permission and are best avoided.

---

### 004 Local Persistence

**Status:** Accepted · 2026-12-30

**Context**
Offline-first (006) means the device must hold the full dataset and be the source of truth for the UI. The data is relational: items belong to locations and have tags and types, and it must be filtered by name, date, type and tag.

**Decision**
- Use SQLite as the on-device database, stored in `FileSystem.AppDataDirectory`.
- Every synced table carries sync metadata columns (see 008 and 009).
- The access library and migration approach are decided in 013.

**Alternatives**
- *LiteDB (document DB):* simple, but weaker at relational filtering, and less common on MAUI.
- *Realm:* its built-in Atlas Device Sync was deprecated by MongoDB in 2024, and it would duplicate PocketBase's role.
- *JSON files / Preferences:* fine for settings, not for filterable records.

**Consequences**
- Fast local queries and indexes for filtering, plus full-text search later via FTS5 if needed.
- The schema must be updated in place on user devices, so migrations are required (013).
- The local schema and the PocketBase collections must be kept aligned by the sync adapter.

---

### 005 Sync Server

**Status:** Accepted · 2026-12-30

**Context**
Several phones in one household need the same inventory, and the data must survive losing a phone. The backend should be cheap to self-host and need almost no maintenance.

**Decision**
Use self-hosted PocketBase as the sync backend.

- PocketBase is a single Go binary with embedded SQLite, a REST API, realtime updates (SSE), built-in auth and an admin UI.
- The app talks to it through the `ISyncGateway` port, implemented by a thin `HttpClient` adapter.
- Pin the exact PocketBase version on the server, and upgrade deliberately after reading the changelog.
- Expose it over HTTPS, using PocketBase's built-in Let's Encrypt support or a reverse proxy.
- Turn on PocketBase's scheduled backups.

**Alternatives**
- *Custom ASP.NET Core API:* full control and same language, but we would build auth, admin and hosting ourselves.
- *Dotmim.Sync:* a real .NET sync framework, but it targets SQL Server/MySQL/Postgres on the server, which means a heavier host.
- *Supabase:* capable, but Postgres plus several services is much more to self-host.
- *Firebase / Firestore:* has offline sync built in, but brings Google lock-in, a weak .NET SDK and no self-hosting.
- *CouchDB:* excellent replication protocol, but no mature .NET client that does replication.

**Consequences**
- PocketBase stores and serves records; it does **not** do sync. Conflict handling, change tracking and IDs are our job (007–009).
- There is no official .NET SDK. Either write a small REST client (preferred; we need about five endpoints) or use a community SDK.
- PocketBase has been pre-1.0, and its minor versions have contained breaking changes. Pinning plus an adapter boundary limits the damage.
- Someone has to run a server: a home server or a small VPS.

---

### 006 Application Default Operating Mode

**Status:** Accepted · 2026-12-30

**Context**
Inventory is checked and updated in places with poor signal (basement, garage, shop), and the app must never block on the network.

**Decision**
The app is offline first.

- All reads and writes go to local SQLite. The UI never waits on the network.
- Sync runs separately and keeps devices converging over time.
- The UI shows a small sync status (last synced time, pending changes, error) and nothing more.
- The sync server being unreachable is a normal state, not an error dialog.

**Alternatives**
- *Online first, with a cache:* simpler data flow, but the app is unusable without signal.
- *Online only:* unacceptable for the use case.

**Consequences**
- Offline first requires answers to four further questions:
  - conflict resolution (007);
  - IDs created offline (008);
  - change tracking (009);
  - when sync runs (010).
- Two devices can briefly show different data. This is acceptable for a home inventory.

---

### 007 Sync Conflict Resolution

**Status:** Proposed · 2026-12-30

**Context**
Two devices can edit the same record while offline. When both sync, one version must win, or the two must be merged.

**Decision (proposed)**
- Last-write-wins per record:
  - each record has `modifiedAt` (UTC, set by the device that made the change) and `modifiedBy` (device ID);
  - on conflict, the higher `modifiedAt` wins, and ties go to the higher `modifiedBy`.
- Deletes are tombstones (009) and follow the same rule, so a later edit can bring back a deleted record.

**Alternatives**
- *Per-field LWW:* loses less data when two devices edit different fields, but needs a timestamp per field. Worth revisiting if conflicts become annoying.
- *Amount as a log of stock movements (+2, −1), with the amount computed as their sum:* concurrent "I used one" actions merge correctly instead of one being lost. More schema and logic.
- *CRDTs:* correct by construction, but too much machinery for this app.
- *Ask the user to resolve:* goes against the minimal UX.

**Consequences**
- It is simple, and the same rule runs on every device.
- Device clocks that are wrong can pick the wrong winner. This is acceptable because phones use network time.
- **Known gap:** if two people change the *amount* of the same item while both are offline, one change is lost. If that happens in practice, switch amounts to stock movements.

---

### 008 Record Identifiers

**Status:** Proposed · 2026-12-30

**Context**
Records created offline need an ID before the server ever sees them, and that ID must be the same everywhere so other records can reference it (item → location).

**Decision (proposed)**
- Generate IDs on the device in PocketBase's default format: 15 characters of `[a-z0-9]`, from a cryptographic random generator.
- Send the ID on create. PocketBase accepts a client-supplied `id` that matches the field's pattern.
- Use the same ID locally and on the server, so no mapping table is needed.

**Alternatives**
- *GUID locally, with a separate PocketBase ID:* needs a mapping table and makes foreign keys awkward.
- *Server-assigned IDs:* impossible offline.
- *Configure PocketBase's `id` field for UUIDs:* possible in newer PocketBase versions, but it ties us to that setting on every collection.

**Consequences**
- No ID remapping step during sync.
- With 36¹⁵ ≈ 2·10²³ possible IDs, collisions are not a practical concern.

---

### 009 Change Tracking

**Status:** Proposed · 2026-12-30

**Context**
Sync must know what changed locally since the last push, and what changed on the server since the last pull, without moving the whole dataset each time.

**Decision (proposed)**
- Every synced local table has:
  - `id`, `modifiedAt`, `modifiedBy`;
  - `deleted` (tombstone, never a hard delete);
  - `isDirty` (changed locally, not pushed yet).
- **Push:** send all `isDirty` rows, then clear `isDirty` once the server confirms. If the server copy is newer, apply rule 007.
- **Pull:**
  - fetch records with `updated > cursor`, where `updated` is PocketBase's server-maintained timestamp;
  - apply them using rule 007;
  - store the new cursor per collection.
- Using server time for the pull cursor means device clock errors cannot cause missed records.
- Order: push first, then pull.
- Keep tombstones indefinitely for now, since the data is tiny. Revisit purging if it grows.

**Alternatives**
- *Outbox table of operations:* more exact, and it replays intent, but it is more code. It becomes necessary if we adopt stock movements (007).
- *Full download every time:* simplest, but wasteful, and it still needs merging.

**Consequences**
- Repositories must set `modifiedAt` / `modifiedBy` / `isDirty` on every write. Enforce this in the SQLite adapter, not in the UI.
- Queries must filter out `deleted = 1`.

---

### 010 Sync Triggers

**Status:** Proposed · 2026-12-30

**Context**
Sync has to run often enough that devices agree, without draining the battery or complicating the app.

**Decision (proposed)**
Sync runs only while the app is in the foreground:

- on app start and on resume;
- a few seconds after the last local change (debounced);
- when the user does pull-to-refresh.

No background sync and no realtime subscription in v1.

**Alternatives**
- *Periodic background sync via WorkManager:* other devices get fresher data, but it means more Android-specific code and battery rules.
- *PocketBase realtime (SSE):* instant updates while the app is open, at the cost of a persistent connection and reconnect handling. A good v2 addition.

**Consequences**
- Another device's changes appear only after this device opens the app. That is fine for a home inventory.
- The sync code stays a plain async service, testable in Core with fakes.

---

### 011 Authentication

**Status:** Proposed · 2026-12-30

**Context**
The PocketBase server is on the internet, so its data must not be readable or writable by anyone.

**Decision (proposed)**
- Use one PocketBase user account per household (email + password), shared by all household devices.
- Collection API rules require an authenticated user.
- The auth token is kept in MAUI `SecureStorage` and refreshed before it expires.
- The server URL and login are entered once, on a settings screen.

**Alternatives**
- *An account per person, plus a `household` relation and rules:* allows "who changed what" and multiple households, but needs more rules and setup.
- *A shared API key / no auth behind a VPN:* simplest, but a lost phone or a misconfigured VPN exposes everything.

**Consequences**
- There is no per-person audit trail beyond `modifiedBy` (device ID).
- Changing the password logs out every device.

---

### 012 Alerts

**Status:** Proposed · 2026-12-30

**Context**
The intent lists alerts on items. At minimum this means expiry is approaching; possibly also low stock. Alerts must work offline.

**Decision (proposed)**
- Alerts are computed and shown **on the device** from local data.
- A daily check runs through Android WorkManager at an inexact time each morning.
- An item is alerted when `expirationDate - today <= threshold`. The threshold is global, with a default of 3 days and an optional per-item override.
- Alerts are grouped into one notification ("4 items expire soon"), and tapping it opens a filtered list.
- This sits behind the `INotificationScheduler` port.
- Low-stock alerts (`amount <= minAmount`) use the same mechanism, if wanted.

**Alternatives**
- *Server push via FCM, sent from PocketBase hooks:* needs Google services, server-side scheduling and a network connection.
- *Exact alarms per item:* needs special permission since Android 12, and is overkill for day-level precision.
- *In-app badge only:* easy to miss.

**Consequences**
- The app asks for `POST_NOTIFICATIONS` on Android 13+. If permission is denied, alerts fall back to an in-app list.
- Every device alerts on its own, so a household with three phones gets three notifications. This is acceptable, or alerts can be made a per-device setting.

---

### 013 Data Access Library

**Status:** Proposed · 2026-12-30

**Context**
The SQLite adapter (004) needs a library and a way to update the schema on devices that are already installed.

**Decision (proposed)**
- Use `sqlite-net-pcl`, the library used in Microsoft's own MAUI samples, inside the SQLite adapter only.
- Schema changes are hand-written, numbered SQL scripts tracked with `PRAGMA user_version`, run at startup inside a transaction.
- Persistence row types are separate from domain types, and the adapter maps between them.

**Alternatives**
- *EF Core SQLite:* real migrations and LINQ, but heavier, slower to start, and harder to keep working with trimming/AOT on Android.
- *Microsoft.Data.Sqlite + Dapper:* very light, with full SQL control, but more boilerplate, and Dapper's reflection also needs trimming care.

**Consequences**
- Small dependency and fast startup.
- Migrations are written by hand, so each one needs a test that upgrades a database from the previous version.

---

## Open Questions

These decide whether the proposed records above get accepted as written:

1. **Users:** is one household with a shared account enough (011), or should each person have an account?
2. **Amounts:** how likely are concurrent edits of the same item's amount? If likely, switch 007 to stock movements.
3. **Alerts:** expiry only, or low stock too? What default threshold?
4. **Domain:** what are "type" and "tag" exactly? Is type a fixed list or user-defined? Can an item have several tags? Are locations nested (house → kitchen → fridge)? These are probably worth their own record before modelling.
