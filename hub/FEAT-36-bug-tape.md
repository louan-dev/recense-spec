# FEAT-36 · Bug tape: the listening broadcast records its own screen and sound


## Problem
- Listening bugs on the iPhone cannot be recorded. Bug reports skew to iPadOS.
- Cause (assumed, check in P0): iOS runs **one system broadcast at a time**.
  Control Center's Screen Recording is itself a broadcast, so it cannot run while
  Recense's Listen broadcast (`mobile/ios/Broadcast/SampleHandler.swift`) runs.
- The iPad path (cable to the Mac) does not exist for the iPhone: no USB-C to Lightning cable.

## Decision
- Record inside the broadcast that already runs. It already receives `.video`,
  `.audioApp` and `.audioMic` buffers; today it drops video (`SampleHandler.swift:89`).
- Rejected: UxPlay (AirPlay mirroring to the Mac).
  - 45 Homebrew packages, about 2 GB, on a Mac with 4.7 GB free.
  - Needs the Mac awake on the same Wi-Fi at the moment of the bug (fails the offline gate).
  - Mirroring moves the audio route to the Mac: it changes the very bug it records.
  - FairPlay is handled by UxPlay, but it is a moving target Apple can change.
- Rejected: a second ReplayKit recorder in the app. Captures only the app's own
  window and audio, not the system audio Listen hears.

## Rules
1. A **Bug tape** switch on the Listen page (one visible control, also a voice phrase). Off by default.
2. While on, the extension keeps a rolling tape: the **last 2 minutes** of screen, app sound
   and caption lines, as segments of 30 s.
3. **Save tape** (button on the Listen page and the floating window) keeps the current ring
   as one bug folder; recording goes on.
4. Nothing lost: each segment is a fragmented MP4, so a memory kill keeps every finished fragment.
5. Memory: hardware HEVC, frames scaled to 720 px tall, 10 fps; audio AAC.
   The extension stays under its 50 MB limit with SpeechAnalyzer running (check in P0).
   If memory is tight, video steps down first (5 fps, 540 px); hearing is never dropped.
6. Disk: the ring is bounded (about 25 MB). A saved tape is about 25 MB.
7. A bug folder is a capture tagged `bug` (ruling r3): `library/Captures/<stamp>/` with the segments (P1: one
   `clip.mp4` from shared/clip ClipWriter), `lines.json` (the caption lines, from `Captions`), `meta.json`
   (`tags: ["bug"]`, `mode: "sync"`) and `device.json` (model, iOS, app build, audio route, engine, tape stats).
7b. Transfer without an App Group (free team): the extension sends the saved tape to the app over 127.0.0.1 while
   Listen keeps the app alive (`TapeInbox`); fallbacks if that fails: Photos add-only, then Keychain chunks.
8. The folder goes to the Mac through the **hub library** (FEAT-18 H2), which replaces Carry (2026-11-19: "Carry is abandoned"). Until H2 exists, the tape stays on the phone in Files › Recense › library › Captures.
9. On the Mac, the folder lands where the bug intake files it to a bug entry,
   ready to hand on.

## Outside services
- None at the moment of use. Recording and saving work offline; the hub library (FEAT-18 H2) catches up later and never blocks.

## Phases and checks
- **P0 spike** (iPhone through iPhone Mirroring):
  - Check: Control Center Screen Recording stops when Listen starts (proves the cause).
  - Check: extension writes 2 min of tape with SpeechAnalyzer on, no memory kill, captions still flow.
- **P1** rules 1–7 · Check: saved tape plays on the Mac with sound, lines.json times match the video.
- **P2** rules 8–9 · Check: a tape saved offline on the iPhone appears on the Mac after the hub library syncs it (waits on FEAT-18 H2).

## Files
- `mobile/ios/Broadcast/SampleHandler.swift` (writer, ring)
- `mobile/HostApp/iOS/Listen.swift`, `Captions.swift` (switch, Save tape, state)
- the hub library glue (FEAT-18 H2) for P2; no Carry code (abandoned 2026-11-19)
