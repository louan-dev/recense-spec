# UI-15 · Two rooms: Home is now and decide; Library is where things live

Folded into this spec: FEAT-21 (search door) and FEAT-22 (Main and Guest one app) layout parts (twin risk).
Seam: FEAT-23 Media Notes plugs one row, "Notes", into this Library (L3).
Rules: mirror check, "one control per function", "minimal lateral movement".

Labels: **proven** = code, test or screenshot shows it · **assumed** · **untested**.

## Verdict
**Home = what is happening now, and what waits for a decision.**
**Library = where things live, as one plain list, top to bottom.**
**Search stays its own door (FEAT-21).**

## Facts this replaces (code before this spec, all proven)
- Library mixed four kinds of thing in one scroll: the skin's shows and spaces, three feeds (Saved, Downloaded,
  Latest Episodes), ten app places, then a two-column "Recently Updated" grid.
  `shared/ShowsKit/Sources/ShowsKit/Views/Library.swift:12-33`, `mobile/HostApp/iOS/Places.swift:9-30`.
- The skin had four tabs: Home, New, Library, Search (`Views/Root.swift:37-50`).
- Mac: the home-bar line opened an R2 web overlay, a second library beside App menu › Library…
  (`strip/app.swift:4357-4370`, `:4940`, `:5120-5129`).

## Library (slice 1)
- **L1 · One list, one column.** Rows go down only. No grid, no sideways rail. Width `Theme.readable`. Large text (`.title3`).
- **L2 · The rooms, in this order** (the skin owns the order, `LibraryLayout.order`, so every device lists the same):
  1. **Temp** (`tray.full`): files that wait for a decision (snapshot §8). The host gives its screen.
  2. **Main** (`square.grid.2x2`): the skin's own native screen: Shows, the spaces (Study, Folio, Matters, locked
     until unlocked), Saved, then one row "Main on the web" (the host's gallery page with its Ask), the one way to the site.
  3. **Archive** (`icloud`): the host's native folder view (`FolderView`).
  4. **Draft** (`square.and.pencil`).
  5. **Notes** (FEAT-23): the slot is reserved; the row appears when the host passes a place with id `notes` (L3).
  6. **Shared** (`person.2`): the site's Shared section (web place, kept: the requirements list names it).
  7. **On this device** (`iphone`): the skin's Downloaded feed under one name (was "Downloaded").
  8. A divider, then **Tools ›** (`wrench.and.screwdriver`): Downloads (paste a link), Terminal, Devices,
     Live edits, Headphones, Data, Ask. Only when the host has tools.
- **L3 · The seam for FEAT-23** (agreed with the FEAT-23 work, 2026-11-23):
  - The host adds `Place(id: "notes", title: "Notes", symbol: "note.text", detail: <count>) { MediaNotesList(...) }`
    to its places. The skin puts it after Draft by its id. The skin never imports the notes files.
  - `Place` gains `detail` (the badge, right-aligned, e.g. a count) and `shelf` (`.room` or `.tool`).
  - Whichever branch merges second adds the one line to `mobile/HostApp/iOS/Places.swift`.
  - Done 2026-11-23 (FEAT-23 merged first, 594eea1): the row opens `MediaNotesList`; a row opens the note through
    `model.openNote`. The badge is counted off the main thread (`NotesBadge`, `Places.swift`); no badge until the first count.
  - Not passed yet: `present` (Unlinked) and `title` keep their defaults; every note lists as linked, titled from its arrival. untested.
- **L4 · One control per function.** The Library `···` holds only Refresh. Lock or Unlock Matters lives once:
  the profile circle (`Views/Root.swift` `ProfileButton`), and the locked space's own Unlock button.
- **L5 · Every action has a visible button.** Every row is a tappable row with a chevron; Tools is a row, not a gesture.
  Pull to refresh stays as a fast path; Refresh in `···` is its button.
- **L6 · Calm.** No motion added. Reduce Motion is untouched because nothing animates (proven: no `withAnimation` in
  the Library files).
- **L7 · Mirror check.** Rows use leading and trailing only; `SkinTests` renders Library right-to-left.

### What moves out of the Library
- **Latest Episodes** row: removed. "What is new" lives on Home (slice 2: Decide + Recently played). Twin 6.
- **Recently Updated** grid: removed. Same reason; also the two-column grid (lateral scan).
- **Shows** and the **spaces** rows: moved inside Main. Twin 3 (Main twice).
- **Saved**: moved inside Main.
- **Downloaded**: renamed **On this device**. Twin 9 (Downloaded vs Keep offline) shrinks to one name;
  FEAT-33's Keep offline is the action, On this device is the place.
- **Main (web)**, **Ask**, **Exhibits** rows: Main is now native; the site is one row inside it ("Main on the web").
  Ask goes to Tools (one control; the web Main keeps its own). Exhibits is reached from the site (twin 8).
- **Terminal, Devices, Live edits, Headphones, Data, Downloads**: under Tools.
- **Lock Matters** in Library `···`: removed (twin 1).

### Twins removed (path:line, before this slice; proven)
- Lock Matters twice: `Views/Library.swift:45-49` against `Views/Root.swift:94-98`.
- What is new three times: `Views/Library.swift:18` and `:21-33` against the New tab (`Views/Root.swift:41-43`).
- Main twice: `mobile/HostApp/iOS/Places.swift:12` (web) against `Views/Library.swift:12-15` (native shows).
- Exhibits twice: `mobile/HostApp/iOS/Places.swift:24-26` against the site's own link.
- Two Libraries on the Mac: `strip/app.swift:4940` (R2 overlay) against App menu › Library… (`strip/app.swift:7632`).

## Mac (slice 1)
- **M1 · The home-bar line opens the native Library** (`MusicShelf.shared.show`, the same window as App menu › Library…).
  Tooltip "Open Library". The R2 overlay is no longer reachable from it (requirement: "the R2 overlay goes").
- **M2** The Mac window shows the same `LibraryView` (`LibraryShelf`): Temp, Main, On this device. The Mac passes no places
  yet, so Archive, Draft and Tools are not on the Mac list (gap, see Owed).

## Temp, device first (slice 2)
- **T1 · Temp is the skin's own room.** It lists what `library/Hold` holds on this device (the catalog's Temp show,
  `Store.swift:257`): offline, no web at the moment of use. Proven by `LibraryLayoutTests.testTempShowIsTheHoldFolder`.
