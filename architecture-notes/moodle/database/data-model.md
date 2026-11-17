# Database Schema & Data Model

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Consolidates the table-level findings scattered across the access-control,
> course-management, and events/tasks notes into one data-model reference.

## 1. Purpose — why look at the data model as a whole?

Each subsystem note so far verified a handful of tables. This note steps back to
answer: **what is the shape of Moodle's data as a whole, what are the recurring
modeling patterns, and how do the core tables connect?** For a team that will
design a new LMS, the data model is the most transferable artifact — it encodes
20 years of decisions about how to represent an LMS domain.

## 2. Scale and how the schema is defined

- **Verified scale:** core defines **254 tables** (`grep -c '<TABLE'
  lib/db/install.xml`). Including enabled plugins, the **live database has 494
  tables** (`information_schema` count on our running site). Each plugin ships its
  own `db/install.xml` (87 schema files across the codebase).
- **Schema is declarative and DB-agnostic.** Tables are defined in **XMLDB**
  (`db/install.xml` per component) and migrated by `db/upgrade.php`
  (`xmldb_*_upgrade`), as covered in the plugin-architecture note. Moodle supports
  PostgreSQL, MySQL/MariaDB, SQL Server, and Oracle from the *same* XMLDB
  definitions — the DML layer (`$DB`, from the request-lifecycle note) translates.
- **All tables share a prefix** (`m_` on our site, `$CFG->prefix`) applied by the
  driver, so application code uses unprefixed names (`$DB->get_record('user', …)`).
- **Conventions you'll see everywhere:** an integer surrogate `id` PK on every
  table; `timecreated`/`timemodified` timestamps (Unix epoch ints, not DB
  datetimes); soft-delete/visibility flags (`deleted`, `suspended`, `visible`);
  and `component`/`itemid` columns that tag a row with "which plugin owns this and
  which of its things does it belong to."

> **Note on foreign keys:** XMLDB declares `<KEY TYPE="foreign">` relationships,
> but Moodle historically does **not** enforce them at the database level — they
> document intent and create indexes, while referential integrity is enforced in
> PHP. This is a deliberate portability/performance choice (and a notable
> trade-off). *(interpretation, consistent with the DML abstraction goal)*

## 3. The recurring modeling patterns (the real lessons)

Across the 254 core tables, a few patterns repeat and explain most of the schema.
Recognizing them is more valuable than memorizing tables.

| Pattern | Where we saw it | What it is |
|---------|-----------------|-----------|
| **Materialized-path tree** | `context`, `course_categories` | `parent` + `depth` + `path` ("/1/3/42") encode a hierarchy so a subtree is one `LIKE` query and inheritance walks a string. |
| **Generic placement + type table** | `course_modules` → type table (`quiz`, `forum`) | a generic row links to the type registry (`modules`) and to a row in the type's own table (`instance`). Polymorphism without inheritance. |
| **Ordered-list-as-string** | `course_sections.sequence` | order stored as a CSV of ids, not a position column. |
| **EAV (entity-attribute-value)** | `course_format_options`, `config_plugins` | flexible per-entity settings as `(owner, name, value)` rows. |
| **Join/link tables** | `role_assignments`, `user_enrolments`, `groups_members` | many-to-many relationships as their own tables with metadata (timestamps, status). |
| **`component`/`itemid` tagging** | `files`, `groups_members`, `role_assignments` | rows tagged with the owning plugin + its internal id, so shared tables serve many plugins. |
| **Content-addressed store** | `files` (`contenthash`) | file *metadata* rows point at deduplicated content by hash (see §5). |

## 4. The core entity map

The tables we've verified across all notes connect into this core graph. Users
exist globally; courses live in a category tree; enrolment and roles both attach
users to courses (via different tables, for different reasons); activities hang
off courses; and almost everything anchors to a **context** for permissions.

