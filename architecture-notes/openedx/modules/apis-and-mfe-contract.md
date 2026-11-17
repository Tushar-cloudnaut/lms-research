# Open edX — APIs & the Micro-Frontend (MFE) Contract

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX overview, request, auth,
> and enrollment notes.
> Study method: source-first. The **MFE React apps are separate git repos**
> (`frontend-app-*`) and `@edx/frontend-platform` is an external npm package — **not
> in this clone**. This note documents the *contract* (edx-platform's APIs + the
> JWT/CORS/config mechanisms) and flags the external frontend side.
> Parallels Moodle's **web-services** note.

## 1. Purpose

How does Open edX expose its functionality over HTTP, and how do the **React
micro-frontends** consume it? This is the counterpart to Moodle's web-services
note — but with a crucial twist: Open edX's API layer serves its **own frontend**
(the MFEs), which have been **split out of the monolith into separate repos** and
are pure API clients. Moodle's web UI is still server-rendered; Open edX's is
becoming a headless-ish API backend for React apps.

## 2. The REST API layer (DRF)

A single global DRF contract in `REST_FRAMEWORK` (`lms/envs/common.py`, verified):
- **Auth:** JWT-first, then session (recap from the auth note).
- **Renderer:** **JSON only** (no browsable API) — machine-facing.
- **Pagination:** `DefaultPagination` (edx-drf-extensions), page size 10.
- **Throttles:** tiered (`user` 60/min, `service_user` 800/min, …).

APIs live in per-app **`api/` or `rest_api/` subpackages** (~25–29 dirs), usually
with versioned subpackages (`v1/`, `v2/`), mounted under `api/` in `lms/urls.py`:
- `api/enrollment/v1/` (general-purpose enrollment CRUD), `api/courses/` (course
  list/detail, `v1` internal), `api/user/`, `api/mobile/v(0.5–4)/` (version in a
  URL capture group), `api/discussion/`.

**Versioning** uses two coexisting styles — version in the mount prefix
(`api/enrollment/v1/`) or inside the app's urlconf — and **deprecation** keeps old
mounts beside new ones with comments (e.g. the transitional `api/course_home/v1/`
marked "going away as soon as the MFE stops referencing it"). **API docs** via
`edx_api_doc_tools` / drf-spectacular (`make_docs_urls`). *(all verified)*

## 3. The BFF (backend-for-frontend) pattern — the key idea

Two apps are **BFFs**: thin aggregation layers shaped for *one* MFE screen,
explicitly **not** general-purpose or version-stable.

- **`course_home_api` → Learning MFE** (`api/course_home/`). Its source comments
  are explicit: *"a BFF ('backend for frontend') for the Learning MFE … not a
  stable API on which other code can rely."* Endpoints are screen/tab-shaped:
  `outline/`, `dates/`, `progress/`, `course_metadata/`.
- **`learner_home` → Learner Dashboard MFE** (`api/learner_home/`): one `init/`
  aggregate call that boots the whole dashboard.

`OutlineTabView` (verified) shows the pattern concretely: a **single GET assembles
an entire screen's data in one round-trip** — access expiration, course blocks
(outline tree), goals, tools, dates widget, enrollment mode, resume-course,
welcome message, passing-grade — fanning out across grades/enrollment/blocks/
goals subsystems server-side.

**Why BFFs exist:** an MFE needs exactly-the-data-for-this-screen in one request.
A general resource API would force many round-trips; a BFF does the fan-out on the
server. The trade-off: BFFs are single-consumer and change with their MFE (the
general enrollment/course/user APIs stay stable for many clients). This is a
modern frontend-architecture pattern Moodle has no analog for — Moodle's server
assembles the page *and* renders it; here the server assembles screen data as JSON
and the React app renders it.

## 4. The MFE runtime-config API

`lms/djangoapps/mfe_config_api` (`MFEConfigView`, verified) serves **runtime
configuration** so MFEs don't bake environment config into their builds:
- `GET /api/mfe_config/v1?mfe=<app_id>` returns JSON merging `MFE_CONFIG` (common
  to all MFEs) + `MFE_CONFIG_OVERRIDES[app_id]` (per-app), overridable per-tenant
  via SiteConfiguration, cached.
- The documented shape includes `BASE_URL`, `LMS_BASE_URL`, `LOGIN_URL`,
  `LOGOUT_URL`, `STUDIO_BASE_URL`, `DISCOVERY_API_BASE_URL`, cookie names, logo.