- **T2** The host's Temp web page (`/main/hold`, the hold-expiry work) is the room's last row, "Decide on the web", until the
  Keep and Extend actions are native.
- **T3** The Library row's badge is "<n> waiting", from the same device count.

## Home (slice 2, built 2026-11-23; was "not built")
- **H1 · Now:** the host's Listening card (`mobile/HostApp/iOS/ListeningCard.swift`) with one Resume button.
- **H2 · Decide (n):** the first three Temp items (device first, T1); the header "Decide (n) ›" opens the Temp room.
  Owed: the three buttons Keep in Main · Keep in Archive · Extend 7 days on each item, native (now only on the web row). Reads the data of the hold-expiry work (`library/src/hold.js`); never a second Temp store.
- **H3 · Recently played:** its first three rows, going down; the header "Recently Played ›" opens the whole list. No rails.
- **H5 · Up Next** stays, the same way (first three rows, header ›), between Now and Decide: nothing that worked is lost.
- **H4 · The New tab goes;** three tabs: Home · Library · Search. `Views/New.swift` removed; `RECENSE_TAB=new` opens Home.

## Web `/main` (slice 3, built 2026-11-25; was "not built")
- One column, light mode, the same room order. Requirement: "same layout, one column, light mode".
- **W1** `/main/` is the Library (`library/src/main.js` `libraryRooms`, `LIBRARY_ORDER`), the one front page, transformed;
  no new route, so the offline copy (`client/mainsw.js`, keyed by `?p=`) keeps working. proven: `test/routes.test.mjs` "UI-15".
- **W2** Order: `test/rooms.test.mjs` reads `Theme.swift` and fails when the web order differs. proven.
- **W3** Main and On this device open in place (`<details>`, remembered per device); the rest are links. Tools: Devices,
  Make a share link; Ask stays its one bar button. Exhibits rail only on `?exhibits=1` (the apps' place).
- **W4** Light only on the Library; folders and the viewer stay dark (owed). Logical CSS only (mirror). No motion added.
- untested here: the browser render and the RTL check (`test/ui.test.mjs` "Library"), because Chromium could not start
  in the build sandbox; run `cd library && npm test`.

## Outside services (offline gate)
- Library rows, Main, On this device, Archive list, Draft, Tools: read the device (catalog, homes). None at use.
- **Temp** reads `library/Hold` on the device (T1): none at use. Its "Decide on the web" row and **Shared** open the site
  (`galleryURL`): Cloudflare at the moment of use, by their names.
- "Main on the web" inside Main: Cloudflare, by its name; optional.
- Exit: none needed for the Library itself; the web places keep their documented Worker exit.

## Checks
- `cd shared/ShowsKit && swift test` (`LibraryLayoutTests`: order, Notes slot, Tools split, nothing lost; RTL render).
- Mac: `(cd strip && zsh build.sh)` + `recense selftest`.
- iOS: `zsh mobile/ios/build.sh <udid>`; screenshot Library on the device; UI audit and mirror check.

## Owed
- Mac places (Temp, Archive, Draft, Tools) need Mac screens; a Mac slice after Home.
- After the hold-expiry branch merges (ruling 2026-11-23): rebase, remove its `Browser.swift` sidebar "Temp Library"
  entry; the Library Temp row is the one door, on the Mac too (home-bar Library). Its App-menu item stays (menu route).
- **Device-first Temp decisions (offline gate: no web at the moment of use).** The list is device first now (T1); the
  decisions are not: Keep in Main, Keep in Archive and Extend 7 days must act on the device (move out of `library/Hold`,
  or stamp the extension) and reach the Worker only as catch-up. The actions belong to the hold-expiry work; this spec gives
  them a button on each Decide row and in the Temp room. Until then they need a connection.
- The R2 overlay code (`R2Tray`) is now unreachable; remove it in a later slice once the new door has been used.
