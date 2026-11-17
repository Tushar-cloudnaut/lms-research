# Open edX — Authentication & Authorization

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX overview + request notes.
> Study method: source-first. Several auth libraries are **external pip packages**
> (django-oauth-toolkit, python-social-auth, edx-drf-extensions, bridgekeeper,
> edx-rbac) — documented from usage + config, and flagged.
> Parallels the Moodle **access-control** note for direct comparison.

## 1. Purpose

Who are you (authentication), and what can you do (authorization)? Open edX
answers both quite differently from Moodle — and crucially adds a dimension Moodle
(a single monolith) doesn't have: **cross-service auth via OAuth2 + JWT**, because
Open edX is a monolith talking to separate services and React MFEs.

## 2. Authentication — "who are you"

### Identity model
Open edX uses Django's stock `auth_user` as the identity row and extends it with a
**one-to-one `UserProfile`** (table `auth_userprofile`, in
`common/djangoapps/student/models/user.py`) holding name/country/etc. Same idea as
Moodle's `user` table, but split across Django's base user + a profile row.
*(verified)*

### Session login (the first-party path)
`openedx/core/djangoapps/user_authn/views/login.py` `login_user()` is the login
REST endpoint the **Authn MFE** calls. It authenticates first-party credentials
(or hands off to SSO), then establishes a **Django session** and, via
`set_logged_in_cookies()`, writes the session cookie **plus split JWT cookies** for
MFEs. Session auth is hardened by `SafeSessionMiddleware` +
`CacheBackedAuthenticationMiddleware` (from the request-lifecycle note). *(verified)*

### Third-party auth / SSO
`common/djangoapps/third_party_auth/` wraps **python-social-auth** (external). A
configurable **pipeline** (`SOCIAL_AUTH_PIPELINE`) runs after the external IdP
authenticates: it can pause, bounce the user through edX registration/linking, and
resume. Providers: SAML (`saml.py`), OAuth backends (Google etc.), and LTI
(`lti.py`) as an identity source. This is the equivalent of Moodle's pluggable auth
plugins — here built on a social-auth pipeline. *(verified; social-auth external)*

## 3. OAuth2 + JWT — the cross-service dimension (the big difference from Moodle)

This is what a single-monolith Moodle has no equivalent of: **edx-platform is
itself an OAuth2 provider** and issues **JWTs** that MFEs and sibling services
present back to it.

- `openedx/core/djangoapps/oauth_dispatch/` is the provider layer, built on
  **django-oauth-toolkit** (DOT, external). It exposes the token endpoint and
  mints both opaque access tokens and **JWT-formatted** ones.
- `oauth_dispatch/jwt.py` is the JWT factory (verified): `create_jwt_for_user()`
  and `_create_jwt()` build a payload with `iss`/`aud`, `exp`/`iat`,
  `preferred_username`, `scopes`, `sub` (anonymized id), and **scope-gated
  claims**: `user_id`, `email`, `name` (from `UserProfile`), and notably
  `administrator = user.is_staff`, `superuser = user.is_superuser`, plus a
  cross-service `roles` claim built by external `edx_rbac`. Signed symmetric
  (`JWT_SECRET_KEY`) or asymmetric (`JWT_PRIVATE_SIGNING_JWK`) — asymmetric is
  forced for restricted third-party clients.
- **Verification** is external: DRF's `JwtAuthentication` and the split-cookie
  `JwtAuthCookieMiddleware` live in **edx-drf-extensions**. The middleware
  reassembles the JWT from `edx-jwt-cookie-header-payload` +
  `edx-jwt-cookie-signature` cookies so browser MFE requests authenticate by JWT.
  `JWT_AUTH` config (issuer, audience, keys, cookie names) is in
  `lms/envs/common.py` (verified present: `JWT_AUTH_COOKIE = 'edx-jwt-cookie'`,
  etc.).

```mermaid
flowchart LR
    MFE["React MFE / mobile"] -->|JWT (split cookies)| LMS
    SVC["services: forum, discovery,\necommerce, credentials"] -->|OAuth2 token -> JWT| LMS
    LMS["edx-platform (OAuth2 PROVIDER)\noauth_dispatch + jwt.py"]
    LMS -->|verify via edx-drf-extensions\nJwtAuthentication (JWT-first), then session| VIEW["DRF view"]
    BROWSER["server-rendered page"] -->|Django session\n(SafeSession + CacheBackedAuth)| VIEW
```

**Architectural point:** auth is **dual** — session (first-party web) and
JWT/OAuth2 (MFEs + services) — and the monolith is the identity authority for the
whole distributed system. Moodle's web services issue tokens too, but Moodle's own
UI is server-rendered from the monolith; Open edX has pushed auth across a service
boundary.

## 4. Authorization — "what can you do" (multiple overlapping mechanisms)

Here's the honest, important contrast with Moodle. Moodle has **one** unified
capability system (`has_capability` resolving roles along a context tree). Open edX
has **four overlapping mechanisms** that largely delegate into each other:

