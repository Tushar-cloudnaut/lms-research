# Frontend — React Micro-Frontends (MFEs)

> Status: `done`
> Open edX version: Teak — `edx-platform` @ `release/teak.3` (commit `233d6522`)
> Last updated: 2026-10-21

## Scope

How Open edX's user-facing frontend is structured, given that the modern UI is a
set of **independently deployed React single-page apps** — the *micro-frontends*
(MFEs) — that live in their own repositories (`frontend-app-learning`,
`frontend-app-authn`, `frontend-app-learner-dashboard`, …) and are **not part of
the `edx-platform` clone**.

This note deliberately documents **what frontend machinery still lives inside
`edx-platform`**, because that is what we can read in source. The MFE apps
themselves, and the npm packages they share, are external — described from the
contract and flagged as unverifiable in this clone.

Covered: the MFE redirect/hand-off machinery in the monolith, runtime config
delivery (MFE Config API), the legacy server-rendered Mako/pipeline/RequireJS
frontend that MFEs are replacing, and the settings/CORS glue that wires the two
origins together.

NOT covered: the internals of any `frontend-app-*` repo, React component design,
the `@edx/frontend-platform` / `@openedx/frontend-build` npm packages (their
source is out of this clone — see the auth note for JWT and the APIs note for the
BFF endpoints).

## The shape in one paragraph

In Teak, the frontend is **two worlds living side by side**. The old world is
server-rendered: a Django view renders a **Mako** template into HTML, with CSS/JS
bundled by **django-pipeline + webpack** and partly loaded through **RequireJS**,
served from `/static/`. The new world is **decoupled**: the monolith responds
with a **302 redirect** to a separately deployed **React SPA** (an MFE) running on
a *different origin*; that SPA then calls back into the LMS over JSON APIs
(the DRF/BFF endpoints from the APIs note). Teak has tipped the balance — the
courseware experience is MFE-by-default now (see §MFE redirect) — but the legacy
frontend has not been deleted; it survives for preview, admin, and not-yet-migrated
pages. This is the opposite of Moodle, which renders everything server-side
(Mustache + AMD) from a single origin and has no "redirect to a separate SPA"
concept at all.

## How to reproduce

Source-first (no running stack). All paths below are inside
`openedx/edx-platform`.

- MFE URL builders & origin detection:
  `openedx/features/course_experience/url_helpers.py`
- Courseware → MFE redirect:
  `lms/djangoapps/courseware/views/index.py` (`CoursewareIndex`)
- Authn MFE gate:
  `openedx/core/djangoapps/user_authn/toggles.py`
- MFE Config API (in-repo):
  `lms/djangoapps/mfe_config_api/views.py`, `urls.py`
- All `*_MICROFRONTEND_URL` + `MFE_CONFIG*` settings:
  `lms/envs/common.py`; concrete dev ports in `lms/envs/devstack.py`
- CORS/CSRF cross-domain glue: `lms/envs/production.py`
- Legacy frontend pipeline: `PIPELINE`, `WEBPACK_LOADER`, `REQUIRE_JS*` in
  `lms/envs/common.py`; `webpack.common.config.js` at repo root

## Entry points

There is **no single global MFE router**. Each feature area (courseware, authn,
account, discussions, …) wires its own hand-off. The recurring pattern is:

```
*_MICROFRONTEND_URL setting   (where the MFE lives)
      +
per-feature toggle            (should_redirect_* / *_mfe_is_active / waffle flag)
      +
URL-builder helper            (concatenates the MFE deep link)
      ↓
redirect() / RedirectView / raise Redirect(...)
```

| Feature | Setting | Gate | Redirect site |
|---------|---------|------|---------------|
| Courseware (`frontend-app-learning`) | `LEARNING_MICROFRONTEND_URL` | `courseware_mfe_is_active()` (`lms/djangoapps/courseware/toggles.py`) | `CoursewareIndex._redirect_to_learning_mfe()` (`courseware/views/index.py`) |
| Authn / logistration (`frontend-app-authn`) | `AUTHN_MICROFRONTEND_URL` | `should_redirect_to_authn_microfrontend()` (`user_authn/toggles.py`) | `user_authn/views/login_form.py` |
| Account settings | `ACCOUNT_MICROFRONTEND_URL` | site `ENABLE_ACCOUNT_MICROFRONTEND` + `account.redirect_to_microfrontend` waffle | `RedirectView` in `user_api/legacy_urls.py` |
| Discussions | `DISCUSSIONS_MICROFRONTEND_URL` | `discussions/config/waffle.py` flag | `discussions/url_helpers.py` |

## Request / data flow

### (a) Monolith hands a learner off to the courseware MFE

