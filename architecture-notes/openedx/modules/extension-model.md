# Open edX — Extension Model (how Open edX is extended)

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX overview, request,
> modulestore, auth, and enrollment notes.
> Study method: source-first. The framework libraries (openedx-events,
> openedx-filters, edx-django-utils plugins, XBlock SDK) are **external pip
> packages** — documented from in-tree *declarations, call sites, and config*,
> and flagged. Direct parallel to the Moodle **plugin-architecture** note.

## 1. Purpose

How do you extend Open edX without editing core? This is the counterpart to
Moodle's plugin-architecture note. Open edX extends along **four distinct axes**,
and — like Moodle — carries an *older* and a *newer* generation side by side. The
newest (and most interesting) is the **Open edX Hooks Extension Framework**:
**events** (notify) + **filters** (modify/halt), with events optionally crossing
service boundaries over an **event bus** — something Moodle's monolith has no
equivalent of.

## 2. The four extension axes

```mermaid
flowchart TB
    subgraph Content["AXIS A — content"]
        XB["XBlocks (xblock.v1)\npluggable component TYPES"]
        AS["XBlockAsides (xblock_asides.v1)\ndecorate EVERY block (tagging, extras)"]
    end
    subgraph Apps["AXIS B — code"]
        DJ["Django-app plugins\n(lms.djangoapp entry point + plugin_app dict)\nURLs + settings + signals"]
    end
    subgraph Hooks["AXES C+D — the Hooks Extension Framework"]
        EV["openedx-events (NOTIFY)\ntyped versioned signals, fire-and-forget\n+ EVENT BUS (cross-service async)"]
        FI["openedx-filters (MODIFY/HALT)\nconfigured pipelines that transform data\nor raise Prevent* to stop a flow"]
    end
    CORE["edx-platform core\n(declares + sends + runs; framework is external pip)"]
    CORE --> XB & AS & DJ & EV & FI
```

