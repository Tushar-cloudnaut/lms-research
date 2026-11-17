# Open edX — Data Model (consolidated persistence view)

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the overview, modulestore, auth, and
> enrollment notes.
> Study method: source-first. Consolidates the persistence specifics from prior
> notes into one picture. Parallels Moodle's **data-model** note.

## 1. Purpose

A step back from individual models to **the shape of Open edX's data as a
whole** — and its defining decision: **two databases.** Where the Moodle
data-model note described ~500 relational tables in one RDBMS, Open edX splits
persistence across **MySQL (relational) + MongoDB (content)**, and much of the
data-model's character is about *bridging* that split.

## 2. The headline: a two-database architecture

```mermaid
flowchart TB
    subgraph SQL["MySQL (Django ORM) — relational, transactional"]
        U["auth_user + UserProfile"]
        E["CourseEnrollment + CourseMode"]
        R["CourseAccessRole"]
        G["PersistentCourseGrade / PersistentSubsectionGrade"]
        C["GeneratedCertificate"]
        SM["StudentModule (per-user XBlock state)"]
        CO["CourseOverview (mirror of Mongo course metadata)"]
        CFG["config models, waffle flags, history tables"]
    end
    subgraph MONGO["MongoDB — flexible, versioned content"]
        MS["modulestore: active_versions / structures / definitions\n(course tree + XBlock content, draft/published)"]
        CS["contentstore / GridFS (static assets)"]
    end
    CO -. "lazily mirrors (CourseOverview.load_from_module_store)" .-> MS
    E -->|FK db_constraint=False| CO
    SM -. "UsageKeyField (string, no FK)" .-> MS
    G -. "course_version pointer" .-> MS
    NOTE["No cross-store FK. The relational world points at Mongo\nvia opaque-key STRING fields + the CourseOverview mirror."]
    CO -.-> NOTE
```

- **MySQL (Django ORM)** = nearly everything relational: identity, enrollment,
  modes, roles, computed grades, certificates, per-user XBlock state, runtime
  config, feature flags.
- **MongoDB (modulestore)** = course structure + XBlock content (the
  `active_versions`/`structures`/`definitions` collections) + static assets
  (contentstore/GridFS). *(detail in the modulestore note)*

The relational side never stores authored content; the Mongo side never stores
users/enrollment/grades. **This is the two-consistency-domains reality everything
else works around.**

### Three MySQL databases (verified, `lms/envs/common.py`)
- **`default`** — the main `edxapp` schema, with **`ATOMIC_REQUESTS: True`** (each
  LMS request wrapped in a DB transaction).
- **`read_replica`** — a read-only replica (no `ATOMIC_REQUESTS`); code opts in
  with `.using("read_replica")` for read-heavy queries.
- **`student_module_history`** — a *separate* DB `edxapp_csmh`, dedicated to
  courseware student-state **history** (a row per problem-state change — extremely
  high write volume), kept off the main DB to protect it.

Routing is via `DATABASE_ROUTERS`: a `StudentModuleHistoryExtendedRouter` pins
history to `edxapp_csmh` (and allows the cross-DB CSM↔CSMH relation with
`db_constraint=False` — no FK stored), plus a `ReadReplicaRouter`. *(verified:
`openedx/core/lib/django_courseware_routers.py`)*

## 3. Scale & how the schema is defined

No single `install.xml`. The schema is the **union of ~88 Django-app `models.py`
files** (~236 model classes), evolved through **~561 migration files** (verified
counts). Each app owns its tables, prefixed by `app_label` (`student_courseenrollment`,
`courseware_studentmodule`, `course_overviews`…).

**Contrast with Moodle:** Moodle defines schema declaratively in per-component
`db/install.xml` (XMLDB) and migrates via `db/upgrade.php`. Open edX uses
**Django models + migrations** — the framework's native, code-first mechanism.
Same job (define + evolve schema), very different tooling: Moodle hand-rolls a
DB-agnostic XML layer; Open edX gets it from Django.

## 4. The core MySQL entity map (verified)

