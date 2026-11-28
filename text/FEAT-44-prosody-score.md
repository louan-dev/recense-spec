# FEAT-44 · Prosody score: the voice written down, and a take measured against it

Anchored in: Map line 75 (prosody, one implementation), C3 (Cadence), C5 (keep/), C6 (en/fr/vi) · Provisional §5
Labels: **checked** = read in the code at the time of writing; **assumption** = not yet measured; **untested** = not yet run.

## Two meanings, both kept
- **The score (S):** the voice written down, as a composer writes a line: pitch in semitones, length, loudness,
  breaths, links. Most of it exists today as the prosogram.
- **The match (M):** a learner's take compared with that score, one dimension at a time.
- Terminology: "score" for the notation, "match" for the comparison. No single grade.

## Built `[x]` (checked)
- `library/src/client/prosody.js`: one line per word from letters and the measured voice: `height` (pitch: one
  scale per clip, 2/span with the span clamped 8–18 st, over a median reference, prosody.js:526-538), `weight`
  (loudness, normalised as Pataca & Costa, prosody.js:512-525), `gaps` (articulation), `nodes` (accented vowel),
  `links` (French liaison, enchaînement, elision), `breaths`. Vietnamese tones in `VI_TONE` (prosody.js:40), French
  phrase events in `FR_EVENT` (prosody.js:350). Exported as `Prosody.analyze` (prosody.js, last lines).
- `library/src/client/prosogram.js`: each syllable stylised as one tonal segment in semitones over the speaker's
  reference, staff at ±4 st (`STAFF = 4`, prosogram.js:26), level below 1.5 st (`GLISS = 1.5`, prosogram.js:27),
  salient intervals at |Δ| ≥ 3 st.
- `strip/prosody.swift`: runs both files in a hidden web view on the Mac; result cached as `<key>.prosody.json`
  (prosody.swift:59), schema `v == 5`, keyed to the transcript stamp; fields `semitone`, `reference`, `span`, `words`.
- The measure under it: `Features.measure` at 100 frames a second (db, onset, pitch by YIN, clarity, voiced),
  `shared/ShowsKit/Sources/ShowsKit/Cadence/Features.swift:117`; speech measured too (`Features.measureSpeech`,
  Features.swift:105), already on the device (SongLight.swift:45, BUG-24 P2).
- iPhone and iPad: the prosogram is not drawn yet (FEAT-20 row 8; BUG-24).

## Planned `[ ]`

### S · The score
- **S1 · Keep it, not only cache it.** `keep/<key>/prosody.json` beside the transcript: the same v5 shape, plus
  `measuredAt` and the transcript stamp. The cache stays a cache; the kept copy carries between devices (FEAT-09 log).
- **S2 · Export.** A line or a passage as MusicXML (open format; **assumption**: MuseScore opens it): one note per
  syllable at its rounded semitone, its length from the syllable's span, dynamics from `weight`, a breath mark per
  breath, a slur per link. Lyrics are the syllables. Nothing is quantised to a beat unless asked.