| Axis | Mechanism | What it extends | Moodle analog |
|------|-----------|-----------------|---------------|
| **A. XBlocks** (`xblock.v1`) + **asides** (`xblock_asides.v1`) | entry points | new content component types; asides decorate *every* block | activity module plugins; cross-cutting subplugins/tagging |
| **B. Django-app plugins** (`lms.djangoapp` + `plugin_app`) | entry points + edx-django-utils | pip packages mounting as apps (URLs/settings/signals) | Moodle plugin types |
| **C. openedx-events** | typed signals (+ event bus) | react to "something happened" (can't change flow) | Moodle events/observers + the *event* side of Hooks API |
| **D. openedx-filters** | configured pipelines | transform data or halt a flow | Moodle Hooks API / callbacks that alter behavior |

### Axis A — XBlocks + asides (recap + the aside half)
XBlocks (the content component model) are registered via the `xblock.v1` entry
point — covered fully in the modulestore note. The *aside* half is the
cross-cutting extension: **`XBlockAside`** plugins (registered via
`xblock_asides.v1`, verified in `setup.py`) attach extra behavior/data to **every**
block without modifying it (e.g. tagging). The LMS runtime
(`lms/djangoapps/lms_xblock/runtime.py`) decides which asides decorate a block
(`lms_applicable_aside_types`) and wraps their output; a `ConfigurationModel`
(`XBlockAsidesConfig`) can disable asides for specific block types. So: XBlocks =
"add a new component type," asides = "decorate all components."

### Axis B — Django-app plugins (recap)
Pip packages advertise an `lms.djangoapp`/`cms.djangoapp` entry point and a
declarative `plugin_app` dict (URLs/settings/signals), auto-discovered by
`edx_django_utils.plugins` at startup. **Fully covered in the request-lifecycle
note** — relevant here because `plugin_app`'s `PluginSignals` is the clean way for
a plugin to subscribe to the openedx-events below.

## 3. Axis C — openedx-events (the "notify" half)

**Typed, versioned, fire-and-forget events.** Each is an `OpenEdxPublicSignal`
with a dotted versioned `event_type` and a **typed `attrs` payload** (not loose
kwargs). Receivers **cannot change the caller's behavior** — they're notifications.

Verified send sites in edx-platform:
- `COURSE_ENROLLMENT_CREATED` / `CHANGED` / `COURSE_UNENROLLMENT_COMPLETED` — in
  `course_enrollment.py` (`enroll()`/`update_enrollment()`), with typed payloads
  (`CourseEnrollmentData`, `UserData`, `UserPersonalData`).
- `SESSION_LOGIN_COMPLETED` (login), `STUDENT_REGISTRATION_COMPLETED` (register),
  `COURSE_ACCESS_ROLE_ADDED/REMOVED` (roles).

Each call site carries `# .. event_type: org.openedx.learning...v1` doc markers
(feeding Open edX's event catalog tooling). A plugin **receives** an event via a
Django-signal receiver (`SIGNAL.connect(...)`, `@receiver`, or the `plugin_app`
`PluginSignals` config).

### The two-pub/sub pattern (same as Moodle)
The *older* raw `django.dispatch.Signal`s still coexist
(`student/signals/signals.py`: `ENROLL_STATUS_CHANGE`, `UNENROLL_DONE`,
`ENROLLMENT_TRACK_UPDATED` — untyped, args-in-comments). The enrollment code fires
**both** the legacy signal *and* the typed openedx-event at once. This is exactly
Moodle's pattern of an older callback/observer layer running beside the newer
typed Hooks API — a recurring "evolving mechanism, bridged legacy" theme across
both platforms.

### The EVENT BUS — cross-service async (no Moodle equivalent)
The big architectural leap: the *same* typed events can be serialized and
published to a **Kafka/Redis event bus** for **asynchronous, cross-service**
delivery — events cross process/service boundaries, not just in-process receivers.
Verified in settings:
- `EVENT_BUS_PRODUCER_CONFIG` (`lms/envs/common.py`) maps each `event_type` →
  `{topic: {event_key_field, enabled}}` (most default `enabled: False` or a
  derived toggle; production merges YAML overrides via `merge_producer_configs`).
- `EVENT_BUS_PRODUCER = 'edx_event_bus_redis.create_producer'`,
  `EVENT_BUS_CONSUMER`, `EVENT_BUS_TOPIC_PREFIX` (devstack) select the backend.

So a single `COURSE_ENROLLMENT_CREATED.send_event(...)` can fan out to in-process
receivers **and** (if its topic is enabled) onto the bus for the credentials or
analytics *service* to consume asynchronously. **Moodle, a monolith, has nothing
like this** — its events are strictly in-process. This is Open edX's clearest
modern-distributed-architecture divergence.

## 4. Axis D — openedx-filters (the "modify / halt" half)

**Synchronous, in-line pipeline hooks.** Unlike events, a filter runs *inside* the
caller's flow and can **(a) transform** the data passing through it or **(b) HALT**
the flow by raising a control exception. A filter type (a versioned string) maps
in `OPEN_EDX_FILTERS_CONFIG` to an ordered list of **pipeline step classes**
(subclasses of external `PipelineStep`, each implementing `run_filter(...)`); the
framework chains them, feeding each step's output to the next.

Verified call sites (each wrapped in try/except for its halt exception):
- `CourseEnrollmentStarted.run_filter(user, course_key, mode)` at the top of
  `enroll()` — **returns reassigned `user, course_key, mode`** (proof it can mutate
  inputs); `PreventEnrollment` → `EnrollmentNotAllowed`.
- `CourseUnenrollmentStarted` (unenroll), `StudentLoginRequested` (login →
  `PreventLogin`), `StudentRegistrationRequested` (register → `PreventRegistration`
  with a status code), plus render-time filters (dashboard, course-about,
  certificate).

The `test_filters.py` steps make the two powers concrete (verified): a step that
`return {"mode": "honor"}` (rewrites the enrollment mode — **modify**), and a step
that `raise CourseEnrollmentStarted.PreventEnrollment()` (**halt**). Config maps
type→steps: `OPEN_EDX_FILTERS_CONFIG[<type>]['pipeline'] = ['path.to.Step', ...]`;
setting it to `{}` disables filtering.

**This is the closest analog to Moodle's Hooks API** — both let a plugin alter
core behavior at a defined point. The mechanics differ: Moodle dispatches a typed
*hook object* that observers mutate; openedx-filters runs a *configured pipeline*
that transforms data or halts. Same intent (extensible, typed-ish alteration
points), different shape.

## 5. Synthesis — the honest Moodle ↔ Open edX mapping

```mermaid
flowchart LR
    subgraph OEX["Open edX — 4 axes"]
        A1["XBlocks + asides"]
        A2["Django-app plugins"]
        A3["openedx-events (notify)\n+ EVENT BUS (cross-service)"]
        A4["openedx-filters (modify/halt)"]
        A5["(legacy raw Django signals)"]
    end
    subgraph MDL["Moodle — mechanisms"]
        M1["activity module plugins (mod_*)"]
        M2["plugin types (blocks/local/auth...)"]
        M3["events + observers"]
        M4["Hooks API (typed hook objects)"]
        M5["(legacy lib.php callbacks)"]
    end
    A1 --- M1
    A2 --- M2
    A3 --- M3
    A4 --- M4
    A5 --- M5
```

Three honest takeaways:
1. **Both platforms split "notify" from "modify"** — Open edX cleanly into two
   packages (events = immutable notifications; filters = mutate/halt), Moodle into
   events/observers vs the Hooks API. Open edX's *package-level* separation is
   arguably clearer than Moodle's.
2. **Both carry a legacy + modern generation side by side** (raw Django signals vs
   openedx-events; `lib.php` callbacks vs Hooks API) — the same bridged-legacy
   reality.
3. **The event bus is the sharpest divergence.** Open edX can publish typed events
   *across services* asynchronously (Kafka/Redis); Moodle's monolith cannot. This
   is the single biggest architectural difference the extension model reveals, and
   it's the direct consequence of Open edX being a distributed system while Moodle
   is a monolith.

## Verified findings

- Four extension axes: XBlocks + asides (`xblock.v1`/`xblock_asides.v1`),
  Django-app plugins (`lms.djangoapp` + `plugin_app`), openedx-events, and
  openedx-filters. **[verified: `setup.py`, `lms_xblock/runtime.py`, call sites]**
- **openedx-events** are typed versioned `OpenEdxPublicSignal`s sent via
  `.send_event()` with `attrs` payloads; fire-and-forget; received via Django
  receivers / `PluginSignals`. **[verified: `course_enrollment.py`, `login.py`,
  `student/signals/signals.py`]**
- **Legacy raw Django signals coexist** with the typed events (both fired in the
  same enrollment code). **[verified]**
- **Event bus**: `EVENT_BUS_PRODUCER_CONFIG` maps events→topics; `EVENT_BUS_PRODUCER/
  CONSUMER` select Kafka/Redis for cross-service async delivery. **[verified:
  `common.py`, `devstack.py`, `production.py`]**
- **openedx-filters** are configured pipelines (`OPEN_EDX_FILTERS_CONFIG` → ordered
  `PipelineStep`s) that **transform data** (return reassigned values) or **halt**
  (raise `Prevent*`). **[verified: `enroll()` run_filter + `test_filters.py`]**
- Framework machinery is in external pip packages; edx-platform supplies
  declarations, call sites, and config. **[verified: imports; flagged]**

## Architectural observations & interpretations

- **The events/filters split is a clean, well-named design** — "notify vs modify"
  as two separate packages is easier to reason about than one mechanism doing
  both. A point in Open edX's favor over Moodle's somewhat overlapping
  events-vs-hooks story. *(interpretation)*
- **The event bus is genuinely forward-looking** — typed, versioned,
  cross-service async events are exactly what a modern microservice/event-driven
  platform wants. It's also *optional* (most topics default off), so Open edX can
  run monolithically or event-driven. Strong idea. *(interpretation)*
- **Four axes is more surface area than Moodle's model** — XBlocks, app plugins,
  events, filters (plus legacy signals) is a lot to learn, and the boundaries
  between "use an event vs a filter vs a signal" require judgment. More powerful,
  less unified. *(interpretation/trade-off)*
- **Entry points + external framework packages** keep core clean (extension
  machinery is pip-installed, not in-tree) — cleaner than Moodle's in-tree
  everything, at the cost of a large dependency graph (openedx-events,
  openedx-filters, edx-django-utils, edx-event-bus-*, XBlock…). *(interpretation)*

## Open questions / not yet investigated

- Framework internals (`OpenEdxPublicSignal`, `PipelineStep`, event-bus producer/
  consumer) — all external pip packages. *(open)*
- The full event-bus consumer side (a separate service consuming topics) — only
  the producer config is in edx-platform. *(open)*
- The complete catalog of defined events/filters (large; lives in the
  openedx-events/openedx-filters packages). *(open)*
- XBlock aside authoring in depth (how a real aside like tagging is built). *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Split "notify" from "modify" explicitly, like openedx-events vs
   openedx-filters.** Have one typed **event** bus (fire-and-forget) *and* a
   distinct **filter/pipeline** mechanism (can transform/veto) — don't conflate
   them. This is cleaner than a single do-everything hook, and TypeScript makes
   both typable.
2. **Design events as typed + versioned from day one** (`event_type` + a typed
   payload schema). Open edX's versioned event contracts are what make them safe to
   consume across services and over time.
3. **Make cross-service delivery optional but designed-in.** Even if we start as a
   modular monolith, model events so they *can* go on a bus (Kafka/NATS/Redis)
   later without rewriting producers — Open edX's "same event, in-process or on the
   bus, toggled per topic" is the pattern to copy.
4. **Prefer a package-manager + manifest plugin model** (Open edX entry points /
   our npm packages + typed manifest) over directory conventions — reinforces the
   request-lifecycle lesson.
5. **But keep the number of extension axes small and well-bounded.** Open edX's
   four-plus-legacy axes are powerful but a lot to learn; a greenfield LMS can
   likely serve content-components, app-modules, events, and filters with fewer,
   clearly-scoped mechanisms and typed contracts throughout.
