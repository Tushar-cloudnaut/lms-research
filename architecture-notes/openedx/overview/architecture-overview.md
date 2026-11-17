# Open edX — High-Level Architecture Overview

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer new to LMS internals; assumes the Moodle study.
> Study method: **source-first** (we did not run the heavy Tutor stack; we study
> the cloned `edx-platform` source + official docs, and mark anything that would
> need a running instance to confirm).

## 1. Purpose — what this note establishes

Before studying any single subsystem, see **how Open edX is shaped as a whole** —
and how fundamentally it differs from Moodle. Open edX is not one program; it's a
**Django monolith with two faces, backed by two kinds of database, surrounded by
separate services and React frontends.** That shape is the context for everything
else.

## 2. The headline: Open edX vs Moodle at a glance

| Aspect | Moodle | Open edX (Teak) |
|--------|--------|-----------------|
| Language / framework | PHP, no framework | **Python / Django** |
| Shape | one monolith, server-rendered | **monolith (`edx-platform`) + separate services + React MFEs** |
| "Two faces" | one app does everything | **LMS** (learners) + **Studio/CMS** (authors) — two Django projects, one codebase |
| Content store | relational only | **split: MySQL (ORM) + MongoDB (modulestore)** |
| Content component | activity modules (`mod_*`) | **XBlocks** |
| Background work | cron (adhoc/scheduled tasks) | **Celery** workers + a broker |
| Frontend | Mustache + AMD + reactive editor | **React micro-frontends (MFEs)** over REST APIs |

The single biggest conceptual difference: **course content doesn't live in the
SQL database.** It lives in the *modulestore* (MongoDB). Users, enrollments, and
grades live in MySQL. Hold that thought — it reshapes everything.

## 3. Two Django projects, one codebase: LMS and Studio

The repo root has two parallel Django projects (verified: `lms/` and `cms/`):

- **`lms/`** — the **Learning Management System**: the learner-facing site
  (dashboard, courseware, grades, enrollment, discussions).
- **`cms/`** — **"Studio" (CMS)**: the course-**authoring** tool for creating and
  editing content.

They share the same code, dependencies, and `manage.py`, but boot as **separate
processes** with separate settings, URLs, and WSGI apps (verified):

- `manage.py` dispatches `./manage.py lms …` vs `./manage.py cms …`, setting a
  `SERVICE_VARIANT` and a different settings base (`lms/envs` vs `cms/envs`).
- `lms/wsgi.py` and `cms/wsgi.py` are separate WSGI entry points (gunicorn in
  production).
- `lms/urls.py` wires learner routes (dashboard, `api/enrollment/v1/`,
  courseware); `cms/urls.py` is Studio-centric (OAuth2 login first, `contentstore`
  authoring views, course/library key patterns).
- Settings are layered: each project has `envs/common.py` (shared defaults) and
  `envs/production.py` (which does `from .common import *` then overrides) — the
  same "base + environment" layering idea as Moodle's `config.php` + `setup.php`,
  but done the Django way.

**Why two projects:** authoring and delivery have very different concerns
(Studio writes draft content into the modulestore; the LMS reads published
content and tracks learners). Splitting them lets each scale and deploy
independently while sharing the domain code.

## 4. How the monolith is organized: Django apps

Where Moodle has plugins in type-named folders, Open edX has **Django apps** in
four locations, differentiated by *sharing scope* (verified counts from
directory listings — well over 100 apps total):

| Location | Scope | Representative apps |
|----------|-------|---------------------|
| `common/djangoapps/` | shared by **both** LMS & Studio (~14) | `student` (the central user/enrollment app), `course_modes`, `entitlements`, `third_party_auth`, `track` (event tracking), `edxmako` |
| `openedx/core/djangoapps/` | platform-core shared services (~65) | `user_api`, `user_authn`, `enrollments`, `oauth_dispatch` (OAuth2 provider), `content_libraries`, `content_tagging`, `discussions`, `programs`, `plugins` (the plugin framework) |
| `lms/djangoapps/` | LMS-only (~45) | `courseware` (core content delivery), `grades`, `certificates`, `course_api`, `course_home_api`, `instructor`, `instructor_task`, `mobile_api` |
| `cms/djangoapps/` | Studio-only (~10) | `contentstore` (the heart of authoring), `course_creators`, `api` |

The convention: **`common` = both projects, `openedx/core` = reusable platform
services (newer well-factored code lands here), `lms`/`cms` = project-specific.**
`INSTALLED_APPS` lists them by dotted path (e.g.
`common.djangoapps.student.apps.StudentConfig`). This is Open edX's analog to
Moodle's subsystem/plugin split — but it's *Django apps*, a first-class framework
concept, rather than a hand-rolled component system.

## 5. The content subsystem: XBlocks + the modulestore (the big differentiator)

This is where Open edX diverges most from Moodle and from a "normal" Django app.