| # | Mechanism | Where | What it covers |
|---|-----------|-------|----------------|
| a | Django `is_staff` / `is_superuser` | the `auth_user` row | global admin |
| b | **Course/Org roles** → `course_access_role` table | `common/djangoapps/student/roles.py` | `CourseStaffRole`, `CourseInstructorRole`, `CourseBetaTesterRole`, `OrgStaffRole`, `GlobalStaff`, `data_researcher`, … |
| c | **`has_access(user, action, obj)`** | `lms/djangoapps/courseware/access.py` | the central "can user do X on this course/block" — closest analog to `has_capability` |
| d | **bridgekeeper rules** + Django `user.has_perm` | `*/permissions.py`, `courseware/rules.py` | newer named permissions (e.g. `instructor.override_grades`) |

### (b) Course roles — the `course_access_role` table
`CourseAccessRole` (table `student_courseaccessrole`) stores `(user, org,
course_id, role)` — a blank `course_id` means an **org-wide** role. `roles.py`
defines the hierarchy (`CourseStaffRole`, `CourseInstructorRole`, etc.) with
`RoleBase.has_user()` consulting a per-user **`RoleCache`** (preloaded
`CourseAccessRole` rows, so checks don't hit the DB each time). *(verified)* This
is structurally like Moodle's `role_assignments`, but **there is no context tree
with inheritance** — roles are scoped to a course or an org, not nested contexts.

### (c) `has_access()` — the central gate
`has_access(user, action, obj, course_key=None)` (verified, `access.py`) is a
**dispatcher** by object type (`CourseBlock` → `_has_access_course`, `XBlock` →
`_has_access_to_block`, etc.) returning an **`AccessResponse`** (truthy = allowed,
and carries the *reason* when denied — `StartDateError`,
`EnrollmentRequiredAccessError`, …). `_has_access_course.can_load()` runs a layered
gate **in order** with a **staff bypass re-checked at each failed layer**:
visibility (`visible_to_staff_only`) → course start date → prerequisites →
expiry. `_has_access_to_block` does the per-XBlock version (group/partition gating
→ staff bypass → `visible_to_staff_only` → per-block release date). This is the
closest thing to Moodle's `has_capability`, but it's **course/content-specific**,
not a general capability resolver.

### (d) bridgekeeper — and the honest overlap
Newer code registers named permissions into the external **bridgekeeper** engine,
checked via Django's `user.has_perm(name, course)`. Verified in
`instructor/permissions.py`: e.g.
`perms['instructor.override_grades'] = HasAccessRule('staff')`,
`perms['instructor.research'] = is_staff | HasRolesRule('data_researcher')`. But
`courseware/rules.py` shows these rules **delegate right back**: `HasAccessRule`
calls `has_access(...)`, `HasRolesRule` calls `CourseRole(...).has_user(...)`. So
bridgekeeper is a *newer facade* over the *older* `has_access` + `course_access_role`
mechanisms — they overlap rather than compose.

> **The key architectural contrast, stated plainly:** answering "can user X do Y
> in course Z?" in Open edX may route through `is_staff`, a `CourseAccessRole`
> lookup, `has_access(...)`, or `user.has_perm('instructor.foo', course)` depending
> on the code path — and the newest layer (bridgekeeper) mostly delegates into the
> older ones. There is **no single unified capability-over-context-tree model** the
> way Moodle resolves everything through `has_capability`. This is accumulated
> history, not a single design. *(interpretation, strongly supported by the code)*

## 5. The scenario — learner opens an enrolled course, then hits staff-only / unreleased content

Parallel to the Moodle note's scenario (verified across `access.py` /
`access_utils.py`):

```mermaid
sequenceDiagram
    autonumber
    actor L as Learner
    participant MW as middleware (session / JWT)
    participant V as courseware view
    participant HA as has_access()
    participant EN as CourseEnrollment
    participant B as block access

    L->>MW: request a course unit
    MW->>V: request.user established (session or JWT)
    V->>HA: has_access(user, 'load', course)
    HA->>HA: visible_to_staff_only? -> start date? (check_start_date) -> prereqs
    V->>EN: check_enrollment -> CourseEnrollment.is_enrolled  (SEPARATE gate)
    EN-->>V: enrolled -> continue / not -> EnrollmentRequiredAccessError
    V->>B: has_access(user, 'load', block)
    B->>B: group/partition -> STAFF BYPASS -> visible_to_staff_only -> block start date
    B-->>V: AccessResponse (StartDateError / allowed / staff-only denied)
```

- **Course visibility + start date** is checked by `has_access('load', course)` —
  but note it does **not** check enrollment.
- **Enrollment is a separate gate** (`CourseEnrollment.is_enrolled`), enforced by
  the view — deliberately decoupled so block loads don't repeatedly hit the
  enrollment table.
- **Staff-only content** fails `_visible_to_nonstaff_users`; **unreleased content**
  fails `check_start_date` → `StartDateError`; **course staff** pass via the staff
  bypass. Beta testers get early access via `CourseBetaTesterRole` +
  `days_early_for_beta`.

## 6. Enrollment vs roles (the same split as Moodle)