| Entity | Table / file | Role |
|--------|--------------|------|
| `auth_user` + `UserProfile` | `auth_userprofile` | identity |
| `CourseEnrollment` + `CourseMode` | `student_courseenrollment` | participation + track |
| `CourseAccessRole` | `student_courseaccessrole` | authorization (role per course/org) |
| `CourseOverview` | `course_overviews` | **the SQL mirror of Mongo course metadata (the bridge)** |
| `StudentModule` | `courseware_studentmodule` | per-user XBlock state (`Scope.user_state`) |
| `PersistentCourseGrade` / `PersistentSubsectionGrade` | `lms/djangoapps/grades` | computed grades (immune to later content changes) |
| `GeneratedCertificate` | `lms/djangoapps/certificates` | issued certificates |

`User` is the hub (enrollment, roles, grades, certs, student modules all key to
it). Notably, `PersistentCourseGrade` stores a `course_version`/`grading_policy_hash`
— recording *which Mongo content snapshot* a grade was computed against (another
SQL→Mongo pointer). `GeneratedCertificate`'s manager only returns certs for courses
that *have* a `CourseOverview` — integrity enforced in **app code**, not a DB FK.

## 5. Recurring patterns (the data-model "vocabulary")

Like Moodle's note found ~7 repeating patterns, Open edX has its own Django-flavored set (verified):

| Pattern | What it is | Example |
|---------|-----------|---------|
| **opaque-key fields** | `CourseKeyField`/`UsageKeyField`/`LearningContextKeyField` store a course/block key as a **string** — the way SQL names Mongo content without a FK | `StudentModule.module_state_key` |
| **`ConfigurationModel`** (django-config-models) | "settings in the DB": append-only versioned config rows; `.current()` returns the latest enabled — 43 `models.py` subclass it | `CourseModeExpirationConfig` |
| **Waffle flags** | DB-backed feature flags; `CourseWaffleFlag` adds per-course/org overrides | `FLAG.is_enabled(course_key)` |
| **`simple_history`** | `HistoricalRecords` auto-creates `Historical*` audit tables capturing every change | `CourseEnrollment`, `CourseMode`, `CourseOverview` |
| **`TimeStampedModel`** (django-model-utils) | ubiquitous `created`/`modified` base class | `CourseOverview`, `PersistentCourseGrade` |
| **read-replica opt-in** | read-heavy queries call `.using("read_replica")` | `StudentModule.all_submitted_problems_read_only()` |

The interesting comparison: Moodle's patterns were *schema shapes* (materialized-path
trees, generic-placement, EAV, join tables). Open edX's are mostly *Django/library
conventions* (config-models, waffle, simple_history, model-utils) — it inherits a
rich ecosystem of reusable model mixins rather than hand-rolling patterns. The one
genuinely Open-edX-specific pattern is **opaque-key fields**, which exist precisely
because of the two-store split.

## 6. The SQL ↔ Mongo bridge (the integrity story)

There is **no cross-store foreign key.** The relational world points at Mongo
content two ways (verified):

1. **Opaque-key string fields.** `StudentModule.module_state_key` (a `UsageKeyField`)
   *logically* addresses a Mongo XBlock but is just an unconstrained string column.
   Nothing in MySQL enforces that the referenced block still exists in Mongo —
   dangling references are possible.
2. **`CourseOverview` as a MySQL mirror.** `load_from_module_store(course_id)` reads
   Mongo (`modulestore().get_course()`), builds an overview, and saves it to MySQL
   inside a transaction; `get_from_id()` reads the MySQL row first and only reloads
   from Mongo when the cached `VERSION` is stale. So `CourseOverview` is a
   lazily-populated, version-stamped **cache of Mongo metadata** that SQL tables can
   actually FK/join against.

Even `CourseEnrollment.course` — a real Django FK — points at `CourseOverview`
(MySQL) with **`db_constraint=False, on_delete=DO_NOTHING`**, so it isn't enforced
at the DB level and never crosses into Mongo.

**Net:** consistency between the two stores is maintained by **application code +
the CourseOverview cache**, not by the database. There's an eventual-consistency
window between a Studio publish (Mongo) and the LMS's refreshed `CourseOverview`
(MySQL). This bridge *is* the cost of the two-store split, made concrete.

## 7. Trade-offs vs Moodle

