# Architecture Decision Records

| Id | Decision | Status | Date |
| --- | --- | --- | --- |
| 001 | Hexagonal architecture | Accepted | 2026-12-30 |
| 002 | .NET 10, MAUI, Blazor Hybrid | Accepted | 2026-12-30 |
| 003 | Android only | Accepted | 2026-12-30 |
| 004 | SQLite for local persistence | Accepted | 2026-12-30 |
| 005 | Self-hosted PocketBase as sync server | Accepted | 2026-12-30 |
| 006 | Offline first | Accepted | 2026-12-30 |
| 007 | Last-write-wins per record | Proposed | 2026-12-30 |
| 008 | Client-generated, PocketBase-compatible IDs | Proposed | 2026-12-30 |
| 009 | Dirty flag, tombstones, server-time pull cursor | Proposed | 2026-12-30 |
| 010 | Foreground-only sync | Proposed | 2026-12-30 |
| 011 | One PocketBase account per household | Proposed | 2026-12-30 |
| 012 | On-device expiry alerts | Proposed | 2026-12-30 |
| 013 | sqlite-net-pcl with hand-written SQL migrations | Proposed | 2026-12-30 |

---

## 001 Hexagonal architecture

**Accepted** · 2026-12-30

The app depends on three things that change or get faked in tests: SQLite, PocketBase and the Android platform. Core (domain and use cases) owns the ports and references none of them. Adapters implement the ports, and the MAUI project only wires them together. Diagrams: [docs/c4](c4/).

*Rejected:* layered architecture, because the data layer leaks into services and sync is hard to fake. Plain MVVM, because the logic ends up in view models.

## 002 .NET 10, MAUI, Blazor Hybrid

**Accepted** · 2026-12-30

There is one developer, who is fluent in C# and prefers HTML/CSS to XAML. We use .NET 10 LTS with MAUI as the native host and a Blazor Hybrid UI.

*Consequence:* the APK is bigger and cold start is slower than native. "Minimalistic" refers to the UX, not the binary.

## 003 Android only

**Accepted** · 2026-12-30

All household phones run Android. Only `net10.0-android` is built and tested. Core stays platform-neutral, but no effort goes into other platforms.

## 004 SQLite for local persistence

**Accepted** · 2026-12-30

Offline first (006) means the device holds the full dataset. That data is relational and must be filterable by name, date, type and tag.

*Rejected:* Realm, because its device sync is deprecated and would duplicate PocketBase. LiteDB, because it is weaker at relational filtering.

## 005 Self-hosted PocketBase as sync server

**Accepted** · 2026-12-30

Several phones need shared data that survives losing a phone, with near-zero server maintenance. PocketBase is a single binary with a REST API, auth, an admin UI and backups. Its version is pinned and upgraded deliberately.

*Consequence:* PocketBase stores records but does not sync them. Conflicts, change tracking and IDs are ours to handle (007–009). There is no official .NET SDK, so we write a thin `HttpClient` adapter.

*Rejected:* a custom ASP.NET API, because we would rebuild auth and admin ourselves. Supabase, because it is too much to self-host. Firebase, because of lock-in and no self-hosting.

## 006 Offline first

**Accepted** · 2026-12-30

The app is used in places with poor signal. All reads and writes go to local SQLite, and the UI never waits on the network. Sync runs separately, and an unreachable server is a normal state, not an error.

*Consequence:* devices can briefly disagree, which is acceptable for a home inventory.

## 007 Last-write-wins per record

**Proposed** · 2026-12-30

When two devices edit the same record offline, the higher `modifiedAt` wins, and ties go to the higher device ID. Deletes follow the same rule.

*Known gap:* if two people change the same item's amount while both are offline, one change is lost. If that hurts in practice, model amounts as stock movements.

## 008 Client-generated, PocketBase-compatible IDs

**Proposed** · 2026-12-30

Records created offline need a stable ID before the server sees them. The device generates IDs in PocketBase's format (15 chars of `[a-z0-9]`), and the same ID is used locally and on the server, so no mapping table is needed.

## 009 Dirty flag, tombstones, server-time pull cursor

**Proposed** · 2026-12-30

Synced rows carry `modifiedAt`, `modifiedBy`, `deleted` and `isDirty`. A push sends the dirty rows. A pull then fetches records whose server `updated` time is past a per-collection cursor. Server time is used so that device clock errors cannot cause missed records.

*Rejected:* an operation outbox. It is more exact but adds more code, and becomes necessary only if 007 moves to stock movements.

## 010 Foreground-only sync

**Proposed** · 2026-12-30

Sync runs on app start, on resume, a few seconds after a local change, and on pull-to-refresh. There is no background or realtime sync in v1, because that would mean more Android-specific code for little gain. PocketBase realtime is a candidate for v2.

## 011 One PocketBase account per household

**Proposed** · 2026-12-30

The server is on the internet, so its API rules require authentication. One shared household login is the simplest setup that keeps the data private. The token lives in `SecureStorage`.

*Consequence:* there is no per-person audit trail, and changing the password logs out every device.

## 012 On-device expiry alerts

**Proposed** · 2026-12-30

Alerts must work offline. A daily check (WorkManager, at an inexact time) groups the items nearing expiry into one local notification. It sits behind `INotificationScheduler`.

*Rejected:* server push via FCM, because it needs Google services and the network. Exact alarms, because they need special permission and are overkill.

## 013 sqlite-net-pcl with hand-written SQL migrations

**Proposed** · 2026-12-30

We use sqlite-net-pcl inside the SQLite adapter only. Schema changes are numbered SQL scripts tracked by `PRAGMA user_version`.

*Rejected:* EF Core. It is the obvious choice, but it is heavier, slower to start and harder to keep trim-safe on Android.

---

## Open questions

These need answers before the proposed records can be accepted:

1. **Users (011):** is one shared household account enough?
2. **Amounts (007):** how likely are concurrent amount edits? If likely, switch to stock movements.
3. **Alerts (012):** expiry only, or low stock too? What default threshold?
4. **Domain:** is type a fixed list or user-defined? Can an item have several tags? Are locations nested?
