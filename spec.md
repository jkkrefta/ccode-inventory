# Kredens v1 specification

Status: **Draft 2** · 2027-01-02

This spec describes what v1 of Kredens does, screen by screen, and how the solution is built and delivered. It is the document to implement from.

It does not repeat decisions. Where a rule is already decided it links the source:

- [intent.md](intent.md): what the app is for.
- [docs/ADR.md](docs/ADR.md): architecture decisions, cited as (ADR 0xx). **ADRs win** over this spec and over the mocks.
- [docs/datamodel.md](docs/datamodel.md): schema, local and server.
- [docs/designs/](docs/designs/stitch_smart_grocery_inventory_tracker/): UI mocks and the Kredens design system. The mocks show layout and style. Where they disagree with an ADR, §7 lists the deviation.

Items marked **[Decision]** are open and listed in §9 with a proposed default. The default applies until changed.

---

## 1. Scope

### In v1

- Track items as batches: name, count with optional unit, optional expiry, optional location, tags, optional barcode (ADR 014).
- Track flat locations with a name and an icon (ADR 015).
- Filter by name (search), location, tag and expiry window (intent, ADR 014).
- Expiry alerts: a "Use soon" list in the app and a daily on-device summary notification (ADR 012).
- Barcode and QR scanning to add a batch of something bought before (ADR 014).
- Offline-first use with optional sync to a household PocketBase instance (ADR 005, 006, 009–011).
- Local-only use without an account (ADR 011).
- English and Polish, following the device language (ADR 016).
- Android only (ADR 003).

### Not in v1

