# FEAT-37 · Capture: keep moments of dialogue, study them, loop, export (one engine with FEAT-36)

Amends FEAT-36 (Bug tape): a bug is a capture tagged `bug`.

## Purpose
- Keep a moment of dialogue after it is said, to study it: words, prose, subtext, energy, tone, delivery.
- Dialogue = apps playing it and live talk in the room (microphone).
- Works inside Recense and outside it.

## Built `[x]`
- Broadcast extension gets `.audioApp` of any app; drops `.video` (`mobile/ios/Broadcast/SampleHandler.swift:88-89`) (checked).
- Host and extension talk through Keychain + Darwin notifications only; no App Group on the free team (`mobile/HostApp/iOS/Captions.swift`) (checked).
- Mac screen + system audio to .mov: `strip/app.swift:1733-1790` (checked).

- `ClipEdits` + `ClipRender` offline burn-in, S2 spike green on the Mac: `shared/clip/Sources/ClipKit/ClipRender.swift`, `ClipEdits.swift`; tests `shared/clip/Tests/ClipKitTests/RenderDrainTests.swift` (5 tests, 5 runs green) (checked 2026-11-18).
  Findings (checked): `.dataPlayedBack` never fires in offline rendering, `.dataConsumed` does; `AUAudioUnit.latency` reads 0; head not delayed, tail not cut at rates 0.5-2.0 with 1x and 3x loops.
  Not yet: iOS build of the package, P1 ClipWriter, P4 ClipPlayer.

- P1 writer + ring: `shared/clip/Sources/ClipKit/ClipWriter.swift` (ring bound, scale, fps drop, kill-survival, keep-then-continue; `swift test` 11/0 x5).
- P8 web slice: `library/src/client/audiofromvideo.js:300` (`extract`: MP4/MOV box reader, AAC + ALAC passthrough from plain, QuickTime v1 and fragmented files; v2 entries parsed, untested; no-sound → null); control **Save audio** on the upload sheet (`library/src/client/upload.js:57`), kept offline by `library/src/client/mainsw.js:18`; tests `library/test/audiofromvideo.test.mjs` (11), `ui.test.mjs` "FEAT-37 P8" (5 runs green), `offline.test.mjs` (Chromium) (checked 2026-11-28).
  Not yet: Mac strip drag-in and iOS Share → "Open with Recense" glue, `library/Captures/<stamp>/` placement and P3 words on the new file, WebCodecs re-encode of non-AAC sound, WebKit/Safari run, spike S7 on a real device recording.

## Planned `[ ]`
1. **P0 spikes** (kill criteria in the plan): S0 disk >= 4 GB; S1 Control Center + import; S2 offline render drain (Mac `swift test`);
   S3 extension-to-host transfer without App Group; S4 HEVC 720 px at 10, 15, 24 fps with SpeechAnalyzer, 10 min, peak <= 50 MB;
   S4b mic in the broadcast; S5 DRM; S6 one-broadcast premise (FEAT-36 P0). Untested = spike target, never the pick.
2. **P1 Writer + ring.** `shared/clip/ClipWriter.swift`: fragmented MP4 segments of 30 s; ring window a parameter
   (bug 2 min; study default 5 min); "keep that" saves pre-roll + after; a memory kill keeps every finished fragment.
   Audio is never stepped down; video steps down first.
3. **P2 One layout.** `library/Captures/<stamp>/{clip.mp4, lines.json, meta.json, edits.json}`, `device.json` only for bugs.
   `meta.json`: {version, createdAt, source: broadcast|import, tags[], mode: device|sync|share, hasMic, durationMs, lang}.
   Default mode: device for other apps' audio; sync for `bug` (FEAT-36 r8). Share is an explicit act per item with a copyright notice.
4. **P3 Words.** `lines.json` timed in clip time; broadcast: from Captions as shown; imports: offline transcription of the file.
5. **P4 Edit + study.** `ClipEdits` (versioned JSON): trims, A-B loops (count or infinite), rate 0.5-2.0 with pitch preserved.
   `ClipPlayer` (AVAudioEngine; video slaved through `Transport`, ShowsModel.swift:8; drift limit from FEAT-04).
   Study = FEAT-23 media note on the capture, line notes on its lines. No EQ, no Key shift (purpose: dialogue).
6. **P5 Burn-in export.** `ClipRender`: offline manual rendering to .m4a, partial then rename, `ExportJobs`/`ExportGate`.
   Drain rule: expected frames = ceil(sum(segment frames) / rate); loop until framesWritten >= expected AND player completion fired, then render the engine latency tail.
7. **P6 Inside Recense.** A moment is a reference: `recense://<key>?t=<s>` + range (FEAT-23); no second copy.
8. **P7 Fallback + future.** Control Center recording + import (stops while Listen runs, assumed). ScreenCaptureKit behind `#available(iOS 27)` (iOS 26 devices today).

