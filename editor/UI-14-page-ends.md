# UI-14 · Draft page ends: no dead end, either hand; the Content Manager

Amends: UI-06 G1, G2, D3 (`ui-teardowns/UI-06-antinote-navigation/UI-06.md`). Rule: project interaction rules; mirror check.

## Verdict
**A horizontal swipe only ever moves between pages.**
**Past either end, the same end card appears. Nothing is made or lost by a swipe.**

## Terms
- **Page:** one section of `draftpad.md`, split by `<!-- page -->`. The file stays one endless document.
- **Newest end:** page 0, on the left. **Oldest end:** the last page, on the right (UI-06 Layout, unchanged).
- **End card:** a small card over the page, shown after a swipe past an end.
- **Empty page:** no text but its date line (UI-06 D3, `isWindowEmpty`).

## Facts this replaces (code before this spec)
- At page 0, swipe left→right made a new page (`pagemode.js:343-345`). At the last page, swipe right→left was a dead end (`:372`).
- Swipe right→left on an empty page deleted it (`:361`). One swipe meant move, make or delete, by page state.
- A Pencil stroke from the edge zone turned the page (`:793-797`); a finger from the same zone opens a wing.

## Rules (slice 1)
- **E1 · Move only.** Swipe left→right: one page newer. Swipe right→left: one page older. Trackpad, touch, mouse+Option, voice.
- **E2 · Both ends the same.** A swipe past either end, or "newer page" / "older page" at an end:
  - the page rubber-bands (0.25×) and settles back; no exit glide;
  - the `edge` haptic plays once (the seam), and the end card appears.
- **E3 · The end card** holds three buttons, in this order, the same at both ends:
  - **New page** (today's date; always at the newest end, so dates stay in order; the card says "at the front");
  - **Overview** (the Content Manager, C1; named Overview because the ··· menu's "Pages" already toggles page mode);
  - **Go to the other end** ("Go to oldest" at the newest end, "Go to newest" at the oldest end).
  - It closes on a swipe back, a tap outside, Escape, or any button. It never opens on its own.
- **E4 · Empty pages tidy themselves.** Leaving an empty page by a swipe removes it, when it is not the only page.
  - Only an empty page is removed: no text and no ink (a page whose strokes resolve to it is never empty;
    ink anchors by page, `resolveStrokeAnchor`). This guard also covers ··· › Delete page and voice.
  - An empty page at an end stays while it is open (it is the page just made).
- **E5 · One meaning at the edge.** A finger or a Pencil that starts in the edge zone (28 px; Pencil 42 px) belongs to the wing.
  It never turns the page (Pencil and finger work the same). Pencil turns pages with the bar's ‹ ›, the card, or voice.
- **E6 · Explicit making stays.** ＋, the ··· menu "New page" and voice "new page" still make a page (`newPage`), unchanged.
- **E7 · Every way in.** The end card is reachable by gesture, by the bar's ‹ › at an end (the buttons stay tappable there, only dimmed; a disabled button made this untrue until 2026-11-21), by voice ("newer page" at the front), and by Mac's step keys.

## Content Manager: the Overview (slice 2)
Model: Notability's Content Manager (reference recording). Clean-room: behaviour only.
- **C1 · Opens from:** the end card's Overview; the bar's ▦ button; ··· › Overview; voice "overview", "show pages", "aperçu", "tổng quan".
  iPad and Mac: a side panel on the side of the end it was opened from (else the end side of the layout). iPhone: a sheet.
- **C2 · Holds:** Search · "All pages ▾" filter (All pages / Slotted) with a count · ↶ ↷ · − + · numbered page thumbnails · Select · Expand · Close.
- **C3 · Thumbnails (11-20):** each page drawn small, its number under it, the current one outlined.
- **C4 · Each thumbnail's ··· :** Open, Promote to front, Slot…, Delete page. Select: many pages, then Delete.
  Delete refuses the only page and a page with ink, and says so (`deletePage`, `pagemode.js`).
- **C5 · Undo:** every add, delete and reorder is one editor change, so Undo (↶ in the panel and the bar, Edit › Undo, voice "undo") reverts it.
- **C6 · Reorder:** drag a thumbnail (same rule as UI-06 G4).
- **C7 · Search:** typed text, and ink where OCR text exists; hits counted, words bold.
- **C8 · Underlay feed (11-20):** in a media note or any page with a recording, the list shows what was written, word by word, each with its note time;
  tap a word: the media (or the page's recording) jumps to that moment (FEAT-23 note time; FEAT-08 P6 real-life time).
  Built: rows per passage (`timedEntries`, `contents.js`), media rows seek (`playMedia`); rows with only a real-life time
  jump the caret to the passage. **Owed:** seeking a Draft recording by real-life time (recordings keep no wall-clock start yet).

## Zoom (slice 3)
- **Z1 · Thumbnails:** pinch, or − / + in the panel: 1 to 5 columns.
- **Z2 · Page:** pinch, or the ··· menu's Larger / Smaller text: text grows and reflows in the column; never sideways scroll.
  `pinchFontSize` (`theme.js`): base × scale on 2 px steps, 12–36. Not while an ink tool is chosen; not when a finger began
  in the 28 px edge zone (the wings' two-edge inward swipe).
- **Z3 · Mac:** WebKit sends the trackpad pinch as gesture events; other browsers as ctrl+wheel (one 2 px step per 80 ms).
  The ··· menu's Larger / Smaller text do the same.

## Checks
- `npm test` in `editor/`: `test/ui14-page-ends.test.mjs` (E1–E5), `test/ui14-contents.test.mjs` (C1–C8, Z1, Z2),
  `test/p1-navigation.test.mjs` updated to E1–E4.
- Device: iPhone + iPad through iPhone Mirroring, swipe past both ends; Mac trackpad. `device:` owed until shot.

## L · The legal pad (requirement 2026-11-22, dictated)
Requirement: "summon → write at once; a fresh blank page always waiting at the TOP, new page starts writing at top; older below."
- L1 On open (the host's first text) and on summon (the app returns to the front: `visibilitychange` to visible, or the
  host calls `api.summon`), Draft shows page 1 (the front) with the caret on the empty line under its date.
- L2 If page 1 is already empty (blank or date only, `isWindowEmpty`), it is reused: never two blank pages.
  Otherwise one blank page is prepended by New page's own path (`openNewWindowOnLeft`: date line + `<!-- page -->`).
- L3 Typing there makes it a real page. The next blank page comes only on the next summon. A blank page left unused
  is removed by the E rule (leaving an empty page). No other page's bytes change; only their position moves down by one.
- L4 Never while a media note (`keep/<key>/note.md`) is open: that file is not touched (no blind overwrite).
- L5 Default ON. Switch: ··· › **Fresh page on top** (`aria-pressed`), voice "fresh page on / off", "page vierge",
  "trang trống (bật / tắt)". Per device (localStorage `recense.draftpad.freshPage`). Off = R1 (reopen on last page).
- Mirror check: a menu item and voice; no side-bound gesture.
- Out of scope (undecided): recently-edited ordering; date display redesign.
- Code: `freshPageOnTop` in `editor/src/pagemode.js`; `summon`/`setFreshPage` in `editor/src/index.js`; voice in
  `editor/src/gestures.js`. Test: `editor/test/ui14-legal-pad.test.mjs`. Device: owed (Mac, iPhone, iPad together).
