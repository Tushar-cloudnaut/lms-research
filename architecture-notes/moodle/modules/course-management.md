# Course Management & Structure

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.

## 1. Purpose — what LMS problem does this solve?

A course is the central container of an LMS — it's where teaching actually
happens. The course subsystem has to answer:

- How is content **organized**? (a course isn't a flat list — it has topics or
  weeks, each holding activities in a deliberate order)
- How does the LMS support **many kinds of activities** (quiz, forum, assignment,
  …) uniformly, without the course engine needing to know the details of each?
- How is a course page **rendered efficiently** when it may contain dozens of
  activities, each needing its name, icon, link, visibility, and completion
  state?
- How can the *same* course content be **displayed differently** (as weekly
  blocks, as topics, as a single activity, as a social forum)?

Moodle's answers to these four questions *are* the architecture of this
subsystem, and each is a reusable idea.

## 2. The domain model (plain-language first)

Think of the hierarchy like a filing system:

```
Category  (a drawer:  "Science", "Year 1")         -> course_categories
└── Course  (a binder: "Intro to Biology")          -> course
    ├── Section 0  (the always-present intro)        -> course_sections
    ├── Section 1  ("Week 1" / "Cells")              -> course_sections
    │   ├── Activity: a quiz                          -> course_modules + quiz
    │   └── Activity: a forum                         -> course_modules + forum
    └── Section 2  ("Week 2")                         -> course_sections
```

- **Category** — a folder for courses, which can nest (a tree).
- **Course** — one class/binder, belonging to one category, rendered by one
  *format*.
- **Section** — a "topic" or "week"; the horizontal dividers of a course.
- **Activity (course module)** — one thing a student does (quiz, forum, page…),
  placed into a section.

### Verified data model

Tables and columns verified from `lib/db/install.xml`; structure confirmed
against the live `m_*` tables.

| Table | Key columns | Role |
|-------|-------------|------|
| `course_categories` | `id, name, parent, depth, path, sortorder, visible` | the category **tree** (materialized path, same pattern as contexts) |
| `course` | `id, category, fullname, shortname, format, visible, startdate, groupmode, …` | one course; `category`→category, `format`→a course-format plugin |
| `course_sections` | `id, course, section, name, **sequence**, visible, availability` | one topic/week; `section` = the number (0,1,2…) |
| `course_modules` | `id, course, module, instance, section, visible, availability, completion, groupmode` | **generic placement** of an activity |
| `modules` | `id, name, visible` | registry of **installed activity types** (quiz, forum, …) |
| `course_format_options` | `courseid, format, sectionid, name, value` | EAV store for per-course / per-section format settings |

Live DB confirms: categories use the same `parent`/`depth`/`path` tree as
contexts; **24 activity module types** are registered in `m_modules` (assign,
forum, quiz, page, label, …); the sole course so far is the site front page
(`format='site'`).

## 3. Two architectural ideas that make this work

### Idea A — the two-table activity pattern (the central indirection)

This is the single most important thing to understand about Moodle's course
model. **A placed activity is split across two tables:**

1. `course_modules` — the **generic row**: "an activity of *some type* lives in
   this course, in this section, with this visibility / group mode / completion /
   availability." These cross-cutting fields are identical for every activity
   type, so the course engine works with them uniformly.
2. The **type-specific table** named after the module (`quiz`, `forum`,
   `assign`) — holds the fields only that type cares about (a quiz's time limit,
   a forum's type, …).

Two columns bridge them (verified in `course_modules` + the modinfo code in
`lib/modinfolib.php`):

- `course_modules.module` → `modules.id` → tells you the **TYPE**
  (e.g. `modules.id=17` → `'quiz'`, so the data table is `quiz`).
- `course_modules.instance` → the **primary key in that type's own table**
  (which specific quiz).

```mermaid
flowchart LR
    CM["course_modules row\n(id=42, module=17, instance=3,\nsection=5, visible=1)"]
    CM -->|module=17| MOD["modules\n17 -> 'quiz'"]
    CM -->|"instance=3 (in the 'quiz' table)"| Q["quiz table\nid=3: name, timelimit, grade..."]
    CM -->|section=5| SEC["course_sections\nid=5"]
```

**Why this matters:** it's how Moodle supports 24+ activity types (and any
third-party ones) through *one* course engine. The engine never hard-codes
"quiz" or "forum"; it manipulates generic `course_modules` rows and delegates
type-specific work to the plugin via naming-convention callbacks
(`quiz_add_instance()`, `forum_add_instance()`, …). This is the
project-structure note's "core-plus-plugins" spine applied to activities.

### Idea B — the section `sequence` is the ordering source of truth

A surprising-but-elegant detail: **the order of activities within a section is
not stored on the activities.** There is no "position" column on
`course_modules`. Instead, `course_sections.sequence` is a **comma-separated,
ordered list of `course_modules.id` values** (a TEXT column). Rendering literally
`explode(',', $section->sequence)` and walks it in order.

- Maintained by `course_add_cm_to_section()` (`course/lib.php`): it splices the
  new cmid into the sequence (at a position, or appended), writes
  `course_sections.sequence`, *also* sets `course_modules.section` back-reference,
  then rebuilds the course cache.
