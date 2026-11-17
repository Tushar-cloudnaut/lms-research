# Moodle Project Structure — How a Mature LMS Is Organized

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.

## Why read this first

Before studying any single subsystem (auth, enrolment, grading…), it helps to
see **how Moodle divides an entire LMS into parts and why**. The organizing idea
is small and powerful, and once you have it, the 50+ top-level folders stop
looking random.

## The one big idea: a small core + a large set of plugins

An LMS has to do a *lot* — authenticate users, enrol them in courses, host many
kinds of learning activities, grade work, send messages, generate reports, store
files, back things up, and more. No single team can build or maintain all of
that as one monolith that everyone edits.

Moodle's answer: **keep a relatively small, stable core that defines the rules
and the "slots," and deliver almost every actual feature as a plugin that fills
a slot.** A quiz, a forum, a login-via-Google method, a "self enrolment" option,
a theme, a report — in Moodle these are all *plugins*, not core code.

Analogy: think of the core as a **power grid with standardized sockets**, and
plugins as **appliances**. The grid doesn't know what a toaster is; it just
guarantees "if you have a plug of this shape, you get power and these signals."
Any appliance built to the socket spec works, and you can add or remove
appliances without rewiring the grid.

This is *the* architectural decision that explains Moodle's structure, its
longevity, and its huge third-party ecosystem.

### Verified: Moodle formally declares its parts

This isn't an interpretation — Moodle has a machine-readable registry at
`lib/components.json` that lists exactly two things:

- **`plugintypes`** — the kinds of sockets (47 of them in 4.5).
- **`subsystems`** — the core capability areas.

A few of the plugin types (verified from `components.json`, with how many ship
in a default 4.5 install):

| Plugin type | Lives under | What one plugin *is* | Count shipped |
|-------------|-------------|----------------------|--------------:|
| `mod` (activity module) | `mod/` | one learning activity students use | 24 |
| `auth` | `auth/` | one way to log in | 14 |
| `enrol` | `enrol/` | one way to get users into a course | 17 |
| `block` | `blocks/` | one sidebar widget | 46 |
| `report` | `report/` | one admin/course report | 21 |
| `repository` | `repository/` | one source to pull files from | 23 |
| `filter` | `filter/` | one text transformation | 16 |
| `qtype` (question type) | `question/type/` | one kind of quiz question | 20 |
| `format` (course format) | `course/format/` | one way to lay out a course | 8 |
| `tool` (admin tool) | `admin/tool/` | one admin utility | 41 |
| `theme` | `theme/` | one visual skin | 2 |
| `local` | `local/` | site-specific custom plugins | 0 (empty by default) |

That's ~230 plugins shipping *in the box* for just those types — and the point
is they all follow the **same structural contract** (below), so learning one
teaches you hundreds.

## The three buckets of top-level folders

With the core-plus-plugins idea in hand, every top-level directory falls into
one of three buckets.

### Bucket 1 — The core engine

The machinery that boots Moodle and provides shared services to everything else.

| Folder | Role |
|--------|------|
| `lib/` | The heart: core libraries, base classes (`lib/classes/`), the database layer (`lib/dml/`), the autoloader, and the boot engine `lib/setup.php` (see the request-lifecycle note). |
| `admin/` | Site administration UI, upgrade logic, and CLI tools (`admin/cli/`). |
| `install/` | The installer. |
| `config.php` / `config-dist.php` | Per-site settings (the only file an admin edits) and its template. |
| `version.php` | The Moodle version. |

### Bucket 2 — Plugin-type containers

Each folder here is **not a feature — it's a box of plugins of one type.** The
folder name is the type; each subfolder is one plugin. Examples:
`mod/` (`mod/forum`, `mod/quiz`, …), `auth/` (`auth/manual`, `auth/ldap`, …),
`enrol/`, `blocks/`, `theme/`, `report/`, `repository/`, `filter/`,
`question/type/`, `course/format/`, `admin/tool/`, `local/`.