9. **P8 Screen recording → audio file (uploaded conversion)** `[~]` web slice built (see Built) (owner, 2026-11-28: "spec screen recording to audio file", "uploaded conversion").
   - Input: any screen recording handed to Recense (Control Center .mp4/.mov, Mac screenshot-tool .mov, a capture's `clip.mp4`),
     arriving by Share → "Open with Recense" (FEAT-03), drag onto the Mac strip, or the Gallery upload.
   - Output: `library/Captures/<stamp>/audio.m4a` beside the P2 layout; `meta.json` `source: import`; video kept only if the owner keeps it.
   - **Amended 2026-11-28 (owner, paraphrased: it should simply work on the online and offline web mirror too):**
     one converter for every surface, `library/src/client/audiofromvideo.js`: a small hand-written MP4/MOV box reader that copies
     the audio track into an .m4a in the browser (no upload, no server, no third-party library). It runs in the Gallery web app online,
     offline from the cached PWA (`mainsw.js`, `keepoffline.js`, FEAT-33), and in the Mac and iOS apps through the bundled client,
     so all embodiments share one source. Entry point on the web: the existing upload sheet (`upload.js`) gains **Save audio** for a video file.
     Method: in-browser remux over AVFoundation-per-platform and over a Worker conversion · evidence: one locus (parity law), works with
     no network, no re-encode; the Worker route would need the network (offline gate). Non-AAC audio: WebCodecs `AudioEncoder` to AAC where
     the browser has it (assumed Safari 26+, untested), else a plain message.
     The AVFoundation line below is kept per Article 8 as the native fallback if the JS remux fails spike S7 on a device.
   - Method: AVFoundation audio-track passthrough (`AVAssetExportSession`, AppleM4A, no re-encode) over ffmpeg re-encode ·
     evidence: native on Mac, iPhone and iPad with no binary to ship (ffmpeg is Mac-only, `shared/mediadownload.swift:4`); passthrough keeps
     the AAC bytes unchanged (assumed; spike S7 proves it with `ffprobe` codec + sample count equal). Non-AAC audio falls back to an AAC re-encode.
   - Runs through `ExportJobs` (`shared/exportjobs.swift:55`, one at a time); partial file, then rename; nothing is lost if the app is killed.
   - Words: P3 offline transcription runs on the new audio, so the file opens with its transcript (FEAT-42).
   - Control: a **Save audio** button on the capture's sheet, plus the Share-sheet entry; also reachable by menu and voice ("save the audio").
   - No audio track: a plain message ("This recording has no sound"), no empty file.

## Invariants (a test can check)
- P8: the exported audio duration is within 50 ms of the source audio track; passthrough keeps codec and sample count; a recording with no audio track creates no file.
- Exported frame count within 1 render block of expected for rate in {0.5, 0.75, 1, 1.5, 2} and loops.
- A ring never exceeds its bound; every finished segment plays after a killed writer.
- `lines.json` times fall inside `durationMs`.
- `mode == device` files never appear in the sync set (the hub library, FEAT-18 H2).

## Planned code layout and tests
`shared/clip/{ClipWriter,ClipEdits,ClipPlayer,ClipRender}.swift`; `mobile/HostApp/iOS/Capture.swift` (glue);
tests: `shared/clip/Tests/render_drain`, `ring_bound`, `sync_mode` (names planned). SampleHandler/Listen/Captions: changed by FEAT-36 only.

## Home (required)
`home: shared/clip/`. Everything else is glue.

## Embodiments (required)
- Mac: n/a for capture (keeps `strip/app.swift:1733`); `ClipEdits`/`ClipRender` compiled by `strip/` later.
- iPhone: `[ ]`. iPad: `[ ]`. Web: n/a (no self-owned capture API).

## Debug-channel events (required)
`clip.start clip.segment clip.ring clip.keep clip.import clip.render clip.error` → `~/Recense/logs/clip.jsonl`.

## Device checks (required)
- iPhone and iPad through iPhone Mirroring, Wi-Fi off: capture Safari, a podcast app, a DRM app with Recense foreground then background; screenshot each; DRM silence reported.
- Say a line aloud (mic on), tap "keep that", clip contains the line with its words.
- Loop A-B, slow to 0.75, export .m4a; `ffprobe` duration matches; plays in airplane mode.
- Measurements: peak MB, CPU %, battery %/h (30 min), taps to start.

## Outside services (offline gate)
None at the moment of use. Setup: none. Other devices: the hub library (FEAT-18 H2) or AirDrop, catch-up only, self-hosted path first; Carry was abandoned 2026-11-19.

## Risks
Copyright of third-party audio (device-only default, share explicit); broadcast "No longer supported" from iOS 27 (`RPBroadcastExtension.h:120`);
Jetsam (50 MB, assumption); DRM silence; two work streams on SampleHandler.swift; mic permission friction.
Facts checked 2026-11-18: SCClipBufferingOutput max 15 s; ScreenCaptureKit on iOS is ios(27.0) only (iPhoneOS27.2.sdk headers).
