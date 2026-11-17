# Synthesis — Moodle vs Open edX → Sharpened Lessons for Our Node LMS

> Status: `done`
> Based on: the 11 Moodle notes (`architecture-notes/moodle/`, Moodle 4.5
> `MOODLE_405_STABLE`) and the 10 Open edX notes (`architecture-notes/openedx/`,
> `edx-platform` @ `release/teak.3`, commit `233d6522`).
> Audience: us, when we start designing our own Node.js / TypeScript LMS.
> **Reminder:** still the research phase. Nothing here is a design decision — it
> is the distilled, source-grounded insight to *inform* design later.

## How to read this

The Moodle synthesis (`../moodle/overview/synthesis-lessons-for-node-lms.md`) already
distilled Moodle's cross-cutting patterns. This note is the **capstone**: it puts
Moodle and Open edX side by side. They solve the *same* LMS problems with
*deliberately different* architectures, so the comparison is where the real
design insight lives — it separates "this is how LMSes must work" from "this is
one team's historical choice."

Every claim traces back to a subsystem note (named in brackets); those notes
carry the source file/line citations. Moodle notes live in
`architecture-notes/moodle/`; Open edX notes in `architecture-notes/openedx/`.

---

## The two architectures at a glance

| Dimension | Moodle | Open edX |
|-----------|--------|----------|
| Language / framework | PHP, no framework (hand-rolled) | Python / **Django** (two projects: `lms`, `cms`) |
| Process shape | one monolith, script-per-request | monolith **+** Celery workers **+** separate services **+** React MFEs |
| Content store | one relational DB (Postgres) | **split**: MySQL (relational) **+** MongoDB (modulestore) |
| Content model | activity *plugins*, rows in tables | **XBlocks** — components with scoped fields, versioned in Mongo |
| Extensibility | plugins (47 types) + Hooks API (PSR-14) + DI | **four axes**: XBlocks, Django-app plugins, `openedx-events`, `openedx-filters` |
| Authorization | **one** `has_capability()` over a context tree | **four** overlapping mechanisms (Django perms, `bridgekeeper`/rules, roles, enrollment checks) |
| Background work | DB-polling cron drains adhoc/scheduled tasks | broker-backed **Celery** (+ `instructor_task` DB status layer) |
| Frontend | server-rendered Mustache + AMD, single origin | **redirect to external React MFEs**, multi-origin, JWT+CORS |
| API | one `external_functions` registry, bearer tokens | **DRF** REST + **BFF** apps (`course_home_api`…), OAuth2/JWT |
| Install | `moodle-docker` (studied from source) | **Tutor** (evaluated; studied from source) |

The headline: **Moodle centralizes; Open edX decomposes.** Nearly every contrast
below is a facet of that one axis.

---

## Six themes where they diverge (and what it teaches us)

### 1. Centralization vs decomposition — the master axis

**Moodle** is one PHP monolith with one database, one access-control chain, one
template system, one worker. Simplicity and coherence come *for free*; you can
hold the whole system in your head. [project-structure, request-lifecycle]

**Open edX** splits aggressively: two Django projects, two databases, external
MFEs, external services, a broker + workers, and a dozen plugin packages pulled
from pip/npm. Each piece scales and deploys independently, but the *seams* become
the architecture. [oedx: architecture-overview, data-model, frontend-react-mfes]