The naming rule to memorize: **`mod/forum` = "the `forum` plugin of type `mod`"
= the component `mod_forum`, whose classes live in `mod/forum/classes/`.** This
single convention is used everywhere and is also how the class autoloader finds
code (see request-lifecycle note, "Frankenstyle autoloader").

### Bucket 3 — Core subsystems (built-in capability areas)

These are domain features that are part of core (not plugin boxes), each owning
a folder. From `components.json`'s `subsystems` list, the ones that matter most
for LMS understanding:

| Subsystem (folder) | The LMS problem it owns |
|--------------------|-------------------------|
| `course/` | Courses: structure, viewing, management, formats |
| `user/` | User accounts, profiles, preferences |
| `login/` | Login / logout / signup pages |
| `enrol/` *(also a plugin type)* | Getting users into courses |
| `grade/` | The gradebook |
| `completion/` | Tracking whether activities/courses are "done" |
| `calendar/`, `message/`, `group/`, `cohort/` | Scheduling, messaging, grouping users |
| `badges/`, `competency/` | Achievement and skills tracking |
| `files/` | Stored file management |
| `cache/` | The caching layer (MUC — Moodle Universal Cache) |
| `webservice/` | External API access |
| `backup/` | Backup & restore of courses/activities |
| `privacy/` | GDPR data export/deletion |
| `report/`, `reportbuilder/` | Reporting |
| `question/` | The question bank shared by quiz-like activities |
| `lang/` | Translatable text (`lang/en/` is the English master) |
| `admin/roles/` | Roles & permissions administration (the `access`/`role` subsystem) |

Note some names appear as *both* a subsystem and a plugin type (e.g. `auth`,
`enrol`, `message`) — core owns the shared logic, plugins provide the
interchangeable implementations.

## The repeating plugin contract (learn once, applies ~everywhere)

Every plugin, regardless of type, follows the same internal layout. Using
`mod/forum` as the example (verified by listing the directory):

| Inside a plugin | What it is | Why it matters architecturally |
|-----------------|-----------|-------------------------------|
| `version.php` | plugin version + dependencies | lets Moodle manage install/upgrade per plugin |
| `lib.php` | callback functions core calls *by naming convention* | **this is how a plugin plugs into core** — no explicit registration |
| `view.php`, `index.php` | entry-point pages (URL = file path) | user-facing screens |
| `classes/` | modern autoloaded classes (`\mod_forum\…`) | events (`classes/event/`), web-service APIs (`classes/external/`), etc. |
| `db/install.xml` | the plugin's **table definitions** | the plugin owns its schema |
| `db/upgrade.php` | schema migration between versions | safe evolution over years |
| `db/access.php` | **capabilities** (permissions) the plugin defines | ties into the roles/permissions system |
| `db/events.php`, `db/tasks.php` | event observers & scheduled jobs | async / decoupled behavior |
| `lang/en/` | text strings | i18n built in from day one |
| `templates/` | Mustache (logic-less) HTML templates | separates markup from logic |
| `amd/` | JavaScript (AMD modules) | frontend behavior |
| `backup/`, `tests/`, `pix/` | backup/restore, tests, icons | every plugin is self-contained |

Two things that routinely confuse newcomers (worth stating plainly):

- **`db/` holds *definitions*, not data.** `install.xml` describes tables to
  create; the actual rows live in PostgreSQL. `access.php`/`events.php`/`tasks.php`
  are declarations of capabilities/observers/jobs, not runtime data.
- **The plugin "API" is naming conventions, not interfaces.** Core doesn't
  `import` a plugin. When core wants every activity to contribute something, it
  looks for a conventionally named function (e.g. `forum_…`, `quiz_…`) in each
  plugin's `lib.php`, or an autoloaded class at a conventional namespace path.
  "If it exists with the right name, it gets called." We'll verify the modern
  form of this (the Hooks API and `component_class_callback`) when we study the
  plugin subsystem.

## How structure + lifecycle fit together

