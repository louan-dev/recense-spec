# FEAT-40 · Gallery file actions: folders on Main, files in a link, link → Main, PullTube

Linked specs: FEAT-38 (two-way intake, PullTube) · BUG-30 (trash names never clash) · FEAT-29 (kept links)

Labels: **checked** = seen in the code at writing time · **assumption** = not verified.

## Why
Main can rename, move and delete files, and make folders, but a folder cannot be renamed, moved or deleted
from the page. A share link can only be retitled; a single file in it cannot be renamed. A guest's upload
in a link cannot be kept in Main without downloading and uploading it again.

## Checked (what exists)
- Main files: `mainDelete` → `trashFile` (trash/<day>/<path>@<ms>), `mainRename`, `mainMove` → `moveFile`
  (carries art/, comments, annotations, key, invites), `mainNewFolder` (`library/src/main.js`).
- Folder order follows the `.folder-<id>` marker (`order/id/<id>.json`); a folder with no marker uses `order/<path>.json`.
- Link items live at `links/<id>/<NNN>` (+ `.art`); the manifest item carries `name` (shown over the file's own) and `comment`.
- Download already exists on both sides: the selection bar (`#dl`), the viewer's Download button and the editor menu entry.
- PullTube is macOS only; `Downloads.openInPulltube` (`shared/mediadownload.swift:552`) opens a link in it.

## Routes (all private to Main, under `/main/api/`, behind Access)
1. `POST /main/api/folder?action=rename` `{ path, name }` → `{ ok, path }`
2. `POST /main/api/folder?action=move` `{ path, to }` → `{ ok, path }` (`to` must exist; never into itself)
3. `DELETE /main/api/folder?path=<p>` → `{ ok, trashed: n }` — every file goes to the trash through `trashFile`,
   so nothing is hard-deleted; markers go to the trash too.
4. `POST /main/api/link?action=rename&id=ID` `{ item: "NNN", name }` → `{ ok, name }` (extension kept when left off).
6. `POST /main/api/copy` `{ paths: [files or folders], to }` → `{ ok, copied: [{ from, to }], failed }` (2026-11-22:
   Copy is the **only** place a copy is made; every other transfer is a MOVE).
5. `POST /main/api/link?action=toMain&id=ID` `{ items: ["NNN"], to: <Main folder>, mode: "move" | "copy" }`
   → `{ ok, saved: [{ item, path }], failed: [{ item, why }] }`.

## Rules (a test checks each)
1. **Nothing lost on folder rename/move:** every object under `files/<p>/` (markers included) arrives under the
   new prefix with the same size, with its art/, comment, annotations and key (each file goes through `moveFile`);
   the legacy `order/<path>.json` follows. Refused (409) when the target exists; nothing is moved then.
2. A folder rename or move stops at the first failure and reports it; files already moved stay moved and
   readable (no file is ever in neither place: copy, verify, then delete).
3. **Folder delete is a move to the trash,** one `trashFile` per file. The root cannot be deleted.
4. **Link → Main is a MOVE by default** (rule: transfers are moves unless stated). The link's item is
   removed only after the Main object is verified: same size, and same etag when the source etag is a single-part
   MD5 (no `-`). `mode: "copy"` keeps the item in the link. The item's comment and cover come along. A name clash
   in Main gets a numbered copy (`song 2.m4a`); nothing is overwritten.
6. **Copy** leaves the original untouched, never overwrites (a taken name gets `name 2`), carries cover and comment,
   and gives a copied folder fresh `.folder-` markers (its own order record, not a twin).
5. Link file rename changes only the manifest's `name`; the stored object is untouched.

## Controls (one visible button + one menu entry each; no gesture-only)
- Main, inside a folder, the ⋯ menu: **Rename Folder**, **Move Folder**, **Delete Folder** (Move reuses the Move sheet).
  Visible button: the ⋯ menu button itself is the visible control (no second copy in the header: one control per function).
- Link (viewed from Main): the viewer's info row gets **Save to Main** and **PullTube** beside Download; the
  home-bar item slide gets **Rename**, **Save to Main**; tapping the name renames (as on Main) — the slide entry is its menu twin.
- Main, Select mode: **Copy** beside Move in the foot (visible); ⋯ › **Copy Folder** for the folder shown.
- Main viewer: **PullTube** beside Download; the editor menu gets **PullTube**.
- **Export = the existing Download** (file or selected files). No second Export button: it would be a duplicate
  control. Open question: rename "Download" to "Export"?
- **PullTube:** in Recense's web view the host handler `recenseIntake` gets `{ kind: "pulltube", url }`
  (Mac: `openInPulltube`; iPhone/iPad: the FEAT-38 P3 queue). In a plain browser: the share sheet
  (`navigator.share`, which reaches Share to Recense once FEAT-38 P3 ships), else the link is copied.
  **Gap:** the host handler is not built (Swift glue, FEAT-38 work) — `FUNCTION ONLY` on the host side.

## Mirror check
All new controls sit in existing rows and menus that are built in DOM order; mirrored, each is still reachable.

## Outside services
R2 only (both buckets, already used). No new service.
