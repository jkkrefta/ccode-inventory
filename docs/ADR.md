# Architecture Decision Records

| Id | Decision | Status | Date |
| --- | --- | --- | --- |
| 001 | Hexagonal architecture | Accepted | 2026-12-30 |
| 002 | .NET 10, MAUI, Blazor Hybrid | Accepted | 2026-12-30 |
| 003 | Android only | Accepted | 2026-12-30 |
| 004 | SQLite for local persistence | Accepted | 2027-01-02 |
| 005 | Self-hosted PocketBase as sync server | Accepted | 2026-12-30 |
| 006 | Offline first | Accepted | 2026-12-30 |
| 007 | Last-write-wins per record, amounts as deltas | Accepted | 2026-12-31 |
| 008 | App-owned UUIDs, mapped to PocketBase IDs in the sync adapter | Accepted | 2027-01-02 |
| 009 | Dirty flag, tombstones, server-time pull cursor | Accepted | 2027-01-02 |
| 010 | Foreground sync, plus a background push of pending changes | Accepted | 2026-12-31 |
| 011 | One PocketBase instance per household, personal accounts | Accepted | 2027-01-02 |
| 012 | In-app expiry list plus a daily on-device summary | Accepted | 2027-01-02 |
| 013 | EF Core with SQLite and EF migrations | Accepted | 2027-01-02 |
| 014 | Items are batches, counted with an optional unit, classified by tags | Accepted | 2027-01-02 |
| 015 | Flat locations | Accepted | 2027-01-02 |
| 016 | English and Polish, following the device language | Accepted | 2027-01-02 |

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

**Accepted** · 2026-12-30 · amended 2027-01-02

Offline first (006) means the device holds the full dataset. That data is relational and must be filterable by name, date, location and tag.

There are two database files, each owned by one adapter:

- `inventory.db` belongs to the SQLite adapter and holds the domain data. Synced rows also carry their per-row sync flags (`isDirty`, `pendingAmountDelta`, 009), so a local edit and its dirty mark commit in one transaction.
- `sync.db` belongs to the PocketBase adapter and holds the pull cursors (009) and the ID mapping (008).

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

**Accepted** · 2026-12-31 · amended 2027-01-02

Records created offline need a stable ID before the server sees them. The ID format belongs to Core, not to the sync server.

- **UUIDs everywhere in our data:** the device generates a UUIDv7 (`Guid.CreateVersion7()`). Core, `inventory.db` and all references between records use only this UUID.
- **On the server:** each PocketBase collection has a `clientId` text field with a unique index. References are stored as UUID text fields, not PocketBase relation fields. We need neither `expand` nor cascade delete, because the app joins locally and deletes are tombstones.
- **Mapping:** PocketBase keeps its own `id`. The PocketBase adapter maps `clientId → id` in `sync.db` (`remote_ids`). A create stores the returned `id`, and every pulled record fills in its pair.
- **Recovery:** the mapping is a cache, rebuildable from the server, because every record carries its `clientId`.
  - A retried create that fails on the unique `clientId` index is resolved by looking the record up by `clientId`.
  - A PATCH that returns 404 drops the mapping and creates the record again.

*Consequence:* relation-based API rules are unavailable. None are needed while each household has its own instance (011). A multi-tenant server would not need them either, because rules can compare a plain `householdId` text field with the signed-in user's.

*Rejected:* IDs in PocketBase's own format, because the server's format would leak into Core and the local schema. UUIDs as PocketBase's `id`, because the `id` field of every collection would have to be reconfigured, which ties us to a setting of pre-1.0 PocketBase.

## 009 Dirty flag, tombstones, server-time pull cursor

**Accepted** · 2026-12-30 · amended 2027-01-02

**Where the state lives.** Synced rows in `inventory.db` carry `modifiedAt`, `modifiedBy`, `deleted` and `isDirty`. Items also carry `pendingAmountDelta`, the amount change not yet pushed (007). These stay on the domain rows, so a local edit and its dirty mark commit in one transaction. `sync.db` holds only the pull cursors and the ID mapping (008).

**Push** runs first.

- Dirty rows go up with amount left out of the payload.
  - A row never pushed before is created with its full current local amount. When the create is confirmed, `pendingAmountDelta` is set to the current local amount minus the pushed amount, so a change made while the create was in flight is pushed next time.
