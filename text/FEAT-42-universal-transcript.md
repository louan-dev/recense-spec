# FEAT-42 · Universal transcript: every source, every device, at rest

## Rule
- Every item that arrives (download, Telegram/Tidal file, played file, AirDrop/share, Hold, any home) gets a transcript at rest.
- Fully offline. en/fr/vi code-switching, per line.
- No new file name. Transcripts: `keep/<key>/lines.json` (iOS), `<key>.v2.json` (Mac). Translation: `<key>.tr.<lang>.json`.

## Slices
- **S1 · Transcribe at rest on arrival.** Reuse `PlaybackEars` + `SpeechAhead` (`shared/speechcore.swift`); Mac keeps its path.
  `SpeechDetector` marks instrumental-only items (mark, no transcript). untested API.
  Blocked in part: Hold code is frozen (hub-hold transfer) until a decision is made.
- **S2 · One translation.** `RecenseText.translate` is the implementation.
  - Mac (`strip/recense.swift`, `OnDevice.translate`): macOS 26+ calls it; the view-hosted sessions remain only for macOS 15-25.
  - iOS (`Listen.swift`): live captions keep `.translationTask` (it can show the pack download sheet); at-rest translation calls `RecenseText.translate`.
- **S3 · Parity.** Table below; any `no` is fixed in this spec.

## Visible control
- Item row: `Transcript: ready / working / instrumental`.
- Item menu: `Transcribe now` (and the voice command of the same name), Mac, iPhone, iPad.

## Parity table (S3)
| Surface | Mac | iPhone | iPad | Web player |
|---|---|---|---|---|
| Played file | yes (proven earlier, FEAT-05) | untested | untested | yes, where `<key>.v2.json` is served |
| Download (PullTube/yt-dlp) | yes | untested | untested | — |
| Telegram/Tidal file | untested | untested | untested | — |
| AirDrop/share | untested | untested | untested | — |
| Hold / home | untested | blocked (Hold frozen) | blocked | — |

## Checks
- Mac build (`strip/build.sh` part before `# Install:`).
- S2: a macOS 26 run translates one fr line to en through `RecenseText.translate` with Wi-Fi off. untested.

## Amendment 2026-11-22 · S1 as built (the Hold freeze is lifted)
- **iOS (iPhone, iPad):** `AtRest` in `mobile/HostApp/iOS/Ears.swift`.
  - Sweeps every media file in the pool on launch and on each return to the app; each saved copy is queued as it lands.
  - One file at a time, `SpeechAhead` (offline, Listen's language or Automatic's en/fr/vi).
  - Stored in the existing iOS layout: `PlaybackEars.cache` (by origin path). Not `keep/<key>/lines.json`: that file is the Mac's,
    in the Worker's format, and carry brings it; writing it from the phone needs an encoder that does not exist yet (gap).
  - The playing file is left to `PlaybackEars` (same cache), unless Transcribe now asks for it.
- **Mac:** `MacAtRest` in `strip/musicshelf.swift`. State read from `keep/<key>.v2.json`; Transcribe now runs the player's `Episode` on the file.
  No sweep on arrival on the Mac in this slice (gap: the Mac's own arrival paths are unchanged).
- **Instrumental:** a file heard to the end with no words. `SpeechDetector` is **not** used: the mark reuses the hearing's own
  result, so no untested API. iOS keeps the mark in UserDefaults (`atRest.instrumental`); the Mac reads a complete, empty `.v2.json`.
- **Visible control (one shared locus):** `EpisodeFiles.transcriptStatus / canTranscribe / transcribe` (ShowsKit) through `HomeFiles`.
  - Row: `Transcript: ready / working / instrumental` (EntryRow, EpisodeRow), replacing the old "Transcribing…" text and quote icon there.
  - ··· menu and context menu: the state, then **Transcribe now** (media rows in a home).
  - Voice (iPhone, iPad): Siri / Shortcuts "Transcribe now in Recense" (`TranscribeNowIntent`). The Mac has no voice path yet (gap).
- **Release gate (nothing stays on a device):** `TranscriptRelease` in `shared/homefiles.swift`.
  - Covered: every media file under the pool's tops: library/ (the Temp Library library/Hold too), downloads/, shared files in inbox/.
  - The sweep hears what leaves first, first: Temp Library, downloads/, inbox/, then the rest.
  - `mayRelease(path)`: a media file is released only when ready or instrumental. The outbox (Temp Library build order 4,
    not built yet) must ask it before dropping the device copy, and upload `sidecar(path)` beside the file as
    `<name>.transcript.json` (`{v, status, lines}`). Until the outbox exists, nothing releases files, so nothing is lost.
  - Gap: iOS hears only while Recense is open (launch, each return, each arrival); no background task in S1.
- **S2 test:** `recense selftest transcript` (`strip/musicshelf.swift`, `transcriptSelftest`).
