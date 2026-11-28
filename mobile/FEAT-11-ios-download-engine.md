# FEAT-11 · Downloads on iPhone and iPad, no Mac in the loop


Paste a link on the iPhone or iPad; the file lands in `Recense/downloads/`
with its manifest entry. The Mac is never asked. Today iOS can only queue
a request for the Mac (`downloads/.queue/`, `shared/mediadownload.swift`).

## Facts (proven, with evidence)
- **yt-dlp needs neither ffmpeg nor a JS runtime to fetch** YouTube's
  separate streams (Mac, 2026-11-14, yt-dlp 2026.10.26, PATH without
  ffmpeg/deno/node): audio `140` m4a 9.8 MB and video `160` h264 4.1 MB,
  about 2 s each. Test video: Big Buck Bunny `aqz-KE-bpKQ` (Blender, CC BY).
- **AVFoundation joins them by passthrough** (no re-encode): composition
  with both tracks → `AVAssetExportSession` Passthrough → `.mp4`,
  0.46 s on the Mac; playable, `vide` + `soun`; frame times identical to
  the source (frame 301 at 9.966667 s in both).
- **AVFoundation reads YouTube's DASH files at twice their length**
  (1269.13 s for a 634.57 s film; both audio and video). The file's own
  `moov/mvhd` holds the true length (9746944 / 15360 = 634.57 s).
  Rule: every time range is clamped to the `mvhd` duration.
- **iOS forbids subprocesses** (PEP 730), so yt-dlp can never call
  ffmpeg there. Everything ffmpeg did moves to AVFoundation (table below).

## Assumptions (unproven until the device run passes)
- Embedded CPython 3.14 (BeeWare Python-Apple-support `3.14-b14`) imports
  yt-dlp and reaches YouTube over HTTPS on the iPhone (certifi bundled).
- AVFoundation on iOS behaves as on the Mac (same DASH doubling, same fix).
- yt-dlp's no-JS YouTube path keeps working. yt-dlp calls it deprecated
  ("some formats may be missing"); see P4.

## Embodiments (PARITY)
- Mac: unchanged (yt-dlp + ffmpeg, `shared/mediadownload.swift`).
- iPhone + iPad: this spec. Web: none (a browser cannot run yt-dlp).
- Shared logic goes in `shared/` so the Mac can later use the same
  format choice and join plan.

## Outside services (offline gate)
- **The media site itself** (YouTube etc.), at the moment of download.
  Unavoidable for a download; offline the request is kept in
  `downloads/.queue/` and runs on reconnect (`NWPathMonitor`, as on the
  Mac). Nothing blocks.
- **One-time, at build time, bundled in the app:**
  - BeeWare Python-Apple-support 3.14-b14, 37,299,470 bytes,
    sha256 `703ff822529f46edcbcd8b88096b2544f6990f3109ad38b4b4b61bb489a7c1ee`,
    github.com/beeware/Python-Apple-support (BSD-style; CPython PSF licence).
  - yt-dlp 2026.10.26 + certifi 2026.10.23 from PyPI (Unlicense; MPL 2.0).
- No Cloudflare, no Groq, no project-operated company in the path.

## What replaced ffmpeg
| yt-dlp + ffmpeg (Mac) | iOS replacement |
|---|---|
| merge `bv+ba` | P1 join: composition + passthrough |
| `-x --audio-format m4a` | pick an m4a format, remux by passthrough (DASH → plain m4a) |
| `--remux-video mp4` | passthrough export |
| subtitles | yt-dlp writes `.vtt` itself (no ffmpeg); untested |
| `--download-sections` | trim the composition's time range (P3) |
| ffprobe codecs | `AVAssetTrack.formatDescriptions` |
| embed thumbnail | `AVMetadataItem` artwork on export (P3) |
Codecs: H.264 + AAC only, the ones every iPhone and iPad decodes; VP9
and AV1 are not chosen (AV1 decode needs A17 Pro / M3 or later).

## Planned `[ ]`

### P1 · Engine (pure logic first, tests before code)
- `shared/downloadplan.swift`, no AVFoundation, no Python, testable with
  `swiftc` on the Mac:
  - `pickFormats(info:mode:maxHeight:)` → format ids from yt-dlp's
    info JSON (`formats[]`: `format_id`, `vcodec`, `acodec`, `ext`,
    `height`, `tbr`). Audio: best `ext == m4a` audio-only. Video: best
    `vcodec ^= avc1`, `height <= maxHeight`. A single muxed mp4 wins when
    it is as good (no join needed).
  - `mvhdDuration(_ data:)` → true length from the file head (v0 and v1 boxes).
  - `joinPlan(video:audio:)` → range = min of both `mvhd` durations.