- Then each non-zero `pendingAmountDelta` goes as an `amount+` / `amount-` update to the mapped PocketBase `id` (008).
- The user may edit a row while the push is in flight, so confirming a push never simply resets state:
  - `isDirty` is cleared only if `modifiedAt` still equals the pushed value.
  - The pushed delta is subtracted from `pendingAmountDelta`, not zeroed.

**Pull** runs next, per collection.

- Fetch records with server `updated > cursor − overlap`, sorted by `updated`, then `id`. Server time is used so that device clock errors cannot cause missed records.
  - The overlap is a few seconds (start with 5). It catches records that share a timestamp with the cursor or whose write committed after a later one.
  - Records pulled twice are harmless, because applying a pulled record is idempotent (below).
- Apply each record:
  - Unknown locally: insert it.
  - Local row not dirty: take the pulled fields.
  - Local row dirty: LWW on the non-amount fields (007). If the local row wins, it stays dirty and is pushed next time. Tombstones follow the same rule.
  - Amount, always: `local amount = pulled amount + pendingAmountDelta`. Pull sets the amount and never adds to it, so pulling a record again gives the same value.
- **Cursor rule:** no transaction spans `inventory.db` and `sync.db`. The cursor advances to the highest `updated` seen only after the pulled changes are written locally. A crash in between re-pulls the same records, which the idempotent apply absorbs.

**Local-only use (011).** Until the user signs in, `sync.db` does not exist and nothing is pushed or pulled.

- Local writes mark rows dirty as usual. Nothing ever clears the flag, so every row is still dirty when sync is first set up.
- `modifiedBy` stays null, because there is no account.
- The first push treats every row as never pushed before. It sets `modifiedBy` to the signed-in account's `id` on each row, in the payload and locally, without changing `modifiedAt`. The API rules reject any other value (011).

*Consequence:* the pull cursor is safe from device clock errors, but LWW still compares device `modifiedAt` (007). A phone with a wrong clock can win or lose conflicts it should not. This is accepted for a household. Tombstones are never purged.

*Rejected:*
- An operation outbox. It is more exact but adds more code, and becomes necessary only if 007 moves to stock movements.
- A strict cursor (`updated > cursor`) with no overlap, because a record sharing the cursor's timestamp or committed late would be skipped for good.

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

## 011 One PocketBase instance per household, personal accounts

**Accepted** · 2026-12-30 · amended 2027-01-02

The server serves around 10 households, and each person needs their own login. The server is on the internet, so its API rules require authentication.

- **One instance per household:** each household gets its own PocketBase process and data folder on one VPS, on its own subdomain behind a reverse proxy that also handles TLS.
  - All instances run the same pinned version (005) and share one `pb_migrations` folder, so their schema stays identical. A script upgrades them all.
  - The household boundary is the instance itself, so data needs no `householdId`. Every collection's API rules are `@request.auth.id != ""`: any signed-in user of that instance can read and write everything.
- **Personal accounts:** each person has a record in the instance's `users` collection. One account is signed in per phone.
  - Self-registration is off (`users` createRule is `null`). The admin creates accounts and resets passwords in the PocketBase admin UI. The app has no account management.
  - `modifiedBy` (009) is the account `id`. The rules reject a write that sets any other value, so the audit trail is trustworthy. Names for display come from the `users` collection.
- **App setup:** the user enters the household's server URL, shared as a QR code, then signs in.
- **Local-only use:** the sign-in screen also offers using the app without an account. Data then stays on the device and nothing syncs (009). The user can sign in later. The first sync then pushes everything the phone holds into the household's data, with no deduplication.
- **Token:** the auth token lives in `SecureStorage`, and the password is never stored. Every successful sync refreshes the token, so a phone in normal use never reaches expiry. The token duration is set in the shared migrations.
  - If the token has expired, the app asks the user to sign in again. Pending local changes stay dirty and are pushed after sign-in. The background push (010) simply fails until then.

*Consequence:* operations grow with the number of households: one process, admin UI and backup each. At around 10 that is covered by a script. The admin holds other households' data. Backups are per instance, and exporting or deleting a household is a matter of copying or removing its folder. A phone used locally before signing in to a household that already has data brings its own locations along, so the household can end up with two "Fridge" locations. The user merges them by hand, as in 015.

