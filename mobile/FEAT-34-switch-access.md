# FEAT-34 · Switch access: every Recense action from one or two switches, and devices on and off

Binding rule it serves: "A gesture only speeds an action up. The same action also has a visible control, a menu item and a voice command."

## Verdict first
- **Affirmed, with one objection:** a custom scanner is not built first.
  - Apple's Switch Control already scans whatever an app makes accessible, on iPhone, iPad and Mac, offline (Apple's documentation; **not tested here**).
  - The missing piece is upstream: **no list of Recense's actions exists, and no gesture has an accessible equivalent.**
- **Order:**
  1. P0: every action reachable by Apple's Switch Control.
  2. P1: one action catalogue, also exposed as Shortcuts actions.
  3. P2: a light in-app switch deck (spoken, en/fr/vi, headphone buttons).
  4. P3: devices on and off.
  - Each phase is useful alone.

## Premises checked against the code (main bfb4bab, 2026-11-18)
- **proven:** no `accessibilityAction`, `accessibilityCustomActions` or `NSAccessibilityCustomAction` anywhere.
  - So the rest-hold console (`RestHoldConsole`, `strip/app.swift:352-380`), edge swipes and finger-count gestures are unreachable by a switch unless a menu holds them too.
- **proven:** no action catalogue. Actions are scattered:
  - menus in `strip/app.swift`
  - `RecensePlaces` (`Places.swift:6`)
  - editor voice moves (`executeVoiceMove`, `editor/src/index.js:1157`)
  - editor key handlers
- **proven, reusable:**
  - App Intents: `DraftpadVoiceIntent.swift` (Add to Draft, Action button), `PairIntent.swift` (an `AppShortcutsProvider`).
  - Lock Screen and headphone commands: `MPRemoteCommandCenter` (`NativePlayer.swift`).
  - Pencil double-tap and squeeze: `editor/src/index.js`, `Draftpad.swift`.
  - Mac Shortcuts runner: `/usr/bin/shortcuts run` (`strip/app.swift:3843`).
  - Mac audio output switching (`kAudioHardwarePropertyDefaultOutputDevice`) and brightness: `strip/app.swift`.
  - The headphone route brain: `BridgeDecision.decide` (`shared/bosebridge.swift`, FEAT-15).
