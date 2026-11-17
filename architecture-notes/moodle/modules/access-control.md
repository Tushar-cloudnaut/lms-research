# Access Control — Authentication, Sessions, Contexts, Roles, Permissions & Enrolment

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Closes the two open questions from `workflows/request-lifecycle.md`
> (tail of `require_login()`, and `session\manager::start()`).

## 1. Purpose — what LMS problem does this solve?

Every LMS has to answer one question on almost every click:

> *"Is **this person** allowed to do **this thing** in **this place**?"*

- **this person** → authentication + sessions (who are you, and how do we remember you).
- **this thing** → capabilities (a named permission like "attempt a quiz").
- **this place** → contexts (the site? a category? a course? one quiz?).
- plus a parallel question: **are you even a participant of this course?** → enrolment.

An LMS can't use a flat "admin vs. user" model. A person is a *teacher* in one
course, a *student* in another, and nothing in a third — simultaneously. Moodle's
access control exists to express exactly that: **permissions that depend on
where you are.** That "where" is the central idea of the whole subsystem.

## 2. The five pieces (plain-language first)

| Piece | Plain meaning | Analogy |
|-------|---------------|---------|
| **Authentication** | Prove who you are (password, Google, LDAP…). | Showing ID at the building entrance. |
| **Session** | Remember you across requests so you don't re-login each click. | A wristband you get after showing ID. |
| **Context** | A "place" in the site, arranged as a tree (site → category → course → activity). | Rooms nested inside floors inside a building. |
| **Role** | A named bundle of permissions (student, teacher, manager…). | A job title. |
| **Capability** | One specific permission (`mod/quiz:attempt`). | A single key on a keyring. |
| **Enrolment** | Being a *participant* of a course (separate from your role!). | Being on the class roster. |

The two most important — and most commonly confused — ideas:

1. **Context = where.** The same capability can be allowed in one place and
   denied in another because permissions are checked *against a context*, and
   contexts form a tree where permissions flow downward.
2. **Enrolment ≠ role.** "Being on the roster" (enrolment) and "what you're
   allowed to do" (role/capabilities) are *separate systems with separate
   tables*. You can be enrolled without a role, or hold a role without
   enrolment. Normally enrolling a student also assigns the student role, but the
   mechanisms are independent.

## 3. The context tree (the backbone)

Contexts are "places," stored in the `context` table and linked into a tree via a
**materialized path** (a `/`-separated chain of ancestor context ids).

Verified from the live database (`m_context`) on our running site:

```
 contextlevel | meaning   | example row (id, path, depth)
--------------+-----------+------------------------------
     10       | SYSTEM    | id=1,  path=/1,    depth=1   (exactly one, the root)
     40       | COURSECAT | id=3,  path=/1/3,  depth=2
     50       | COURSE    | id=2,  path=/1/2,  depth=2
     70       | MODULE    | (an activity's context; nests under its course)
     30       | USER      | id=4,  path=/1/4,  depth=2
     80       | BLOCK     | id=6,  path=/1/6,  depth=2
```

So a quiz's module context has a path like `/1/<coursecat>/<course>/<module>`.
That path **is** the inheritance chain: a permission granted at the course level
automatically applies to every activity inside it, unless overridden lower down.
This is why "teacher of this course can edit everything in it" needs only *one*
role assignment at the course context, not one per activity.

```mermaid
flowchart TD
    SYS["context_system (10)\npath /1"] --> CAT["context_coursecat (40)\npath /1/3"]
    CAT --> CRS["context_course (50)\npath /1/2"]
    CRS --> MOD["context_module (70)\ne.g. the quiz"]
    CRS --> BLK["context_block (80)"]
    SYS --> USR["context_user (30)"]
    note["A role assigned at CRS is inherited by MOD and BLK\n(permissions flow DOWN the path)"]
    CRS -.-> note
```

