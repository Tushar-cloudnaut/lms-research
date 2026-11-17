# File Storage

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Goes deeper than the data-model note's `files`-table shape — this is the API,
> the content-addressed store, file areas, and serving.

## 1. Purpose — what LMS problem does this solve?

An LMS is full of files: assignment submissions, forum attachments, course
resources, user profile pictures, question images. It needs to store them
**efficiently** (the same 5 MB PDF uploaded to 200 courses shouldn't cost 1 GB),
**safely** (deleting one reference mustn't delete content others still use),
**access-controlled** (a student can't read another student's submission by
guessing a URL), **portably** (store on local disk now, S3 later), and in a way
that **backup/restore and context moves** can reason about.

Moodle's file subsystem solves all of that with one strong idea: **separate file
*metadata* from file *content*, and address content by its hash.** This note
traces the three layers that implement it.

## 2. The three layers

```mermaid
flowchart TD
    subgraph Meta["Metadata layer (SQL)"]
        API["file_storage (API, singleton)\nget_file_storage()"]
        SF["stored_file\n(one files row + content access)"]
        TBL["files table\n(6-tuple identity, contenthash)"]
    end
    subgraph Content["Content layer (pluggable)"]
        FSYS["file_system (abstract)"]
        FDIR["file_system_filedir (default)\ncontent-addressed blobs on disk"]
        ALT["alternative_file_system_class\n(e.g. S3)"]
    end
    subgraph Serve["Serving layer"]
        PF["pluginfile.php -> file_pluginfile()"]
        CB["{component}_pluginfile callback\n(per-component access check)"]
        SEND["send_stored_file / xsendfile"]
    end

    API --> SF --> TBL
    API --> FSYS
    FSYS --> FDIR
    FSYS -.->|config switch| ALT
    PF --> CB --> SEND --> FSYS
    SEND -.reads via.-> SF
```

## 3. Metadata layer — the `file_storage` API

`$fs = get_file_storage()` returns the singleton `file_storage`
(`lib/filestorage/file_storage.php`). It's the universal door into the subsystem;
code never touches the `files` table or disk directly.

### The 6-tuple identity + pathnamehash

Every file is identified by **`(contextid, component, filearea, itemid, filepath,
filename)`**. From these, `get_pathname_hash()` (verified) derives a SHA-1
`pathnamehash`:

```php
sha1("/$contextid/$component/$filearea/$itemid" . $filepath . $filename)
```

That hash is the practical lookup key (`get_file_by_hash()` → one indexed DB
lookup) — it exists to collapse the unwieldy 6-column index into one. So
`get_file($context, $component, $filearea, $itemid, $filepath, $filename)`
(verified) just hashes and looks up; `get_area_files(...)` lists a whole bucket.

### stored_file

A `stored_file` (`stored_file.php`) wraps one `files` row + content access. It's
a thin handle that **delegates all byte work to the file_system**:
`get_content()`, `copy_content_to()`, `readfile()`, `get_contenthash()`,
`get_filesize()`, metadata getters, and `delete()`. A crucial design rule
(verified in the docblocks): **file content is immutable** — to change a file you
create a new one and delete the old; you never write into the pool. `filename ===
'.'` marks a directory record.

### Storing a file

`create_file_from_string($filerecord, $content)` /
`create_file_from_pathname($filerecord, $path)` (verified) validate the record
hard (component, area, itemid, path format), push the bytes into the content
layer (`add_file_to_pool`, which fires a `before_file_created` hook), compute the
`pathnamehash`, and insert the `files` row — rolling back the blob if the DB
insert fails.

## 4. Content layer — content-addressed storage & dedup

The content backend is **pluggable**: `file_storage::setup_file_system()`
(verified) uses `$CFG->alternative_file_system_class` if set (the S3/remote
hook), else the default **`file_system_filedir`**. All of Moodle talks only to
the abstract `file_system` interface — never to disk — which is the whole
pluggability story.

### How content is stored (verified against the live filesystem)

- **contenthash** = SHA-1 of the bytes.
- Physical path is derived purely from that hash via **2-level sharding**:
  `filedir/<h0h1>/<h2h3>/<fullhash>`. Verified on the running site:

```
moodledata/filedir/
├── warning.txt
├── 0c/51/0c5190a24c3943966541401c883eacaa20ca20cb
├── 5f/8e/5f8e911d0da441e36f47c5c46f4393269211ca56
├── 75/c1/75c101cb8cb34ea573cd25ac38f8157b1de901b8
└── 8c/96/8c96a486d5801e0f4ab8c411f561f1c687e1f865
```

The two-level split stops any directory from holding too many entries. The bytes
are **not** in the DB; the path *is* the hash.

### Deduplication

When storing, `add_file_from_path/string` (verified) computes the hash and checks
whether that blob already exists with the same size. If so, it **reuses the
existing blob and writes no bytes** (`newfile=false`); it only copies-then-
atomically-renames when the content is new. Result: **one physical blob per
unique content, many `files` rows sharing the `contenthash`.** (New files are
written to a `.tmp` and the hash re-verified before `rename()` — an integrity
check — with a `jackpot/` collision guard.)

### Safe, reference-counted deletion

`stored_file::delete()` (verified) deletes only the **row** (converting any
aliases to copies first), then asks the file_system to remove the blob. But
`file_system::is_file_removable()` first checks `files` for *any* other row with
that `contenthash` — **if one exists, the blob is kept.** When removable, the
blob is **moved to `trashdir`, not deleted**; real disk reclamation happens later
via a cron/`empty_trash()`. This is why delete is safe under dedup and even
recoverable (`recover_file()` restores from trash).

## 5. File areas & the itemid concept

A **file area** is a named bucket of files owned by one `component` in one
`context` — e.g. `mod_forum/attachment`, `user/draft`,
`assignfeedback_editpdf/stamps` (the last one verified live). The `(contextid,
component, filearea)` triple scopes the bucket; **itemid** subdivides it (e.g.
all attachments of *one* forum post share that post's itemid).

Because every file is anchored to a **context**, the file subsystem plugs
directly into the context tree from the access-control note — which is also what
makes backup/restore and context deletion tractable (operate on a `(context,
component, filearea, itemid)` set).

**Draft areas** are the UX bridge: while a user fills in a form, uploads go to a
per-user `user/draft` area in the user's own context. On submit,
`file_save_draft_area_files()` (verified) diffs the draft against the target area
and moves files to the permanent `(context, component, filearea, itemid)` —
keeping unchanged files, deleting removed ones, enforcing `maxfiles`/`maxbytes`.

## 6. Serving layer — files with per-component access control

Files aren't served from a public directory (that would bypass permissions).
They go through **`pluginfile.php`** → `file_pluginfile($relativepath, …)`
(verified). A file URL encodes the 6-tuple:
`/pluginfile.php/{contextid}/{component}/{filearea}/{itemid}/{filepath}/{filename}`.

`file_pluginfile()` resolves the context, then **branches on `$component`**:
- Core subsystems (blog, grade, tag, user…) are handled inline, each doing its
  own capability/visibility checks before serving.
- For a plugin, it calls the convention-named callback
  **`{component}_pluginfile($course, $cm, $context, $filearea, $args, …)`**
  (e.g. `mod_forum_pluginfile`). **The callback must perform the authoritative
  per-file access check and then send the file**; if it returns, the dispatcher
  falls through to `send_file_not_found()`.

So the contract is: **core gates login + resolves context; the component's
`_pluginfile` callback enforces the fine-grained "can this user read *this*
file?" check.** This is the same convention-callback pattern from the
plugin-architecture note, applied to file access.

Bytes are sent by `send_stored_file()` → `readfile_accel()` (verified), which
prefers **X-Sendfile** (hand off to the web server, don't stream through PHP) when
the file_system supports it, and closes the session lock during long downloads.
**Token-based serving** (`tokenpluginfile.php`, `webservice/pluginfile.php`,
verified to exist) funnels the same machinery for the mobile app / web-service
clients that can't use cookies — the tie to the web-services note.

## Verified findings

- `get_file_storage()` returns the `file_storage` singleton; files are identified
  by a 6-tuple reduced to a SHA-1 `pathnamehash` lookup key. **[verified:
  `file_storage.php`]**
- `stored_file` is a thin metadata handle delegating byte work to the
  file_system; content is immutable (change = new file + delete). **[verified:
  `stored_file.php`]**
- Content backend is pluggable (`alternative_file_system_class`), default
  `file_system_filedir`; all code talks only to the abstract `file_system`.
  **[verified: `file_storage.php`, `file_system.php`]**
- Content is SHA-1-addressed, stored at `filedir/<h0h1>/<h2h3>/<hash>` —
  **confirmed on the live filesystem** (sharded dirs + `warning.txt`). Dedup:
  identical content → one blob, many rows. **[verified: `file_system_filedir.php`
  + live filedir]**
- Deletion is reference-counted (`is_file_removable` checks for other rows) and
  trash-based; disk reclaimed later by cron. **[verified]**
- File areas = `(context, component, filearea)` buckets subdivided by `itemid`,
  anchored to the context tree; drafts move to permanent via
  `file_save_draft_area_files()`. **[verified; live area
  `assignfeedback_editpdf/stamps`]**
- Serving goes through `pluginfile.php` → `file_pluginfile()` → the component's
  `_pluginfile` callback (per-component access check) → `send_stored_file`/
  X-Sendfile. Token serving for WS/mobile. **[verified: `pluginfile.php`,
  `filelib.php`]**

## Architectural observations & interpretations

- **Content-addressing is an elegant, high-leverage choice.** One decision buys
  dedup, integrity (path = hash, re-verified on write), cache-friendliness
  (immutable blobs → stable ETags, seen in `readfile_accel`), and a natural object
  key for remote backends. Worth copying almost verbatim. *(interpretation,
  strongly supported)*
- **The metadata/content split + reference counting** is what makes dedup safe —
  a clean separation of "what/where/who" (SQL) from "the bytes" (pool).
  *(interp.)*
- **Per-component `_pluginfile` access control is powerful but fragile**: a
  component that forgets a check in its callback is a security hole, and
  `file_pluginfile()` is a large monolithic switch mixing many subsystems' rules.
  Flexible, but correctness is distributed. *(interp./trade-off)*
- **Immutability + trash-based deletion** means edits churn blobs and space is
  reclaimed lazily — fine at Moodle's scale, a conscious trade-off. SHA-1 (not
  SHA-256) is dated but collision-guarded. *(interp./trade-off)*
- **X-Sendfile offload** is a solid performance pattern — let the web server
  stream bytes, keep PHP out of the hot path. *(interp.)*

## Open questions / not yet investigated

- A concrete `{component}_pluginfile` body (e.g. `mod_forum_pluginfile`) — the
  contract is verified from the dispatcher, the specific checks weren't read.
  *(open)*
- The repository subsystem (`repository/` plugins) — how files *get in* (upload,
  URL, cloud) and the reference/alias (`files_reference`) mechanism. *(open)*
- `tokenpluginfile.php` / `webservice/pluginfile.php` internals (token → file
  access). *(open)*
- The file-conversion API (previews, document conversion) beyond image previews.
  *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Adopt content-addressed storage.** Store metadata rows pointing at
   hash-named blobs (on disk or, better for us, S3/object storage keyed by hash).
   Use SHA-256. Get dedup + integrity + caching for free. This is the top takeaway.
2. **Keep the metadata/content split and reference-count deletions.** Never delete
   a blob while another row references its hash; defer physical cleanup to a
   background job (ties to our events/tasks lesson about deferred work).
3. **Make the storage backend an interface** (`FileSystem` with local + S3
   implementations) so the app never couples to disk — Moodle's pluggable
   `file_system` is exactly right; in TypeScript it's a typed interface.
4. **Anchor files to a context/owner + area + item**, not a public path, and route
   downloads through an authorizing endpoint that runs the same capability checks
   as the rest of the app. Keep the access check *centralized and typed* rather
   than Moodle's per-component callbacks, to avoid the "forgotten check" risk.
5. **Use a draft/staging area for uploads during form editing**, committing to the
   permanent location on submit — a clean UX pattern worth reusing.
6. **Offload byte streaming** to the web server / CDN (X-Sendfile / signed object
   URLs) rather than streaming through the app.