- The two tables cross-reference each other (section ↔ modules), a deliberate
  redundancy that `course_integrity_check()` repairs if they drift.

**Trade-off (interpretation):** storing order as a denormalized string makes
reordering a drag-and-drop O(1) write to one row (great for the UI), but it
sacrifices referential integrity — the sequence can point at deleted cmids, which
is exactly why an integrity-check/repair routine exists.

## 4. modinfo — the cached read model (the performance answer)

Rendering a course page needs lots of per-activity data. Querying each
activity's own table individually would be **N queries per page**. Moodle solves
this with `modinfo`, a denormalized, cached snapshot.

- Entry point: `get_fast_modinfo($course)` → `course_modinfo::instance()`
  (`lib/modinfolib.php`).
- **Two cache layers**: (1) a per-request static cache (LRU-bounded), and (2) the
  MUC versioned cache `core/coursemodinfo`.
- **Versioned invalidation**: `course.cacherev` is a revision number. To
  invalidate, Moodle *increments* `cacherev` rather than deleting the cache
  entry — the old version simply becomes unreachable. Cheap, race-safe, and works
  across a cluster.
- **What's cached**: for each activity, the generic `course_modules` fields *plus*
  whatever the plugin's optional `modname_get_coursemodule_info()` callback
  contributes (name, icon, URL). Defaults are stripped to keep the serialized blob
  small.
- **Read objects**: `cm_info` (one per activity — exposes `name`, `url`,
  `modname`, visibility, completion, availability) and `section_info` (one per
  section). Static data comes from the cache; **per-user** data (`uservisible`,
  `available`) is computed lazily on demand (this is the tie to availability and
  capabilities from the access-control note).

So a course page render ≈ one cache read + per-user dynamic evaluation, instead
of dozens of queries. `modinfo` is effectively a materialized view that Moodle
maintains by hand.

## 5. Course formats — the display plugin dimension

The *same* course structure can be presented in different ways. A **course
format** is a plugin (`course/format/<name>/`) selected by the `course.format`
column. Shipped formats include `topics`, `weeks`, `singleactivity`, `social`,
`site` (8 total).

- All formats extend `core_courseformat\base` (`course/format/classes/base.php`);
  you obtain one via `course_get_format($course)` → `base::instance()`, which maps
  `course.format` → class `format_<name>`.
- A format controls: whether sections are used, how sections are **named**
  (`topics` → "Topic N", `weeks` → date ranges), the course **view URL** (single
  vs multi-page), which section is "current", and the **page rendering** (via
  output classes under `course/format/classes/output/` rendered through Mustache).
- Per-course and per-section settings live in the EAV table
  `course_format_options(courseid, format, sectionid, name, value)` —
  `sectionid=0` = a course-level option, non-zero = a per-section option. Formats
  declare their options (`course_format_options()` / `section_format_options()`);
  options flagged `'cache' => true` trigger a modinfo rebuild when changed so the
  cached read model stays correct.

**Design insight:** structure (sections + modules) is separated from
presentation (the format). The data model doesn't change when you switch a course
from "weeks" to "topics" — only the rendering does. That's a clean
model/view separation applied at the course level.

## 6. Key workflows (who does what)

### Creating a course — `create_course()` (`course/lib.php`)
Validates the category and uniqueness → inserts the `course` row → immediately
creates its `CONTEXT_COURSE` context → saves format options → adds default blocks
→ **creates the default sections (0..N)** → sets up enrolment instances
(`enrol_course_updated`) → fires `course_created` event. Net result: a course
with a context, sections, blocks, and enrolment methods ready to use.

### Adding an activity — `add_moduleinfo()` (`course/modlib.php`)
This is the two-table pattern in motion (verified order):
1. Create the **generic `course_modules` row first** (with `instance=0` as a
   placeholder) → gives a cmid and lets the module context be created.
2. Call the plugin callback **`<modname>_add_instance()`** → inserts the
   type-specific row (e.g. into `quiz`) and returns its id.
3. **Link** them: write that instance id back into `course_modules.instance`.
4. Create the `CONTEXT_MODULE` context for the activity.
5. **Update the section `sequence`** via `course_add_cm_to_section()`.
6. Fire `course_module_created`, rebuild the course cache.

This single workflow ties together: the two-table pattern (Idea A), the sequence
ordering (Idea B), the plugin callback convention, the context tree, and the
availability JSON — a nice microcosm of the whole subsystem.

### Viewing a course — `course/view.php`
Resolve the format (`course_get_format`) → load the read model once
(`get_fast_modinfo`) → `require` the format's `format.php`, which instantiates the
format's `content` output class and renders it. The output classes walk
`section_info`/`cm_info` in **sequence order**, using each `cm_info`'s per-user
`uservisible`/`url`/`name`, and emit HTML via Mustache. (The general bootstrap is
in the request-lifecycle note; this is the course-specific tail.)

