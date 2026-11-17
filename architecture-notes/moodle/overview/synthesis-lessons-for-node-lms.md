# Synthesis — Key Lessons for Our Node.js / TypeScript LMS

> Status: `done`
> Based on: the ten architecture notes in this repo (Moodle 4.5.15+,
> `MOODLE_405_STABLE`, commit `cae172ee`).
> Audience: us, when we start designing our own LMS.
> **Reminder:** this is still research. Nothing here is a design decision yet —
> it's the distilled, source-grounded insight to *inform* design later.

## How to read this

Each prior note ends with "Lessons for our Node LMS." This document steps back
and finds the **patterns that recur across subsystems** — because those are the
ones that actually define how a mature LMS is engineered, and the ones most worth
deciding on deliberately. For each theme: what Moodle does, why, and what we
should **adopt / adapt / avoid**.

Every claim traces back to a subsystem note (named in brackets); those notes
carry the source file/line citations.

---

## The five cross-cutting themes

### 1. A small core + pluggable everything

**What Moodle does.** Almost every feature is a plugin filling a core "slot":
activities, auth methods, enrolment methods, course formats, themes, logstores,
session handlers, file-system backends, report types, question types. Core
declares 47 plugin types (`lib/components.json`) and discovers/installs them
uniformly. [project-structure, plugin-architecture]

**Why it matters.** This single decision explains Moodle's 20-year lifespan and
huge third-party ecosystem: features evolve without forking core, and upgrades
stay tractable. We saw the *same* spine reused at every layer — auth providers,
enrol methods, course formats, logstores, filesystems are all "interchangeable
implementations behind a core interface." [access-control, course-management,
events-tasks, file-storage]

**For us:**
- **Adopt** the core-plus-plugins spine as the backbone from day one. It's the
  highest-leverage architectural idea in the whole codebase.
- **Adapt**, don't copy, the *mechanism* (see theme 2).

### 2. The evolution arc: convention → explicit, typed contracts

**What Moodle does.** How core calls into plugins evolved over three generations
(all still coexisting via a deprecation bridge):
1. **`lib.php` functions named by convention** — implicit, untyped,
   string-discovered.
2. **Class-based callbacks** (`component_class_callback`) — autoloaded,
   interface-typed, still "core pulls."
3. **The Hooks API** (4.3+, PSR-14) + a **DI container** (PSR-11) — explicit,
   typed, registered, prioritized listeners. [plugin-architecture]

The same arc appears in the frontend (YUI → jQuery/AMD → shared Mustache →
reactive components) [frontend-rendering-js] and partly in the API layer.

**Why it matters.** Convention-based wiring is flexible but **invisible to
tooling and the compiler** — which is exactly why our Graphify graphs couldn't
see plugin↔core links and we validated against source throughout.
[graphify-evaluation]

**For us:**
- **Skip to the end of the arc.** In TypeScript, define real interfaces for each
  extension point (`ActivityModule`, `AuthProvider`, `EnrolmentMethod`,
  `FileSystem`, `SessionStore`) + a registry/manifest, so the compiler and
  tooling enforce contracts. Keep the *extensibility*, fix the *implicitness*.
- **Adopt** a pub/sub event/hook bus and a DI container — but as first-class,
  typed primitives, not bolted on late.

### 3. Context tree + materialized path as a universal backbone

**What Moodle does.** A single hierarchy pattern — `parent` + `depth` + `path`
(`/1/23/456`) — is reused for the **permission context tree** (system →
category → course → module), for **course categories**, and anchors **files**,
**cohorts**, and more. Permissions flow *down* the path; a role assigned at a
course applies to every activity inside it. [access-control, course-management,
data-model, file-storage]

**Why it matters.** It's a near-perfect fit for the LMS domain ("who can do what
*where*"), makes subtree queries one `LIKE`, and gives inheritance for free. It's
the most reused structural idea in the data model.

**For us:**
- **Adopt** context-scoped permissions resolved along an ancestry path — not flat
  global roles.
- **Adapt** the implementation: PostgreSQL `ltree` or recursive CTEs give us the
  same thing with real referential integrity (vs Moodle's string path with no DB
  FKs). [data-model]

### 4. Build one thing, reuse it across many consumers

**What Moodle does.** Repeatedly, Moodle builds a single artifact and reuses it
everywhere instead of duplicating:
- **One API** (`external_functions`) serves REST, SOAP, the web UI's AJAX, and
  the mobile app — with **one shared access-control chain**. [web-services-api]
- **One Mustache template** renders on both the PHP server and the JS client.
  [frontend-rendering-js]
- **One access-control chain** (`require_login` → capabilities) is reused by web
  pages, web services, and file serving. [access-control, web-services-api,
  file-storage]
- **One file blob** backs many references (content-addressed dedup). [file-storage]

**Why it matters.** This is how Moodle avoids the classic "the API and the app
drifted apart" and "server and client markup diverged" failures — by
construction, not discipline.

**For us:**
- **Adopt** "one typed API for all clients" (tRPC/OpenAPI gives Moodle's
  self-describing-schema benefit with *compile-time* types). Treat our own
  frontend as just another API client.
- **Adopt** SSR frameworks' shared server/client components (we get Moodle's
  "one template, two runtimes" natively, without maintaining two Mustache
  engines by hand).
