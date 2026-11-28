# FEAT-47 · Pair prompt: Allow on a device you already use


## Today
- The donor opens `/main/pair`, reads six digits, the joiner types them at `/pair` (`library/src/pair.js`).
- Two screens, one typed code.

## Wanted
- The joiner taps **Pair**. Every paired device with Gallery open shows a sheet:
  `<device type> wants to join · Allow / Don't Allow`.
- The joiner shows a two-digit number; the paired device taps the same number out of three (number matching), which pairs the joiner with no typing. A wrong pick ends the ask. The six-digit code stays as the fallback.

## Design
- `POST /pair/ask` (public, device host): stores `.pair/asks/<id>.json` {devtype, created, state:"waiting"},
  sets a short-lived `gask` cookie on the joiner, answers `{id}`. Expires in 5 min.
- Joiner page polls `GET /pair/ask/<id>` every 2 s (cookie must match). On `allowed`, the Worker sets the
  `gdev` pass exactly as `claim` does, and the page goes to `/main/`.
- Donor side (one script, `library/src/client/pairprompt.js`, on Main and `/main/pair`): poll `GET /main/api/pair/asks` (owner only) every 5 s while visible;
  a waiting ask raises the sheet. `POST /main/api/pair/asks/<id>` {allow|deny}.
- No new service, no database: R2 keys under `.pair/`, same as codes and devices.

## Offline gate
- Needs the network only at the moment two devices meet (allowed: reaching another device).
  Cloudflare Worker + R2 today; exit = the same routes on the self-hosted gallery path.

## Risks
- Anyone can raise an ask (public). Mitigation: Allow shows device type + approximate time; asks rate-limited
  per IP (5 per 10 min); deny is the default on close.
- A locked phone never sees the sheet (web page only). Later: the iOS app's local notification.

## Checks
1. `pair.test.mjs`: ask → allow → joiner poll gets the pass; deny → pass never set; expired ask → 410.
2. A non-owner cannot list or answer asks (401).
3. UI test: donor page shows the sheet within one poll of an ask.

## Control
- Joiner: **Pair** button on the code page ("Ask a device I use"). Donor: the Allow sheet in Main and `/main/pair`.
