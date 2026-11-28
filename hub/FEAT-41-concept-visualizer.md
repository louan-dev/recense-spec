# FEAT-41 · Visual Story: the transcript's words perform the relationships they speak, over the original audio

Builds on: UI-13 woven page (design canvas "Recense · The woven page"), FEAT-23 underlay, `shared/ShowsKit/Sources/ShowsKit/Views/Transcript.swift`
Labels: **proven** = seen in code or measured · **assumed** = reasoned, not checked · **untested** = needs the check named.
Words: **storyboard** = the file and the whole performance · **scene** = one stretch of it (was "card", renamed 2026-11-25) · **actor** = a transcript word cast in a scene · **device** = the film move a scene uses.

## Brief (2026-11-25)
A multimodal visualization of relationships in storytelling form is required: not a slideshow of images that restates meaning, but a creative application that brings cinematic technique to typography and static displays of text.

## Answers already given
- Narration = **the original audio track**. No synthetic voice (no AVSpeechSynthesizer, no Kokoro). (2026-11-22)
- Standard (2026-11-22): works on **Mac, iPhone and iPad**, for **every source** (downloads, Telegram/Tidal, played, shared files),
  **offline at the moment of use**, in **en, fr, vi**.
- Not a slideshow, and no images that repeat what was said. The type itself performs. (2026-11-25)
- The transcript is the base: the woven page stays as it is, and the story is a second view of the same recording. (2026-11-25)

## 1 · The idea
- A scene is **not** a picture of a sentence. It is **one relationship** between two or more concepts, performed by the **transcript's own words**.
- The actors are real words from the transcript, never new text. A word lifts off its line, performs, then **flies home to its exact place in the line**.
  The flight home is the link back to the source: provenance that is visible, with no separate "Return" mode needed.
- The **voice drives the performance**. Cadence already measures each sung or spoken beat: `Cadence.Voice { swell, lift, shiver, thin, soft }`
  (`shared/ShowsKit/Sources/ShowsKit/Cadence/Cadence.swift:79-84`, `voice(_:_:)` at `:84`). proven (the struct exists)
  - swell → font weight and scale (variable-font weight axis);
  - lift → baseline rise;
  - shiver → a small tremble in the glyphs;
  - thin → the width axis (condensed);
  - soft → opacity and blur.
  - Syllable timing comes from `Beat.syl` (`Cadence.swift:8`), so motion lands on syllables.
- **Still frames count too.** Each scene also has a **poster**: one frozen typographic layout of the relationship, like a film-title card.
  It shows when paused, when Reduce Motion is on, in print and export, and as the scene's thumbnail.
- **What is heard stays apart from what is added** (project authorship rule). Each layer is labelled and can be turned off on its own:
  - **from the voice** (measured, belongs to the speaker): the weight, lift, tremble and softness above;
  - **from the director** (inferred): which words relate, the kind, the device, the mood light;
  - **from the language**: the translation under the line, as on the woven page today.
  - Turning every layer off leaves the woven page exactly as it is. The original words and audio are not changed by any layer.

### Where this comes from (prior art: ideas, not code)
- Saul Bass, title sequences (*Vertigo*, 1958; *Anatomy of a Murder*, 1959): type and shape as actors. assumed (dates from memory)
- Robert Massin, *La Cantatrice chauve* (Gallimard, 1964): Ionesco's play set so the type shows who speaks, how loud and when voices overlap. A transcript performed in type, in French. assumed
- Sergei Eisenstein, intellectual montage (1929): two shots collide and make a third meaning. Here, two words collide and make the relationship. assumed
- Apollinaire, *Calligrammes* (1918), and concrete poetry: the layout carries the meaning. assumed
- Vietnamese Latin-script calligraphy (thư pháp chữ Quốc ngữ): diacritics treated as gesture, not noise. assumed
- Apple Music sing-along lyrics: syllable-timed, voice-swelled type. The nearest shipped practice, and close to what Cadence already lights. assumed