- `mobile/HostApp/iOS/PyEngine.swift` (glue): starts CPython once on a
  background thread, runs `downloader.py` (resolve → JSON; download one
  format id to a path). One download at a time.
- `mobile/HostApp/iOS/Join.swift` (glue): composition + passthrough
  export, clamped by `joinPlan`. Writes into `Recense/downloads/`, then
  `Downloads.record` (sha256, `via: "yt-dlp-ios"`).

### P2 · The flow
- Library › Downloads › Paste link (button, menu and voice; no
  gesture-only path). Choose Audio / Audio + Video / Video (`DownloadMode`).
- Progress row; Cancel. Offline → queued, says so in one line.
- The existing "Ask the Mac" path stays as a fallback when the engine fails.
- Share Extension entry ("Download with Recense") comes from FEAT-03 P1;
  not required for P2.

### P3 · PullTube features
Quality cap (360–2160), trim by timecodes, subtitles, cover art + title.

### P4 · Keep it working for years
- yt-dlp breaks when YouTube changes, every few weeks. A bundled copy
  ages. Update path: the app fetches a newer yt-dlp wheel (pure Python)
  from PyPI, checks PyPI's published sha256, unpacks it into
  Application Support ahead of the bundled copy; bundled copy stays as
  the fallback. **Decision:** downloading code is refused by App
  Store review; acceptable for the project's own signed builds.
- JS challenges: if YouTube stops serving formats to the no-JS path,
  run yt-dlp's challenge solver (yt-dlp-ejs) in JavaScriptCore, which
  iOS ships, through a yt-dlp JS-runtime plugin. Untested; spike first.

## Risks
- **YouTube's Terms of Service forbid downloading** except where YouTube
  offers it. App Store review refuses apps that do it. This engine
  stays in the project's own dev-signed builds; never TestFlight or the App Store.
- App size: +19.8 MB download, +58.8 MB installed (Python stdlib minus
  its test suite, idlelib, tkinter, ensurepip, turtledemo; yt-dlp 24 MB).
- Free Personal Team signing still expires every 7 days (unchanged).

## Done checks
1. `swiftc` test of `downloadplan.swift`: format pick on a recorded
   info JSON (audio 140, video ≤1080 avc1), mvhd on the real DASH head
   (634.57 s, not 1269.13), join range = min of both.
2. iPhone and iPad: paste the CC BY test link, Audio → `.m4a` in
   `Recense/downloads/`, manifest sha256 matches `shasum -a 256`; plays
   in Recense's player for its true length.
3. Audio + Video → one `.mp4`, `vide` + `soun`, length within 0.1 s of
   `mvhd`; the picture and the sound in step (watch 10 s at 5:00).
4. Airplane mode → queued; reconnect → done, no tap needed.
5. iPhone Mirroring screenshot of the Downloads screen, UI audit.
6. Share sheet, iPhone and iPad: a link shared from Safari lands in `.queue/` and downloads;
   a .flac shared from Telegram lands in Music once (sharing it again adds nothing; a different
   file with the same name is numbered).

## Spike result · 2026-11-14 · iPhone 12 Pro Max, real device · PASS
- Rebuild: `zsh spike/ios-ytdlp/setup.zsh <scratch dir> <device UDID>`.
- CPython 3.14.10 (BeeWare) + yt-dlp 2026.10.26, embedded, run in the app process.
  subprocess is refused, as expected; ffmpeg is absent.
- Downloads without a JS runtime: format 140 (AAC m4a, 10.3 MB) in 2.39 s,
  format 134 (360p H.264, 18.3 MB) in 2.10 s.
- DASH duration trap: AVFoundation reports 1269 s, about twice the true 634.6 s
  in each file's own mvhd header. Fix proven: remux the audio to M4A by passthrough (0.13 s),
  then insert both tracks clamped to the mvhd duration.
- Join: passthrough export to MP4 in 2.80 s, 28.5 MB, tracks avc1 + aac,
  634.57 s. AVPlayer reached ready + playing (seeked to 60 s, at 64.66 s after 6 s).
- Not covered: the ffmpeg-only paths (merge `160+140`, mp3 extraction). The merge run
  stalled at "Downloading webpage" once. They are now behind `SPIKE_FFMPEG=1` with
  socket_timeout 20 s. Higher formats (VP9/AV1, above 1080p) were not tried.

## Amendment A1 · 2026-11-22 · one queue, Hold, updates, iPad (plan, not built)
Labels: **proven** (code or device run cited), **assumed**, **untested**.