*(Verified: `lib/accesslib.php` context-level constants `CONTEXT_SYSTEM=10`,
`CONTEXT_USER=30`, `CONTEXT_COURSECAT=40`, `CONTEXT_COURSE=50`,
`CONTEXT_MODULE=70`, `CONTEXT_BLOCK=80`; context classes in
`lib/classes/context/*`; `context` table columns `id, contextlevel, instanceid,
path, depth, locked` from `lib/db/install.xml`; tree shape confirmed in the live
`m_context` table.)*

## 4. Roles & capabilities — the permission model

- A **capability** is a permission string, e.g. `mod/quiz:attempt`. Each plugin
  **declares its own** capabilities in `db/access.php` (verified:
  `mod/quiz/db/access.php` declares `mod/quiz:view`, `mod/quiz:attempt`,
  `mod/quiz:addinstance`, each with a `captype` read/write, a `contextlevel`
  where it applies, a risk bitmask, and default role archetypes). This is the
  same self-contained-plugin pattern from the project-structure note: a plugin
  owns its permissions.
- A **role** is a row in the `role` table. Our live site ships 8 standard roles
  (verified in `m_role`): `manager, coursecreator, editingteacher, teacher,
  student, guest, user, frontpage`.
- Three join tables wire it together (columns verified from `install.xml`):

| Table | Key columns | Meaning |
|-------|-------------|---------|
| `role_assignments` | `roleid, contextid, userid` | "User U has role R in context C." |
| `role_capabilities` | `roleid, capability, permission, contextid` | "Role R grants `permission` for capability X (in context C)." |
| `capabilities` | `name, captype, contextlevel, component, riskbitmask` | registry of all known capabilities |

`permission` is one of **ALLOW / PREVENT / PROHIBIT** (or inherit). The
resolution rule (verified in `has_capability_in_accessdata`, `lib/accesslib.php`):

> Walk the context path from the current place up to the system root. Collect the
> user's roles along that chain. **Any PROHIBIT anywhere → denied, full stop.**
> Otherwise → allowed if some role yields ALLOW (a PREVENT cancels an ALLOW
> within the same role). Site admins short-circuit to allowed via `is_siteadmin`.

Two entry points (verified, `lib/accesslib.php`):
- `has_capability($cap, $context, $user)` → returns a **boolean** (use it to
  branch, e.g. "show the edit button or not").
- `require_capability(...)` → calls `has_capability` and **throws** a
  `required_capability_exception` if denied (use it to hard-stop a request). It
  does *not* perform login itself — login must already have happened.

## 5. Enrolment — a separate system

Enrolment answers "is this user a participant of this course," and is delivered
by **enrol plugins** (`enrol/`, 17 shipped: manual, self, cohort, guest, …). Data
model (columns verified from `install.xml`):

| Table | Key columns | Meaning |
|-------|-------------|---------|
| `enrol` | `courseid, enrol, status, roleid, …` | an enrolment *method/instance* configured in a course (e.g. "self enrolment is on for course 2, assigns the student role") |
| `user_enrolments` | `enrolid, userid, status, timestart, timeend` | "user U is enrolled via method E, active between these dates" |

So enrolling a user = create a `user_enrolments` row linked to an `enrol`
instance. The `enrol.roleid` is what *usually* also creates the student
`role_assignments` row — which is how the two independent systems get connected
in practice. `is_enrolled($context, $user)` (verified, `lib/enrollib.php`) checks
this via a `user_enrolments ⋈ enrol` join on the course.

**Why two systems?** Because they answer different questions. Enrolment governs
*participation and lifecycle* (start/end dates, suspension, who's on the roster,
who gets gradebook entries). Roles govern *authority* (what you can do). Keeping
them separate lets Moodle express things like "suspended student" (enrolled but
access removed) or "non-editing teacher observing a course they're not enrolled
in" (role without enrolment).

## 6. Real-world workflow — the scenario, end to end

**Scenario:** a student logs in, opens an enrolled course, and clicks a quiz that
has an access restriction. Here's the actual order of checks and who performs
each (verified across `lib/moodlelib.php`, `lib/accesslib.php`,
`lib/modinfolib.php`, `lib/classes/session/manager.php`).