1. Browser hits a legacy courseware URL on the LMS origin.
2. `CoursewareIndex.render()` prefetches/binds the course, chapter, section, then
   calls `self._redirect_to_learning_mfe()`
   (`lms/djangoapps/courseware/views/index.py`, render flow ~line 216).
3. `_redirect_to_learning_mfe()` checks `courseware_mfe_is_active()`. In Teak this
   is simplified to `not in_preview_mode()` — i.e. **everyone gets the MFE** as the
   canonical courseware; the legacy Mako courseware is reserved for Studio preview.
4. If active, it reads `self.microfrontend_url`, which resolves `activate_block_id`
   to a unit key and calls `make_learning_mfe_courseware_url(...)` in
   `course_experience/url_helpers.py` to build
   `{LEARNING_MICROFRONTEND_URL}/course/{course_key}[/sequence[/unit]]`.
5. Django returns a **302** to that URL. The browser loads the React SPA from the
   MFE origin. **The monolith is now out of the render path.**

### (b) The MFE boots and fetches its runtime config

6. The React app starts and (via `@edx/frontend-platform`, **external**) calls
   **`GET /api/mfe_config/v1?mfe=<APP_ID>`** on the LMS.
7. In-repo, `MFEConfigView` (`lms/djangoapps/mfe_config_api/views.py`) returns
   404 unless `ENABLE_MFE_CONFIG_API` is True; otherwise it reads
   `MFE_CONFIG` (base, common to all MFEs) and merges
   `MFE_CONFIG_OVERRIDES[<APP_ID>]` on top. Both are read through
   `site_configuration.helpers.get_value`, so a per-site `SiteConfiguration` row
   can override the Django setting. The response is cached
   (`MFE_CONFIG_API_CACHE_TIMEOUT`, default 5 min).
8. The config payload carries the URLs the MFE needs: `BASE_URL`, `LMS_BASE_URL`,
   `LOGIN_URL`, `LOGOUT_URL`, `STUDIO_BASE_URL`, `DISCOVERY_API_BASE_URL`,
   `CREDENTIALS_BASE_URL`, `LOGO_URL`, the language-cookie name, etc.

### (c) The MFE calls back for data

9. The SPA makes credentialed cross-origin JSON requests to the LMS BFF/DRF
   endpoints (`course_home_api`, `learner_home`, `courseware_api`, …). Because the
   MFE is on a *different origin*, this only works with the CORS/CSRF glue
   (see §Settings) and the JWT-cookie auth from the auth note.
10. The LMS can tell a request came from the learning MFE via
    `is_request_from_learning_mfe(request)`, which compares `HTTP_REFERER` against
    the `LEARNING_MICROFRONTEND_URL` netloc (`url_helpers.py`).

## Key files, classes & functions

| Path | Symbol | Role |
|------|--------|------|
| `openedx/features/course_experience/url_helpers.py` | `make_learning_mfe_courseware_url()`, `get_learning_mfe_home_url()` | Build deep links into the learning MFE |
| `openedx/features/course_experience/url_helpers.py` | `is_request_from_learning_mfe()` | Detect MFE-origin requests by `HTTP_REFERER` |
| `lms/djangoapps/courseware/views/index.py` | `CoursewareIndex._redirect_to_learning_mfe()`, `.microfrontend_url` | Actual courseware→MFE 302 |
| `lms/djangoapps/courseware/toggles.py` | `courseware_mfe_is_active()` | Gate; in Teak = `not in_preview_mode()` |
| `openedx/core/djangoapps/user_authn/toggles.py` | `should_redirect_to_authn_microfrontend()` | Authn MFE gate (+ `?skip_authn_mfe` escape hatch) |
| `lms/djangoapps/mfe_config_api/views.py` | `MFEConfigView` | In-repo runtime config delivery to MFEs |
| `lms/urls.py` | `path('api/mfe_config/v1', …)` | Mount point of the MFE Config API |
| `lms/envs/common.py` | `*_MICROFRONTEND_URL`, `MFE_CONFIG`, `MFE_CONFIG_OVERRIDES`, `ENABLE_MFE_CONFIG_API` | Wiring between the two worlds |
| `lms/envs/production.py` | `CORS_*`, `CSRF_TRUSTED_ORIGINS`, `CROSS_DOMAIN_CSRF_COOKIE_DOMAIN` | Cross-origin glue |
| `common.djangoapps.edxmako` + `lms/envs/common.py` `PIPELINE`/`WEBPACK_LOADER`/`REQUIRE_JS*` | — | The legacy server-rendered frontend |
| `webpack.common.config.js` (repo root) | — | In-repo webpack build for legacy + built-in-block JS |

## The legacy server-rendered frontend (still in-repo)

`edx-platform` still ships a complete pre-MFE frontend. Worth understanding
because (a) it's what you actually see when reading most templates, and (b) it
shows the direction of travel.