## 2 · The film grammar: each relationship kind has its device
Six kinds to start (the paste's 13 are folded into these). Each looks different by **shape and motion, not colour alone** (paste §4.3).
1. **Dissonance (tension, contrast):** split frame. The two words push to opposite edges; their weights fight in step with the voice. The gap shows the stakes.
2. **Cause / influence:** a drawn line. A stroke travels from cause to effect (`CAShapeLayer.strokeEnd`, or a SwiftUI `Path` trim). The effect word takes the cause's ink.
3. **Analogy / resonance (a callback):** match cut. Word A morphs into word B in the same spot (glyph outlines via `CTFontCreatePathForGlyph`, else a matched-geometry crossfade).
   This is how a phrase said 20 minutes earlier comes back.
4. **Transformation / emergence:** the letters scatter into particles and gather as the new term (SwiftUI `Canvas`, or `CAEmitterLayer`).
5. **Time / sequence:** a tracking shot. The words sit on a rail with depth (scale and blur by distance). It reuses the time ruler's idea (`Views/Scrubber.swift`).
6. **Part / whole:** a dolly-in. The whole word grows to fill the frame, and its parts appear inside its letters.

How sure a link is also shows **without colour**:
- **from the source** (said outright) = solid ink;
- **inferred** (the model or the fallback found it) = outline only;
- **disputed** (two passages disagree) = the word drawn split in two.
Accepting a scene never upgrades its status (paste §19).

Editor's rules (the director pass enforces them):
- never the same device twice in a row;
- each scene holds at least 1.2 s before its device starts, so the reader lands first (untested: tune on device);
- one focus per scene: two to four actors, never more (ADHD, low clutter).

## 3 · Multimodal layers (all on-device; every API checked in the macOS 27.2 SDK on 2026-11-25)
| Layer | What it adds | Apple tool | SDK check |
|---|---|---|---|
| Type performance | glyph-level motion, weight, baseline, blur | SwiftUI `TextRenderer` + `TextAttribute`, `KeyframeAnimator`, `PhaseAnimator` | proven (SwiftUICore.swiftinterface) |
| Glyph morph | word-to-word match cut | Core Text `CTFontCreatePathForGlyph` | proven |
| Light and mood | the stage's lighting, slow and calm | SwiftUI `MeshGradient`; Metal shaders through `.layerEffect` / `.distortionEffect` | proven |
| Particles | emergence and transformation | SwiftUI `Canvas`; `CAEmitterLayer` | proven |
| Props | a small sign for a concept, never a picture of it | SF Symbols with `.symbolEffect` | proven |
| Backdrop (optional) | a dim, abstract still behind the type | Image Playground `ImageCreator`; styles `animation`, `illustration`, `sketch` | proven (API); untested (output on this Mac) |
| Touch | a gentle tap on iPhone when a relationship lands | Core Haptics | assumed |
| Depth (later) | type in 3D on Mac and iPad | RealityKit `MeshResource.generateText` | proven (API); parked |
| Film export (later) | an `.m4v` with the original audio | `AVVideoCompositionCoreAnimationTool`; ClipKit (`shared/clip/Sources/ClipKit/ClipWriter.swift`) | proven (API and ClipKit exist) |
| Meaning | concepts, relationships, kinds | Foundation Models (`LanguageModelSession`, `DynamicGenerationSchema`); NaturalLanguage `NLContextualEmbedding`, `NLTagger` | proven (APIs); untested (`NLContextualEmbedding` for vi) |

Rejected: any cloud image or video model (it fails the offline gate at the moment of use, and most are subscriptions).
Image Playground has an `externalProvider` style (`ImagePlayground.swiftinterface:242`); it is **never allowed**, because it may leave the device. proven (the style exists); assumed (what it does).

## 4 · How it is made (the Mac directs at rest; every device performs)
**One rule: a frame is a pure function of (storyboard, time).** Cadence's playback time is the only clock (paste §15.2). Live play, scrubbing, the poster and the film export all call the same function, so they never drift apart.

### 4.1 The director (Mac, when idle and on power; reuses `shared/recensetext.swift`)
1. Segments: the transcript's lines, keyed by the stable line key (§6, G1).
2. Concepts per segment: Foundation Models, using the lenses pattern (`recensetext.swift:168` `lenses`, `:184` `cited`). One call per segment, ≤ ~2,500 tokens (4,096 context, `:20`). proven (limit), assumed (budget)
   - Casting rule: the model may cast **only words that occur in that segment**. The schema test checks every actor against the line's `words`. That makes "every visual links to its source" true by construction.
3. Relationships across segments: `NLContextualEmbedding` finds pairs of passages close in meaning (callbacks, even an hour apart). Then the model names the kind (§2), its status and one sentence of why, citing both passages.
4. Director pass: pick devices by the editor's rules (§2); fit each scene to its time span; write the poster layout.
5. Write `keep/<contentKey>/storyboard.json` (beside the existing `keep/<key>/tr/<lang>.json`), which syncs on the existing `keep/` path. A few KB per hour. assumed

### 4.2 The fallback (iPhone 12 Pro Max, A14, no on-device model; anything never directed)
- Discourse markers per language, kept in a plain JSON table (`shared/` data file):
  - dissonance: but · mais · nhưng
  - cause: because, so · parce que, donc · vì, nên
  - time: then, before · puis, avant · rồi, trước
- A content word repeated across distant lines (`NLTagger` lemmas) makes a resonance scene.
- Fewer scenes and plainer ones, but the same devices and the same renderer. The scene says who made it ("Mac" / "basic").
- vi lemmas are weaker in `NLTagger`; for vi, the fallback matches exact word forms. untested

### 4.3 Storyboard file (plain JSON; Swift `Codable` beside `Line` in `shared/`)
```
storyboard.json
  v, contentKey, made ("mac" | "basic"), transcriptRev (hash of all lines' text + times)
  scenes[]:
    id                 stable; survives a re-direct when its lines did not change
    lines[]            stable line keys (one, several in a row, or several apart)
    start, end         seconds in the ORIGINAL audio (never moved by visual timing, paste §16.3)
    lineRevs[]         hash of each cited line's text when directed (G2)
    kind               dissonance | cause | resonance | transform | time | partWhole
    status             source | inferred | disputed
    why                one sentence, in the passage's own language
    actors[]           { line, word (index in line.words), role ("a" | "b" | "link") }
    device             as §2, plus its parameters
    poster             { layout, keyMoment (s) }
    backdrop?          { file, style, prompt } (optional, Mac-made, §3)
```
Code-switching: `why` and every actor keep their own language (en/fr/vi in one scene is allowed).

## 5 · Where it shows, and every control
The base is the woven page (UI-13): the dark stage gradient per kind (`.k-video`, `.k-audio`, `.k-image` on the canvas); the Newsreader transcript with past, current and next lines; the current word lit; the translation under the current line; the Search pill.
- **Switch:** a two-part control under the title, **Transcript | Story**. Also More (•••) ▸ Story, and the voice command "show story". Mac: menu Recense ▸ View ▸ Story.
  - Inputs already on this surface (one input, one meaning): Back, Note, More, Captions, Full screen, the Search pill (hold to scrub, arrows move 15 s), tap a line to play from it. The switch shares none of them.
- **Story view (recommended: Q1):** the stage takes the media area above the transcript and grows to about 60% of the height. The transcript stays below, smaller, still lit.
  An actor leaving its line leaves a soft gap there, and the gap closes when the word flies home.
- **Tap an actor, or a scene's poster:** the audio seeks to that word; its line lights; playback starts only when play is pressed (paste §16.4 keeps "go to" apart from "play").
- **Scene strip:** the posters in a row on the time ruler. Tap one to go to it; VoiceOver reads "Dissonance: *softly* against *the music*, 0:42".
- **No story yet:** the stage shows **Make story** (whole recording, or the selected lines when some are selected) and the scope in words ("Whole recording" / "3 lines").
  Progress, in steps: Reading · Finding concepts · Finding links · Directing · Ready. Each scene shows as soon as it is made. Cancel never touches the audio or the transcript.
- **Already made:** the stored story opens; nothing is made twice (paste §15.3).
- **Reduce Motion:** posters only, swapped on the scene's start time, with a 200 ms cross-dissolve and no flight.
- **Mirror check:** the switch, the strip and every actor stay reachable in a mirrored layout.

## 6 · Groundwork this needs first (missing today)
- **G1 · A stable line key.** `Line.id` is an `Int` (`shared/transcript.swift:23-24`). It is an index, so one edit can renumber every line after it. proven (type); assumed (re-indexing on edit)
  - Required: a key that survives text edits and is the same on every device. Proposal (to be decided at build time): derive it from the line's start time in ms plus its speaker, written once into `tr/<lang>.json`; older transcripts derive the same key on read.
  - Twin: the JS transcript (`library/src/transcript.js`) must derive the same key. One vector test pins both (GENETIC-MAP §legacy-key notes, `docs/GENETIC-MAP.md:143-151`).
- **G2 · Edits mark scenes; they never redo them** (paste §17). When a cited line's hash ≠ `lineRevs`, that scene shows a hollow dot, "Changed since made". The control: **Update scene** (one) or **Update changed scenes** (all). The old version is kept.
  Edits are not made in the story: the existing transcript edit path stays the only one.
- **G3 · One clock.** The stage reads Cadence time; it never runs a timer of its own. A test plays 60 s and checks that the scene at time t matches the line lit at t, every 100 ms.
- **G4 · Diacritics stay whole.** Glyph motion splits by **grapheme cluster**, never by single glyph, so a stacked Vietnamese mark (ở, ấ, ữ) never comes apart from its letter.
  Fixture, from the design canvas: "Thở cùng nhau ở dấu ngân, rồi buông ra." untested
- **G6 · Web twin.** PARITY row "Transcript view + light" (`docs/specs/PARITY.md:11`) already has a separate JS copy. The storyboard is JSON, so the web can perform it later; file the gap in PARITY's Gaps column when S1 lands.
- **G7 · RAM spike on the 8 GB Mac (run before S2).** One 60 s clip, the director's model calls per segment, then 30 fps poster renders, measured with
  `/usr/bin/time -l` (max resident set) and Activity Monitor ▸ Memory Pressure. Pass: peak RSS < 2.5 GB and pressure stays green. Otherwise run one call at a time and render posters at 720p. untested

## 7 · Slices (each ships to Mac + iPhone + iPad alone)
- **S0 · Groundwork:** G1 key + vector test; G2 hashes; G5 sweep. No UI change; it ships with S1's control.
- **S1 · Stage + fallback:** the Transcript | Story switch; the renderer; devices 1–3 (dissonance, cause, resonance); the voice drive; actors fly home; posters; Reduce Motion. Works on the iPhone 12 with no model.
- **S2 · The Mac director:** Foundation Models + `NLContextualEmbedding`; `storyboard.json` syncs; G7 runs first.
- **S3 · Devices 4–6** (transform, time, part/whole); the scene strip; Update scene (G2's control).
- **S4 · Backdrop and touch:** Image Playground stills on the Mac at rest, dim and abstract, off by default (Q2); Core Haptics on iPhone (Q3).
- **S5 · Film export:** ClipKit `.m4v`, Mac first; iOS shares the Mac's file.
- **S6 · Web twin** (G6).

## Offline gate
- At the moment of use: **none**. The renderer, the fallback and the audio are local; the director's file is already on the device.
- At setup: none new (the Apple model and Image Playground ship with the OS, Mac only).
- Between devices: the existing `keep/` sync, catch-up only, self-hosted path; it never blocks viewing.
- Cloudflare / R2 / Groq: not touched. Image Playground `externalProvider`: forbidden (§3).

## Done checks
1. Fallback test: en, fr and vi fixture transcripts each give ≥1 scene, and every actor is a word of its cited line.
2. Schema test: a model reply parses into scenes; every actor index exists in `line.words`; `start`/`end` lie inside the cited lines' times.
3. One-clock test (G3): scene(t) and lit line(t) agree every 100 ms over 60 s.
4. Diacritics test (G4): the vi fixture renders with no mark split from its letter (poster snapshot compared by pixels).
5. Stability test (G1): edit one word in line 5 of 20; lines 6–20 keep their keys; only scenes citing line 5 show "Changed since made".
6. Export (S5): a 60 s clip gives an `.m4v` whose audio duration matches the source ± 1 frame (`AVAsset` duration).

## Device checks
- Mac (8 GB): G7 passes; the Story switch performs in time with the audio; tapping an actor seeks and lights its line.
- iPhone 12 Pro Max through iPhone Mirroring: with Wi-Fi off, a Mac-made story plays after sync; a never-synced item shows "basic" scenes; Reduce Motion shows posters only.
- iPad: same as iPhone; note whether Apple Intelligence is available (Settings ▸ Apple Intelligence & Siri).

## Concept questions (taste; recommended first)
Answered 2026-11-25: the choice was delegated, and (a) was chosen for all five. Build to these.
1. Where the story shows: **(a) stage above the transcript, transcript stays below and lit** · (b) full-screen theatre, transcript as subtitles.
2. Backdrop stills (Image Playground, Mac-made): **(a) off by default, one switch per story; type carries the story** · (b) on by default, dim and abstract.
3. iPhone touch: **(a) one gentle tap when a relationship lands, Settings switch, on** · (b) off by default.
4. Tuning: **(a) one Layers sheet (More ▸ Layers) with a switch each for Voice, Director and Language, plus one Calm ⇄ Cinematic dial, starting Calm** · (b) the dial only.
5. Film export: **(a) later (S5), the live stage first** · (b) needed in S1.

### Earlier questions (2026-11-22), kept for the record
- Q1 card look → answered 2026-11-25: type as actor, multimodal (§1–§3).
- Q2 pace → answered by the paste: a scene may span lines (§4.3 `lines[]`).
- Q3 where → now Q1 above.
- Q4 video export → now Q5 above.
- Q5 colour → the app's calm theme, one accent (the woven page's `.now` violet); light by `MeshGradient` per kind. Re-ask only on objection.