*Rejected:*
- One shared login per household, because it has no per-person audit trail, and changing the password logs out every device.
- One multi-tenant instance with a `householdId` on every record, because every rule on every collection must be right or data leaks across households, and restoring a single household is hard. Reconsider it if the number of households grows well beyond 10 or they must be able to sign up on their own.
- Storing the password for silent re-login, because the password would sit on the phone, and refresh-on-sync makes it unnecessary.

## 012 In-app expiry list plus a daily on-device summary

**Accepted** · 2026-12-30 · amended 2027-01-02

Alerts must work offline and stay minimal. Both parts below use one Core query, "items expiring within the threshold", so the rule lives only in Core. The threshold is one global setting, 3 days by default. It is a per-device preference, not synced. A per-item override can be added later as a nullable column.

- **In-app list:** the home screen starts with a "Use soon" section listing those items. The app pulls on start and on resume (010), so the list is current whenever the app is open.
- **Daily summary:** a periodic WorkManager job runs once a day at an inexact time.
  - It reads `inventory.db` only. It does not sync and needs no network.
  - It groups the items into one local notification, and posts nothing if there are none.
  - Tapping the notification opens the app, which pulls and shows the current list.
  - The job sits behind `INotificationScheduler` in Core, with the WorkManager code in the Android platform adapter, as in 010.
- **Permission:** on Android 13+, the app asks for `POST_NOTIFICATIONS` when the user first turns the summary on. If the user refuses, the in-app list still works.

*Consequence:* the summary can be stale. It may list an item that another phone already used up but the local phone has not pulled yet. This is accepted, because the summary is only a reminder and the in-app list is current once the app is opened.

*Rejected:*
- One scheduled notification per item, because every alarm must be rescheduled after each edit, pull and reboot, and many items mean many notifications.
- Pulling before the daily summary, because it would move pulling into the background (against 010) and cost battery, while the in-app list already shows current data.
- A server-side check (PocketBase cron, then email or ntfy), because the expiry rule would live in server JS outside Core (001), and phones would need the network to be alerted.
- Server push via FCM, because it needs Google services and the network.
- Exact alarms, because they need a permission the user must grant (denied by default since Android 14) and the timing does not need to be exact.

## 013 EF Core with SQLite and EF migrations

**Accepted** · 2026-12-30 · amended 2027-01-02

The app is small, so APK size and cold start matter less than writing little data-access code. We use EF Core with its SQLite provider.

- **Two contexts, one per database file (004):** `InventoryDbContext` lives in the SQLite adapter, and `SyncDbContext` lives in the PocketBase adapter. Neither is visible to Core.
  - The mapping is done with the Fluent API inside each adapter, so Core types carry no EF attributes.
  - The adapters are class libraries with an `IDesignTimeDbContextFactory`, so `dotnet ef` works without the MAUI project.
- **Migrations:** each context has its own EF migrations, checked in. The app applies them with `Database.MigrateAsync()` at start-up. `dotnet ef migrations script` shows the SQL for review.
- **Short-lived contexts:** each unit of work gets its own context from `IDbContextFactory`. The UI, the sync lock (010) and the background jobs (010, 012) never share one.
- **Sync updates (009):** the conditional updates use `ExecuteUpdateAsync`, so each is one SQL statement. For example, clearing `isDirty` only while `modifiedAt` still equals the pushed value, and subtracting the pushed delta from `pendingAmountDelta`.
- **SQLite type limits:** the SQLite provider cannot compare or order `DateTimeOffset` or `decimal` in SQL. Times are stored as UTC `DateTime` (or ticks), and amounts use a type that SQLite can compare in queries. Calendar dates with no time, such as the expiry date (014), are `DateOnly`.

*Consequence:* the APK is bigger and start-up is slower than with a lightweight library. This is accepted. Trimming stays at the MAUI default (`TrimMode=partial`). Full trimming and Native AOT are off the table, because EF Core's Native AOT support is experimental.

*Rejected:*
- sqlite-net-pcl, because its mapping is reflection-based as well, and non-trivial queries end up as raw SQL anyway.
- Microsoft.Data.Sqlite with hand-written mapping, because it means more boilerplate than it is worth here.
- Dapper, because its reflection-based mapping gives nothing over EF here, and the status of its AOT variant on .NET 10 is unclear.
- Hand-written SQL migrations tracked by `PRAGMA user_version`, because EF migrations come with the chosen library and can still be reviewed as SQL.