**The lesson is not "pick one."** It's that **decomposition relocates complexity
into the boundaries** — cross-origin auth, config delivery, eventual consistency
between stores, service wiring. Moodle pays a scaling/coupling tax; Open edX pays
a boundary-complexity tax. For a *new* Node LMS:
- Start **monolith-first** (Moodle's coherence), but draw **clean internal module
  boundaries** (Open edX's discipline) so pieces can be extracted later.
- Only pay the distributed-systems tax where a real scaling or team-autonomy need
  justifies it — not by default.

### 2. One datastore vs a split datastore

**Moodle**: everything is relational. Course *structure* and course *content* are
rows; the `modinfo` cached read model turns the read-heavy course page into one
cache hit. [data-model, course-management]

**Open edX**: a hard **two-store split** — MySQL for enrollments/users/grades,
**MongoDB "modulestore"** for versioned course content (think "Git for courses":
`active_versions` → `structures` → `definitions`, with draft/published branches).
The two are bridged by **opaque keys** (course/usage keys as strings) with **no
foreign keys across the boundary**, and MySQL's `CourseOverview` is a *mirror* of
Mongo content kept for fast relational queries. [oedx: data-model,
xblocks-and-modulestore, enrollment-and-learner-experience]

**The lesson:** the split buys content versioning and authoring/publishing
workflows that are genuinely hard in a flat relational schema — but it costs you
**referential integrity and consistency at the seam** (the `CourseOverview`
mirror exists precisely to paper over it). Interesting observation: *both* systems
end up building a **cached/denormalized read model** for the hot path (Moodle's
`modinfo`, Open edX's `CourseOverview`). That convergence is a strong signal.
- **Adopt** a dedicated read model for the course-view hot path regardless of
  storage choice.
- **Default to one Postgres** with real FKs; reach for content versioning via
  Postgres (JSONB + explicit version rows) before splitting stores. Only split if
  authoring/versioning demands outgrow it — and if you do, own the consistency
  bridge deliberately, don't discover it.

### 3. One authorization mechanism vs four

This is the sharpest contrast in the whole study.

**Moodle**: a *single* question — `has_capability($capability, $context)` —
resolved along a context tree (system → category → course → module). One
mechanism, reused by web pages, web services, and file serving. Easy to reason
about; the risk is a *forgotten* check. [access-control, web-services-api]

**Open edX**: **four overlapping** mechanisms coexist — Django's model perms,
`bridgekeeper`/`rules` predicate objects, a bespoke course/org **roles** system
(`student/roles.py`), and **enrollment-state** checks (`courseware/access.py`).
Answering "can this user do X" can require consulting several of them. Power and
flexibility, at the cost of "where is this actually decided?" [oedx:
auth-and-authorization]

**The lesson is loud:** **converge on one authorization model.** Moodle's
single-question design is the better idea; Open edX shows what accretion does to
authz over time. For the Node LMS:
- **Adopt** Moodle's "one typed question, context-scoped" model
  (`can(user, action, resource)`), resolved along an ancestry path.
- **Avoid** letting a second and third mechanism grow alongside it. If a new
  requirement doesn't fit, extend the one model, don't add a parallel one.

### 4. Extensibility: a tidy spine vs four parallel axes

**Moodle**: one plugin spine reused everywhere (47 types), now with a typed Hooks
API (PSR-14) + DI container. The *mechanism* evolved (convention → class
callbacks → typed hooks) but it stayed **one spine**. [plugin-architecture]

**Open edX**: **four distinct extension axes**, each with its own model —
**XBlocks** (content components + asides), **Django-app plugins** (whole apps
auto-discovered via entry points + `edx-django-utils`), **`openedx-events`** (a
signal/event-bus for reacting), and **`openedx-filters`** (synchronous
pipeline interception). Each is well-designed on its own; together they're a lot
to learn. [oedx: extension-model, xblocks-and-modulestore]

**The lesson:** both prove the *core-plus-pluggable* strategy is the backbone of
a long-lived LMS — but Open edX shows the cost of letting extension *grow by
accretion* into several parallel systems. Notably, both ended up with a
pub/sub split between "notify asynchronously" (events) and "intercept
synchronously" (filters / hooks) — another convergence worth heeding.
- **Adopt** the core-plus-plugins backbone from day one (both agree).
- **Adopt** the events-vs-filters distinction, but implement it as **one** typed
  bus with two modes, not two libraries.
- **Adapt** XBlocks' best idea — **field scopes** (a content component declaring
  which of its data is per-user, per-course, shared, preferences) that route to
  storage automatically. That's a genuinely good abstraction worth stealing even
  if we don't copy XBlocks wholesale.

### 5. Background work: cron-polling vs a real broker

**Moodle**: one `cron` process polls the DB and drains adhoc + scheduled tasks;
retries/backoff via DB columns. Simple, no extra infra, but latency- and
scale-bounded by polling. [events-tasks-background]

**Open edX**: broker-backed **Celery** (Redis/RabbitMQ) with real workers and
queues, **celery-beat** for schedules, plus an `instructor_task` layer that mirrors
long-running job status into MySQL so the UI can show progress. [oedx:
background-processing-celery]

**The lesson:** the Moodle synthesis already said "adopt a real queue over cron
polling" — **Open edX is the worked example of that recommendation.** But Open edX
adds a subtlety worth copying: a **DB-backed status/progress layer on top of the
queue** (`instructor_task`) so users get visibility into long jobs. A raw broker
gives you execution; it doesn't give you a queryable "is my export done yet?"
- **Adopt** a real broker-backed queue (BullMQ/Redis) — confirmed by both.
- **Adopt** a thin DB status-and-progress table over the queue for user-facing
  long jobs (Open edX's refinement).
- **Keep** the three-way split Moodle teaches: notify (sync) vs defer (job) vs
  schedule (recurring).

### 6. Frontend: one server-rendered origin vs decoupled SPAs

**Moodle**: server-rendered Mustache + AMD modules, one origin. The same Mustache
template renders on server *and* client. Cohesive; no cross-origin problem exists.
[frontend-rendering-js]

**Open edX**: the monolith **302-redirects** the browser to external **React
MFEs** on *other origins*, which then call back over JSON with a **JWT cookie +
CORS + shared CSRF domain**. In Teak, courseware is MFE-by-default; the legacy
Mako frontend survives for preview/unmigrated pages. The hard part isn't React —
it's the **boundary plumbing** (config-delivery endpoint, credentialed CORS, token
auth that survives cross-origin). [oedx: frontend-react-mfes, apis-and-mfe-contract,
auth-and-authorization]

**The lesson:** decoupling the frontend buys independent deploys and team
autonomy but **moves complexity into the origin boundary** — the single biggest
"accidental" cost in Open edX's model. Both systems, however, agree on one deeper
principle: **treat your own frontend as just another API client**
(Moodle via `external_functions` serving its AJAX; Open edX via BFFs serving MFEs).
- **Adopt** "frontend is an API client / one typed API for all consumers" — both
  agree, and the Moodle synthesis already flagged it.
- **Prefer a single-origin SSR app** (Next.js/Remix) unless independent-deploy
  needs are real; it gives Moodle's "shared server/client rendering" natively and
  skips Open edX's entire cross-origin tax.
- **If** we ever go multi-origin, copy Open edX's **runtime config endpoint**
  (build once, configure per environment/tenant at boot) and budget for CORS/CSRF/
  JWT up front.

---

## Where they agree (the strongest signals)

When two independently evolved, architecturally opposite LMSes land on the *same*
idea, that idea is probably intrinsic to the domain — weight it heavily.

| Converged idea | Moodle | Open edX | Takeaway |
|----------------|--------|----------|----------|
| **Core + pluggable everything** | 47 plugin types | XBlocks + app plugins + events/filters | Non-negotiable backbone for a long-lived LMS |
| **A cached/denormalized read model for the course hot path** | `modinfo` | `CourseOverview` | Build one regardless of storage |
| **Frontend is just an API client** | AJAX over `external_functions` | MFEs over BFFs | One typed API for all consumers |
| **Split sync-notify from async-defer** | events vs adhoc tasks | `openedx-filters` vs `openedx-events`/Celery | Two modes, ideally one bus |
| **Context/hierarchy-scoped authority** | context tree | course/org roles + access | Permissions resolved along an ancestry, not flat |
| **Enrollment ≠ roles** | distinct enrol vs role tables | `CourseEnrollment` (mode) vs roles | Participation and authority are different concerns |

## Where Open edX sharpens (or reverses) a Moodle lesson

| Topic | Moodle synthesis said | Open edX evidence | Sharpened lesson |
|-------|-----------------------|-------------------|------------------|
| Background jobs | "real queue over cron polling" | Celery + `instructor_task` status layer | …and add a DB status/progress layer for long user-facing jobs |
| Authorization | "centralize into one typed mechanism" | four parallel mechanisms = confusion | Strong confirmation: resist a second authz model at all costs |
| Content model | (relational rows + plugins) | XBlock field scopes + Mongo versioning | Steal **field scopes** and first-class **content versioning**; skip the two-store split unless forced |
| Extension wiring | "typed interfaces + registry" | entry-point app plugins + events + filters | Good, but keep it **one** bus/registry, not four systems |
| Frontend tooling | "SSR framework, one API" | decoupled MFEs + cross-origin tax | Confirms "API-first"; cautions against multi-origin SPAs without a real need |
| Data integrity | "Postgres FKs, not app-enforced" | opaque-key bridge, no cross-store FK | Even stronger: a split store *forces* you to give up FKs at the seam |

## The one-paragraph takeaway

Moodle and Open edX are two valid answers to the same problem, sitting at opposite
ends of a **centralize ↔ decompose** axis. Moodle's strength is coherence — one
store, one authz question, one plugin spine, one origin — bought at a
scaling/coupling cost. Open edX's strength is independent evolution — split stores,
MFEs, Celery, four extension axes — bought at a boundary-complexity cost
(cross-origin auth, eventual consistency, "where is this decided?"). Where they
*agree* (core-plus-plugins, a cached course read model, frontend-as-API-client,
sync-notify vs async-defer, hierarchy-scoped authority, enrollment ≠ roles) is the
durable core of LMS engineering. For our Node/TypeScript LMS the strategy is:
**take Moodle's coherence as the default** (one Postgres with real FKs, one typed
authz model, a monolith with clean module seams), **borrow Open edX's best
individual mechanisms** (content versioning, XBlock-style field scopes, a
broker-backed queue with a status layer, a runtime-config endpoint), and **treat
Open edX's decomposition as opt-in, justified by real scale, not adopted by
default** — skipping to the end of the evolution arcs both systems had to walk the
long way.

## Status of the research phase

Both reference implementations are now studied and documented:
- **Moodle** — 11 notes + synthesis (`architecture-notes/moodle/`), from a running
  instance + source.
- **Open edX** — 10 notes + this cross-cutting synthesis
  (`architecture-notes/openedx/`), from source (`release/teak.3`), with
  running-instance-only facts explicitly flagged.

This closes the research phase's planned scope. We are **not** starting the
Node.js LMS implementation — these two syntheses are the bridge to that future
phase, to revisit when we begin designing.
