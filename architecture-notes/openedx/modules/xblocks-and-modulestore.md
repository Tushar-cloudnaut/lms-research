# Open edX — XBlocks & the Modulestore (the content model)

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX overview + request notes.
> Study method: source-first. The core **`xblock` SDK is a separate pip package**
> (not in this clone) — the XBlock concept is documented from how `xmodule/` *uses*
> it (field/scope declarations, entry points), and flagged where it isn't in-tree.

## 1. Purpose — the subsystem that most distinguishes Open edX

This is *the* defining difference from Moodle. In Moodle, course content lives in
the relational DB (the `course_modules` two-table pattern + each activity's table).
In Open edX, **course content is a tree of XBlocks stored in MongoDB** (the
*modulestore*), versioned, with **draft and published branches** — while per-user
state lives in MySQL. Understanding this split is understanding Open edX's content
engine.

Two big ideas:
1. **XBlock** — the pluggable content component (a problem, a video, even the whole
   course are XBlocks), whose state is partitioned by **scope** into *where it's
   stored*.
2. **The modulestore** — a custom, versioned, document-oriented store for the
   XBlock tree, with the clever **"split Mongo"** model.

## 2. XBlocks — the content component model

**Everything in a course is an XBlock.** The whole `course`, each `chapter`
(section), `sequential` (subsection), `vertical` (unit), and every leaf
(`problem`, `video`, `html`) is an XBlock. Verified: `setup.py` registers them as
setuptools entry points under the **`xblock.v1`** group, mapping a type string to a
class — e.g. `course → CourseBlock`, `sequential → SequenceBlock`,
`vertical → VerticalBlock`, `problem → ProblemBlock` (`capa_block.py`),
`html → HtmlBlock`, `video → VideoBlock`. 24 block types ship in `xmodule/`.

This is the direct analog of Moodle's activity-module plugin types — but here
*containers and leaves are the same abstraction* (an XBlock), composed into a tree,
and registered via Python entry points (the same mechanism as the Django plugins
from the request note), not a filesystem convention.

### Field scopes = where state is stored (the crucial idea)

An XBlock declares class-level **fields**, each with a `scope`. The scope decides
*where the value is persisted* (verified across `html_block.py`, `capa_block.py`,
`seq_block.py`):

| Scope | Example fields | Stored in |
|-------|----------------|-----------|
| `Scope.content` | a problem's XML (`data`), HTML body | **MongoDB** — the shared *definition* document |
| `Scope.settings` | `display_name`, `max_attempts`, `due`, `weight` | **MongoDB** — the per-course *structure* document |
| `Scope.user_state` | `attempts`, `student_answers`, `score`, `done`, `position` | **MySQL** — `courseware_studentmodule` (per user) |

So **a single `problem` XBlock is physically split across two databases**: its
authored content/settings in Mongo, and each learner's answers/score in MySQL.
This is the content model's defining structural fact.

### The runtime

An XBlock can't resolve its children, field values, or services alone — it needs a
**runtime**. In split-mongo that's `CachingDescriptorSystem`
(`xmodule/modulestore/split_mongo/caching_descriptor_system.py`): it loads a
block's JSON from the cached structure, resolves the class via the `xblock.v1`
entry point (`load_block_type`), and instantiates it. XBlocks declare the services
they need with decorators (`@XBlock.needs("mako")`, `@XBlock.wants("completion")`).
*(The runtime base/field machinery is in the external `xblock` package — verified
via usage, not read in-tree.)*

### The course as a tree + opaque keys

The canonical hierarchy:

```
course
└── chapter   (section)
    └── sequential  (subsection)
        └── vertical  (unit)
            └── components: problem / video / html / ...
```

Identity uses the external **opaque-keys** library: a `CourseKey` identifies a
course, a `UsageKey` (`BlockUsageLocator`) identifies one block *usage* within a
course, and a `DefinitionLocator` identifies shared content. Containers set
`has_children = True`; children are stored inside the structure as
`(block_type, block_id)` pairs. *(Legacy name: this was "XModule"; the dir is still
`xmodule/`, classes still mix in `XModuleMixin`, and Teak is mid-extraction to an
external `xblocks_contrib` package — residual migration complexity.)*

## 3. The modulestore — content storage in MongoDB

```mermaid
flowchart TD
    CMS["Studio (cms) authoring"] -->|writes draft/published| MMS
    LMS["LMS courseware"] -->|reads published| MMS
    MMS["MixedModuleStore (facade)\nroutes CourseKey -> backend"]
    MMS --> SPLIT["split_mongo (modern, versioned)"]
    MMS --> OLD["mongo (legacy Draft store)"]
    SPLIT --> AV[("active_versions\nbranch -> structure id")]
    SPLIT --> ST[("structures (immutable, versioned)\ntree + settings + children + edit_info")]
    SPLIT --> DEF[("definitions (versioned, shareable)\ncontent payload")]
    USER[("MySQL: courseware_studentmodule\nper-user Scope.user_state")]
    LMS --> USER
    ASSET[("contentstore (MongoDB/GridFS)\ncourse static files")]
    CMS --> ASSET
```

- **Facade:** `MixedModuleStore` (`xmodule/modulestore/mixed.py`) routes each
  `CourseKey` to the right backend and scrubs version/branch info off returned keys
  by default. *(verified)*
- **Two backends:** `split_mongo/` (the modern "Split Mongo" versioned store) and
  `mongo/` (the legacy "Old Mongo" Draft store). *(split verified in depth; legacy
  internals not read — flagged)*
- **Reading content** (`split.py`): `get_course()`, `get_item(usage_key)`,
  `get_items()`. Critically, the modulestore returns **live XBlock instances** (the
  runtime builds them from stored JSON field data via `_load_items` →
  `runtime.load_item`), not raw documents. *(verified)*
- **Static assets** (images/uploads) live in a *separate* store — the
  `contentstore` (MongoDB/GridFS) — not the modulestore. *(verified via imports)*

## 4. The split-Mongo versioning model (the clever part)

The name "split" = **content is split across three MongoDB collections** (verified
in `mongo_connection.py` and the authoritative `split.py` header docstring):

| Collection | Holds | Mutability |
|------------|-------|------------|
| `modulestore.active_versions` | per course: `versions: {branch → structure_id}` — pointers | mutable (small) |
| `modulestore.structures` | the block **tree**: each block's type, settings (`Scope.settings`), `children`, a pointer to its definition, and `edit_info` (with `previous_version`/`original_version`) | **immutable, versioned** |
| `modulestore.definitions` | the **content payload** (`Scope.content`), separate so it can be shared/reused | **immutable, versioned** |

**How it works:**
- A course's `active_versions` doc maps each **branch** (`draft`, `published`,
  `library`) to a specific immutable **structure** id.
