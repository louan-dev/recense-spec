# Recense

Specifications are published in this repository. Recense is announced as a reading, writing and listening theatre for one person working across languages and devices; it is run offline first, and changes are synced when a connection is available.

Each part of the app is described here, together with the research behind its design. The folders are arranged by the parts of the app.

Reading is begun with the [preface](PREFACE.md). Where each part lives is shown in the [genetic map](GENETIC-MAP.md) and its two figures.

## [ui/](ui/)
The interface as the code draws it now, drawn by the code itself.

## [editor/](editor/)
Draft: writing, ink and pages.

- [FEAT-08 · Draft as one matter](editor/FEAT-08-draftpad-one-matter.md)
- [FEAT-13 · Show page file actions: "+" adds, ··· moves and removes, rows show a thumbnail](editor/FEAT-13-show-page-file-actions.md)
- [FEAT-26 · Paste as Text: any copied file becomes editable text](editor/FEAT-26-paste-as-text.md)
- [FEAT-45 · The still: audio that holds a picture, on the woven page](editor/FEAT-45-the-still.md)
- [UI-12 · The editor at a local path: offline by default, sync on a drip](editor/UI-12-offline-editor-local.md)
- [UI-14 · Draft page ends: no dead end, either hand; the Content Manager](editor/UI-14-page-ends.md)
- [UI-15 · Two rooms: Home is now and decide; Library is where things live](editor/UI-15-two-rooms.md)

## [text/](text/)
Transcripts, read-aloud, translation and prosody.

- [FEAT-01 · Clean text → chaptered audiobook](text/FEAT-01-clean-text-audiobook.md)
- [FEAT-05 · Transcript modes (Transcript · Learn · Follow) and the floating window as a mirror](text/FEAT-05-transcript-modes-floating-mirror.md)
- [FEAT-10 · Translate the transcript as it plays (English, Tiếng Việt, Français), on the device](text/FEAT-10-translate-as-it-plays.md)
- [FEAT-16 · The transcript is complete before the audio plays](text/FEAT-16-transcript-before-play.md)
- [FEAT-21 · One search: transcript words, notes and titles together](text/FEAT-21-one-search.md)
- [FEAT-23 · One note per media item, inside Draft](text/FEAT-23-media-notes.md)
- [FEAT-35 · Rhythm: texture, tempo sync and the drum track](text/FEAT-35-rhythm-and-drums.md)
- [FEAT-37 · Capture: keep moments of dialogue, study them, loop, export (one engine with FEAT-36)](text/FEAT-37-capture-clips.md)
- [FEAT-42 · Universal transcript: every source, every device, at rest](text/FEAT-42-universal-transcript.md)
- [FEAT-44 · Prosody score: the voice written down, and a take measured against it](text/FEAT-44-prosody-score.md)

## [library/](library/)
Downloads, storage and where files live.

- [FEAT-06 · Homes: the folder contract on every device](library/FEAT-06-homes-folder-contract.md)
- [FEAT-12 · Audio downloads land straight in Music](library/FEAT-12-downloads-straight-to-music.md)
- [FEAT-22 · Where notes, transcripts and the index live, how they catch up, and who sees them (Main and Guest)](library/FEAT-22-where-it-lives.md)
- [FEAT-24 · Screenshots and screen recordings follow the tmp move rule](library/FEAT-24-storage-sweep.md)
- [FEAT-25 · One Recense destination for screenshots, downloads and trash](library/FEAT-25-global-destination.md)
- [FEAT-29 · One lifecycle per item](library/FEAT-29-one-lifecycle.md)
- [FEAT-30 · Safari on iPhone and iPad tells Recense what plays, and when](library/FEAT-30-safari-bridge.md)
- [FEAT-33 · The web library works with no network: pin an item, open it in Safari offline, one explorer on every surface](library/FEAT-33-offline-web-library.md)
- [Temp Library upload contract](library/HOLD-CONTRACT.md)

## [sync/](sync/)
Carry between devices, pairing and catch-up.

- [FEAT-02 · P2P transport (Bluetooth + Wi-Fi, no network required)](sync/FEAT-02-p2p-transport.md)
- [FEAT-03 · Share: consolidated cross-device destination](sync/FEAT-03-share-destination.md)
- [FEAT-04 · Exact time sync for stored transcripts](sync/FEAT-04-exact-time-sync.md)
- [FEAT-09 · Carry between devices: pair once, then the same homes everywhere](sync/FEAT-09-carry-between-devices.md)
- [FEAT-31 · Big uploads resume where they stopped, on every device](sync/FEAT-31-resumable-parts.md)
- [FEAT-38 · Two-way intake: PullTube, Telegram and links land in Music from the Mac or the phone, and pull to refresh](sync/FEAT-38-two-way-intake.md)
- [FEAT-40 · Gallery file actions: folders on Main, files in a link, link → Main, PullTube](sync/FEAT-40-gallery-file-actions.md)
- [SEC-02 · Carry peer auth: a paired device proves its key, not its name](sync/SEC-02-carry-peer-auth.md)
- [SEC-03 · A self-owned password manager: KDBX 4 vault, carried like any file](sync/SEC-03-password-manager.md)

## [mobile/](mobile/)
iPhone and iPad.

- [FEAT-07 · Transcript search pill + the sound curve (haptic zoning of the time ruler and the sound controls)](mobile/FEAT-07-search-pill-haptic-ruler.md)
- [FEAT-11 · Downloads on iPhone and iPad, no Mac in the loop](mobile/FEAT-11-ios-download-engine.md)
- [FEAT-15 · Bose Bridge: one pair of QC SC, many sources](mobile/FEAT-15-bose-bridge.md)
- [FEAT-19 · Playback survives the Lock Screen and leaving the app, with a Lock Screen scrubber, everywhere](mobile/FEAT-19-play-on-lock.md)
- [FEAT-20 · The Mac's song pipeline and syllable light on iPhone and iPad, 1:1](mobile/FEAT-20-prosody-on-ios.md)
- [FEAT-34 · Switch access: every Recense action from one or two switches, and devices on and off](mobile/FEAT-34-switch-access.md)

## [hub/](hub/)
The hub, shell and visual tools.

- [FEAT-18 · The offline Recense hub: one address any browser opens, served by a self-owned Mac](hub/FEAT-18-offline-hub.md)
- [FEAT-26 · Local shell on iPhone and iPad (ios_system), a second mode of Library › Terminal](hub/FEAT-26-local-shell.md)
- [FEAT-32 · Recense a source: a page, a song or a video becomes one item that can be read, heard and translated, offline](hub/FEAT-32-recense-a-source.md)
- [FEAT-36 · Bug tape: the listening broadcast records its own screen and sound](hub/FEAT-36-bug-tape.md)
- [FEAT-41 · Visual Story: the transcript's words perform the relationships they speak, over the original audio](hub/FEAT-41-concept-visualizer.md)

## [research/](research/)
Research notes.

- [ICLOUD-WEB.md · optional unofficial iCloud web mirror · 2026-10-13](research/ICLOUD-WEB.md)
- [Haptics for reading and listening · evidence](research/haptics.md)
- [iCloud backend plan: technical report](research/icloud-backend-technical-report.md)
- [Ledger: use Apple's own client as the protocol](research/ledger-report.md)
- [Sync Matrix: Apple services, what leaves them, and how](research/sync-matrix.md)

## License
See [LICENSE](LICENSE).