```mermaid
erDiagram
    user ||--o{ user_enrolments : "enrolled via"
    enrol ||--o{ user_enrolments : "method instance"
    course ||--o{ enrol : "has enrolment methods"
    course_categories ||--o{ course_categories : "parent (tree)"
    course_categories ||--o{ course : contains
    course ||--o{ course_sections : "topics/weeks"
    course ||--o{ course_modules : "activities"
    modules ||--o{ course_modules : "activity TYPE"
    course ||--o{ groups : "has"
    groups ||--o{ groups_members : members
    user ||--o{ groups_members : "belongs to"

    context ||--o{ role_assignments : "scope of"
    role ||--o{ role_assignments : "grants"
    user ||--o{ role_assignments : "assigned to"
    role ||--o{ role_capabilities : "defines perms"
    context ||--o{ role_capabilities : "in scope"

    context ||--o{ files : "owns files"
    course ||--o{ grade_items : "gradebook"
    grade_items ||--o{ grade_grades : "per user"
    user ||--o{ grade_grades : "earns"

    user {
        int id PK
        string username
        string email
        int deleted "soft delete"
        int suspended
        string auth "auth plugin"
    }
    context {
        int id PK
        int contextlevel "10/40/50/70..."
        int instanceid
        string path "materialized path"
    }
    course {
        int id PK
        int category FK
        string format "course format plugin"
    }
    course_modules {
        int id PK
        int module FK "-> modules (type)"
        int instance "-> type table row"
    }
    files {
        int id PK
        string contenthash "dedup key"
        int contextid FK
        string component
        string filearea
    }
```

### The core entities (verified schemas)

- **`user`** — global accounts. Notable: `auth` (which auth plugin owns this
  user), `deleted`/`suspended`/`confirmed` flags (soft lifecycle), `mnethostid`
  (federation). Users are *not* scoped to a course; enrolment/roles connect them.
- **`context`** — the permission-scope tree (access-control note). The spine that
  roles, files, and cohorts anchor to.
- **`course` / `course_categories`** — the course domain (course-management note),
  with the category materialized-path tree.
- **`course_modules` / `modules`** — the two-table activity pattern
  (course-management note).
- **`groups` / `groups_members`** — intra-course grouping. `groups` belongs to a
  course; `groups_members` is the user↔group join (with `component`/`itemid`
  tagging so enrol/plugins can own memberships).
- **`role` / `role_assignments` / `role_capabilities`** — the RBAC model
  (access-control note).
- **`enrol` / `user_enrolments`** — course participation, separate from roles
  (access-control note).
- **`grade_items` / `grade_grades`** — the gradebook: a `grade_item` is one
  column (an activity's grade, a category total, or a manual item — note
  `itemtype`/`itemmodule`/`iteminstance` is the *same* generic-placement pattern
  as `course_modules`), and `grade_grades` is one user's value for one item.
- **`files`** — file metadata, content-addressed (§5).
- **`config` / `config_plugins`** — site and per-plugin settings (EAV); 586
  config rows on our fresh site.

## 5. File storage, at the data-model level

The `files` table is worth calling out because it encodes a **content-addressed
store** (a full file-storage note can go deeper later). Verified columns:
`contenthash, pathnamehash, contextid, component, filearea, itemid, filepath,
filename, filesize, mimetype, …`.

- The actual file *bytes* are **not** in the database. They live on disk under
  `moodledata/filedir/`, named by **`contenthash`** (a SHA-1 of the content).
- The `files` table holds only *metadata*. Two identical uploads produce two
  `files` rows but **one** stored blob (same `contenthash`) — automatic
  deduplication.
- A file is located in the system by `(contextid, component, filearea, itemid,
  filepath, filename)` — again the `component`/`itemid` tagging pattern, anchored
  to a **context**. So "the intro attachment of forum X in course Y" is addressed
  by its context + component + area, and `pathnamehash` is a hash of that path for
  fast lookup.

This ties the file system back to the context tree (access control) and the
plugin ownership model — one shared `files` table serves every component.

## 6. How a query actually runs (tie to earlier notes)