- Editing or publishing creates a **new immutable structure version** and
  **repoints** `active_versions` at it — append-only. This gives cheap
  **versioning, full history** (via the `previous_version`/`original_version`
  chain), and **branching**.
- **Definitions are separate and shareable** → the basis for **content libraries**
  and reuse. They're loaded **lazily** (fetched only when a content field is
  actually read).

**Draft vs published** (verified): Studio edits the `draft` branch; the LMS reads
the `published` branch (`MODULESTORE_BRANCH = 'published-only'` for LMS).
Publishing copies the draft structure to the published branch and repoints
`active_versions`. This is a real **content lifecycle** Moodle simply doesn't have
— in Moodle a course edit is immediately live.

**Teak-era detail (verified):** `active_versions` is now primarily stored in
**MySQL** (`SplitModulestoreCourseIndex` model, via `DjangoFlexPersistenceBackend`)
with a **dual-write to Mongo** "so we can switch back"; structures and definitions
remain Mongo-only. A migration in progress — honest evidence that even the content
store is evolving.

## 5. How it connects to the rest

- **Studio (cms/contentstore) writes** to the modulestore, firing `openedx_events`
  authoring signals (`XBLOCK_CREATED/UPDATED/PUBLISHED`, `COURSE_CREATED` — verified
  wired in `mixed.py`). *(the writer app itself not read — flagged)*
- **LMS courseware reads** published blocks and renders them via the runtime.
- **User state → MySQL.** `StudentModule` (`lms/djangoapps/courseware/models.py`,
  verified) stores one row per `(student, usage_key, course_id)`: `module_type`
  (the XBlock type), `module_state_key` (the usage key), `state` (a JSON blob of the
  `Scope.user_state` fields), `grade`/`max_grade`, `done`. `StudentModuleHistory`
  keeps change history. **This is the MySQL half of the content/state split.**

So the full picture of one learner answering one quiz question: the question's XML
+ settings come from **Mongo** (definition + structure, published branch); the
learner's answer, attempts, and score are written to **MySQL** (`StudentModule`);
there is **no cross-store transaction** between the two.

## Verified findings

- Everything in a course is an **XBlock**, registered via `xblock.v1` entry points
  (24 types in `xmodule/`); containers and leaves share the abstraction, composed
  into course→chapter→sequential→vertical→component. **[verified: `setup.py`,
  `xmodule/*_block.py`]**