## 014 Items are batches, counted with an optional unit, classified by tags

**Accepted** · 2027-01-02

Expiry alerts (012) are only useful if each date is right, and two cartons of milk bought a week apart expire on different days.

- **Item = batch:** each purchase is its own item with its own amount, unit, expiry date, location and tags. There is no separate product entity.
  - The list groups batches that share a name. Within a name, batches that share a unit form a package row, such as "150g cup (3)". Both are computed when the list is read.
  - Editing a group's location or tags updates every batch in it, each under its own LWW (007).
  - The expiry date is optional, because some things (cleaning supplies) do not expire. It is a `DateOnly`, stored and synced as `yyyy-MM-dd` text. An expiry is a calendar day, not an instant, so it has no time zone. This is the one exception to the UTC `DateTime` rule in 013. The text sorts and compares correctly in SQL.
- **Amount:** a `double` count plus an optional free-text unit label ("pcs", "kg", "150g cup"). Units are only labels and are never converted. Deltas (007) work on the count as they are. `double` avoids the SQLite provider's `decimal` limits (013) and matches PocketBase's number field.
- **Used up:** a batch that reaches 0 stays an ordinary row. It does not become a tombstone. The rule is applied when the list is read:
  - A group hides its batches at 0.
  - If every batch in a group is at 0, the group is shown once with a count of 0, until the user removes it.
  - Concurrent deltas can take a count below 0, for example when two phones each use the last yogurt. The stored value is kept, so later deltas still add up. Display and comparisons clamp it at 0.
- **Barcode:** an optional text field on each batch, trimmed and with spaces removed. Scanning looks up the newest batch with that barcode, used-up and deleted ones included. It copies that batch's name, unit, location and tags into a new batch, and the user confirms the amount and expiry. QR payloads are stored the same way.
- **Tags:** an item has any number of free-text tags, stored as a list on the item record, with no tag table. Tags are the only classification: the intent's "type" (Dairy, Produce) is a tag like any other. Locally it is an EF Core primitive collection (a JSON column, queried with `json_each`); on the server it is a JSON field. The UI suggests existing tags as the user types. Suggestions are grouped by tag key (016), and each shows its most common spelling.
- **Filtering:** filter chips come in two kinds: location and tag.
  - Location chips combine with OR, because an item has only one location. Tag chips combine with AND, so "Organic" plus "Staple" narrows the list.
  - The two kinds combine with AND: "Fridge" plus "Dairy" means dairy in the fridge.
  - A tag chip matches a tag key exactly (`json_each` over the tag keys). The search box matches a substring of the name key, the tag keys, and the location name key (016).
  - Filters match batches. A group is shown if any of its batches matches, and its package rows show only the matching batches.
- **Alerts:** expiry only (012). Low stock is not in v1, so neither the low-stock filter nor the per-location low-stock toggle shown in the mocks is built. It can be added later as a Core query over the groups, with one global threshold and a flag on the location. No product entity is needed for that.

*Consequence:* the same product appears as several rows, so grouping by name must be consistent. It uses the name key from 016, not the raw name. Used-up batches are never removed automatically. They are kept in the same way tombstones are kept (009). Tag filters cannot use an index, so each one scans all items. At household scale that takes well under a millisecond. If it ever becomes slow, the SQLite adapter can keep a local-only `ItemTag(ItemId, TagKey)` table derived from the tag keys. It is not synced, so it avoids the conflicts of the synced tag table rejected below. Adding floating-point deltas can leave tiny remainders (0.30000000000000004), so amounts are rounded for display and comparisons. Tags follow the item's LWW (007): if two phones change the tags of one item offline, one change is lost. Renaming a tag means editing every item that has it.