```mermaid
sequenceDiagram
    autonumber
    actor S as Student (browser)
    participant L as login/index.php
    participant AU as auth plugin (manual/…)
    participant SM as session\manager
    participant Q as mod/quiz/view.php
    participant RL as require_login()
    participant EN as enrol plugins
    participant AV as availability (cm_info)
    participant HC as has_capability()

    Note over S,AU: ONE-TIME: logging in ("who are you")
    S->>L: submit username + password
    L->>AU: authenticate_user_login() -> $plugin->user_login()
    AU-->>L: credentials valid (user record)
    L->>SM: complete_user_login() -> manager::login_user()
    SM-->>S: session established (cookie); $USER set

    Note over S,SM: EVERY request: restore identity
    S->>Q: GET /mod/quiz/view.php?id=…
    Q->>SM: (lib/setup.php) manager::start() restores $USER from session

    Note over Q,HC: ACCESS DECISION, in order
    Q->>RL: require_login($course, true, $cm)
    RL->>RL: (a) logged in? else redirect to login
    RL->>RL: (b) course visible? (moodle/course:viewhiddencourses)
    RL->>EN: (c) is_enrolled()? try_autoenrol / try_guestaccess
    EN-->>RL: enrolled → continue  /  not → redirect to enrol/index.php
    RL->>AV: (d) $cm->uservisible? (availability conditions + hidden flag)
    AV-->>RL: available → continue  /  restricted → "Activity not available"
    RL-->>Q: access to the course+activity OK
    Q->>HC: require_capability('mod/quiz:attempt', $modulecontext)
    HC-->>Q: ALLOW → render quiz  /  deny → required_capability_exception
```

The crucial insight is that **there are two distinct ways to be blocked at an
activity**, handled by two different systems:

- **Availability/visibility denial** (step d, inside `require_login` via
  `cm_info->uservisible`): the activity is hidden or an *access restriction*
  (date, grade, group, completion condition) isn't met. Verified: computed by
  `cm_info::obtain_dynamic_data()` → `\core_availability\info_module::is_available()`
  → `update_user_visible()` in `lib/modinfolib.php`, using the `availability/`
  subsystem. Result: "Not available" / greyed out.
- **Capability denial** (step 4, `require_capability`): the activity is visible,
  but the student's roles don't grant `mod/quiz:attempt` in that context. Result:
  a permissions error.

This is the "how they interact" payoff: identity (session/auth) → participation
(enrolment) → visibility (availability) → authority (capability), each a separate
mechanism, composed in a fixed order by `require_login` + the activity's own code.

## 7. Sessions — closing the open question

`\core\session\manager::start()` (`lib/classes/session/manager.php`) runs on
every request from `lib/setup.php`. Verified behavior:

- Loads a pluggable **session handler** — file, `database` (the `sessions`
  table), `redis`, or `memcached` (classes alongside `manager.php`). This is
  another instance of Moodle's plugin pattern: the *mechanism* of session storage
  is swappable.