```mermaid
flowchart TD
    U["Browser: /mod/forum/view.php?id=5"] --> P["mod/forum/view.php\n(plugin entry point)"]
    P -->|require config.php -> lib/setup.php| CORE["lib/ core engine\n(builds \$CFG \$DB \$USER \$PAGE \$OUTPUT)"]
    CORE -->|returns| P
    P --> GATE["require_login() + capability checks\n(core access subsystem)"]
    GATE --> DATA["plugin reads/writes its own tables via \$DB\n(defined in mod/forum/db/install.xml)"]
    DATA --> REND["\$OUTPUT + Mustache templates\n(theme plugin decides layout)"]
    REND --> HTML["HTML to browser"]

    subgraph Plugins["plugins fill core's slots"]
        AUTH["auth/* : how you log in"]
        ENROL["enrol/* : how you join a course"]
        MOD["mod/* : the activities"]
        THEME["theme/* : how it looks"]
    end
    GATE -. uses .-> AUTH
    GATE -. uses .-> ENROL
    P -. is one of .-> MOD
    REND -. uses .-> THEME
```

## Design reasoning — advantages, limits, trade-offs

**Why this organization is effective (observations, grounded in the registry +
directory layout):**

- **Extensibility without core changes.** New activities, auth methods, or
  reports are added as plugins; the core stays stable. This is why Moodle has a
  massive third-party plugin marketplace and a 20-year lifespan.
- **Uniformity lowers the learning curve.** Because every plugin shares the same
  contract (`version.php`, `lib.php`, `db/`, `classes/`, `lang/`, `templates/`),
  a developer who learns one plugin type can navigate any other.
- **Self-contained plugins** (own schema, own strings, own backup, own tests)
  keep responsibilities local and make install/uninstall clean.

**Trade-offs and limitations (interpretation — to re-check as we go deeper):**

- **Convention over explicit contracts.** Wiring plugins by function-name and
  namespace convention is flexible but *implicit*: there's no compiler-checked
  interface saying "a `mod` plugin must implement X." Mistakes surface at runtime,
  and static analysis tools (including Graphify) can't see these links — which is
  exactly why we validate against source.
- **Global shared state.** Core services are reached through request-global
  singletons (`$CFG`, `$DB`, `$USER`, `$PAGE`, `$OUTPUT`) rather than injected
  dependencies — convenient, but it couples plugins to globals.
- **Breadth as burden.** 47 plugin types and dozens of subsystems is a lot of
  surface area; the same uniformity that helps reading can make "where does this
  behavior actually live?" non-obvious.

## Lessons for our Node.js / TypeScript LMS

1. **Adopt the core-plus-plugins spine.** A small core that owns the domain rules
   and exposes extension points, with features as pluggable modules, is the
   single most valuable idea here — it's why Moodle scaled as a product and a
   community. Worth designing for from the start.
2. **Prefer explicit, typed contracts over naming conventions.** We can keep the
   *extensibility* while fixing the main weakness: in TypeScript, define real
   interfaces for each extension point (an `ActivityModule`, an `AuthProvider`,
   an `EnrolmentMethod`) so the compiler enforces the contract and tooling can
   see the graph. This is "adapt, don't copy."
3. **Make plugins self-contained** (own schema/migrations, own i18n, own tests) —
   that part of Moodle's contract is genuinely good and portable.
4. **Replace request-global singletons with dependency injection.** Keep the
   *set* of shared services (config, db, current user, request/response context),
   but inject them instead of reaching for globals — better testability and
   clearer data flow in a Node service.

## Open questions (to resolve in later subsystem notes)

- The exact modern mechanism for plugin↔core wiring (Hooks API vs. legacy
  `lib.php` callbacks vs. `component_class_callback`) — deferred to the **plugin
  architecture** note.
- How `subsystems` with a `null` path (e.g. `access`, `bulkusers`) are
  implemented, since they have no dedicated folder — likely living inside `lib/`;
  to confirm when relevant.