*Rejected:*
- Item = product with a single expiry date, because it gives wrong dates as soon as two batches are in stock.
- A product entity with batches below it, because it adds a table and a screen that a minimal UX does not need yet.
- A fixed list of types, because no list fits every household.
- A user-defined, synced `types` collection next to tags, because it adds a collection, a screen and a second filter kind, while tags already cover classification. Tags lose two guarantees that a type had: an item can have no category or several, and renaming "Dairy" means editing every item that has it.
- Decimal quantities with unit conversion, because they add complexity that counting does not need.
- A synced tag table with an item-tag link table, because every link would be its own synced record with its own conflicts, for no gain while tags are free text.
- Turning a batch into a tombstone when it reaches 0. Two phones could each use up a different batch of the same group offline, and the whole group would vanish after sync. The barcode lookup would also lose the batch it copies from.
- Package photos in v1, because syncing files is not covered by 009 (see 015).

## 015 Flat locations

**Accepted** · 2027-01-02

Locations are a flat list with no hierarchy. Detail goes in the name, for example "Kitchen, bottom cabinet, drawer 2".

- **Storage:** a synced `locations` collection, where each location has a name and an icon. An item refers to at most one location by its UUID (008).
  - The icon is required. It is stored as a Material Symbols name (`kitchen`, `ac_unit`, `shelves`), chosen in the UI from a fixed set.
  - A location has nothing else: no photo, climate or per-location expiry alert (012 has one global threshold).
- **Finding things:** location names are searched with the name key (016), so "drawer" finds "Kitchen, bottom cabinet, drawer 2". The location filter matches one location exactly.
- **Renaming** a location changes one record under LWW (007). Its items are unaffected, because they refer to its UUID.
- **Deleting** is a tombstone (009). Its items are then shown without a location.

*Consequence:* there is no "everything in the kitchen" filter unless the names share a word that search can find. Two phones can each create "Fridge" offline, which leaves two locations with the same name after sync. The user deletes one and moves its items to the other.

*Rejected:*
- Nested locations, with a `parentId` tree. They need a tree UI, and sync can produce cycles and orphans that Core would have to repair when it reads the data. A minimal UX does not need them yet. A nullable `parentId` can be added later, and the existing flat locations would simply become top-level ones.
- Location photos in v1. Syncing files needs PocketBase file fields, local file storage and clean-up of orphaned files, none of which 009 covers. If photos are wanted later, they need their own ADR.

## 016 English and Polish, following the device language

**Accepted** · 2027-01-02

The app starts with English and Polish. English is the fallback for any other device language.

- **Strings:** `.resx` files read through `IStringLocalizer<T>` (`Microsoft.Extensions.Localization`): `Strings.resx` for English and `Strings.pl.resx` for Polish, built as embedded resources.
  - Core holds no user-facing text (001). It returns codes and enums, and the UI layer turns them into text.
  - The daily summary (012) builds its text when the job runs, using the culture current at that time.
- **Language choice:** the app follows the device language, as MAUI sets it. On Android 13+, the manifest's `localeConfig` declares `en` and `pl`, so the user can choose the app's language in Android settings. There is no language screen in the app.
- **Plurals:** Polish has three forms (1 produkt, 2 produkty, 5 produktów). `.resx` has no plural support, so texts with counts are formatted with SmartFormat's plural rules rather than hand-written ones.
- **Numbers and dates** are shown and parsed in the current culture (`1,5` in Polish). Storage and sync stay culture-independent.
- **Search and grouping:** SQLite folds case only for A–Z, so `NOCASE` and `LIKE` do not match "ŁOSOŚ" with "łosoś".
  - The SQLite adapter stores a `nameKey` next to each name: lowercased, with diacritics removed, so that "losos" finds "łosoś". It is indexed, and name filters and grouping (014) use it.
  - Removing diacritics uses Unicode decomposition, plus an explicit mapping for letters that do not decompose, such as `ł` → `l`.
  - Tag filters compare the same key, stored as a second list next to the tags (014).
  - Lists are small, so they are sorted in C# with a culture-aware comparer, which puts "Łosoś" after "Losos", not after "Z".
- **Not translated:** user data (item names, tags, locations, units) stays as the user typed it.
- **Check:** a unit test fails when a key is present in one `.resx` file but missing from the other.

*Consequence:* changing the language while the app runs takes effect after the app reloads. Every new user-facing text needs both translations before it ships.

*Rejected:*
- A language switch inside the app, because Android 13+ already offers one per app.
- Hand-written plural rules, because SmartFormat already has them.
- JSON or gettext (`.po`) files, because `.resx` is built into .NET and enough for two languages.
- A custom SQLite collation, because it must be registered on every connection, and tools that open the file without it misread its indexes.