So an MFE **boots by fetching its config from this API**, then makes authenticated
calls. Conversely, the monolith stores each MFE's base URL
(`LEARNING_MICROFRONTEND_URL`, `ACCOUNT_MICROFRONTEND_URL`, …, verified ~15
settings) so server-rendered pages can *redirect/link* to the right MFE. A clean
**bidirectional handshake**: the monolith knows where MFEs live; MFEs learn where
the API lives.

## 5. How MFEs authenticate & call APIs (the cross-origin contract)

An MFE is a React SPA on its *own domain* (`learning.example.com`) calling the LMS
API on another (`courses.example.com`). Three mechanisms make authenticated
cross-origin calls work (all verified in `common.py`):

```mermaid
flowchart LR
    MFE["React MFE on learning.example.com\n(@edx/frontend-platform authenticated axios)"]
    MFE -->|"credentialed XHR\n(JWT split-cookie sent)"| CORS
    subgraph LMS["edx-platform on courses.example.com"]
        CORS["CORS: CORS_ALLOW_CREDENTIALS=True\n+ origin whitelist (use-jwt-cookie header)"]
        JWTM["JwtAuthCookieMiddleware\nreassembles split cookie -> Authorization: JWT"]
        CSRF["cross-domain CSRF\n(CorsCSRFMiddleware + cross-domain cookie)"]
        VIEW["DRF view: JwtAuthentication -> request.user"]
        CORS --> JWTM --> CSRF --> VIEW
    end
    VIEW -->|JSON| MFE
    CFG["GET /api/mfe_config/v1?mfe=learning\n(runtime config)"]
    MFE -.boot.-> CFG
```

1. **JWT in cookies** — login sets a split-cookie JWT (header.payload + separate
   signature cookie); `JwtAuthCookieMiddleware` reassembles it into a JWT auth
   header so the DRF view authenticates the user (recap from auth note).
2. **CORS with credentials** — `CORS_ALLOW_CREDENTIALS=True` + an origin whitelist
   (per-deployment) let the browser send the JWT cookie cross-origin; a
   `use-jwt-cookie` header tells the backend to auth from the cookie.
3. **Cross-domain CSRF** — because the cookie travels cross-site, a separate
   cross-domain CSRF cookie + `CorsCSRFMiddleware`/`CsrfCrossDomainCookieMiddleware`
   cover unsafe methods.

**The external client half:** every MFE uses **`@edx/frontend-platform`** (external
npm) — an authenticated axios client (`getAuthenticatedHttpClient`) that attaches/
refreshes the JWT, plus config bootstrap, i18n, logging. The full contract is:
**JWT cookie → frontend-platform authenticated client → REST/BFF endpoints.** *(the
JS libs are external — documented as the client side of the contract, flagged.)*

## 6. The MFE ecosystem (brief)

Named MFEs (from `*_MICROFRONTEND_URL` settings + toggles): **learning**, **authn**,
**account**, **profile**, **learner-dashboard**, **discussions**, **ORA grading**,
**gradebook**, **program console**, **exams dashboard**. Each **incrementally
replaced a server-rendered Django/Mako page** (legacy routes still coexist — e.g.
the Mako `dashboard/` beside `api/learner_home/`). Each is a **separate git repo**
(`frontend-app-*`), built/served by the external `tutor-mfe` plugin — **not in
edx-platform**. This note covers the contract, not their internals.

## 7. Synthesis — Moodle (server-rendered) vs Open edX (decoupled MFEs)

| | Moodle | Open edX |
|--|--------|----------|
| Web UI | **server-rendered** from the monolith (Mustache + PHP) | **separate React MFE repos**, pure API clients |
| API role | web services for **mobile/integration**; UI not decoupled | APIs serve the **first-party frontend** too |
| Screen data | server assembles *and renders* the page | BFF assembles JSON; React renders client-side |
| Config | in the monolith | **runtime config API** (build-agnostic MFEs) |
| Auth for UI | server session | cross-origin **JWT + CORS + cross-domain CSRF** |
| Deploy | one app | monolith **+ a fleet of frontend repos** + tutor-mfe |