- `initialise_user_session()` looks up the session by its `sid`, enforces the
  idle timeout (`$CFG->sessiontimeout` vs the record's `timemodified`), and if a
  user id is stored, **rehydrates `$USER` from the stored session data**. Not
  logged in → an empty guest `$USER`.
- A reference trick wires the globals to storage:
  `$GLOBALS['USER'] =& $_SESSION['USER']`, so anything written to `$USER` during
  the request persists to the session automatically.
- Login (`login_user()`) regenerates the session id (fixation defense), records
  the session, and sets `$USER`. The `sessions` table columns
  (`sid, userid, state, sessdata, timecreated, timemodified, firstip, lastip`)
  are verified from `install.xml`.

So "the current user" is simply whatever `$USER` the session manager restores;
authentication is the *one-time* act that put a user into the session, and the
session is what makes the user persist across the stateless PHP requests from the
lifecycle note.

## Verified findings

- The context tree is a real materialized-path structure: live `m_context` shows
  system context `id=1 path=/1 depth=1` with all others nested beneath it.
  Permissions inherit down this path. **[verified: live DB + `lib/accesslib.php`]**
- 8 standard roles ship by default, matching their archetypes.
  **[verified: live `m_role`]**
- Capability resolution is PROHIBIT > (ALLOW vs PREVENT) resolved along the
  context path, with a site-admin short-circuit.
  **[verified: `has_capability_in_accessdata`, `lib/accesslib.php`]**
- Enrolment and role assignment are separate systems/tables
  (`enrol`+`user_enrolments` vs `role_assignments`); `enrol.roleid` is the usual
  bridge. **[verified: `install.xml` schema + `lib/enrollib.php`]**
- Order of checks for an activity: session/auth → `require_login` [login →
  course visibility → enrolment → activity availability] → `require_capability`.
  **[verified across moodlelib/accesslib/modinfolib]**
- Activity restriction (availability) and permission denial (capability) are
  distinct failure modes handled by different subsystems.
  **[verified: `cm_info::update_user_visible` vs `require_capability`]**
- Sessions use pluggable handlers; `$USER` is rehydrated each request from the
  session store; login regenerates the sid. **[verified: `session/manager.php` +
  `sessions` schema]**

## Architectural observations & interpretations

- **Context-as-materialized-path is an elegant fit for the LMS domain.** Checking
  a permission becomes "walk up a string-encoded path and union the role grants,"
  which is cheap and lets authority be scoped and inherited naturally. The cost is
  that moving a course between categories means rewriting `path` for its whole
  subtree. *(interpretation)*
- **Separating enrolment from roles is a genuinely good domain decision**, not
  just historical baggage: it cleanly models participation lifecycle vs.
  authority, which real institutions need (suspensions, time-limited access,
  observers). *(interpretation)*
- **Two independent "deny" paths at an activity** (availability vs capability)
  add conceptual load — a teacher debugging "why can't my student see this?" must
  know which system is responsible. The upside is separation of concerns
  (pedagogical gating vs. security). *(interpretation / trade-off)*
- **Pluggable auth and session storage** follow the same core-plus-plugins spine;
  the credential check and the storage backend are both swappable without core
  changes. *(verified pattern, consistent with project-structure note)*

## Open questions / not yet investigated

- Exact internals and caching of `load_all_capabilities()` /
  `get_user_accessdata()` / `get_role_definitions()` (the `$USER->access` accessdata
  structure) — read at the behavioral level only. *(open)*
- The literal check ordering inside `mod/quiz/view.php` / `startattempt.php` was
  inferred from `quiz_settings` wrappers, not read from the view script. *(open)*
- Role *overrides* (assigning a capability a different permission in a specific
  lower context) and role *switching* ("view as student") were seen in resolution
  logic but not studied as workflows. *(open)*
- The availability condition types (date, grade, group, completion, profile) as a
  plugin family (`availability/condition/*`) deserve their own short note when we
  cover the plugin architecture. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Adopt context-scoped permissions, not global roles.** The "permission is
   checked against a place in a tree" model is the right shape for an LMS and is
   worth copying. In Node we'd model contexts explicitly (system/category/course/
   activity) and resolve permissions along an ancestry path — a materialized path
   or a recursive CTE in PostgreSQL both work.
2. **Keep enrolment and authorization as separate concerns.** Model "membership/
   participation" (with lifecycle: active/suspended, start/end) independently from
   "roles/permissions." This separation is a clear win to carry over.
3. **Make the deny-reasons explicit and few.** Moodle's two independent activity
   gates (availability vs capability) are powerful but can confuse. For our LMS,
   keep gating mechanisms minimal and surface *why* access was denied as
   first-class, typed information.
4. **Pluggable auth providers and session stores are worth it** — but define them
   as explicit TypeScript interfaces (`AuthProvider`, `SessionStore`) rather than
   naming conventions, so the contract is compiler-checked (the same "adapt, don't
   copy" point from the project-structure note).
5. **Prefer ALLOW/DENY with a clear precedence rule.** Moodle's
   PROHIBIT>PREVENT>ALLOW is expressive; a simpler, well-documented precedence may
   be enough for us. Evaluate the trade-off (expressiveness vs. "why am I denied?"
   debuggability) rather than copying three-level permissions by default.