- **Centralize authorization** so every entry path (UI, API, file download) runs
  the same typed checks — but keep it *one* central, typed mechanism rather than
  Moodle's per-component callbacks, which risk a "forgotten check" security hole.
  [file-storage, web-services-api]

### 5. Decouple work by time: notify, defer, schedule

**What Moodle does.** Three distinct mechanisms, cleanly separated:
- **Events** — synchronous observer notifications ("something happened"), the
  backbone of logging/reporting.
- **Adhoc tasks** — a DB-backed **job queue** for deferred heavy work, with
  retries + exponential backoff.
- **Scheduled tasks** — recurring cron jobs.
- **Cron** is the single worker draining both task types.

The idiomatic pattern: *event fires (sync) → an observer queues an adhoc task →
cron runs it (async)*. [events-tasks-background]

**Why it matters.** It keeps the user's request fast (no heavy work inline) while
staying decoupled and observable (`task_log`, the event log). We also learned a
correction here: the `events_queue` table is vestigial — events aren't a durable
queue. [events-tasks-background]

**For us:**
- **Adopt** the three-way split (notifications vs deferred jobs vs scheduled
  jobs) — conflating them is a common mistake.
- **Adapt** the backend: a real queue (BullMQ/Redis or a Postgres-backed queue)
  over Moodle's cron-polling, but keep its good semantics (typed payloads,
  retries, backoff, delete-on-success).
- **Adopt** persisting a structured event/audit log from day one — it's what
  powers Moodle's reporting and analytics.

---

## Design choices worth copying almost verbatim

These are specific, high-quality mechanisms (not just themes):

| Idea | From | Why it's good |
|------|------|---------------|
| **Content-addressed file storage** (hash-named blobs, metadata/content split, reference-counted deletion) | file-storage | Dedup + integrity + cache-friendliness + pluggable backend from one decision |
| **Self-contained plugins** (own schema+migrations, permissions, i18n, tests, templates) | project-structure, plugin-architecture | Clean install/uninstall, local responsibility |
| **Versioned cache invalidation** (bump `cacherev`, don't delete) | course-management (modinfo) | Cheap, race-safe, cluster-safe |
| **Enrolment separate from roles** (participation vs authority, distinct tables) | access-control | Models real institutional needs (suspension, observers, time-limited access) |
| **A cached read model** for read-heavy pages (`modinfo`) | course-management | Turns N queries into one cache read |
| **Draft/staging area** for uploads during form editing | file-storage | Clean UX; commit-on-submit |
| **Byte-serving offload** (X-Sendfile / signed URLs) | file-storage | Keep the app out of the download hot path |

## Choices to improve on (Moodle-specific or dated)

Mostly driven by Moodle's "run on cheap shared hosting, support 4 databases, 20
years of back-compat" constraints — which *we don't share*:

| Moodle choice | Why it exists | What we'd do |
|---------------|---------------|--------------|
| **No DB-enforced foreign keys**; integrity in PHP | cross-RDBMS portability | Postgres-only → use real FKs, constraints, `timestamptz` [data-model] |
| **Unix-epoch int timestamps** | portability | `timestamptz`, let the DB handle time zones [data-model] |
| **Request-global singletons** (`$CFG,$DB,$USER,$PAGE,$OUTPUT`) | PHP script-per-request history | Dependency injection / request-scoped context [request-lifecycle] |
| **No front controller** (every `.php` re-boots) | PHP filesystem-as-router | Single app entry + router + middleware [request-lifecycle] |
| **Convention-based plugin wiring** (strings, `lib.php` names) | historical | Typed interfaces + registry [plugin-architecture] |
| **Hand-rolled RequireJS combo + dual Mustache engines** | predates modern bundlers | Vite/webpack + ES modules + SSR framework [frontend-rendering-js] |
| **Bearer tokens** (not OAuth2) for WS | simplicity/age | OAuth2 for third-party/delegated; keep scoped tokens for first-party [web-services-api] |
| **Two pub/sub systems** (events + hooks) | historical accretion | One well-designed event/hook bus [events-tasks, plugin-architecture] |
| **Per-component file access callbacks** | plugin flexibility | One central, typed authorization layer [file-storage] |
| **Order-as-CSV-string** (`course_sections.sequence`) | O(1) reorder writes | Numeric/fractional `position` column (keep the goal, gain integrity) [course-management] |

## The one-paragraph takeaway

Moodle's enduring strengths are **a small core with pluggable everything**, **a
context tree that unifies permissions/categorization/files**, **building one
artifact and reusing it across many consumers** (one API, one template, one
access chain, one file blob), and **a clean separation of synchronous
notification from deferred and scheduled work**. Its weaknesses are almost all
**consequences of portability and 20 years of back-compat** — global state,
convention-over-contract wiring, no DB-level integrity, dated frontend tooling.
For our Node/TypeScript LMS the strategy writes itself: **adopt the architectural
patterns, implement them with modern, typed, Postgres-native mechanisms**, and
skip to the end of the evolution arcs Moodle had to walk the long way.

## Status of the research phase

All planned subsystems are documented (see `README.md` notes map). Remaining
optional deep dives, each flagged as an open question in its note, **not** yet
done: enrolment plugin family in depth, the gradebook as a subsystem, the
repository subsystem, backup/restore. We are **not** starting the Node.js LMS
implementation — this synthesis is the bridge to that future phase, to revisit
when we do.