- **XBlocks** are the pluggable content-component model (a problem, a video, an
  HTML block, a whole course — all XBlocks). The legacy content library is
  `xmodule/`; XBlock is the modern SDK. *(A dedicated note will go deep.)*
- **The modulestore** (`xmodule/modulestore/`) stores course **structure and
  content in MongoDB**, not SQL. Key pieces (verified): `mixed.py`
  (`MixedModuleStore`, a façade routing to a backend), `split_mongo/` (the modern
  versioned "Split Mongo" store), `mongo/` (the legacy store), `draft*.py` (the
  **draft vs published** branches), `xml_importer`/`xml_exporter` (OLX
  import/export).
- **Draft vs published** is first-class: Studio edits the *draft* branch; the LMS
  renders the *published* branch (`MODULESTORE_BRANCH = 'published-only'` for LMS
  by default). This is a genuinely different model from Moodle, where a course
  edit is immediately live.

So: **Studio authors content → modulestore (MongoDB, versioned, draft/published);
LMS reads published content to render courseware; MySQL holds everything *about*
learners** (who's enrolled, their grades, certificates).

## 6. The data stores (verified from `lms/envs/common.py`)

```mermaid
flowchart TB
    subgraph Projects["edx-platform (one codebase)"]
        LMS["lms/ (learners)\nwsgi + urls + envs + djangoapps"]
        CMS["cms/ Studio (authors)\nwsgi + urls + envs + djangoapps"]
    end
    MYSQL[("MySQL (Django ORM)\nusers, enrollment, grades,\ncertificates, config")]
    MONGO[("MongoDB (modulestore + contentstore)\ncourse structure, XBlock content,\ndraft/published, static assets")]
    CELERY["Celery workers\n(async tasks)"]
    BROKER[("Broker + cache\n(RabbitMQ/Redis, memcached)")]
    SEARCH[("Search\n(Elasticsearch)")]

    CMS -->|writes draft/published| MONGO
    LMS -->|reads published| MONGO
    LMS --> MYSQL
    CMS --> MYSQL
    LMS -. enqueues .-> BROKER --> CELERY
    CMS -. enqueues .-> BROKER
    CELERY --> MYSQL
    LMS --> SEARCH

    subgraph Outside["Separate services + frontends"]
        MFE["React MFEs\n(learning, account, authn, ...)"]
        SVC["Services: forum, notes,\ncredentials, discovery, ecommerce"]
    end
    MFE -->|REST + OAuth2| LMS
    LMS <-->|REST + OAuth2| SVC
```

- **MySQL** (Django ORM) — `DATABASES` defines `default` (db `edxapp`), a
  `read_replica`, and `student_module_history`. Users, enrollment, grades, etc.
- **MongoDB** — `DOC_STORE_CONFIG` + `MODULESTORE` (`MixedModuleStore` → split /
  draft) + `CONTENTSTORE` (course static assets in Mongo/GridFS).
- **Celery** — extensive `CELERY_*` config, multiple priority queues, per-project
  `celery.py`. Default broker transport is AMQP (RabbitMQ) in base settings.
- **Caching** — `CACHES` default to memcached in base settings.
- **Search** — `SEARCH_ENGINE` defaults to `None` in `common.py`; `production.py`
  wires Elasticsearch (`search.elastic.ElasticSearchEngine`) when enabled.

*(Honest flag: Redis and Meilisearch are commonly used in real deployments like
Tutor, but they're introduced at the deployment-config layer — they are **not**
hard-coded in `edx-platform`'s base settings, which default to memcached +
RabbitMQ + Elasticsearch. Verified from source; the Tutor-level choices are not
runtime-confirmed here since we didn't run Tutor.)*

## 7. Beyond the monolith: services + MFEs

`edx-platform` is one node in a **distributed system** (verified via settings
referencing external service URLs + OAuth2):

- **Separate services**: forum/comments, notes, credentials, course discovery/
  catalog, ecommerce — each a separate deployable, integrated over **REST +
  OAuth2** (the monolith is the OAuth2 provider via
  `openedx/core/djangoapps/oauth_dispatch/`).
- **Micro-frontends (MFEs)**: React apps that replaced many server-rendered pages
  (`LEARNING_MICROFRONTEND_URL`, `ACCOUNT_/AUTHN_/PROFILE_...` settings). They call
  the monolith's REST APIs. `lms/djangoapps/mfe_config_api` serves their runtime
  config.
- **Where the APIs live in-repo**: `*/api/` and `*/rest_api/` subpackages
  (e.g. `openedx/core/djangoapps/enrollments`, `lms/djangoapps/course_home_api`,
  `cms/djangoapps/api`). These endpoints are the MFE ↔ backend contract.

This is a sharp contrast to Moodle, whose web services expose the *same* monolith
to a mobile app, but whose web UI is still server-rendered from the monolith. Open
edX has pushed the UI *out* into separate React apps that are pure API clients.

## 8. Request entry (shape only; deep lifecycle is a later note)

Each project boots its own WSGI app (`lms/wsgi.py` / `cms/wsgi.py`) → Django
middleware stack (`MIDDLEWARE` in `envs/common.py`) → the project's `urls.py`,
which combines hard-coded patterns with **pluggable URL patterns** from installed
plugin apps (`get_plugin_url_patterns`). So, like Moodle, installed extensions can
contribute routes — but via Django's URL framework, not filesystem-as-router.

## Verified findings

- `edx-platform` contains **two Django projects** (`lms/`, `cms/`) sharing one
  codebase, dispatched by `manage.py`, with separate settings/urls/wsgi.
  **[verified: `manage.py`, `lms/`, `cms/`, `*/wsgi.py`, `*/urls.py`]**
- Apps live in four scope-differentiated locations (`common/djangoapps`,
  `openedx/core/djangoapps` ~65, `lms/djangoapps` ~45, `cms/djangoapps` ~10);
  100+ apps total. **[verified: directory listings + INSTALLED_APPS convention]**
- Course content/structure lives in the **MongoDB modulestore**
  (`xmodule/modulestore/`, `MixedModuleStore` → split/draft, draft vs published),
  **separate from MySQL** which holds users/enrollment/grades.
  **[verified: `lms/envs/common.py` MODULESTORE/DATABASES + modulestore source]**
- Base settings use MySQL + MongoDB + memcached + Celery/AMQP + (production)
  Elasticsearch. **[verified: `lms/envs/common.py`, `production.py`]**
- Open edX is a monolith **plus** separate services (forum, notes, credentials,
  discovery, ecommerce) **plus** React MFEs, integrated via REST + OAuth2.
  **[verified: settings service URLs, MFE URLs, `oauth_dispatch`, `rest_api` dirs]**

## Architectural observations & interpretations

- **The LMS/Studio split is a clean separation of "author" from "deliver"** that
  Moodle doesn't make — Moodle edits courses live. The cost is a draft/published
  modulestore and two deployables; the benefit is independent scaling and a real
  publishing workflow. *(interpretation)*
- **The MySQL + MongoDB split is the defining decision.** Putting flexible,
  deeply-nested, versioned course trees in a document store (Mongo) and
  transactional learner data in a relational store (MySQL) is a deliberate
  polyglot-persistence choice — powerful, but it means two consistency models and
  two mental models. We'll weigh this hard for our Node LMS. *(interpretation)*
- **"Monolith + services + MFEs" is mid-migration architecture.** Open edX
  started as a Django monolith and has been extracting services and pushing the UI
  into React MFEs for years. So we see *both* the old (server-rendered Mako
  templates, `edxmako`) and the new (REST + React) coexisting — much like Moodle's
  layered legacy, but along a service/frontend axis. *(interpretation)*
- **Django gives Open edX for free what Moodle hand-rolled**: the ORM, migrations,
  app system, URL routing, middleware, admin. Open edX's "plugin system" builds on
  Django apps rather than inventing a component loader. *(interpretation)*

## Open questions / not yet investigated (each a later note)

- The **request lifecycle** in depth (middleware, auth, courseware rendering).
- **XBlocks + modulestore** internals (the content model — the big one).
- **Auth** across the monolith + services (OAuth2, JWT, session).
- The **MySQL data model** (Django apps' `models.py`) and the **MongoDB document
  shapes** (the latter would benefit from a running instance — flagged).
- **Celery** task architecture; the **MFE ↔ API** contract; the **plugin/
  extension** model (XBlocks + Django-app plugins + openedx-events/filters).
- Anything requiring **runtime inspection** (live Mongo documents, service-to-
  service wiring) is explicitly deferred/flagged, since we're studying
  source-first without the Tutor stack.

## Lessons for our Node.js / TypeScript LMS (preliminary — refined in synthesis)

1. **Separate authoring from delivery as an explicit decision.** Open edX's
   Studio/LMS split + draft/published content is worth seriously considering —
   it's a real content lifecycle Moodle lacks. We can get it without two whole
   apps (e.g. a draft/published state model).
2. **Polyglot persistence is a tool, not a default.** Open edX uses Mongo for
   flexible content trees and SQL for transactional data. For a Node LMS,
   Postgres with JSONB might give us the "flexible nested content" benefit
   *without* running two databases — a strong middle path to evaluate.
3. **Push the UI out as API clients early if we want MFEs.** Open edX shows the
   end state (React apps over REST/OAuth2) *and* the pain of getting there from a
   server-rendered monolith. If we want a decoupled frontend, designing the typed
   API boundary first (our web-services lesson) avoids that migration.
4. **Lean on the framework.** Open edX benefits enormously from Django's batteries
   (ORM, migrations, apps, admin). Our Node LMS should pick a framework/stack that
   gives us equivalents rather than hand-rolling them (Moodle's lesson, reinforced).