### A1.1 · Entry: the one queue, no second one
- Rule (reuse before new code): reuse `Downloads.ask` / `put` / `queued` / `drain` / `kickDrain`
  in `shared/mediadownload.swift`. No iOS queue, no iOS manifest.
- Paste (Library) and Share sheet both call `Downloads.ask(url, mode:, from: <device>)`.
  The request is a JSON file in `downloads/.queue/` (proven: `put`, line 419).
- iOS runs the same `drain(.network)`; only the `.link` case changes engine:
  `fetch` on the Mac (yt-dlp + ffmpeg), the CPython engine on iOS (`#if os(iOS)`).
  `.audiobook` stays Mac-only: iOS skips that lane (`QueueLane.network` only).
- Double-run guard (new, small): the queue folder syncs, so the Mac and an iPhone
  could both see one request. A device claims a request by `rename` to
  `<id>.json.<device>` before running; a claim older than 30 min is free again.
  Assumed: rename is atomic on the local copy; a sync race across devices can
  still yield two copies, caught by `existing(link, mode)` (proven, line 317)
  and sha256 dedupe in the manifest. Untested across devices.
- Fallback "Ask the Mac" stays: if the iOS engine fails for good, the request
  is left unclaimed for the Mac rather than moved to `failed/`. Untested.

### A1.2 · Where the file lands: Hold, then Music
- Same rule as the Mac (2026-11-22, proven in code lines 245-316):
  `Downloads.record` then `settle(e, arriving: true)` → `library/Hold/Downloaded/`.
  A keep moves it to Music (audio) or keeps it (av/video), as on the Mac.
- `via: "yt-dlp-ios"` in the manifest entry; `holdLane` already maps it to
  `Downloaded` (proven: only `adopted` and PullTube differ).
- Keep Offline: files are written to the device's local copy first; sync is catch-up.

### A1.3 · Offline: the request waits, never lost
- Proven on the Mac (code): `drain` keeps a link queued on `isOffline`; the
  60 s timer, folder watcher and `NWPathMonitor` call `kickDrain` on reconnect.
- iOS reuses that code unchanged. Assumed: `NWPathMonitor` and a 60 s timer run
  while the app is in front; in the background iOS suspends the app.
  Plan: `BGProcessingTask` to drain on reconnect, and a drain at every app open.
  Untested.
- A request written on the plane is a file in `.queue/` before any network call
  (proven: `put` writes first). A half file stays `.part`, resumed by yt-dlp;
  `sweepStale` never removes one a queued request still names (proven, line 362).

### A1.4 · yt-dlp updates without an app rebuild
- Bundled yt-dlp in the app is the floor; a newer pure-Python wheel goes in
  `Application Support/ytdlp/<version>/`, put ahead on `sys.path`.
- Two routes, either one enough:
  1. The Mac (which already updates yt-dlp) drops the wheel plus its sha256
     into `downloads/.engine/`; sync carries it. No outside service on iOS.
  2. iOS fetches it from PyPI when online, checks PyPI's published sha256.
- Bad wheel (import fails or self-test fails) → falls back to the bundled copy,
  the wheel is set aside. Assumed; untested.
- Decision kept: App Store refuses downloaded code; the project's dev-signed builds only.

### A1.5 · The visible control
- Library › Downloads: a **Download** button (also in the menu and by voice),
  a paste field, Audio / Audio + Video / Video. One row per queued request
  with its state (waiting offline · downloading · in Hold) and Cancel.
- Share sheet: a Share Extension "Download with Recense" (new target; the
  existing iOS extension is a File Provider, not a share one). It only writes
  the request into the shared App Group `.queue/` and ends; the app drains it.
  Assumed: the extension can reach the app's container through the App Group.
- Before adding: Library has no other paste or Download trigger on iOS today
  (to confirm by screenshot); none may share its input.

