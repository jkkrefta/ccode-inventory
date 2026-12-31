# Architecture Decision Records

| Id | Decision | Status | Date |
| --- | --- | --- | --- |
| 001 | Hexagonal architecture | Accepted | 2026-12-30 |
| 002 | .NET 10, MAUI, Blazor Hybrid | Accepted | 2026-12-30 |
| 003 | Android only | Accepted | 2026-12-30 |
| 004 | SQLite for local persistence | Accepted | 2026-12-31 |
| 005 | Self-hosted PocketBase as sync server | Accepted | 2026-12-30 |
| 006 | Offline first | Accepted | 2026-12-30 |
| 007 | Last-write-wins per record, amounts as deltas | Accepted | 2026-12-31 |
| 008 | App-owned UUIDs, mapped to PocketBase IDs in the sync adapter | Accepted | 2026-12-31 |
| 009 | Dirty flag, tombstones, server-time pull cursor | Proposed | 2026-12-30 |
| 010 | Foreground sync, plus a background push of pending changes | Accepted | 2026-12-31 |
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

**Accepted** · 2026-12-30 · amended 2026-12-31

Offline first (006) means the device holds the full dataset. That data is relational and must be filterable by name, date, type and tag.

There are two database files, each owned by one adapter:

- `inventory.db` belongs to the SQLite adapter and holds the domain data.
- `sync.db` belongs to the PocketBase adapter and holds the sync state (008, 009).

Each file has its own migrations. Without sync configured, `sync.db` is never created. Deleting it resets sync.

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

## 007 Last-write-wins per record, amounts as deltas

**Accepted** · 2026-12-31

The app serves one household of at most 5 people, so conflicts are rare. Two rules apply:

- **Fields other than amount:** when two devices edit the same record offline, the higher `modifiedAt` wins, and ties go to the higher device ID. Deletes follow the same rule.
- **Amount:** synced as a delta, not a value. Concurrent edits tend to go the same way ("used one" on two phones), and LWW on the absolute value would lose one of them. Each device accumulates its unpushed change and pushes it with PocketBase's `amount+` / `amount-` modifiers, so concurrent changes add up. Setting an exact amount (after counting) becomes a delta against the local value.

*Consequence:* if a push reaches the server but the response is lost, the retry applies the delta twice. This is accepted as rare for a household. If it shows up in practice, move to a stock movements table with client IDs, which makes retries idempotent.

*Rejected:* LWW per field, because different fields of one item are rarely edited at once. A stock movements table, because it is more schema than needed while no usage history is wanted. Asking the user to resolve, because it goes against the minimal UX.

## 008 App-owned UUIDs, mapped to PocketBase IDs in the sync adapter

**Accepted** · 2026-12-31

Records created offline need a stable ID before the server sees them. The ID format belongs to Core, not to the sync server.

- **UUIDs everywhere in our data:** the device generates a UUIDv7 (`Guid.CreateVersion7()`). Core, `inventory.db` and all references between records use only this UUID.
- **On the server:** each PocketBase collection has a `clientId` text field with a unique index. References are stored as UUID text fields, not PocketBase relation fields. We need neither `expand` nor cascade delete, because the app joins locally and deletes are tombstones.
- **Mapping:** PocketBase keeps its own `id`. The PocketBase adapter maps `clientId → id` in `sync.db` (`remote_ids`). A create stores the returned `id`, and every pulled record fills in its pair.
- **Recovery:** the mapping is a cache, rebuildable from the server, because every record carries its `clientId`.
  - A retried create that fails on the unique `clientId` index is resolved by looking the record up by `clientId`.
  - A PATCH that returns 404 drops the mapping and creates the record again.

*Consequence:* relation-based API rules are unavailable. That is fine with one household account (011), but must be revisited if per-person accounts arrive.

*Rejected:* IDs in PocketBase's own format, because the server's format would leak into Core and the local schema. UUIDs as PocketBase's `id`, because the `id` field of every collection would have to be reconfigured, which ties us to a setting of pre-1.0 PocketBase.

## 009 Dirty flag, tombstones, server-time pull cursor

**Proposed** · 2026-12-30

Synced rows carry `modifiedAt`, `modifiedBy`, `deleted` and `isDirty`. Items also carry `pendingAmountDelta`, the amount change not yet pushed (007).

- **Push:** first the dirty rows, with amount left out of the payload.
  - Rows never pushed before are created with their full current amount, and their delta is cleared.
  - Then each non-zero `pendingAmountDelta` goes as an `amount+` / `amount-` update to the mapped PocketBase `id` (008). It is cleared once the server confirms it.
- **Pull:** next, fetch records whose server `updated` time is past a per-collection cursor kept in `sync.db`. Server time is used so that device clock errors cannot cause missed records. After a successful push, the server's amount is taken as the local amount.
- **Cursor rule:** no transaction spans `inventory.db` and `sync.db`. So the cursor advances only after the pulled changes are written locally. A crash in between re-pulls the same records, and applying them again gives the same result under 007.

*Rejected:* an operation outbox. It is more exact but adds more code, and becomes necessary only if 007 moves to stock movements.

## 010 Foreground sync, plus a background push of pending changes

**Accepted** · 2026-12-31

The household case that matters: someone marks the last milk as used, closes the app, and their partner checks the app in the shop. The change must leave the phone even if the app was closed straight away or had no signal.

- **Full sync (push, then pull):**
  - on app start and on resume;
  - a few seconds after the last local change (debounced);
  - on pull-to-refresh.
- **Push when the app goes to the background.**
- **Retry in the background:** if that push fails, or changes are still pending, schedule a one-off WorkManager job with a network constraint. It pushes once the network returns.
  - The job is enqueued as unique work, so there is only ever one pending.
  - It only pushes. Pulling stays a foreground activity.
- The scheduling sits behind a port in Core, with the WorkManager code in the Android platform adapter.

*Consequence:* the background job and the foreground sync can overlap, so sync runs behind a single lock. The worker gets the sync service from the app's DI container, so the same Core code runs in both places.

*Rejected:*
- Periodic background sync, because the app pulls on open, so it adds Android code and battery cost for little gain.
- PocketBase realtime (SSE), because it only helps when two phones have the app open at once. It is a candidate for v2.
- FCM push, for the same reasons as in 012.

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
2. **Alerts (012):** expiry only, or low stock too? What default threshold? Should the daily check pull first, so it does not alert on items another phone already used?
3. **Domain:** is type a fixed list or user-defined? Can an item have several tags? Are locations nested?
