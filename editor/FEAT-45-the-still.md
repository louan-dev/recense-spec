# FEAT-45 · The still: audio that holds a picture, on the woven page

commented over, a page written and then heard) · Status: [ ]
Anchored in: Map C5 (keep/ layouts), C6 (languages) · Provisional §5 (ContentKey)
Labels: **checked** = read in the code at writing time; **assumption** = not yet measured; **untested** = not yet run.

## Verdict
**A still is an audio item shown with its picture.** It is a way the woven page presents audio, not a new kind.
The library keeps its kinds (`Kind`, `shared/ShowsKit/Sources/ShowsKit/Model.swift:121`): reuse before new.
A song with a cover, an episode with a thumbnail, a photo with a voice over it and a page heard aloud are all
audio plus one picture. The page shows the picture still; the voice moves; the transcript follows the voice.

## Built `[x]` (checked)
- `Kind`: `audio, video, pdf, image, text, web, other`; `image` is a picture alone (Model.swift:121).
- The tile when there is no cover: `Artwork` draws the item's colours and name (`Views/Theme.swift:34`); the comment
  there names the cover as B1, not drawn yet.
- The cover read on the server: `library/src/art.js` `extractArt` (line 356) reads only the tag bytes from R2 with
  range reads; mp3 (ID3v2.2–2.4), flac, m4a/mp4, wav, aiff.
- Read-aloud of a page: `shared/draftpadlibrary.swift` (`willSpeakRange`). Narration to a file: FEAT-01, FEAT-35
  (`shared/voice/`).
- Audio with its transcript and the light: everywhere the transcript is (FEAT-42).

## Where a still's picture comes from (the four origins)
1. **Cover:** inside the m4a or mp3.
2. **Tile:** a saved episode's thumbnail, or its colours and name when it has none.
3. **Photo:** a picture taken and spoken over.
4. **Page:** written in Draft, then read aloud; the picture is the page.

## Planned `[ ]`
- **P1 · The cover on the device, offline.** Read the artwork with AVFoundation (`AVURLAsset`, common metadata,
  artwork key; native, no network). When a file holds several pictures, the front cover wins (ID3 APIC type 3), the
  rule `art.js` applies (art.js:50-52). **Assumption:** AVFoundation reports the APIC picture type; a two-picture
  mp3 fixture in the golden file settles it. Store the bytes as read, never re-encoded, as `keep/<key>/picture.<ext>`
  (`jpg`, `png`, `gif` or `webp`, the types `art.js` returns, art.js:28-44) with `picture.json`
  `{source: "cover", mime, bytes, sha256, from: <file name>}`. `Artwork` draws it when present (B1).
  P1 adds the fixtures (no art test exists yet): one m4a and one mp3 with one cover each, and a golden file of their
  sha256 written by a new `library/test/art.test.mjs`; `CoverTests` reads the same golden file.
- **P2 · The page shows a still.** On Now Playing and in the woven page, an audio item with a picture shows the
  picture above its transcript, held still, with a small "spoken over" mark when the origin is a photo or a page.
  Video keeps its moving frame; audio without a picture keeps its colours.
- **P3 · Photo, spoken over.** The control: **Photo with Voice** in the library's add menu (iPhone, iPad), and by
  voice ("photo with voice"). The camera opens; after the shot, recording starts at once and stops on the Done
  button. No stop phrase by voice: "keep that" already saves FEAT-37's capture ring (FEAT-37:29), and one phrase
  keeps one meaning. One item: `keep/<key>/picture.<ext>` + the audio + its transcript. Reuses the
  capture engine of FEAT-37 (no second recorder); a menu item, no new gesture.
- **P4 · Page, heard.** "Hear This Page" in Draft's menu renders the read-aloud to an audio file with the
  narration voice (FEAT-01/35, offline neural voice), and a picture of the page as `picture.png` (drawn by Recense, so text stays sharp). The page stays the
  source; the audio is a derived copy and says so. Draft ships to the Mac, iPhone and iPad together, so P4 does too.

## Invariants (a test can check each)
- I1 · A still is `Kind.audio` with `picture.json` present; no new `Kind` case.
- I2 · The device reader and `art.js` return byte-identical artwork for every fixture file (the golden sha256 file).
- I3 · An item with no picture draws exactly as today (`Artwork` tile).
- I4 · The picture's `source` is one of `cover | tile | photo | page`.
- I5 · Reading the cover touches no network.

## Code layout and tests
- `shared/ShowsKit/Sources/ShowsKit/Cover.swift` (the device reader), `Tests/ShowsKitTests/CoverTests.swift` (I1–I5),
  `library/test/art.test.mjs` (new in P1: writes and checks the golden sha256 file), fixtures shared by both
  (one tiny m4a and one mp3 with one cover each, and one mp3 with a back cover before its front cover).
- Glue: `Views/Theme.swift` `Artwork` (draws the picture), `Views/NowPlaying.swift` (the still above the transcript).

## Home
`home: shared/ShowsKit/Sources/ShowsKit/Cover.swift` on the devices; `library/src/art.js` stays the server's
locus. One genotype, two runtimes: the Map lists both, and I2 holds them together.

## Embodiments
- Mac: ShowsKit, P1, P2, P4 (Draft ships everywhere). iPhone: P1–P4. iPad: P1–P4.
- Web: the cover is built (`art.js`); the still layout on the gallery page is `[ ]`.

## Debug-channel events (`~/Recense/logs/still.jsonl`)
- `still.cover` (key, source, bytes, ms) · `still.cover-miss` (key, reason) · `still.pair` (key, origin)

## Device checks
- iPhone through iPhone Mirroring, Wi-Fi off: open an m4a with a cover; its cover shows above the transcript.
- iPad, Wi-Fi off: add menu › Photo with Voice, take a photo, speak, tap Done; it opens as one item with the picture
  and the transcript.

## Offline-first gate
No outside service. AVFoundation reads the file on the device. The server read (`art.js`) is the online path for the
gallery and stays optional.