### A1.5b · Scope add (2026-11-22: "pulltube, yt-dlp all to work, everywhere"): files too
- The same Share Extension carries FEAT-38 P3: one extension, two inputs.
  - A link → `Downloads.ask` → the one queue (A1.1).
  - A file (Telegram's Tidal bot .flac/.m4a, or Files) → straight into Music through
    `shared/intake.swift`'s path: `Homes.add`, dedupe by sha256, a name clash numbered. Not the link queue.
- iPhone and iPad both. Untested until built.

### A1.5c · Decisions and results (2026-11-22)
- The queue stays local on each device; a cross-device queue comes with the hub (FEAT-18 Slice 7).
  A failed request stays listed with its reason and Retry (`failed/<id>.reason.txt`, Mac and iOS).
- App Group spike: **failed to sign** (proven, 2026-11-22). Xcode has no account signed in ("No Accounts"),
  and the cached profile lacks the App Groups capability. Whether a free team can sign one: untested.
- Fallback built: document types (public.audio, FLAC, m4a) + `onOpenURL` → `Intake.takeOne` → Music.
- Gap: sharing a link from Safari needs the extension; issue recorded.

### A1.6 · iPad proof still owed
- The spike passed on iPhone 12 Pro Max only (2026-11-14). iPad: untested.
- Owed checks on iPad, same as Done checks 2-5: audio m4a, joined mp4,
  airplane mode → queued → reconnect → done, a screenshot of the Downloads screen.

### A1.7 · Outside services (offline gate)
- The media site (YouTube etc.): at the moment of download only; offline the
  request waits in `.queue/`.
- PyPI: optional, for a yt-dlp update; route 1 (from the Mac) needs none.
- GitHub (BeeWare tarball) and PyPI: once, at build time, pinned with sha256.
- iCloud Drive sync of `Recense/downloads/`: catch-up only, never blocks.
- No Cloudflare, no Groq.

### A1.8 · Build order once approved
1. P1 pure logic + tests (`shared/downloadplan.swift`), Mac `swiftc`.
2. Claim guard in `drain` + its test (needs the feat01-stream review first).
3. iOS engine glue + Library Download control; iPhone run.
4. Share Extension; then the iPad run.

## Amendment A2 · 2026-11-22 · Outbox: nothing stays on a device (snapshot-app §8 step 4)

Contract: `docs/specs/HOLD-CONTRACT.md`.
- Every file in this device's temp library (`library/Hold/`: finished downloads, files dropped into `downloads/` from
  Files or AirDrop, swept into `Hold/Arrived/`) is an outbox entry. It uploads on arrival to the Temp Library:
  `PUT /main/api/hold?device=iphone|ipad&name=<file name>`; the Worker writes `hold/<device>/<name>` (a taken name gets
  ` (2)`, ` (3)`…), reads it back and answers `{ ok, key, size, sha256 }`.
- Release rule (contract): 200 + `ok`, the same size, the same sha256. Only then is the device copy deleted.
  Anything else: the copy stays, the row says so, Retry. A failed file is not re-sent by the timer (no copy after copy).
- A file over one request (100 MB) goes in WebDAV chunks (`/main/nc-tmp/dav/uploads/owner/`) to the same
  `hold/<device>/<name>` key; its read-back is HEAD size + MD5 etag, or a full GET + SHA-256.
- The key is remembered before the release, so a pass cut off there reads back instead of sending twice.
- Offline, not signed in, or the Worker without `/main/api/hold` yet (404): the pass stops, every file stays, "Waiting to upload".
- Each device keeps its own ledger (`library/Hold/.outbox.json`); nothing about it is synced. `keep/` is skipped.
- Code: `shared/outbox.swift` (rules, ledger, `HoldOutbox` transport), `mobile/HostApp/iOS/DeviceOutbox.swift` (start at
  launch, every 60 s, on opening Downloads, Retry). Twin on the Mac: `sync/bin/downloads-hold.zsh` (`rclone moveto`
  to `hold/mac/<name>`, MD5-checked, same free-name rule).
- Control: Library › Downloads › Outbox. Each row: Waiting to upload / Uploading… / In Temp Library / Upload failed, with Retry.
  A request this device's engine could not run (A1.1, left for the Mac) shows the error and Retry, not "Waiting for a connection".
- Outside service: the project's Worker. Needed only to catch up; offline nothing is lost and nothing blocks.
- FEAT-42 seam (cross-spec contract): before a release the outbox asks `OutboxRelease.mayRelease`
  (a media file still being transcribed stays, unsent, "Waiting for its transcript") and sends `<name>.transcript.json`
  from `OutboxRelease.sidecar` beside the file's Temp Library name, read back by sha256; a sidecar mismatch keeps the file.
  `DeviceOutbox.release` is `.free` until that branch is on main; its wiring line is in `DeviceOutbox.swift`.
- Open: uploads run while the app is open (no background session yet); the Mac twin (rclone) has no transcript gate yet.
- Checks: `swiftc -O shared/outbox.swift mobile/ios/Tests/outbox/main.swift -o "$TMPDIR/outbox" && "$TMPDIR/outbox"` (ALL OK);
  live, outside the sandbox: `OUTBOX_LIVE=1 OUTBOX_ID=… OUTBOX_SECRET=…` (keychain `gallery-access`) runs the API upload
  (and with `OUTBOX_NEED_API=1` requires it) and a chunked upload with read-back, then deletes its test files.
  `zsh sync/bin/downloads-hold.zsh selftest` (OK).
