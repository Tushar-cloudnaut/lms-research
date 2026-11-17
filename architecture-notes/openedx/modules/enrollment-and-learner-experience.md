# Open edX — Enrollment & the Learner Experience

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the overview, auth, and
> XBlocks/modulestore notes.
> Study method: source-first. Parallels Moodle's enrolment coverage.

## 1. Purpose

How does a learner get into a course, and what do they experience once in? This
covers the **enrollment** data model + lifecycle (the "participation" record,
separate from roles — established in the auth note), **enrollment modes** (free
vs paid tracks), **entitlements** (run-agnostic enrollment for programs), and the
**React-MFE learner surfaces** (dashboard → course home → courseware).

## 2. The enrollment data model

**`CourseEnrollment`** (`common/djangoapps/student/models/course_enrollment.py`,
table `student_courseenrollment`) is the central row (verified):
- Fields: `user` FK, `course` FK → **`CourseOverview`** (not the modulestore —
  see §7), `is_active`, `mode` (a track slug), `created`.
- **`unique_together = (user, course)`** — exactly *one* row per (user, course).
- **Soft unenroll:** no hard delete — `is_active=False` means "not enrolled."
  `unenroll()`/`deactivate()` flip the flag, preserving the row and its history.
- **Full audit history** via `simple_history` (`student_courseenrollment_history`
  table) — every change is recorded.

Supporting tables (verified):
- **`CourseEnrollmentAllowed`** — pre-authorize an *email* to enroll **before an
  account exists** (invitations, `auto_enroll`); consumed and linked to the user
  on enrollment.
- **`ManualEnrollmentAudit`** — tracks instructor/manual enrollments (who,
  state transition, reason).

**`CourseMode`** (`common/djangoapps/course_modes/models.py`) — a **track** offered
for a course: `(mode_slug, display_name, min_price, currency, expiration_datetime,
sku)`. Modes FK to `CourseOverview` too. Slugs: `audit`, `honor`, `verified`,
`professional`, `credit`, `masters`, `executive-education`, … Groupings (verified):
`AUDIT_MODES` (free), `VERIFIED_MODES` (paid, cert-eligible),
`UPSELL_TO_VERIFIED_MODES = [honor, audit]`. `CourseEnrollment.mode` is a string
expected to match one of the course's `CourseMode.mode_slug`s.

**Contrast with Moodle:** Moodle's enrolment is delivered by *enrol plugins*
(manual, self, cohort…) writing `user_enrolments` rows, with the *method* as the
pluggable axis. Open edX has a *single* `CourseEnrollment` row per (user, course)
with a **`mode`** (track) as the key axis — and "how you got enrolled" (self, API,
bulk, program) all funnel into one `enroll()` method rather than distinct plugins.

## 3. The enrollment lifecycle

`CourseEnrollment.enroll(user, course_key, mode=None, check_access=False, …)` is
the canonical entry point (verified). Flow:

```mermaid
flowchart TD
    START["enroll(user, course_key, mode)"] --> FILTER["openedx-filter:\nCourseEnrollmentStarted.run_filter\n(a plugin can raise PreventEnrollment)"]
    FILTER --> ACCESS{"check_access?"}
    ACCESS -->|yes| GATE["is_enrollment_closed\n-> has_perm('enrollment.enroll_in_course')\n-> has_access('enroll', course)\n+ is_course_full + already-enrolled"]
    ACCESS -->|no| ROW
    GATE --> ROW["get_or_create_enrollment\n(creates inactive row, links any CEA)"]
    ROW --> UPD["update_enrollment(is_active=True, mode=...)"]
    UPD --> SIG["fire events:\n- Django signal ENROLL_STATUS_CHANGE\n- openedx-event COURSE_ENROLLMENT_CREATED\n- analytics edx.course.enrollment.activated"]
```

- **`update_enrollment()` is the single chokepoint** for state changes; it detects
  activation/mode changes and emits the right events, including
  `COURSE_ENROLLMENT_CHANGED` / `COURSE_UNENROLLMENT_COMPLETED` and
  `ENROLLMENT_TRACK_UPDATED` (which schedules a grade recompute on track change).
- **Two parallel event systems fire** (verified): legacy **Django signals**
  (`ENROLL_STATUS_CHANGE`, `UNENROLL_DONE`) **and** the newer decoupled
  **openedx-events** (`COURSE_ENROLLMENT_CREATED/CHANGED`) — plus analytics
  tracking events. This is the same "two pub/sub systems coexisting" pattern we
  flagged in Moodle (events + hooks) and in Open edX's own request note.
- **All enrollment sources funnel through `enroll()`**: self-enroll (Enroll
  button), the enrollment REST API (MFE/mobile), instructor bulk enroll,
  CEA auto-enroll, and entitlement redemption.