### M · The match
Input: the model line (an item's prosody) and a take: that line spoken into the mic.
The take goes through the same path: measure (speech), words (on-device recogniser), syllables (`Cadence.align`),
then `Prosody.analyze`, so both sides carry the same syllables, links and breaths, and the compare is one pure
function, `matchTake(model, take)`.
- **Heights for the match come from the raw semitone track, never from `height`.** `height` is scaled per clip
  (the model's clip is long, a take is one line) and pulled toward the spelled tone (prosody.js:624-628), so a perfect
  mimic would read as off. Both sides: semitones of the measured pitch, minus the median of that line's pitched frames (pitch > 0;
  `voiced` also counts consonants, Features.swift:48-50, so it is not used here).

Alignment: both texts fold with `core` (prosody.js:27); the words align by edit distance over the folded words, so one
word the recogniser drops or adds shifts nothing after it; then syllables pair by index inside each paired word.
A missing or extra word or syllable is counted as coverage, never guessed.

Dimensions, each 0–100, shown apart:

1. **Pitch shape** (every language). Per syllable $i$: model start and end heights $a_i, b_i$, in semitones over
   the median of the model line's pitched frames; the take's $a'_i, b'_i$ over the take line's own median. Each is the
   median of the first or last 3 pitched frames of the syllable (30 ms, so one octave error does not decide it:
   **assumption**). A syllable with no pitched frame at an end is left out of $S_{\text{pitch}}$ and counted in
   `coverage`.
   $$e_i = \tfrac12\left(|a'_i - a_i| + |b'_i - b_i|\right) \qquad
     S_{\text{pitch}} = 100\cdot\frac1N\sum_{i=1}^{N}\max\!\left(0,\;1-\frac{e_i}{4}\right)$$
   4 st is the staff's edge (`STAFF`). Reported beside the number, not in it: directions kept, the count of $i$ where
   $\operatorname{dir}(a'_i,b'_i) = \operatorname{dir}(a_i,b_i)$, with $\operatorname{dir}(a,b) = 0$ if $|b-a| < 1.5$
   (`GLISS`), else $\operatorname{sign}(b-a)$.
2. **Timing.** Each syllable's share of the line: $d_i = \dfrac{t^{e}_i - t^{s}_i}{\sum_j (t^{e}_j - t^{s}_j)}$.
   $$S_{\text{time}} = 100\left(1 - \tfrac12\sum_i |d'_i - d_i|\right)$$
   Breaths are reported beside it, not in it: breaths kept, the model breaths where the take leaves a gap at the same
   word boundary of at least $150\,\text{ms}\cdot T'/T$ ($T$, $T'$ the two lines' lengths, so I3 holds;
   150 ms is an **assumption**).
3. **Stress.** Peak loudness per syllable; Spearman's $\rho$ between model and take.
   $S_{\text{stress}} = 100\cdot\max(0, \rho)$. Absent when the line pairs fewer than 3 syllables or either side's
   loudness is constant ($\rho$ undefined).
4. **Tone** (Vietnamese syllables only). The six base tones; `sacK` and `nangK` (checked syllables) count as `sac`
   and `nang` (VI_TONE, prosody.js:40-48). The expected tone $\tau_i$ is the spelling's (`viSyllable`, `tone`). The
   heard tone $\hat\tau'_i$ is the `VI_TONE` contour nearest the take's syllable, by least squares at 5 even points,
   after the take is scaled as prosody.js scales pitch: semitones over the line's median times $2/\text{span}$, the
   span being that line's p5–p95 range clamped to 8–18 st (prosody.js:531), so −1…+1 matches VI_TONE's range.
   $$S_{\text{tone}} = 100\cdot\frac{\left|\{\,i : \hat\tau'_i = \tau_i\,\}\right|}{N_{\text{vi}}}$$
   Each miss is logged as a pair (hỏi heard as ngã, and so on): the confusable pairs of the plan
   (`docs/specs/unified-offline-first-and-redesign.md:499`).
5. **Links** (French only). Share of the model's liaisons and enchaînements the take carries through: voiced frames
   across the word boundary and no gap above 80 ms (**assumption**).

**No total.** One number would hide which skill to practise. The result names the lowest dimension first
("Practise next: timing") and lights the syllables that cost it most. One focus at a time.

### The control (every feature ships one)
- **Say It Back** in a line's long-press menu (iOS `Transcript.swift` `lineMenu`, beside Play, Share, Copy, Select
  Text), in the Mac prosogram's right-click menu, and by voice ("say it back"). It adds a menu item; it adds no input.
- While the line is spoken, the prosody track shows the model; after, the take is drawn over it, dashed, in the same track, and five
  short bars sit under the line. Tapping a bar lights its syllables.
- Reduce Motion: no sweep; the take appears whole.

### Where takes live
`keep/<key>/takes/<line-id>-<UTC stamp>.m4a` and `.match.json` beside it. A take is the user's own recording: it is data,
never a cache; delete goes through `Homes.remove` (restorable). Recorded by FEAT-37's engine (`shared/clip/`).
FEAT-37 P2's one layout (`library/Captures/<stamp>/`) stays the home of free captures; a recording bound to an item
lives under that item's `keep/<key>/` (the standing `keep/<contentKey>/` priority), as FEAT-23 A5.3's voice notes do.

## Phases (each ends with its check)
- **P0 · The compare, pure.** `library/src/client/prosodyscore.js`, `matchTake(model, take) → {pitch, time, stress,
  tone, link, coverage, worst, directions, breaths}`. Tests on fixtures (below). No UI.
- **P1 · Mac.** Say It Back on the strip's prosogram; mic take; `measureSpeech`; match; drawn over; saved.
- **P2 · iPhone and iPad.** Needs FEAT-20 row 8 (the prosogram on iOS). The measure is there:
  `Features.measureSpeech` already runs on the device (no separation for a mic take: **assumption** a quiet room is
  enough).
- **P3 · The score kept and exported** (S1, S2).
- **P4 · Over time.** Per line, the user's takes as small multiples; per tone pair, a count. The drill list comes from it.

## Invariants (a test can check each)
- I1 · Self-match: `matchTake(x, x)` is 100 on pitch, timing, stress (when present) and links. Tone compares the
  heard tone with the spelled one, so its self-match is 100 only on one fixture: a line of six syllables, one per
  base tone, built from the `VI_TONE` contours at a span of 8 st (simulated during review: 6 of 6 there; at 12 st
  sắc and ngã swap).
- I2 · Speaker-normalised: adding a constant $k$ semitones to the take's raw pitch track leaves $S_{\text{pitch}}$
  unchanged (each side is read over its own line's median).
- I3 · Tempo-normalised: multiplying every take time by $c > 0$ leaves $S_{\text{time}}$ unchanged.
- I4 · A missing syllable lowers `coverage` and is never filled in.
- I5 · `tone` exists only when the line has Vietnamese syllables; `link` only when it has French links.
- I6 · No network call in `match`, the measure or the recogniser.

## Code layout and tests
- `library/src/client/prosodyscore.js` (home), `library/test/prosodyscore.test.mjs` (I1–I5 on two fixtures: the
  generated song in `shared/ShowsKit/Tests/ShowsKitTests/Fixtures/songlight.json` (made by
  `library/test/songlight.test.mjs` from cadence.js: notes, not frames, so the test builds a frame track from its
  notes), and a Vietnamese line made in the test from the `VI_TONE` contours, so each tone's answer is known).
- Glue: `strip/prosody.swift` loads one more file into its web view; iOS reuses the same three files (FEAT-20 row 8).

## Home
`home: library/src/client/prosodyscore.js`. Everything else is glue: menus, the mic, drawing, saving.

## Embodiments
- Mac: P1. iPhone: P2. iPad: P2 (same build as iPhone).
- Web: `n/a` for takes (no mic path in the gallery today); the web can draw a saved match read-only later.

## Debug-channel events (`~/Recense/logs/prosody-score.jsonl`)
- `prosody-score.take` (key, line, seconds, device) · `prosody-score.match` (the five numbers, coverage, worst)
- `prosody-score.align-miss` (word, model syllables, take syllables)

## Device checks
- Mac, Wi-Fi off: a right-click on a line's prosogram › Say It Back, then the line spoken, shows the dashed take and five bars.
- iPhone through iPhone Mirroring, Wi-Fi off: a long-press on a line › Say It Back gives the same result; the take is in
  `keep/<key>/takes/`.

## Offline-first gate
No outside service at any step. Recogniser on the device (SpeechAnalyzer; Whisper on the Mac). Demucs is not needed
for a mic take. Fixtures and tone tables ship with the code.

## Open questions (technical; decided on evidence)
- The 150 ms breath gap and the 80 ms link gap: tuned on real takes before P1 ships.
- Sắc and ngã are close as contours (about 0.1 apart at the end, a break near τ 0.5), so a small scale error swaps
  them. Candidate second feature: the glottal break `VI_TONE` already carries (`glottal`, prosody.js:38). To be decided on
  measured takes before tone ships; until then a sắc/ngã miss is shown as a pair, never as a grade.