- **Mako templates** via `common.djangoapps.edxmako` (two template backends are
  configured in `TEMPLATES` — Django *and* Mako, with Mako-aware loaders so Django
  templates can include Mako). Template roots in `MAKO_TEMPLATE_DIRS_BASE`.
- **django-pipeline**: the `PIPELINE` dict defines big `STYLESHEETS`/`JAVASCRIPT`
  bundles, UglifyJS compression, and theme-aware static finders
  (`ThemeFilesFinder`, `XBlockPipelineFinder`, `PipelineFinder`).
- **RequireJS** (`django-require`): `REQUIRE_JS`, `REQUIRE_JS_PATH_OVERRIDES` — AMD
  module loading for the older JS, including a hash-aware override map for prod.
- **django-webpack-loader**: `WEBPACK_LOADER` (DEFAULT + WORKERS) reads
  `webpack-stats.json` produced by `webpack.common.config.js`. That webpack config
  even has a `DieHardPlugin` whose comment states the intent to eventually remove
  **all** JS from this repo (upstream issue #31620) — explicit confirmation the
  in-repo frontend is being deprecated in favour of MFEs.

So the legacy stack is: *Django view → Mako template → HTML + pipeline/webpack
bundles (some via RequireJS) → served from `/static/`*. The new stack replaces the
first three steps with a redirect to an external SPA.

## Settings that wire the two origins together

- **MFE location** (`lms/envs/common.py`, all default `None`): `LEARNING_`,
  `ACCOUNT_`, `PROFILE_`, `AUTHN_` (+ `AUTHN_MICROFRONTEND_DOMAIN`),
  `ORDER_HISTORY_`, `PROGRAM_CONSOLE_`, `ORA_`, `ORA_GRADING_`, `DISCUSSIONS_`,
  `EXAMS_DASHBOARD_` `*_MICROFRONTEND_URL`. Each setting's docstring warns operators
  to *also* flip a matching feature flag/waffle.
- **Config delivery**: `ENABLE_MFE_CONFIG_API` (default `False`), `MFE_CONFIG`,
  `MFE_CONFIG_OVERRIDES`, `MFE_CONFIG_API_CACHE_TIMEOUT` (default `60*5`).
- **Dev ports** (`lms/envs/devstack.py`) make the model concrete: learning=2000,
  learner-home=1996, account=1997, profile=1995, authn=1999, discussions=2002,
  ora-grading=1993. Each MFE is literally its own origin (`localhost:<port>`).
- **CORS/CSRF** (`lms/envs/production.py`): under
  `ENABLE_CORS_HEADERS`/`ENABLE_CROSS_DOMAIN_CSRF_COOKIE` it sets
  `CORS_ALLOW_CREDENTIALS=True`, `CORS_ORIGIN_WHITELIST`,
  `CROSS_DOMAIN_CSRF_COOKIE_DOMAIN`, plus `CSRF_TRUSTED_ORIGINS`. This is the
  browser-level permission that lets an MFE on origin B send credentialed requests
  (with the JWT cookie) to the LMS on origin A. Without it, the whole decoupled
  model fails at the browser.

## What is external (must-flag — NOT in this clone)

- The MFE apps themselves: `frontend-app-learning`, `frontend-app-authn`,
  `frontend-app-learner-dashboard`, `frontend-app-account`,
  `frontend-app-discussions`, etc. Separate Git repos, separate deploys.
- **`@edx/frontend-platform`** (npm): the shared runtime — app initialization,
  `getConfig()`, the authenticated HTTP client that attaches the JWT cookie, i18n,
  routing. This is what fetches `/api/mfe_config/v1` and what makes the API calls.
- **`@openedx/frontend-build`** (npm): the shared webpack/babel/jest tooling MFEs
  build with.
- **Paragon** (`@openedx/paragon`, npm): the shared React component/design system.

The monolith only ever (a) **redirects** the browser to these apps and (b)
**serves them config and JSON data**. It contains none of their source. Anything
about how the React apps render, route, or manage state is therefore described
from the contract + official docs, not verified here.

## Diagram

```mermaid
flowchart LR
  subgraph browser["Browser"]
    U["Learner"]
  end

  subgraph lms["edx-platform (LMS origin A)"]
    CW["CoursewareIndex\n(Mako / redirect)"]
    MCFG["MFE Config API\n/api/mfe_config/v1"]
    BFF["BFF / DRF APIs\ncourse_home_api, learner_home…"]
    LEG["Legacy frontend\nMako + pipeline + RequireJS\n(/static/)"]
  end

  subgraph mfe["frontend-app-learning (origin B) — EXTERNAL"]
    SPA["React SPA\n@edx/frontend-platform"]
  end

  U -->|"1. GET courseware URL"| CW
  CW -->|"2. 302 to LEARNING_MICROFRONTEND_URL"| U
  U -->|"3. load SPA"| SPA
  SPA -->|"4. GET config"| MCFG
  SPA -->|"5. credentialed cross-origin JSON (JWT cookie + CORS/CSRF)"| BFF
  CW -. preview / not-yet-migrated .-> LEG

  classDef ext fill:#fde,stroke:#c49;
  class mfe,SPA ext;
```

## Verified findings

- **No global MFE router; per-feature hand-off.** Each feature pairs a
  `*_MICROFRONTEND_URL` setting with its own toggle and URL-builder, then
  redirects. Verified across courseware (`courseware/views/index.py`,
  `course_experience/url_helpers.py`), authn (`user_authn/toggles.py`,
  `login_form.py`), account (`user_api/legacy_urls.py` `RedirectView`), and
  discussions (`discussions/url_helpers.py`).
- **Courseware is MFE-by-default in Teak.** `courseware_mfe_is_active()` reduces to
  `not in_preview_mode()` — the legacy Mako courseware survives only for Studio
  preview. (`lms/djangoapps/courseware/toggles.py`.)
- **MFE Config API is genuinely in-repo** at `lms/djangoapps/mfe_config_api/`,
  mounted at `/api/mfe_config/v1`, gated by `ENABLE_MFE_CONFIG_API`, with base
  `MFE_CONFIG` + per-app `MFE_CONFIG_OVERRIDES`, overridable per site via
  `SiteConfiguration`, and response-cached. Shape verified in the view docstring.
- **The legacy frontend still fully exists**: Mako (`edxmako`), django-pipeline,
  RequireJS, and django-webpack-loader are all configured in `lms/envs/common.py`,
  and `webpack.common.config.js` is present. Its webpack config explicitly flags the
  intent to remove in-repo JS (`DieHardPlugin`, issue #31620).
- **Cross-origin is a first-class concern**: `production.py` sets
  `CORS_ALLOW_CREDENTIALS`, `CORS_ORIGIN_WHITELIST`,
  `CROSS_DOMAIN_CSRF_COOKIE_DOMAIN`, `CSRF_TRUSTED_ORIGINS` precisely so MFEs on
  other origins can call the LMS with the JWT cookie.

## Assumptions & open questions

- **How MFEs consume the config and auth** (the `@edx/frontend-platform` runtime,
  `getConfig()`, the authenticated HTTP client) is **inferred from the contract**,
  not read — that code is in an external npm package. Flagged.
- **Render/routing/state inside each MFE** is entirely external; nothing in this
  clone verifies it. Documented from official docs only.
- The exact list of MFEs enabled in a given Teak deployment is operator-dependent
  (Tutor + MFE config); the clone only exposes the *superset* of
  `*_MICROFRONTEND_URL` hooks, not which are actually deployed.
- Did not enumerate every per-feature waffle flag (e.g.
  `account.redirect_to_microfrontend`) beyond those surfaced in settings docstrings.

## Lessons for a Node.js / TypeScript LMS

- **Decoupling the frontend buys independent deploys but moves complexity into the
  boundary.** The hard parts of the MFE model aren't React — they're the
  *cross-origin plumbing*: a config-delivery endpoint, CORS with credentials, a
  shared CSRF-cookie domain, and token auth that survives cross-origin
  (the JWT cookie). If we go SPA-per-area, budget for that boundary up front; a
  single-origin Next.js/Remix app avoids most of it. The decision is origin
  topology, not "React vs server-rendered."
- **A runtime config endpoint beats baking URLs into builds.** Open edX ships one
  built MFE artifact and feeds it environment-specific URLs at boot via
  `/api/mfe_config/v1` (+ per-site overrides). That's a clean pattern worth copying
  for a TS LMS: build once, configure per environment/tenant at runtime, keep the
  override surface small and server-owned.
- **Migrate incrementally behind a toggle + redirect, not a big-bang rewrite.**
  Open edX kept the whole legacy Mako frontend alive and flipped experiences to
  MFEs one `*_mfe_is_active` toggle at a time (courseware is now default-on,
  others still gated). A per-area feature flag that chooses "old page vs redirect to
  new app" is a low-risk migration lever we'd want from day one.
- **The flip side — this is an accreted, not designed, architecture.** Two template
  engines, RequireJS *and* webpack, pipeline bundles *and* external SPAs, and a
  dozen independent `*_MICROFRONTEND_URL` toggles are the residue of a long
  migration, not a clean target state (the `DieHardPlugin` comment admits it). For a
  greenfield TS LMS, treat this as a cautionary tale: pick **one** rendering model
  and **one** build tool, and avoid carrying two frontends at once for longer than a
  bounded migration window.