```mermaid
flowchart TD
    V["course/view.php"] --> F["course_get_format($course)\n-> format_topics (base subclass)"]
    V --> MI["get_fast_modinfo($course)\n(cached read model)"]
    V -->|require| FP["course/format/topics/format.php"]
    FP --> OC["format's 'content' output class\n(course/format/classes/output/)"]
    OC --> SEC["walk section_info in order"]
    SEC --> SEQ["for each cmid in section.sequence"]
    SEQ --> CMI["cm_info: name, url, uservisible"]
    CMI --> MUS["Mustache templates -> HTML"]
```

## 7. Connections to already-documented subsystems

- **Access control:** every `course_modules` row has its own `CONTEXT_MODULE`
  context, nested under the course context, under the category context — the
  context tree *parallels* the category→course→module containment. Capability
  checks on an activity resolve against that module context. `modinfo` even
  verifies each cached module has a valid module context and rebuilds if not.
- **Availability:** `course_sections.availability` and
  `course_modules.availability` store the restriction tree as JSON; `modinfo`
  carries it onto `cm_info`/`section_info`, and the lazy per-user evaluation
  (from the access-control note) computes `available`/`uservisible` from it.

## Verified findings

- A placed activity = a generic `course_modules` row (`module`→type via
  `modules`, `instance`→row in the type's own table) + a type-specific row. The
  course engine is type-agnostic and delegates to plugin callbacks.
  **[verified: `course_modules`/`modules` schema + `lib/modinfolib.php` +
  `course/modlib.php`]**
- Intra-section activity order lives in `course_sections.sequence` (ordered CSV of
  cmids), maintained by `course_add_cm_to_section()`; `course_modules` has no order
  column. **[verified: schema + `course/lib.php`]**
- Categories use the same materialized-path tree (`parent`/`depth`/`path`) as
  contexts. **[verified: schema + live `m_course_categories`]**
- 24 activity module types are installed. **[verified: live `m_modules`]**
- `modinfo` is a two-layer cached read model invalidated by incrementing
  `course.cacherev`; per-user visibility is computed lazily.
  **[verified: `lib/modinfolib.php`]**
- Course formats are plugins (`course.format` → `format_<name>` extending
  `core_courseformat\base`); per-course/section settings live in the
  `course_format_options` EAV table. **[verified: `course/format/classes/base.php`
  + live `m_course.format='site'`]**
- Adding an activity creates the generic row first (placeholder instance), then
  the type row via `<modname>_add_instance()`, then links them and updates the
  sequence. **[verified: `course/modlib.php`]**

## Architectural observations & interpretations

- **The two-table pattern is the course engine's equivalent of polymorphism.** It
  trades a JOIN/indirection for the ability to treat every activity uniformly and
  to add new types without touching the core. Strong, reusable idea. *(interp.)*
- **Order-as-a-string (`sequence`) optimizes the write path at the cost of
  integrity.** Great for drag-and-drop reordering, but needs a repair routine.
  A design to weigh carefully, not copy blindly. *(interp./trade-off)*
- **modinfo is a hand-maintained materialized view.** Effective, but it pushes
  real complexity into cache-invalidation (`cacherev`, partial rebuilds). In a
  modern stack some of this could be a DB view or a query with good indexes +
  a cache layer. *(interp.)*
- **Format = view plugin** cleanly separates structure from presentation — a
  genuinely good separation. *(interp.)*

## Open questions / not yet investigated

- The `course/format/classes/output/` render class hierarchy (`local\content`,
  section, cm) and its Mustache templates were inferred, not read directly.
  Worth a short look when we cover frontend rendering. *(open)*
- Non-topics formats (`weeks`, `singleactivity`, `social`, `site`) — only the
  `topics` example and the base contract were traced. *(open)*
- The reactive JS course editor (`supports_components()`, the drag-and-drop state
  manager) is a frontend-architecture topic for later. *(open)*
- Groups/groupings (`course.groupmode`, `course_modules.groupmode`,
  `groupingid`) appeared throughout but weren't studied as a workflow. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Separate the generic "placement" from type-specific activity data.** The
   two-table pattern maps cleanly to TypeScript: a base `CourseModule` entity
   (placement, visibility, completion) + a typed per-activity table/entity, with a
   `ModuleType` registry. Gives uniform course handling and open extensibility —
   the biggest win to carry over.
2. **Treat display format as a pluggable view, not baked into the model.**
   Keeping structure (sections/modules) independent of presentation lets us offer
   multiple course layouts without schema changes. Adopt.
3. **Reconsider order-as-a-string.** We can keep O(1)-ish reordering with a
   numeric `position` column (or fractional/LexoRank ordering) that preserves
   referential integrity — adapting Moodle's goal without its fragility.
4. **Plan the read model deliberately.** Moodle's modinfo shows that course
   rendering is read-heavy and benefits hugely from a cached, denormalized view.
   For our LMS, decide early between a DB view, a materialized view, or an
   application cache — and design invalidation (Moodle's `cacherev` version-bump
   trick is a good, cluster-safe pattern worth reusing).
5. **A category/context materialized-path tree** is reusable for both
   categorization and permission scoping (we already saw it for contexts).
   Consider standardizing on it, with PostgreSQL recursive CTEs or `ltree` as the
   implementation.
