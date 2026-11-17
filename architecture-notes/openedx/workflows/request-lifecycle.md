# Open edX — Request Lifecycle & Django App Wiring

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX architecture-overview note.
> Study method: source-first (no running stack). Note: some glue lives in
> **external pip packages** (`edx_django_utils`, `crum`) not in this clone — those
> are verified via call sites + the declared contract, and flagged.

## 1. Purpose

How does a request boot Open edX and get served? This is the Django counterpart
to the Moodle request-lifecycle note. The shape is very different: where Moodle
re-bootstraps a global world on every `.php` hit, Open edX relies on **Django's
startup + middleware + URLconf**, configured through **layered settings**, and
extended through an **entry-point-based plugin system**.

## 2. Boot & settings layering (the "config + bootstrap" equivalent)

Open edX runs **two Django projects from one checkout**; *which* one runs is
decided by the **settings module**, not a single config file.

- **CLI entry** `manage.py` is unusual: its first arg is `lms` or `cms`. It sets
  `DJANGO_SETTINGS_MODULE` (default `lms.envs.devstack_docker`) and
  `SERVICE_VARIANT`, then defers to Django. *(verified: `manage.py`)*
- **Web entry** `lms/wsgi.py` / `cms/wsgi.py` set the settings module and call
  `get_wsgi_application()`, which runs `django.setup()` — reading the settings,
  populating the app registry from `INSTALLED_APPS`, and calling each
  `AppConfig.ready()`. *(verified)*

**Settings are layered by `import *` + override** (the real parallel to Moodle's
`config.php` → `setup.php`):

```
common.py   (base defaults: INSTALLED_APPS, MIDDLEWARE, REST_FRAMEWORK, ...)
   ↓ from .common import *
production.py  (overrides + reads YAML config via LMS_CFG, splats keys into settings)
   ↓ from .production import *
devstack.py / test.py / docker-production.py / ...  (environment tweaks)
```

- `production.py` reads a **YAML config file** (`LMS_CFG`) and `vars().update()`s
  its keys into Django settings — with a **denylist** (`FEATURES`, `JWT_AUTH`,
  `REST_FRAMEWORK`, `CELERY_QUEUES`…) for keys that need *merge*, not *replace*.
  That YAML file is the deployment's real config layer (what Tutor would
  generate). *(verified)*
- `INSTALLED_APPS` lists apps by their **`AppConfig` dotted path** (e.g.
  `lms.djangoapps.lms_initialization.apps.LMSInitializationConfig`). The
  convention: each Django app has `apps.py` with an `AppConfig`; plugin apps add a
  `plugin_app` dict on it (§3). *(verified)*

## 3. The plugin system — entry-point-based (the key contrast with Moodle)

This is Open edX's main extensibility mechanism, and it's architecturally
*different* from Moodle's directory-scan + naming conventions.

- **A plugin is any pip-installed Python package** that advertises a setuptools
  **entry point** under the group `lms.djangoapp` or `cms.djangoapp` (verified:
  `ProjectType.LMS = 'lms.djangoapp'`, `ProjectType.CMS = 'cms.djangoapp'` in
  `openedx/core/djangoapps/plugins/constants.py`).
- Its `AppConfig` carries a **declarative `plugin_app` dict** stating which
  settings files to merge, which URL module/namespace/regex to mount, and which
  signal receivers to connect.
- edx-platform auto-discovers them at boot: at the bottom of `common.py`,
  `INSTALLED_APPS.extend(get_plugin_apps(ProjectType.LMS))` +
  `add_plugins(..., SettingsType.COMMON)`; `production.py` calls `add_plugins(...,
  PRODUCTION)`; `lms/urls.py` calls
  `urlpatterns.extend(get_plugin_url_patterns(ProjectType.LMS))`; signals are
  wired in `PluginsConfig.ready()`. *(verified: all call sites in edx-platform)*

**Moodle vs Open edX plugin discovery:**

| | Moodle | Open edX |
|--|--------|----------|
| How plugins are found | scan well-known dirs (`mod/`, `blocks/`…) + `version.php` | **Python packaging entry points** (`lms.djangoapp`) |
| What a plugin declares | naming conventions + `db/*.php` files | a declarative `plugin_app` dict on its `AppConfig` |
| Install | drop files into the tree | `pip install` the package |
| Extends | callbacks / Hooks API | settings + URLs + Django signals |

So Open edX leans on the **language's package manager** for extensibility, while
Moodle hand-rolls a filesystem component system. Open edX plugins are installed
like any Python dependency, not copied into the app.

> **Flag:** the discovery functions (`get_plugin_apps`, `add_plugins`,
> `get_plugin_url_patterns`) live in the external **`edx_django_utils.plugins`**
> package, pip-installed and *not* in our shallow clone. Verified via edx-platform
> call sites + the `plugin_app` contract, not by reading that package's source.

## 4. URL routing

`ROOT_URLCONF` is `lms.urls` (or `cms.urls`). `urlpatterns` is a Django list built
top-to-bottom; first match wins. Two patterns (verified in `lms/urls.py`):
- direct `path(route, view, name=...)` — e.g. `dashboard` →
  `student_views.student_dashboard`;