- XBlock **field scopes** decide storage: `Scope.content`→Mongo definition,
  `Scope.settings`→Mongo structure, `Scope.user_state`→MySQL `StudentModule`. One
  block spans two databases. **[verified: `capa_block.py` etc. + `courseware/
  models.py`]**
- The **modulestore** is a facade (`MixedModuleStore`) over `split_mongo` (modern)
  and `mongo` (legacy); it returns live XBlock instances via the runtime.
  **[verified: `mixed.py`, `split.py`, `caching_descriptor_system.py`]**
- **Split Mongo = three collections**: `active_versions` (branch→structure
  pointers), `structures` (immutable versioned tree+settings), `definitions`
  (immutable versioned content). Editing/publishing appends a new structure and
  repoints active_versions → cheap versioning/history/reuse. **[verified:
  `mongo_connection.py`, `split.py` docstring]**
- **Draft vs published branches**: Studio edits draft; LMS reads published;
  publishing repoints the published branch. **[verified: `ModuleStoreEnum`,
  settings]**
- Teak migrates `active_versions` to **MySQL** with Mongo dual-write; structures/
  definitions stay in Mongo. **[verified: `mongo_connection.py` comments]**
- Static assets live in a separate `contentstore` (Mongo/GridFS). **[verified via
  imports; internals not read — flagged]**

## Architectural observations & interpretations

- **The content/user-state split is a deliberate polyglot-persistence choice** —
  flexible nested versioned trees in a document store, transactional high-volume
  per-user state in a relational store. Powerful and well-matched to the domain,
  but it means **two consistency models and no cross-store transaction** for a
  single block's data. *(interpretation)*
- **Split-mongo's immutable-structure + pointer model is genuinely elegant** —
  it's essentially Git-for-courses (immutable versions, branch pointers, shared
  content objects). It buys versioning, history, draft/published, and content
  libraries from one design. *(interpretation, strongly supported)*
- **The modulestore is a bespoke ODM + versioning engine** — large, with
  known-issue comments, inheritance-cache subtleties, and now a mid-flight MySQL
  migration. That's real complexity and maintenance cost; the capability it buys
  is correspondingly large. *(interpretation/trade-off)*
- **Draft/published is a first-class content lifecycle** Moodle lacks — a clear
  point in Open edX's favor for authoring workflows. *(interpretation)*
- **XBlocks as self-contained components** (own fields, rendering, grading,
  entry-point registration) are a cleaner, more composable content model than
  Moodle's two-table activity pattern — at the cost of the heavy runtime/modulestore
  machinery needed to host them. *(interpretation)*

## Open questions / not yet investigated

- The external **`xblock` SDK** (runtime, `Field`/`Scope` classes) and
  **`xblocks_contrib`** — not in this clone; documented from usage. *(open)*
- The legacy **`mongo/` backend** internals and the exact **`publish()`** /
  `copy_from_template` bodies. *(open)*
- The **`contentstore`/GridFS** asset store internals. *(open)*
- **Content libraries** (the newer Learning-Core-based libraries) vs the
  modulestore — Teak is mid-transition here too. *(open)*
- Live **MongoDB document shapes** — would need a running instance to confirm the
  on-disk JSON exactly (documented from the `split.py` docstring instead). *(open —
  flagged as the source-first limitation)*

## Lessons for our Node.js / TypeScript LMS

1. **Separate "content definition" from "per-user state" — but reconsider two
   databases.** The scope split (authored content vs. per-learner state) is a great
   idea to keep. But we can likely get Open edX's *flexible nested content* benefit
   with **PostgreSQL + JSONB** (store the course tree / block content as JSONB,
   keep user state in normal typed tables) — gaining the flexibility *without*
   running and reconciling two databases. This is the single biggest design
   question Open edX surfaces for us.
2. **Make content versioned with draft/published from day one.** Split-mongo's
   immutable-version + branch-pointer model is worth emulating (even in Postgres:
   immutable content rows + a pointer table per branch). A real publishing workflow
   is a feature Moodle lacks and authors want.
3. **Model content as composable, typed components (our "XBlock").** Define a
   `ContentBlock` interface with typed fields and a declared storage scope, composed
   into a tree — pluggable like XBlocks but with TypeScript-enforced contracts
   (our recurring "typed over convention" theme).
4. **Design the content read path around a cache + lazy loading.** Open edX's
   lazy definitions + structure cache (and Moodle's `modinfo`) both show course
   rendering is read-heavy and benefits from a denormalized/cached read model.
   Plan this deliberately.
5. **Accept that a versioned content engine is real complexity** — budget for it,
   and lean on the database (Postgres JSONB + constraints) rather than hand-rolling
   a bespoke ODM like the modulestore.