- The **`enrollment.enroll_in_course`** bridgekeeper permission gates *creating* an
  enrollment and (per the auth note) delegates to `has_access('enroll', course)` —
  so enrollment reuses the same access engine.

## 4. Enrollment modes & the upgrade flow

- **audit (free)** vs **verified (paid, certificate-eligible)**: a course has
  `CourseMode` rows defining its tracks. The learner's current track is just the
  `mode` string on their single enrollment row.
- **Upgrading = `update_enrollment(mode='verified')`** — flips the string on the
  *same* row (never duplicated, thanks to `unique_together`), firing track-change
  events. `UPSELL_TO_VERIFIED_MODES` marks which starting modes can be upsold.
- **Upgrade deadline** = the verified `CourseMode._expiration_datetime`; after it,
  verified can't be purchased.
- **ID verification** (`lms/djangoapps/verify_student`) gates the verified
  *certificate*; **payment** lives in the external ecommerce service (referenced
  via the mode's `sku`). *(architecture only; payment internals out of scope)*

## 5. Entitlements — run-agnostic enrollment (for programs)

`CourseEntitlement` (`common/djangoapps/entitlements/models.py`, verified) is the
**right to enroll in one run of a course that has multiple runs** — the unit
programs sell:
- Keyed on `course_uuid` (the *course*, not a specific run), unlike
  `CourseEnrollment` which is pinned to a concrete `course_id` run.
- Unredeemed until the learner **picks a session**: `set_enrollment(enrollment)`
  links the entitlement to a concrete `CourseEnrollment` (created via
  `enroll(..., can_upgrade=True)` — a flag that exists *specifically* for
  entitlement session-selection).
- A `CourseEntitlementPolicy` encapsulates expiration/refund/regain windows.

So: **entitlement = "I own a seat in *some* run of this course"; enrollment = "I'm
in *this* run."** Moodle has no direct equivalent — it's tied to Open edX's
programs/multi-run model.

## 6. The learner experience — React MFEs over BFF APIs

The learner-facing UI is now largely **React micro-frontends** backed by
**backend-for-frontend (BFF) APIs** in edx-platform (verified):

```mermaid
flowchart LR
    DASH["frontend-app-learner-dashboard (MFE)"] -->|BFF| LH["lms/djangoapps/learner_home\nLearnerDashboardSerializer\n(enrollments + entitlements + programs + certs)"]
    DASH -->|click a course| LEARN["frontend-app-learning (MFE)"]
    LEARN -->|BFF| CHA["lms/djangoapps/course_home_api\noutline / dates / progress / metadata tabs"]
    LEARN -->|unit| CW["courseware: XBlock runtime\nrenders from modulestore (Mongo)"]
    LH --> CO[("CourseOverview (MySQL cache)")]
    CHA --> CO
```

- **Learner dashboard** (enrollment/program list): the `learner_home` BFF
  (`LearnerDashboardSerializer`) assembles the learner's enrollments, entitlements,
  CourseOverviews, program progress, and cert info into one JSON payload for the
  React dashboard MFE. (A legacy server-rendered `dashboard.py` still exists.)
- **Course home** (outline / dates / progress / updates tabs): the
  `course_home_api` app is explicitly a **BFF for the Learning MFE** — verified
  endpoints `outline/`, `dates/`, `progress/`, `course_metadata/`.
- **Courseware**: selecting a unit renders **XBlocks** via the runtime, pulling
  published content from the **modulestore** (the XBlocks/modulestore note).
- **Discovery**: the `course_about` page hosts the public description + **Enroll**
  button, which posts to the enrollment flow.

This is the dual-response model from the request note in action: the learner
surfaces are React MFEs consuming JSON BFF APIs, not server-rendered pages.

## 7. How it connects — and CourseOverview, the MySQL course cache

A `CourseEnrollment` row is the **join point** of four subsystems:
**user** (auth) + **course** (via CourseOverview) + **mode** (course_modes) +
**access** (`has_access('enroll')` to create, `is_enrolled` to consume).

The crucial glue is **`CourseOverview`**
(`openedx/core/djangoapps/content/course_overviews/models.py`, verified): a
**MySQL cached summary** of course metadata pulled from the Mongo modulestore, so
the dashboard/catalog/about pages don't hit Mongo for every course card. Both
`CourseEnrollment.course` and `CourseMode.course` FK to it (with
`db_constraint=False`/`DO_NOTHING` so enrollments survive overview regeneration). A
`VERSION` constant invalidates the cache on schema bumps; `get_from_id()` reloads
from the modulestore when stale.

**This is a key architectural pattern:** Open edX bridges its two data stores with
a **MySQL read-cache of Mongo content** — the relational side (enrollments, modes)
never FKs into Mongo directly; it FKs into `CourseOverview`, which *mirrors* the
Mongo course. It's the direct analog of Moodle's `modinfo` cached read model, but
across the SQL/Mongo boundary.

## Verified findings

- `CourseEnrollment` = one soft-deletable row per (user, course) with a `mode`
  slug, full `simple_history` audit; supported by `CourseEnrollmentAllowed` and
  `ManualEnrollmentAudit`. **[verified: `course_enrollment.py`]**
- `CourseMode` defines per-course tracks (audit/verified/…) with price + upgrade
  deadline; `CourseEnrollment.mode` references a mode slug. **[verified:
  `course_modes/models.py`]**
- `enroll()` runs an openedx-filter, access/full/already-enrolled checks, creates/
  activates the row, and fires **both** Django signals and openedx-events + an
  analytics event. All sources funnel through it. **[verified: `enroll()` read
  directly]**
- Upgrade = flip `mode` to verified on the same row (deadline from the mode's
  `_expiration_datetime`); ID verification gates the cert; payment is external.
  **[verified]**
- `CourseEntitlement` is a run-agnostic right to enroll (keyed on `course_uuid`),
  redeemed via `set_enrollment` into a concrete enrollment. **[verified:
  `entitlements/models.py`]**
- Learner surfaces are React MFEs over BFF APIs (`learner_home`,
  `course_home_api`); courseware renders XBlocks from the modulestore. **[verified:
  `course_home_api/urls.py`, `learner_home`]**
- `CourseOverview` is a MySQL cache of Mongo course metadata; enrollments/modes FK
  to it, bridging the SQL/Mongo split. **[verified: `course_overviews/models.py`]**

## Architectural observations & interpretations

- **One enrollment row + a `mode` axis is simpler than Moodle's enrol-plugin
  model** — and the single `enroll()` chokepoint (with filters/events) is clean.
  But Moodle's pluggable *methods* (self/cohort/LDAP/…) are more extensible for
  "how enrollment happens"; Open edX pushes that variety into callers + programs.
  *(interpretation/trade-off)*
- **Modes (tracks) encode a business model** (free vs paid, certificates,
  upgrade deadlines) that Moodle leaves to plugins/payment integrations. Open edX
  bakes the monetization model into the core enrollment schema — a product
  decision, reflecting edX's MOOC-marketplace origins. *(interpretation)*
- **Entitlements are a genuinely different concept** born of the programs/multi-run
  catalog — powerful for a course *marketplace*, likely overkill for a single
  institution's LMS. *(interpretation)*
- **`CourseOverview` (MySQL mirror of Mongo) is the pragmatic glue that makes the
  two-database split livable** — it's how the relational world references course
  content without touching Mongo. That it exists at all is evidence of the cost of
  the SQL/Mongo split (you must maintain a cache/mirror to bridge it). *(interp.,
  reinforces the modulestore note's trade-off)*
- **MFE + BFF is a clean separation** (React UI, thin per-surface JSON APIs) and
  the modern direction — at the cost of many small BFF apps to maintain.
  *(interpretation)*

## Open questions / not yet investigated

- The trailing `EnrollmentListView.post` → `api.add_enrollment` orchestration, and
  the entitlements REST API session-selection flow. *(open)*
- Exact `course_home_api` per-tab serializers and the `learner_home` view class.
  *(open)*
- Programs (`openedx.core.djangoapps.programs`) as a subsystem. *(open)*
- The `verify_student` ID-verification flow in depth. *(open)*
- Exact `COURSE_MODE_DEFAULTS` values (deployment config). *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Model enrollment as one membership record with a typed status + track** —
   Open edX's single `CourseEnrollment` (soft-delete `is_active`, `mode`, full
   history) is a clean baseline. Keep it separate from roles (both platforms agree).
2. **Funnel all enrollment creation through one service method with events** —
   `enroll()` with a filter hook + emitted events is a good pattern (one place for
   access checks, auditing, and side-effects). Use our single event bus, not two.
3. **Decide deliberately whether "enrollment tracks/monetization" belongs in core.**
   Open edX bakes free/paid tracks into the schema (its marketplace DNA); for an
   institutional LMS we might keep core enrollment simple and treat
   paid-tracks/certs as an optional module.
4. **If content lives in a flexible store, maintain a relational read-mirror** like
   `CourseOverview`. Even if we use Postgres+JSONB (not two DBs), a denormalized,
   indexed "course summary" table for dashboards/catalog is worth designing up
   front — the dashboard is read-heavy and shouldn't walk the content tree.
5. **Build learner surfaces as thin BFF APIs behind the frontend** — Open edX's
   `course_home_api`/`learner_home` per-surface JSON endpoints are a good model for
   a React frontend; keep them typed (our recurring API lesson).
6. **Entitlements/programs are probably YAGNI for v1** — adopt only if we're a
   multi-run course marketplace; otherwise direct enrollment is simpler.