- `path(prefix, include('app.urls'))` — delegate to an app's URLconf, e.g.
  `include('common.djangoapps.student.urls')`.

After the static list it appends **plugin routes**
(`get_plugin_url_patterns(ProjectType.LMS)`) and then **MFE "backend-for-frontend"
API groups** (e.g. `api/course_home/` explicitly described in-source as the
Learning MFE's BFF). Feature-flagged blocks add more (`ENABLE_MOBILE_REST_API`,
etc.). This is where the dual nature shows: some routes serve HTML pages, many
serve JSON APIs for MFEs.

## 5. The middleware stack — what runs on every request

`MIDDLEWARE` (verified, `lms/envs/common.py`) is a long chain; each wraps the
next. The architectural signal is that **Open edX replaces several stock Django
middlewares with hardened variants** and layers platform concerns on every
request. The important ones in order:

```mermaid
flowchart TD
    WSGI["wsgi -> get_wsgi_application()"] --> XFF["XForwardedForMiddleware (proxy IP/host)"]
    XFF --> CSP["Content-Security-Policy"]
    CSP --> CRUM["crum: stash request/user in thread-local"]
    CRUM --> RC["RequestCacheMiddleware (reset per-request cache)"]
    RC --> MON["monitoring cluster (telemetry attrs)"]
    MON --> JWTC["JwtAuthCookieMiddleware (rebuild JWT from cookies)"]
    JWTC --> SAFE["SafeSessionMiddleware (hardened session)"]
    SAFE --> AUTH["CacheBackedAuthenticationMiddleware -> request.user"]
    AUTH --> CSRF["CSRF + CORS (cross-domain for MFEs)"]
    CSRF --> GEO["geo / embargo"]
    GEO --> I18N["dark-lang + LocaleMiddleware (order matters)"]
    I18N --> THEME["CurrentSiteThemeMiddleware"]
    THEME --> WAFFLE["WaffleMiddleware (feature flags)"]
    WAFFLE --> URLS["URL resolution -> view"]
```

Key swaps (Open-edX-specific, verified):
- **`SafeSessionMiddleware`** replaces Django's `SessionMiddleware` — binds the
  session to the authenticated user, guards against hijacking.
- **`CacheBackedAuthenticationMiddleware`** replaces Django's
  `AuthenticationMiddleware` — cache-backed `request.user` lookup.
- **`JwtAuthCookieMiddleware`** reassembles a JWT from split cookies so API
  requests can auth via JWT (the MFE path).
- Plus site/theme (`CurrentSiteThemeMiddleware`), feature flags
  (`WaffleMiddleware`), geo/`EmbargoMiddleware`, dark-lang-before-locale, and a
  monitoring cluster.

This is the real equivalent of Moodle's `setup.php` per-request steps — but
expressed as composable middleware rather than a linear bootstrap script.

## 6. Request → view → response: the dual model

The defining feature of Open edX's request handling is that it serves **two kinds
of response from the same stack** (verified):

```mermaid
flowchart LR
    REQ["request (after middleware)"] --> RES["URLconf resolves a view"]
    RES --> LEGACY["Legacy view\n-> edxmako render_to_response\n-> Mako template -> HTML"]
    RES --> API["DRF APIView / ViewSet\n-> JSON (JSONRenderer)"]
    LEGACY --> BROWSER["server-rendered page\n(dashboard, courseware shell)"]
    API --> MFE["React MFE / mobile\n(fetches JSON, renders client-side)"]
```

- **Legacy server-rendered (Mako)**: views call `edxmako` helpers
  (`common/djangoapps/edxmako/shortcuts.py` `render_to_response` /
  `render_to_string`), which render **Mako templates** registered as a Django
  template backend. This is Open edX's equivalent of Moodle's server-rendered
  Mustache output.
- **REST/JSON (for MFEs + mobile)**: DRF, configured by `REST_FRAMEWORK`
  (verified). Defaults: **JWT auth first, then session**; **JSON-only renderer**
  (no browsable API); default pagination; custom exception handler; throttles.
  API views are mounted under the `api/...` includes.

Per-request auth lifecycle: for browser requests, `SafeSessionMiddleware` +
`CacheBackedAuthenticationMiddleware` set `request.user` *in middleware* before
the view runs; for API requests, `JwtAuthCookieMiddleware` rebuilds the JWT in
middleware and DRF's auth classes finalize auth *at the view*. (Deep auth is a
later note.)

## 7. Global request state (the `$USER`/`$PAGE` parallel)

Open edX avoids threading the request through every call using **thread-locals**,
conceptually like Moodle's request globals (verified wiring):
- **`crum`** (`CurrentRequestUserMiddleware`, near the top of the stack) stashes
  the request+user in a thread-local; code calls `crum.get_current_request()` /
  `get_current_user()`. `openedx/core/lib/request_utils.py` wraps this and, when
  there's no active request (tests, Celery tasks, XBlocks), **fabricates a stub
  request** so URL building still works — a notable gotcha.
- **`RequestCache`** (`edx_django_utils.cache`) resets a per-request memo cache at
  request start; code memoizes within one request without passing state around.