Taken from the ADRs and [datamodel.md § Not in v1](docs/datamodel.md#not-in-v1):

- Low-stock alerts and the per-location low-stock toggle (ADR 014).
- Photos of items or locations (ADR 014, 015).
- Nested locations (ADR 015).
- Usage history, stock movements, an item log (ADR 007).
- Realtime sync between open apps, periodic background pull, server push (ADR 010, 012).
- Account management in the app: sign-up, password reset (ADR 011).
- An in-app language picker (ADR 016).
- Unit conversion (ADR 014).

---

## 2. Glossary

| Term | Meaning |
| --- | --- |
| **Batch** | One stored `Item` record: one purchase with its own count, unit, expiry, location, tags and barcode (ADR 014). |
| **Group** | All batches with the same name key. Shown as one card on the Inventory screen. Computed on read. |
| **Package row** | Batches within a group that share a unit, shown as one row, e.g. "150g cup (3)". Computed on read. |
| **Count** | A batch's `Amount`. Shown clamped at 0 and rounded (ADR 014). |
| **Used up** | A batch with count ≤ 0. Still an ordinary row, not deleted (ADR 014). |
| **Name key** | Lowercased, diacritics removed; used for search, grouping and tag matching (ADR 016). |
| **Threshold** | Days ahead that count as "expiring soon". Per-device, default 3 (ADR 012). |
| **Days left** | `ExpiresOn − today`, in the device's local calendar. |
| **Local-only mode** | Using the app without signing in. Nothing syncs (ADR 009, 011). |

---

## 3. Core rules

These rules live in Core and are unit-tested there. The UI only displays their results.

### 3.1 Grouping and display (ADR 014)

- R1. Batches group by `NameKey`. The group's display name is the name of its newest batch.
- R2. Within a group, batches group by unit into package rows. Unit comparison is exact after trimming; an empty unit is its own row.
- R3. A package row's count is the sum of its batches' clamped counts.
- R4. A group hides package rows whose every batch is used up.
- R5. A group whose every batch is used up is shown once, with a count of 0, until the user removes it.
- R6. A group's location chips are the distinct locations of its non-used-up batches. A batch with no location, or a location that is tombstoned or unknown, shows no chip.
- R7. A group's tags are the union of its batches' tags, using the most common spelling per tag key.
- R8. Groups sort by display name with a culture-aware comparer (ADR 016).

### 3.2 Filtering and search (ADR 014)

- R9. Location chips OR together. Tag chips AND together. The two kinds AND together.
- R10. The search box matches a substring of the name key, of any tag key, or of the location's name key, after the query itself is turned into a key.
- R11. Filters match batches. A group shows if any batch matches; its package rows show only matching batches.
- R12. Used-up batches never match a filter, except that R5 groups still show when the search matches their name.

### 3.3 Counting

- R13. **−1 on a package row** takes 1 from the batch in that row that expires first; batches with no expiry come last; ties go to the oldest batch. Batches already at 0 are skipped. **[Decision D1]**
- R14. **+1 on a package row** adds 1 to the newest batch in that row.
- R15. **Setting an exact count** on a package row with a single batch stores the difference as a delta (ADR 007). With several batches, the exact-count input is offered per batch, in the batch list (§5.4).
- R16. Every count change updates `Amount`, adds the change to `PendingAmountDelta`, sets `IsDirty` and `ModifiedAt` in one transaction (ADR 009).
- R17. Amounts are rounded to 3 decimal places for display and comparisons (ADR 014).

### 3.4 Expiry (ADR 012)

- R18. A batch is **expiring** when it has an expiry, a count > 0, and days left ≤ threshold. That includes expired batches (days left < 0).
- R19. Expiry buckets: **Expired** (days left < 0), **Today** (0), **Soon** (1 … threshold), **Later** (> threshold). Batches without expiry are in no bucket.
- R20. The Expiring badge in the bottom navigation shows the number of expiring batches (R18). It is hidden at 0.
- R21. The daily summary and the in-app list both call the same Core query (R18).

### 3.5 Group edits (ADR 014)

- R22. Editing a group's name, location or tags writes every batch in the group, each with its own `ModifiedAt` (ADR 007).
- R23. Renaming a group to a name whose key matches another group merges them, since grouping is by key. The UI warns before saving: "This will merge with ‹name›."
- R24. Editing a package row's unit or barcode writes every batch in that row.
- R25. Removing a group tombstones all its batches. Removing a package row tombstones the batches in it.

### 3.6 Barcode (ADR 014)

- R26. Barcodes are trimmed and have all whitespace removed before storing or looking up.
- R27. Lookup returns the newest batch with that barcode, including used-up and tombstoned batches. A new batch copies its name, unit, location and tags; the location is left empty if it is tombstoned.

### 3.7 Validation

- R28. Item name: required, trimmed, 1–100 characters.
- R29. Count: ≥ 0 when entered by the user, at most 3 decimal places; parsed in the current culture (ADR 016).
- R30. Unit: optional, trimmed, ≤ 30 characters.
- R31. Tags: trimmed, 1–30 characters each, duplicates by tag key are dropped on save.
- R32. Location name: required, trimmed, 1–100 characters. Icon: required, from the fixed set in §5.7.

---

## 4. Navigation

- Bottom navigation on all top-level screens: **Inventory · Expiring · Scan · Locations · Settings**. Expiring carries the badge from R20.
- Top bar on top-level screens: app mark, title, a subtitle per screen, and an **Add item** button that opens the Add item sheet (§5.3).
- Detail screens (item, location) replace the top bar with a back button, title, subtitle and **Save**. Back with unsaved changes asks "Discard changes?".
- Start screen: **Sign in** (§5.8) on first launch; otherwise **Inventory**.
- Tapping the daily summary notification opens **Expiring** (ADR 012).
- Pull-to-refresh on Inventory and Expiring starts a full sync when sync is set up (ADR 010). In local-only mode there is no pull-to-refresh.

---

## 5. Screens

Each screen lists its content, its behavior, and acceptance criteria (AC). Mock references point at `docs/designs/stitch_smart_grocery_inventory_tracker/<folder>/screen.png`.

### 5.1 Inventory (mock: `grocery_inventory`)

**Content, top to bottom**

1. Summary card: "In stock **N** items" (groups with any count > 0) and "**M** packs total" (sum of clamped counts across those groups).
2. **Use soon** section (ADR 012): up to 3 expiring batches (R18), soonest first, each with name, unit, days-left badge and location. "See all" opens Expiring. Hidden when empty.
3. Search box: "Search groceries, tags, or locations…".
4. Filter chips, horizontally scrollable: all locations (icon + name), then tags in use (most used first). Selected chips use the primary color.
5. Group cards (R1–R8): name, total count, location chips, tag chips, package rows with unit, count and −/+ buttons.

**Behavior**

- Tapping a group card (outside the −/+ buttons) opens Item details (§5.2).
- −/+ follow R13–R16 and take effect at once, with no confirmation. − is disabled when the row's count is 0.
- Filters and search apply as the user types (debounced 150 ms). Chip and search state is kept while the app runs, not across restarts.
- Empty states: "Nothing here yet. Add your first item." with an Add item button; "No matches" with "Clear filters" when filters hide everything.

**AC**

- [ ] Two batches "Mleko" (1 L, expires 2027-01-05) and "mleko" (1 L, expires 2027-01-09) show as one group with one package row "1 L (2)".
- [ ] −1 on that row lowers the 2027-01-05 batch first.
- [ ] Chips "Fridge" + "Freezer" show items in either; "Fridge" + "Dairy" shows only dairy in the fridge; "Dairy" + "Organic" shows items with both tags.
- [ ] Searching "losos" finds "Łosoś"; searching "drawer" finds items in "Kitchen, bottom cabinet, drawer 2".
- [ ] A group whose only batch reaches 0 stays visible with count 0; a group with one batch at 0 and one at 2 shows only the batch at 2.
- [ ] No screen shows a negative count.
- [ ] The list stays responsive (frame drops aside) with 2,000 batches and 50 locations on a mid-range phone; filtering completes in under 100 ms.

### 5.2 Item details (mock: `item_details`)

Edits one group.

**Content**

- Header: group name; subtitle "‹N› packs · ‹location(s)›".
- **Item name** field.
- **Storage location**: one chip per location, single select, plus "None". If the group's batches are in several locations, no chip is selected until the user picks one.
- **Tags**: current tags as selected chips, suggestions as unselected chips, and a text field that suggests existing tags as the user types (ADR 014, 016). Enter adds a new tag.
- **Packaging & count**: one row per package row: unit field, count with −/+, barcode field with a scan button, delete button. "Add size" adds an empty row (which becomes a new batch on save).
- **Expiration instances**: "‹N› batches · next expires ‹date›". Opens the batch list (§5.4).
- **Remove item from inventory**: confirm dialog, then R25.

**Behavior**

- Save applies R22–R24 and creates batches for new rows. Save is disabled while validation (R28–R31) fails.
- −/+ on this screen are staged and applied on Save, unlike the Inventory screen.
- A new row needs a count > 0 to be saved; its expiry is entered in the batch list or left empty.

**AC**

- [ ] Changing the location of a group with 3 batches writes 3 batches, each marked dirty.
- [ ] Renaming "Jogurt" to "jogurt grecki" where "Jogurt grecki" already exists shows the merge warning; confirming merges the two groups.
- [ ] Removing the group tombstones all its batches; it disappears from Inventory and Expiring; a later scan of its barcode still prefills from it.

### 5.3 Add item (mock: `add_item_modal`)

A bottom sheet, opened from the top bar on any top-level screen.

**Content**

- "Scan product barcode instead" row: closes the sheet and opens Scan (§5.5).
- **Item name**, with suggestions from existing group names as the user types. Picking a suggestion prefills location, tags and the first row's unit from that group's newest batch.
- **Storage location**: chips, single select, optional. Preselected when the Inventory screen has exactly one location chip selected.
- **Packaging & amount**: rows of unit, count (−/+, default 1), **expiry date** (optional date picker), barcode with scan button, delete. "Add size" adds a row. **[Decision D2]**
- **Tags**: as in §5.2. Preselected with the Inventory screen's selected tag chips.
- **Cancel** and **Save to inventory**.

**Behavior**

- Save creates one batch per row with count > 0 (R16 applies: new batches are dirty).
- If the name's key matches an existing group, the batches join that group.
- Cancel with input asks "Discard this item?".

**AC**

- [ ] Saving "Greek Yogurt" with rows "150g cup ×3, exp 2027-01-10" and "500g tub ×1, no expiry" creates exactly 2 batches with those values.
- [ ] Date input accepts and shows the current culture's format; the stored value is `yyyy-MM-dd` (ADR 014).
- [ ] Saved batches appear on Inventory at once and, if within the threshold, in Use soon and Expiring.

### 5.4 Batch list

Opened from "Expiration instances" in Item details. Not in the mocks; styled like the Expiring rows.

- One row per batch of the group, including used-up batches (dimmed, at the bottom): unit, count, expiry with days-left badge, location, "added ‹date›" (from the UUIDv7 timestamp).
- Tapping a row opens an inline editor: count (exact entry, R15), expiry (set or clear), location, delete batch.
- AC: [ ] editing one batch's expiry leaves the group's other batches unchanged.

### 5.5 Scan (mock: `product_scanner`)

**Content**

- Camera preview with a framing guide and a mode switch: **Bar + QR** (default), **Barcode**, **QR code**. Torch toggle. "Type code" for manual entry.
- After a detection: the decoded value, then a **Detected product** card.

**Behavior**

- Camera permission is asked on first open. If refused: explanation and "Type code" only.
- Scanning pauses after a detection until the user acts ("Scan next product" resumes).
- **Match** (R26–R27): the card shows name, unit, location and tags copied from the matched batch, a count (default 1), an expiry date field, and **Log to pantry**, which creates the batch and resumes scanning.
- **No match**: "Not in your inventory yet" and **Add item**, which opens Add item with the barcode in the first row.
- The scanner is also used for the server QR code on Sign in (§5.8) and for barcode fields in Add item and Item details.
- Scanner library: **[Decision D5]**.

**AC**

- [ ] Scanning a code whose only batch was tombstoned still prefills name, unit and tags, and leaves the location empty if that location was deleted.
- [ ] " 0 41196 01012 1 " typed manually matches a batch whose barcode was scanned as `041196010121` (both normalize to `041196010121`).
- [ ] Works offline.

### 5.6 Expiring (mock: `expiration_tracker`)

**Content**

- Summary card: **Expired / Today** count, and **Next ‹threshold› days** count. Tapping either selects the matching chip.
- Search box, as on Inventory (R10).
- Bucket chips (R19): **Expired**, **Today**, **Soon**, **Later**. None selected shows all batches with an expiry and count > 0. Chips OR together.
- One row per batch, sorted by expiry then name: name, unit, expiry badge ("Jan 01 · 2d left", "Dec 29 · expired 1d", "Today"), location chip, **Used** button.

**Behavior**

- **Used** sets the batch's count to 0 (as a delta, ADR 007) and shows a snackbar with **Undo** for 5 s. The row leaves the list.
- Tapping a row opens the batch in the batch list (§5.4).
- Badge colors follow the design system: error for Expired/Today, warning for Soon, success for Later, always with text (design system: status is never color alone).

**AC**

- [ ] With threshold 3 and today 2027-01-02, batches expiring 2026-12-30, 2027-01-02, 2027-01-05 and 2027-01-06 land in Expired, Today, Soon and Later.
- [ ] Used then Undo restores the exact previous count and leaves `PendingAmountDelta` as before Used.
- [ ] The badge count on the navigation bar equals Expired + Today + Soon.

### 5.7 Locations (mocks: `manage_locations`, `location_details`)

**List**

- Summary card: "**N** active locations" and **New location**.
- One row per location: icon, name, "‹groups› items · ‹count› packs", and an edit button. Sorted by name (ADR 016).
- Tapping a row or its edit button opens Location details.

**Location details**

- Header: name; subtitle "‹N› items · ‹M› packs".
- **Location name** field.
- **Icon (required)**: fixed set of Material Symbols: `kitchen`, `ac_unit`, `shelves`, `countertops`, `wine_bar`, `inventory_2`, `door_sliding`, `cleaning_services`, `garage`, `home_storage`. (Final list may change; stored as the symbol name, ADR 015.)
- **Items in ‹name›**: groups with a batch here, with package summary ("150g cup (3) · 500g tub (1)"); tapping opens Item details.
- **Remove location**: confirm ("Items here will have no location"), then tombstone (ADR 015).
- New location uses the same screen with an empty name and no icon selected; Save stays disabled until both are set.

**AC**

- [ ] Renaming a location changes one record; its items show the new name without being written.
- [ ] Removing a location leaves its items in Inventory with no location chip.

### 5.8 Sign in (mock: `login`)

**Content**

- App mark, "Kredens", "Shared kitchen inventory".
- **Service URL** with a **Scan QR** button (ADR 011). `https://` is required; a missing scheme is added.
- **Username or email**, **Password** (with show/hide).
- **Sign in**.
- "or" **Use locally without login** — "Data stays on this device without syncing."

**Behavior**

- Sign in calls PocketBase's password auth for the `users` collection. On success, the token goes to `SecureStorage`; the password is never stored (ADR 011). `sync.db` is created and a full sync starts.
- Errors, shown inline: server unreachable; not a Kredens server (no `items` collection / unexpected response); wrong credentials.
- Use locally: remembers the choice; the app opens Inventory and never shows Sign in at start again.
- Signing in after local-only use shows, before the first push: "‹N› items and ‹M› locations on this phone will be added to the household." (ADR 011: no deduplication.)
- When the token has expired (ADR 011), Sign in opens with URL and username prefilled and a note "Your session expired. Pending changes are kept."

**AC**

- [ ] Airplane mode: Sign in shows "server unreachable"; Use locally works.
- [ ] After signing in on a phone used locally, every local row is pushed once with `modifiedBy` set to the account id, and `modifiedAt` unchanged (ADR 009).

### 5.9 Settings (mock: `settings`)

**Content**

- **Account card**: initials, display name and username from `users`; sync status chip; **Service** URL; "Last synced ‹relative time›".
  - Sync status chip values: **Synced**, **Syncing…**, **‹N› pending**, **Offline**, **Sign in needed**. Tapping it starts a full sync.
  - In local-only mode the card shows **Local only** and a **Sign in to sync** button that opens Sign in.
- **Preferences**
  - **Expiry warning**: "‹N› days before" stepper, 0–14, default 3 (ADR 012). Per device, not synced.
  - **Daily summary**: switch, off by default. Turning it on asks for `POST_NOTIFICATIONS` on Android 13+; if refused, the switch turns back off with a note (ADR 012).
  - **Language**: a row that opens Android's per-app language settings (ADR 016). **[Decision D7]**
- **About**: app version and build date.
- **Log out** (hidden in local-only mode). **[Decision D3]**

**AC**

- [ ] Changing the threshold updates Use soon, Expiring and the badge immediately.
- [ ] With the summary on and 2 expiring batches, one notification lists both; with none, no notification appears (ADR 012).

---

## 6. Sync, background work and platform

The algorithms are in ADR 007–011. This section only pins behavior the ADRs leave to implementation.

- **Triggers** (ADR 010): full sync on start, on resume, 3 s after the last local change, on pull-to-refresh and on tapping the status chip. Push on going to background; if it fails or leaves pending changes, enqueue the unique WorkManager push job with a network constraint.
- **Lock**: one sync at a time, app-wide, shared with the background job (ADR 010). A trigger while a sync runs sets a "run again" flag instead of queuing more.
- **Batching**: pull pages of 200 records per request; push one request per record (household scale).
- **Errors**: network errors are silent and show as **Offline** (ADR 006). HTTP 401 switches to **Sign in needed** (ADR 011). Other errors log and show **‹N› pending**; the next trigger retries.
- **LWW tie-break**: see **[Decision D4]**.
- **Daily summary** (ADR 012): periodic WorkManager job, once a day, reads `inventory.db` only, text built in the current culture (ADR 016). Rescheduled on boot by WorkManager; cancelled when the switch is turned off.
- **Theme**: light and dark from the design system tokens, following the system setting. **[Decision D6]**
- **Logging**: `Microsoft.Extensions.Logging` to a rolling local file (last 7 days) for debugging; no telemetry, nothing leaves the device.

---

## 7. Deviations from the mocks

The mocks predate some ADR amendments. Build per the ADR.

| Mock | Shows | Build instead | Source |
| --- | --- | --- | --- |
| grocery_inventory, item_details, add_item_modal | Package photos and photo placeholders | No photos; rows start with the unit | ADR 014 |
| grocery_inventory | No "Use soon" section; only location chips | Add Use soon on top; add tag chips after location chips | ADR 012, 014 |
| add_item_modal | No expiry date | Optional expiry per packaging row | ADR 014, D2 |
| expiration_tracker | "Next 7 days"; chips Expired / Today / This week / Fresh; "#1, #2" instance numbers | "Next ‹threshold› days"; chips Expired / Today / Soon / Later; no instance numbers | ADR 012 |
| location_details | Photo, "Include in low-stock alerts" | Neither | ADR 014, 015 |
| product_scanner | "Matched products" list of several matches | One match: the newest batch with that barcode | ADR 014 |
| settings | Language dropdown; no expiry or summary settings | Language opens Android settings; add Expiry warning and Daily summary | ADR 012, 016 |
| login | URL typed only | URL field plus Scan QR | ADR 011 |

---

## 8. Solution

### 8.1 Projects

Under [CCode.Inventory/](CCode.Inventory/), one solution `CCode.Inventory.slnx`:

| Project | Target | Contents | References |
| --- | --- | --- | --- |
| `Kredens.Core` | `net10.0` | Domain types, rules §3, use cases, ports, sync orchestration (push/pull/LWW/delta math) | — |
| `Kredens.Adapters.Sqlite` | `net10.0` | `InventoryDbContext`, migrations, repositories, name-key storage (ADR 004, 013, 016) | Core |
| `Kredens.Adapters.PocketBase` | `net10.0` | `HttpClient` API client, auth, `SyncDbContext` (cursors, `remote_ids`), migrations (ADR 005, 008) | Core |
| `Kredens.Adapters.Android` | `net10.0-android` | WorkManager jobs, notifications, secure token store, scanner (ADR 010, 012) | Core |
| `Kredens.App` | `net10.0-android` | MAUI host, Blazor UI, `.resx`, DI wiring only (ADR 001, 002) | all |
| `Kredens.Core.Tests` | `net10.0` | Unit tests of §3 and sync logic with fakes | Core |
| `Kredens.Adapters.Sqlite.Tests` | `net10.0` | Tests against real SQLite files | Sqlite |
| `Kredens.Adapters.PocketBase.Tests` | `net10.0` | Tests against a real, pinned PocketBase binary | PocketBase |
| `Kredens.App.Tests` | `net10.0` | `.resx` key parity (ADR 016), bUnit tests of key components | App (UI lib) |

If Blazor components must be testable without the Android target, they go into a `Kredens.UI` Razor class library (`net10.0`) referenced by `Kredens.App`.

Server side, at repo root:

- `server/pb_migrations/`: shared collections, API rules, token duration (ADR 011).
- `server/scripts/`: create instance, upgrade all instances, backup.
- `server/README.md`: VPS, reverse proxy and TLS setup, how to create the household QR code.

### 8.2 Ports (in Core)

Names are proposals; the responsibilities are fixed by the ADRs.

| Port | Implemented by | Purpose |
| --- | --- | --- |
| `IInventoryStore` | Sqlite | Read/write batches and locations; queries for §3; dirty rows; conditional push confirmation; apply pulled records (ADR 009) |
| `IRemoteInventory` | PocketBase | Create/update records, amount deltas, paged pull, cursor read/advance, ID mapping kept inside (ADR 008, 009) |
| `IAuthSession` | PocketBase | Sign in, token refresh, sign out, current account, session state (ADR 011) |
| `ITokenStore` | Android | Token in `SecureStorage` |
| `IBackgroundPushScheduler` | Android | Enqueue the unique WorkManager push job (ADR 010) |
| `INotificationScheduler` | Android | Enable/disable the daily summary (ADR 012) |
| `IBarcodeScanner` | Android | Scan one code in a mode; torch |
| `IDevicePreferences` | App/Android | Threshold, summary switch, local-only choice |
| `IClock`, `IIdGenerator` | Core defaults | Testable time and UUIDv7 (ADR 008) |

### 8.3 Testing

- **Core**: every rule in §3 and every AC that is pure logic gets a unit test. Sync: table-driven tests for LWW, deltas, in-flight edits and the cursor rule (ADR 007, 009).
- **Sqlite adapter**: migrations apply on an empty file; `json_each` tag filters; name-key search; conditional updates via `ExecuteUpdateAsync` (ADR 013).
- **PocketBase adapter**: start the pinned binary with `server/pb_migrations` in a temp dir per test class. Cover create retry on duplicate `clientId`, PATCH 404 recreate, cursor overlap, API rule rejecting a wrong `modifiedBy` (ADR 008, 009, 011).
- **Two-device sync**: two Core instances, each with its own SQLite file, against one PocketBase: concurrent "used one" on both ends as −2; offline edits converge; tombstones win by LWW.
- **Localization**: `.resx` key parity test; Polish plural formatting for 1, 2, 5, 22 (ADR 016).
- **Manual on device**: background push after closing the app in airplane mode; daily summary; camera permission refusal.
- CI: GitHub Actions builds the solution, runs all non-device tests, builds a debug APK.

---

## 9. Open decisions

Each has a proposed default, used until you decide otherwise. Record the outcome here or, for D4 and D5, as an ADR.

| Id | Question | Default |
| --- | --- | --- |
| D1 | Which batch does −1 on a package row take from? | Earliest expiry first, no-expiry last (R13). Alternatives: newest first; ask each time. |
| D2 | Where is expiry entered when adding? | Per packaging row in Add item. Alternatives: one date for the whole add; only later in the batch list. |
| D3 | What does Log out do with local data? | Wipe `inventory.db`, `sync.db` and the token, return to Sign in. If changes are pending, warn and offer "Sync now" first. Alternatives: keep data and go local-only (duplicates on next sign-in, ADR 011); block while pending. |
| D4 | LWW tie-break: ADR 007 breaks `modifiedAt` ties by device ID, but no record stores a device ID. | On an exact tie, the server's version wins. Both devices converge because the server is the single meeting point. Needs an amendment to ADR 007. Alternative: add a synced `modifiedDevice` field. |
| D5 | Barcode scanner library | Needs an ADR. Native camera view hosted by MAUI (not camera in the Blazor WebView), candidates ZXing.Net.Maui or an ML Kit–based package. Criteria: EAN-13/UPC/QR, works offline, torch, maintained for .NET 10. |
| D6 | Dark mode in v1? | Yes, following the system setting; tokens already exist in the design system. |
| D7 | Language row in Settings | Row that opens Android's per-app language settings (no in-app picker, ADR 016). Alternative: no row at all. |
| D8 | Should the Use soon section on Inventory be capped? | Top 3 with "See all". |

---

## 10. Milestones

Each milestone ends with its ACs passing and an installable APK.

1. **Skeleton**: solution and projects (§8.1), CI, DI wiring, design tokens, navigation shell with empty screens, en/pl `.resx` with parity test.
2. **Local inventory**: locations, Add item, Inventory, Item details, batch list, search and filters, name keys; local-only mode and Sign in's "Use locally". Usable day to day on one phone.
3. **Expiry**: Use soon, Expiring screen, badge, Settings preferences, daily summary job and notification permission.
4. **Scanning**: Scan screen, barcode fields, manual entry (after D5).
5. **Server**: `pb_migrations`, instance scripts, reverse proxy docs, QR code for the service URL.
6. **Sync**: sign in and token refresh, push/pull, LWW and deltas, ID mapping, background push job, sync status, Log out (after D3, D4), first sign-in after local-only use.
7. **Release**: Polish translation pass, dark mode check, accessibility check (TalkBack labels, touch targets ≥ 48 dp), release signing, install on all household phones.
