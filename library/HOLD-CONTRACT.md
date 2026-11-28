# Temp Library upload contract


Rule (2026-11-22, snapshot-app §8): nothing stays on a device. A file waits in the
Temp Library in Cloudflare until one of **Keep in Main**, **Keep in Archive** or
**Extend 7 Days** is picked. If no pick is made by expiry, it goes to the Main trash for 30 days, then is gone.

## Where
- Bucket: `gallery-tmp` (Worker binding `TMP`).
- Prefix: `hold/`. Nothing else in this bucket is the Temp Library.
  - `tmp/` stays the 24-hour share links (lifecycle `tmp/` 1 day). Never upload there.
- Key: `hold/<device>/<file name>`
  - `<device>`: `mac`, `iphone`, `ipad` (lowercase, one word).
  - `<file name>`: the original name, no folders; `/`, `\`, control characters and a leading `.` are not allowed.
  - A taken key is never overwritten: add ` (2)`, ` (3)`… before the extension.
- Files at the bucket root (and the WebDAV mount `/main/dav-tmp/`, which writes there) (the Mac Downloads job, before this contract) are adopted by the
  nightly sweep: moved to `hold/mac/<name>` with a fresh 7 days, read back before the root copy goes.

## Upload (the one way for a device)
`PUT /main/api/hold?device=<device>&name=<file name>` with the bytes as the body (Access-signed, same as every `/main/api`;
  a native client sends no `Origin` and sends `x-gallery: 1`, as the apps already do).
- The Worker writes `hold/<device>/<name>` (the free name above), then **reads the object back** and hashes it.
- Answer: `{ ok, key, size, sha256, expires }`.
- R2 custom metadata on the object:
  - `expires`: epoch ms; upload time + 7 days.
  - `sha256`: set when the sweep or Keep moves it (the upload answer carries the read-back hash).
  - `device`: as sent.
- The Mac's rclone job may keep writing with `rclone move` (it compares size and MD5 itself);
  objects with no `expires` get `uploaded + 7 days`.

## Read-back rule (the device's side)
A device releases (deletes) its copy only when **all** hold:
1. the answer is `200` with `ok: true`;
2. `size` equals the local size;
3. `sha256` equals the local file's sha256.
Anything else: keep the local copy and retry later (the outbox). Offline: keep it; nothing is lost.

## One expiry, in the sink
- One clock per file: the `expires` metadata. Devices keep no clock.
- **Extend 7 Days**: `expires = max(now, expires) + 7 days`.
- Nightly sweep (03:00, `library/src/hold.js` → `holdSweep`): every `hold/` object past `expires` is copied to
  `gallery-main` `trash/<YYYY-MM-DD>/hold/<device>/<name>@<ms>`, read back (sha256), then deleted from `gallery-tmp`.
  `gallery-main`'s `trash/` lifecycle deletes it at 30 days.
- **Any key containing `Nichole` (any case, %-encoded or full-width) is never expired, moved or deleted.**
- **No bucket-wide expire rule** on `gallery-tmp`: it would delete `hold/` with no trash. Only the `tmp/` 1-day rules.

## Keep (the verified route)
- `POST /main/api/hold/keep?key=<hold key>&to=main|archive`
  - Main: `gallery-main` `files/Downloads/<name>`; Archive: `gallery-archive` `archive/Downloads/<name>`.
  - A taken name is kept beside as `name (2).ext` (never overwritten). Copies, reads the target back, compares sha256 with the source;
    deletes the temp copy only on a match. On a mismatch the target it wrote is removed and the temp copy stays.
- `POST /main/api/hold/extend?key=<hold key>`
- `GET /main/hold`: the screen (web; iPhone/iPad sidebar "Temp Library"; Mac menu "Temp Library…").
- `GET /main/api/hold` lists `{ key, name, device, size, uploaded, expires }`, soonest expiry first.