Application code never writes raw SQL strings against these tables directly for
CRUD; it goes through the **DML layer** `$DB` (request-lifecycle note):
`$DB->get_record('course', ['id' => $id], '*', MUST_EXIST)`. `$DB` is the
`pgsql_native_moodle_database` driver on our site; it applies the `m_` prefix,
parameterizes queries (SQL-injection safety by default), and abstracts
dialect differences so the same code runs on any supported RDBMS. Heavy read
paths (like rendering a course) don't hit these tables per-item — they go through
cached read models like **modinfo** (course-management note).

## Verified findings

- Core defines **254 tables** (`lib/db/install.xml`); the live site has **494**
  tables with plugins. **[verified: grep + live `information_schema`]**
- Schema is DB-agnostic XMLDB; the DML driver applies the `m_` prefix and
  translates dialects. **[verified: `install.xml` + request-lifecycle note]**
- Recurring patterns: materialized-path trees (`context`, `course_categories`),
  generic-placement + type table (`course_modules`, `grade_items`), EAV
  (`config_plugins`, `course_format_options`), join tables with metadata
  (`role_assignments`, `user_enrolments`, `groups_members`), `component`/`itemid`
  tagging, and content-addressing (`files`). **[verified across schemas]**
- `files` stores metadata only; bytes live on disk keyed by `contenthash` (SHA-1),
  giving automatic dedup; files are addressed by context+component+filearea+itemid.
  **[verified: `files` schema]**
- Users are global; enrolment (`user_enrolments`) and roles (`role_assignments`)
  independently connect users to courses/contexts. **[verified]**
- Gradebook: `grade_items` (one column, using the generic-placement pattern via
  `itemmodule`/`iteminstance`) × `grade_grades` (one user's value).
  **[verified: `grade_items`/`grade_grades` schema]**

## Architectural observations & interpretations

- **A small number of modeling patterns generate most of the schema.** This is
  the data-model equivalent of the core-plus-plugins spine: uniform patterns make
  400+ tables navigable. *(interpretation)*
- **FKs not enforced at the DB** trades integrity guarantees for cross-RDBMS
  portability and historical performance; integrity lives in PHP. A modern
  Postgres-only LMS would likely make the opposite choice. *(interp./trade-off)*
- **Unix-epoch integer timestamps** everywhere (not native datetime) is another
  portability-driven decision that pushes time-zone handling into the app layer.
  *(interp.)*
- **Content-addressed file storage is a genuinely elegant design** — dedup,
  integrity (hash = content), and cache-friendliness come for free. Worth copying
  almost verbatim. *(interp.)*
- **EAV for settings is flexible but untyped** — great for pluggable config,
  weaker for query/validation. Fine for settings, a smell if overused for domain
  data. *(interp./trade-off)*

## Open questions / not yet investigated

- The gradebook as a *subsystem* (aggregation, categories, calculated items) —
  only its two core tables are mapped here; it deserves its own note. *(open)*
- The file storage *API* (`file_storage`, `stored_file`, file areas, draft
  files) beyond the table shape — a candidate for the file-storage note. *(open)*
- How XMLDB migrations handle large-table schema changes online. *(open)*
- Indexing strategy (which columns are indexed and why) was not examined. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Standardize on a small set of modeling patterns and apply them uniformly.**
   Moodle's navigability at 400+ tables comes from repetition
   (trees, join-tables, generic-placement, tagging). Decide ours deliberately.
2. **Model hierarchy with a materialized path (or Postgres `ltree`/recursive
   CTEs).** Reused for both categories and permission contexts — a proven,
   query-friendly choice.
3. **Enforce referential integrity at the DB.** Since we'll target PostgreSQL, we
   can (and should) use real FKs, constraints, and proper `timestamptz` — fixing
   Moodle's portability-driven weaknesses rather than inheriting them.
4. **Adopt content-addressed file storage.** Store metadata rows pointing at
   hash-named blobs (on disk or object storage); get dedup and integrity for free.
5. **Use EAV only for genuinely open-ended settings**, not core domain data; keep
   domain entities strongly typed with real columns and constraints.
6. **Keep a single data-access layer** (the `$DB` idea) for parameterized queries
   and a consistent API — but in TypeScript back it with a typed query
   builder/ORM so the schema is reflected in types.