**Honest take:** Open edX is substantially further down the decoupled-SPA path —
frontend and backend are separate repos, separate deploys, cross-origin and
JWT-authenticated, with BFFs and a config API. Moodle is still predominantly
server-rendered with APIs mainly for mobile. Open edX pays for it with real
infrastructure complexity (CORS + cross-domain CSRF + split-cookie JWT + a config
API + a shared frontend-platform lib + N frontend repos to version and deploy).

## Verified findings

- Global DRF contract: JWT-first/session auth, JSON-only renderer, default
  pagination, tiered throttles. **[verified: `REST_FRAMEWORK` in `common.py`]**
- ~25–29 versioned `api/`/`rest_api/` packages mounted under `api/` prefixes;
  mixed versioning styles; docs via `edx_api_doc_tools`/drf-spectacular. **[verified:
  `lms/urls.py`]**
- `course_home_api` and `learner_home` are **BFFs** (screen-shaped, explicitly
  unstable/unversioned); `OutlineTabView` aggregates a whole screen in one GET.
  **[verified: urls + view source]**
- `mfe_config_api` serves runtime config (`MFE_CONFIG` + per-app overrides),
  letting MFE builds be environment-agnostic; monolith stores `*_MICROFRONTEND_URL`
  for redirects. **[verified]**
- Cross-origin auth contract = split-cookie JWT (`JwtAuthCookieMiddleware`) +
  CORS-with-credentials + cross-domain CSRF. **[verified: `common.py` +
  MIDDLEWARE]**
- MFEs are separate `frontend-app-*` repos using `@edx/frontend-platform` (external)
  — documented from the contract side. **[flagged: external]**

## Architectural observations & interpretations

- **The BFF pattern is the standout, portable idea** — screen-shaped aggregate
  endpoints give a SPA one-round-trip data without polluting the general resource
  APIs. Worth adopting directly. *(interpretation)*
- **A runtime-config API is a small but high-value pattern** — it decouples the
  frontend *build* from the *environment*, so one built artifact runs anywhere.
  Cheap to add, saves real pain. *(interpretation)*
- **The cross-origin auth triad (JWT cookie + CORS-credentials + cross-domain
  CSRF) is the hardest and most important infra** that makes a decoupled frontend
  work — and it's where most of Open edX's accidental complexity lives. Getting
  this right once is what unlocks everything else. *(interpretation)*
- **A fleet of separate frontend repos is a heavy choice.** It enables independent
  deploys and team ownership, but N repos + a shared platform lib + config
  distribution + a build/serve plugin is a lot of moving parts. For most LMSes a
  single SPA or a monorepo would capture the decoupling benefit at far lower cost.
  *(interpretation/trade-off)*
- **Open edX is "headless-trending," not headless** — Mako pages remain for
  un-migrated screens. The migration has run for years; it's the same bridged-
  legacy reality as everywhere else in both platforms. *(interpretation)*

## Open questions / not yet investigated

- The MFE React internals (`frontend-app-*`) and `@edx/frontend-platform` — external
  repos/npm, out of this clone. *(open — would need those repos)*
- `tutor-mfe` build/serve mechanics (deployment tooling). *(open)*
- The full list of general REST APIs and their stability guarantees. *(open)*

## Lessons for our Node.js / TypeScript LMS

*(We'll likely have a React/TypeScript frontend from day one, so this subsystem is
especially relevant.)*
1. **Decouple deliberately, and treat the frontend as an API client** — but pick
   the *right amount* of decoupling. A single SPA or a monorepo of apps captures
   most of Open edX's benefit without a fleet of separate repos + a config-
   distribution service. Independent frontend repos only if teams truly need
   independent deploys.
2. **Ship stable, versioned, JSON REST (or typed RPC) APIs as the contract** — plus
   a small set of **BFF/aggregate endpoints** shaped for specific screens so the
   SPA makes one round-trip, not ten. The BFF idea is the best thing to copy here.
3. **Add a runtime-config endpoint** so the frontend build is environment-agnostic
   — a cheap pattern with a big operational payoff.
4. **Solve cross-origin auth up front** — it's the single hardest piece. Decide
   cookie-vs-token, CORS-with-credentials, and CSRF early; in TypeScript, a shared
   typed API client (tRPC/OpenAPI-generated) can bundle auth + config + types so
   every app talks to the backend identically (Open edX's `frontend-platform`
   role, but typed end to end).
5. **Favor same-origin or a reverse-proxy** if possible to sidestep Open edX's
   cross-domain-CSRF complexity — only go cross-origin if the architecture truly
   requires it.