| | Moodle | Open edX |
|--|--------|----------|
| Stores | one RDBMS (~500 tables) | MySQL + MongoDB |
| Consistency domains | one | two (no cross-store txn/FK) |
| Schema def / evolution | `install.xml` (XMLDB) + `db/upgrade.php` | Django models + migrations |
| FKs | expressible, mostly not DB-enforced (PHP integrity) | relational FKs within MySQL; **no** FK to Mongo (opaque-keys + CourseOverview mirror) |
| Content storage | relational (two-table activity pattern) | document store (versioned, draft/published) |

Open edX pays for **flexible, versioned content** (Mongo) with a **cache-and-
reconcile bridge** and eventual consistency; Moodle keeps **one consistency
domain** but a less flexible, immediately-live content model.

## Verified findings

- Two-database architecture: MySQL (relational) + MongoDB (content); three MySQL
  DBs (`default` with `ATOMIC_REQUESTS`, `read_replica`, `edxapp_csmh` history) with
  `DATABASE_ROUTERS`. **[verified: `lms/envs/common.py`, `django_courseware_routers.py`]**
- Schema = ~88 `models.py` + ~561 migrations (Django code-first), not an
  `install.xml`. **[verified: counts]**
- Core MySQL entities (user/enrollment/mode/role/grade/cert/StudentModule/
  CourseOverview) key to `User`; grades store a Mongo content-version pointer.
  **[verified: respective `models.py`]**
- Recurring patterns: opaque-key fields, `ConfigurationModel`, waffle flags,
  `simple_history`, `TimeStampedModel`, read-replica opt-in. **[verified; config_models
  internals external — flagged]**
- SQL↔Mongo bridge: no cross-store FK; opaque-key string fields + `CourseOverview`
  mirror; `CourseEnrollment.course` FK is `db_constraint=False`. **[verified]**

## Architectural observations & interpretations

- **The two-store split is the defining data decision and its biggest cost center.**
  Half the data-model's machinery (CourseOverview mirror, opaque-key fields,
  no-FK conventions, version pointers on grades) exists to *bridge* it. Powerful for
  content flexibility, but it moves integrity from the database into application
  code. *(interpretation, strongly supported)*
- **Open edX inherits patterns from Django's ecosystem** (config-models, waffle,
  simple_history, model-utils) rather than inventing them — cleaner and more
  standard than Moodle's hand-rolled schema patterns, at the cost of many library
  dependencies. *(interpretation)*
- **A dedicated high-write history DB (`edxapp_csmh`) + read replica** shows real
  operational scaling maturity — concerns Moodle largely leaves to deployment.
  *(interpretation)*
- **Migrations > XMLDB for us.** Django's code-first migrations are far more
  ergonomic than Moodle's XML schema + hand-written upgrade steps. A modern
  (TypeScript) stack should use a real migration framework. *(interpretation)*

## Open questions / not yet investigated

- `config_models.ConfigurationModel` exact `current()` / stacked-override
  semantics (external package). *(open)*
- The full certificate/grading data models in depth (own subsystems). *(open)*
- Live schema introspection / exact row shapes — would need a running instance
  (the source-first limitation; Django `models.py` are authoritative for schema
  regardless). *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Think hard before adopting two databases.** Open edX's split is powerful but
   its data-model is *dominated* by bridging costs (mirror cache, no FKs, version
   pointers, eventual consistency). For us, **PostgreSQL + JSONB** can likely give
   flexible/versioned content *and* one consistency domain with real FKs — getting
   most of Open edX's benefit without the bridge. This reinforces the modulestore
   note's top lesson.
2. **If content must live in a separate/flexible store, build the "CourseOverview"
   mirror deliberately** — a relational, indexed, version-stamped projection of
   content metadata that the rest of the app can join against. Don't let dashboards
   query the content store directly.
3. **Use opaque, typed identifiers for cross-boundary references** (Open edX's
   opaque-keys). Even within one DB, typed key value-objects for course/block
   identity are cleaner than raw ints — and TypeScript makes them first-class.
4. **Adopt the Django-ecosystem conveniences as first-class choices:** code-first
   **migrations**, **created/modified** timestamps everywhere, **audit history** on
   mutable records, **DB-backed feature flags**, and **versioned runtime config** —
   all are good patterns to carry over (with typed implementations).
5. **Plan for read scaling early** (read replica, a separate high-write store for
   event/history data) — Open edX's `edxapp_csmh` + replica routing is a sound
   template once we have volume.