- **proven absent:** GameController, HomeKit, CoreBluetooth/IOBluetooth, a `recense://` URL scheme.
- **Fact (Apple platform):** an iOS app cannot switch the phone off, lock it, or toggle Wi-Fi or Bluetooth itself. Only the Shortcuts app can, through user-defined shortcuts (**assumed** from Apple's documentation; checked on the iPhone in P3).

## P0 · Apple's Switch Control reaches everything (audit + fixes; low cost; binding rule already)
- Every gesture-only action gets a menu item and an accessibility custom action on the view that owns the gesture.
  - Covers the rest-hold console, edge swipes, scrub, loop, the ink tools and the floating window.
- Every icon-only control gets a label in en, fr and vi.
- The Draft web view: the editor's controls carry ARIA roles and labels so Switch Control scans them.
- **Check:** with Apple Switch Control on (Settings › Accessibility › Switch Control, screen as the switch), on iPhone, iPad and Mac:
  - play, pause, loop a line
  - switch Follow-in language
  - add to Draft
  - open the floating window
  - With no touch except the switch. Recorded through iPhone Mirroring.

## P1 · One action catalogue
- **One file both runtimes read:** `shared/actions/actions.json`. Each action has:
  - `id`
  - its title in en, fr and vi
  - where it applies (place or view)
  - its voice phrases
  - whether it changes data (then it asks before acting, per the binding rule)
- **Swift reads it** (Codable) and **the editor and web read it** (import). No second list.
- **Each action then appears in:**
  - the menu
  - the voice moves
  - a Shortcuts action (one `AppIntent` per action group, in an `AppShortcutsProvider`)
  - so it also reaches Siri, the Action button, Back Tap and the Shortcuts menu of Apple's Switch Control
- **Test:** every `id` in the catalogue has a menu item, a voice phrase and an intent. No menu item is missing from the catalogue.

### P1 detail (2026-11-20; written after P0; labels: **proven** = read in code at the time of writing, **assumed** = not yet checked)
**Slices (each ships alone; stop after any):**
1. **S1 · the file and its guard.** `shared/actions/actions.json` + `sync/test/actions.test.mjs` (Node, no Xcode). Seed: only the actions that already exist (about 30; list built by grep of the 13 `NSMenuItem`s in `strip/app.swift`, the moves in `executeVoiceMove` `editor/src/gestures.js:230`, `RecensePlaces`). **Gate:** the test fails on a duplicate `id`, a missing en/fr/vi title, or a voice phrase claimed by two ids.
2. **S2 · editor reads it.** `executeVoiceMove` takes its phrases from the catalogue instead of inline strings (`gestures.js`); same moves, same handlers. **Gate:** every existing `editor` voice test still passes (`npm test`, 407 now) + one test per catalogue id with a voice phrase.
3. **S3 · Swift reads it.** `shared/actions/ActionCatalogue.swift` (Codable, bundled copy of the JSON); strip menus and iOS menus build their titles from it. **Gate:** a unit test that every menu item's `id` is in the catalogue and the reverse.
4. **S4 · Shortcuts.** One `AppIntent` per action group (playback, language, Draft, windows), added to the existing `AppShortcutsProvider` (`mobile/HostApp/iOS/PairIntent.swift`). Each intent calls the same function the menu calls (**no second path**). **Gate:** every id with `shortcut: true` has an intent (test by name); one real run on the iPhone from the Shortcuts app.
5. **S5 · the visible control.** An **Actions** list: menu item `Actions…` on every surface, searchable, filtered to the current view, each row = title in the user's language + its voice phrase. One input, one meaning: it opens from the menu and by voice ("actions"), never by a gesture alone. Serves the visible-control rule above (this is its menu route). Control file: `editor/src/radialmenu.js` (editor) and the strip menu in `strip/app.swift`. **FUNCTION ONLY: control owed** until S5 ships; S1-S4 name no control by themselves.

**Schema (one row):** `id` (`group.verb`, ASCII, never renamed) · `title{en,fr,vi}` · `where[]` (place/view ids) · `voice{en[],fr[],vi[]}` · `writes` (true = changes data → asks first) · `shortcut` (bool) · `since` (build). Unknown keys are rejected by the test (no silent drift).


**Offline-first gate:** outside services: none at the moment of use, none at setup. Shortcuts/App Intents are on-device. Bundled JSON, no fetch.

**Risks:**
- Voice phrase collisions across en/fr/vi (e.g. fr "lire" vs en "lead"): the S1 test catches exact duplicates; near-collisions are **untested** and go to the S2 gate.
- Renaming an `id` breaks saved user Shortcuts: ids are frozen once shipped; titles may change.
- Mac/iOS drift: both read one file; the test compares the file's hash with the bundled copies.

**Effort:** S1 low, S2 medium, S3 medium, S4 medium (device run), S5 medium. S2 and S4 receive an independent review (data-changing intents: `writes:true` must ask first). No slice is data-loss risk if `writes` is honoured: test asserts every `writes:true` id routes through the confirm path.

**Not in P1:** the switch deck (P2), device on/off (P3), new actions. P1 only names what exists.

## P2 · The switch deck (in the app, spoken, no system mode)
- **Why an in-app deck as well:**
  - Apple's mode takes over the whole device.
  - The in-app deck is on only inside Recense.
  - It speaks each choice in the chosen voice and language, offline (ReadAloud).
  - It can use the headphone buttons while listening.
- **One switch:** the deck steps through choices on its own; a press chooses. **Two switches:** one steps, one chooses.
- **At most 7 choices at a time:** the current view's catalogue actions, most-used first. One focus, a large ring, never colour alone.
- **Step time:** default 1.5 s; adjustable range 0.5–5 s. Nothing moves faster under Reduce Motion; the ring changes in place.
- **Switch sources:** a keyboard key or a foot pedal (it acts as a keyboard), Pencil squeeze, a tap anywhere on the screen, headphone play/pause and next.
  - Headphone buttons mean "switch" only while the deck is on. Turning it on is announced aloud and shown in the strip and floating window.
  - Turning it off returns them to playback at once.
- **Check:** with one key, open a recording, loop a line, switch to Vietnamese, add a note. Every step is heard. Mac + iPhone + iPad.

## P3 · Devices on and off
- **The Mac (Recense code, offline):**
  - display sleep
  - brightness (exists)
  - output device and the Bose route (exist)
  - headphones connect/disconnect (IOBluetooth: **untested** with the QC SC)
- **iPhone and iPad:** Recense runs the user's named shortcuts (Wi-Fi, Bluetooth, Low Power, Focus) through Shortcuts. The deck lists them by name. Recense never claims to do what only iOS can.
- **The hub and other Macs:** wake by Wake-on-LAN (Recense code, local network) once the hub machine exists (FEAT-18 H3); sleep through the hub's own endpoint.
- **Recense's own device roles:** pause or forget a paired device (SEC-02 "Forget <device>") as a deck action.
- **Lights (an Aqara light, Matter + HomeKit, is in use):** controlled through Apple's HomeKit framework, which reaches Matter accessories added to the Home app. It works on the local network with no Aqara account at the moment of use (**assumed**; checked on the iPhone in P3). Mac: through the same Home data on macOS (**untested**).

## Outside services
- **At the moment of use:** none. Switch Control, Shortcuts, App Intents, IOBluetooth and Wake-on-LAN are on the device or the local network.
- **Setup:** none.

## Not adopting (and why)
- **A scanner that replaces Apple's:** duplicates the system. The Recense deck is a light deck on the same catalogue.
- **Gestures as the only route to an action:** forbidden by the binding rule. P0 fixes what exists.

## Decisions (defaults hold until answered)
- **Which devices to switch (answered 2026-11-18):** Mac display, Mac audio and headphones, the iPhone/iPad shortcuts, and the Aqara light (Matter + HomeKit).
- **The deck's default step time:** 1.5 s.