> **Flag:** `crum` and `edx_django_utils.cache` are external packages, not in this
> clone — wiring + a consumer verified, implementations not read here.

## Verified findings

- Two Django projects, one checkout; the settings module selects which runs;
  `django.setup()` loads apps from `INSTALLED_APPS` and runs `AppConfig.ready()`.
  **[verified: `manage.py`, `*/wsgi.py`, `common.py`]**
- Settings layer via `import *` + override (`common` → `production` → env), with
  `production.py` splatting a YAML config (`LMS_CFG`) into settings with a
  merge-denylist. **[verified: `lms/envs/*.py`]**
- The plugin system is **entry-point-based** (`lms.djangoapp`/`cms.djangoapp`),
  with a declarative `plugin_app` dict; plugins are pip-installed, auto-discovered
  via `get_plugin_apps`/`add_plugins`/`get_plugin_url_patterns`. **[verified: call
  sites + `plugins/constants.py`; discovery impl in external pkg — flagged]**
- `urlpatterns` built top-to-bottom (direct + `include`), extended with plugin
  routes and MFE BFF API groups. **[verified: `lms/urls.py`]**
- Open edX swaps hardened middlewares (`SafeSessionMiddleware`,
  `CacheBackedAuthenticationMiddleware`, `JwtAuthCookieMiddleware`) and layers
  site/theme/waffle/geo/i18n/monitoring. **[verified: `MIDDLEWARE`]**
- Dual response model: legacy Mako server-rendered pages (`edxmako`) **and**
  DRF JSON APIs (JWT-first, JSON-only) for MFEs/mobile. **[verified: `edxmako/
  shortcuts.py`, `REST_FRAMEWORK`]**
- Current request/user via `crum` thread-local; per-request memo via
  `RequestCache`. **[verified wiring; external impl flagged]**

## Architectural observations & interpretations

- **Open edX gets its "bootstrap" from Django**, so the per-request work is a
  *middleware chain* rather than Moodle's hand-rolled `setup.php`. More modular
  and inspectable; the cost is a long stack where order matters subtly
  (dark-lang before locale, session-domain-override last). *(interpretation)*
- **Entry-point plugins are cleaner than Moodle's directory conventions**:
  typed-ish declarative `plugin_app`, installed via the package manager, invisible
  to the core tree. The flip side — like Moodle — is that the wiring is still
  partly *runtime discovery* (entry points) that static tools can't fully see.
  *(interpretation)*
- **The dual Mako/REST response model is mid-migration**: Open edX is moving from
  server-rendered Mako pages to React MFEs over JSON, so both coexist. Same
  "evolving mechanism, bridged legacy" theme we saw in Moodle — here along the
  server-rendered-vs-API axis. *(interpretation)*
- **Hardened middleware swaps signal security maturity** (safe sessions, split-
  cookie JWT, CSP, embargo) — a large multi-tenant platform's accumulated
  defenses. Worth learning from. *(interpretation)*
- **Thread-local request state (`crum`) is the same convenience/testability
  trade-off** as Moodle's globals — handy, but the "no request → fabricate a stub"
  fallback is exactly the kind of implicit magic DI avoids. *(interpretation)*

## Open questions / not yet investigated

- Internals of `edx_django_utils.plugins` / `crum` / `edx_django_utils.cache`
  (external packages not in this clone). *(open — would need those repos)*
- The deep **auth** mechanics (JWT/OAuth2 issuance, session hardening) — next note.
- How **comprehensive theming** resolves per-site in `CurrentSiteThemeMiddleware`.
- Courseware rendering specifics (how a view pulls XBlocks from the modulestore
  and renders them) — belongs with the XBlock/modulestore note.

## Lessons for our Node.js / TypeScript LMS

1. **Compose request handling as middleware, not a monolithic bootstrap.** Open
   edX's chain (auth, i18n, site/theme, feature flags, monitoring) is the model —
   Express/NestJS middleware or a framework's request pipeline gives us this
   natively and inspectably. Keep order explicit and documented.
2. **Use the package manager for extensibility.** Open edX's entry-point plugins
   are more robust than drop-in-a-folder: plugins are npm packages with a declared
   manifest, installed as dependencies. We can do the same in Node with a plugin
   registry + typed manifest — and gain compile-time contracts (our recurring
   "typed over convention" lesson).
3. **Design for the dual response model deliberately.** If we'll have a decoupled
   React frontend, commit to JSON APIs as the primary path from day one (and avoid
   Open edX's long server-rendered→MFE migration). Our web-services lesson applies:
   one typed API, many clients.
4. **Prefer explicit request context over thread-local globals.** Open edX's
   `crum`/`RequestCache` solve a real need (current user/request everywhere) but
   via thread-local magic with stub-request fallbacks. In Node (no thread-locals
   anyway) we'd pass a typed request context explicitly or use
   AsyncLocalStorage deliberately — clearer and more testable.
5. **Layer configuration (base → env → secrets) with clear merge semantics.** Open
   edX's `common → production(+YAML)` with a merge-denylist is a decent pattern;
   we'd use typed, validated config (e.g. Zod-checked env + layered files).