Two tables, two meanings — exactly paralleling Moodle's enrolment-vs-roles split:
- **Enrollment** = `CourseEnrollment` (`student/models/course_enrollment.py`, table
  `student_courseenrollment`): "this user is a *learner participating* in this
  run," with `is_active` (soft unenroll) and `mode` (audit/verified/…).
- **Roles** = `CourseAccessRole` (table `student_courseaccessrole`): "this user is
  *course team* (staff/instructor/…)."

A user can be enrolled without a role (ordinary learner), hold a role without
enrolling (an org admin), or both. Access checks consult **roles** for power and
**enrollment** separately for participation. *(verified)*

## Verified findings

- Identity = Django `auth_user` + one-to-one `UserProfile` (`auth_userprofile`).
  **[verified: `student/models/user.py`]**
- Login via `user_authn` sets a Django session + split JWT cookies; SSO via
  `third_party_auth` (python-social-auth pipeline). **[verified; social-auth
  external]**
- edx-platform is an **OAuth2 provider** (DOT) issuing JWTs with user/email/roles/
  admin claims (`oauth_dispatch/jwt.py`); verification via edx-drf-extensions
  `JwtAuthentication` + split-cookie middleware; dual JWT-then-session auth.
  **[verified in-tree factory; verification side external — flagged]**
- Authorization is **four overlapping mechanisms**: `is_staff`/`is_superuser`;
  `course_access_role` roles (`roles.py` + `RoleCache`); the central
  `has_access()` dispatcher; and bridgekeeper named perms that **delegate back**
  into `has_access`/`CourseRole`. No unified context-tree capability model.
  **[verified: `access.py`, `roles.py`, `instructor/permissions.py`,
  `courseware/rules.py`]**
- Scenario: session/JWT auth → `has_access('load', course)` (visibility+start) →
  separate `CourseEnrollment.is_enrolled` → block access (staff-only/release),
  returning typed `AccessResponse`s. **[verified: `access.py`/`access_utils.py`]**
- Enrollment (`CourseEnrollment`) and roles (`CourseAccessRole`) are separate
  tables/meanings — the same split as Moodle. **[verified]**

## Architectural observations & interpretations

- **The cross-service OAuth2/JWT layer is the standout difference from Moodle** and
  the standout *similarity to modern systems*. It's genuinely more scalable for a
  distributed/MFE architecture, and it's what we'd reach for in a Node LMS with a
  separate frontend. *(interpretation)*
- **Fragmented authorization is Open edX's weak spot vs Moodle's elegant unified
  model.** Moodle's one `has_capability` over a context tree is conceptually
  cleaner; Open edX's four overlapping mechanisms (with bridgekeeper delegating
  into the older ones) are the product of years of accretion. For *our* design,
  Moodle's unified model is the better template, Open edX's a cautionary tale.
  *(interpretation, strongly supported)*
- **`AccessResponse`-with-a-reason is a nice touch** — denials carry a typed reason
  (`StartDateError`, `EnrollmentRequiredAccessError`), which beats a bare boolean
  for UX and debugging (echoes our Moodle lesson about making deny-reasons explicit).
  *(interpretation)*
- **Enrollment/roles separation is the same good decision** both platforms made
  independently — strong signal it's the right domain model. *(interpretation)*
- **Heavy reliance on external edx-* libraries** (drf-extensions, rbac, toggles)
  shows Open edX factors cross-cutting concerns into shared packages — cleaner than
  Moodle's in-tree everything, at the cost of a sprawling dependency graph.
  *(interpretation)*

## Open questions / not yet investigated

- Exact `JWT_AUTH` dict + DRF `DEFAULT_AUTHENTICATION_CLASSES` ordering (confirmed
  present, not quoted in full). *(open)*
- The external verification side (edx-drf-extensions `JwtAuthentication`),
  django-oauth-toolkit internals, and bridgekeeper's engine — all external pkgs.
  *(open)*
- `CourseEnrollment.enroll()` side-effects (modes, events) — belongs with the
  enrollment note. *(open)*
- SAML/LTI SSO flows in depth. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Adopt the OAuth2/JWT cross-service model if we go multi-service or MFE** — it's
   the right tool, and (per the web-services lesson) designing the token/identity
   boundary early avoids a painful retrofit. One identity authority, JWTs for
   service-to-service and frontend auth.
2. **But authorize through ONE unified model, not four.** This is the sharpest
   cross-platform lesson: Moodle's single capability-over-context-tree is far
   cleaner than Open edX's `is_staff` + roles + `has_access` + bridgekeeper sprawl.
   We should design **one** typed authorization service (context-scoped
   capabilities) and route *every* check through it.
3. **Return typed denial reasons**, like Open edX's `AccessResponse` — not bare
   booleans. Both platforms' pain points reinforce this.
4. **Keep enrollment separate from roles** — both platforms converged on it
   independently; carry it over.
5. **Dual auth (session for first-party, token for the rest) is fine** — but unify
   where they *land*: the same authorization layer regardless of how the request
   authenticated (our web-services lesson, reinforced).
