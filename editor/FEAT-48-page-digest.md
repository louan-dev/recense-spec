# FEAT-48 · Digest and synopsis: checklists, agenda, outline, phrases, offline


## What is asked
- (owner, paraphrased) A summary and list tool: outline enrichments, grouping by word or phrase, handwriting and typed text turned into paraphrased checklists, an agenda, outlines and a digest.
- (owner, 2026-11-28, verbatim) "global synopsis means universal synopsis per transcript": every transcript has its own synopsis, made automatically wherever the transcript appears, with a control to show or hide it.
- Offline at the moment of use; English, French and Vietnamese, mixed in one page.

## Method
Method: rule-based extractive digest (reusing `summarizeSectionOffline`, `editor/src/audio.js`) over a local generative model (llama.cpp 1-3B, or Apple Foundation Models) · evidence:
- The extractive summarizer already exists and is tested in en/fr/vi (`editor/test/p4-audio.test.mjs`); reuse adds no second summarizer (Treaty Article 5).
- Unsupervised extractive ranking is competitive on news summarization (TextRank, Mihalcea and Tarau 2004, DUC 2002); checklists and agendas are structural (verbs, times, weekdays), which rules read deterministically and testably.
- A generative model needs a 1-4 GB download per device, runs in no browser host of Draftpad, and paraphrases nondeterministically (no exact test). Apple Foundation Models covers Apple OS 26 devices only, not the web PWA.
- Upgrade path, kept open: the same `digestPage` shape can be filled by an on-device model later (FEAT-32 uses the Apple model); the rules stay as the fallback.

## Offline gate
No outside service. Handwriting text comes from the device's own recogniser (`shared/inkocr.swift`, kept on strokes as `ocr.t`).

## Behaviour (S1, built)
- `editor/src/digest.js`:
  - `paraphraseTask(line)`: a line is a task when it is a box (`- [ ]`), starts with a task lead (en "I need to", fr "il faut", vi "tôi cần"…) or an imperative verb from the list; the lead is dropped, the first letter raised, the end mark removed.
  - `agendaItem(line)`: a time (`14:00`, `2pm`, `9h30`, `8 giờ`) or a day (weekday, today/demain/ngày mai) makes an agenda line; sorted by time.
  - `phraseGroups(lines)`: words and two-word phrases on two or more lines, accent-folded, stopwords en/fr/vi removed; a phrase hides its own words.
  - `digestPage(text, { ink })`: digest (3 sentences), Checklist, Agenda, Outline (each heading with its one-sentence gist), Words and phrases, as one Markdown block.
  - `transcriptSynopsis(cues)`: `digestPage` over a transcript's cue text.
- Controls:
  - Draftpad menu › **Digest page** (`editor/src/index.js`, `rc-digest-btn`): inserts the page's digest, typed and read handwriting (`inkLayer.readInk`), after the caret's line; undo removes it.
  - Transcript pane › **Synopsis** (`editor/src/audio.js`, `rc-transcript-synopsis-toggle`): every transcript shown in the pane gets its synopsis above its cues, made on each update; the control shows or hides it.

## Gaps (twins that do not get it in S1)
- The web/app player transcript (`library/src/client/`) and the Mac Recense transcript window (`strip/recense.swift`) show no synopsis yet. Cure: one source; the client imports `editor/src/digest.js` through the build, never a copy. Filed in `docs/specs/PARITY.md` Gaps.

## Checks
- `node --test test/feat48-digest.test.mjs` in `editor/` (en/fr/vi tasks, agenda, phrases, digest, transcript synopsis show/hide).
- `npm test` and `npm run build` in `editor/`.
- Device: Mac, iPhone, iPad Draftpad after install (owed).
