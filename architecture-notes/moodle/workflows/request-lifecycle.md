
# Request Lifecycle / Bootstrap

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21

## Scope

How a normal web request boots Moodle and produces an HTML page, traced with
`course/view.php` as the concrete entry script. Covers: `config.php` vs
`lib/setup.php`, the ordered bootstrap, the global objects (`$CFG`, `$DB`,
`$SESSION`, `$USER`, `$SITE`, `$COURSE`, `$PAGE`, `$OUTPUT`), the Frankenstyle
autoloader, the lifecycle role of `require_login()`, and the
`$PAGE` → `$OUTPUT->header()` → content → `$OUTPUT->footer()` rendering pipeline.

**Out of scope (later subsystems):** deep auth/enrolment/capability internals of
`require_login()` and `accesslib.php`; `\core\session\manager::start()` session
hydration internals; theme/Mustache deep-dive; the DML query API in depth.

## How to reproduce

- Entry script studied: `moodle/course/view.php`. Hit it in the running site:
  http://localhost:8000/course/view.php?id=1 (after logging in).
- Source read directly (all paths relative to `moodle/`): `course/view.php`,
  `lib/setup.php`, `lib/classes/component.php`, `lib/dmllib.php`,
  `lib/dml/moodle_database.php`, `lib/moodlelib.php`, `lib/pagelib.php`,
  `lib/classes/output/core_renderer.php`, `lib/classes/output/renderer_base.php`,
  and the moodle-docker `config.docker-template.php` (what became our `config.php`).
- Line numbers below were re-verified with `grep -n` against the checkout.
- Graphify orientation graphs (code-only, offline):
  `graphify-out/auth/` (probe) and `graphify-out/output/`
  (`lib/classes/output`, 1048 nodes / 2023 edges). Graphify's `extract` takes a
  **directory**, not individual files.

## Entry points

A page script does almost no bootstrapping itself — it delegates to `config.php`.
`course/view.php`:

| Line | Code | Meaning |
|------|------|---------|
| `course/view.php:25` | `require_once('../config.php');` | First executable line; triggers the entire bootstrap. |
| `:26–27` | `require_once('lib.php')` + `completionlib.php` | Now safe — libraries are loaded. |
| `:57` | `$course = $DB->get_record('course', $params, '*', MUST_EXIST);` | First use of `$DB`, set up by `config.php`. |
| `:70` | `$PAGE->set_url('/course/view.php', $urlparams);` | Feed request state to `$PAGE`. |
| `:74` | `$context = context_course::instance($course->id, MUST_EXIST);` | Course context. |
| `:85` | `require_login($course);` | Auth/access gate (see below). |
| `:120` | `$PAGE->set_pagelayout('course');` | Choose the theme layout. |
| `:308` | `echo $OUTPUT->header();` | Begin HTML output. |

## Request / data flow

### config.php vs lib/setup.php — the key split

- **`config.php`** (per-site, generated from `config-dist.php`; ours is the
  moodle-docker template) does exactly two things and no logic:
  1. Creates and populates the `$CFG` global (`unset($CFG); $CFG = new stdClass();`
     then DB settings, `$CFG->prefix = 'm_'`, `$CFG->wwwroot`,
     `$CFG->dataroot = '/var/www/moodledata'`, debug flags, …).
  2. Hands control to the engine on its last line:
     `require_once(__DIR__ . '/lib/setup.php');`
- **`lib/setup.php`** is the version-controlled bootstrap engine. It must NOT be
  edited; `config.php` is the only file an admin changes. `$CFG` is *not* created
  here — setup.php requires it to already exist.

### lib/setup.php — ordered bootstrap (verified line numbers)

| Order | Line | Operation |
|-------|------|-----------|
| 1 | ~60 | Derive `$CFG->dirroot`, `$CFG->libdir`; validate dataroot/wwwroot. |
| 2 | — | Define bootstrap constants (`CLI_SCRIPT`, `AJAX_SCRIPT`, `WS_SERVER`, `NO_OUTPUT_BUFFERING`, PHP≥8.1 gate). |
| 3 | **437** | `define('MOODLE_INTERNAL', true);` — library files do `defined('MOODLE_INTERNAL') || die();` so they can't be hit directly over HTTP. |
| 4 | **441** | `require_once($CFG->libdir.'/classes/component.php');` — load `core_component`. |
| 5 | 442–590 | *Declare* the globals `$DB,$SESSION,$USER,$SITE,$PAGE,$COURSE,$OUTPUT` (populated later). |
| 6 | **592** | `\core\component::register_autoloader();` — register the Frankenstyle autoloader + Composer file-autoloads. |
| 7 | 608–619 | `ABORT_AFTER_CONFIG` fast path (optimized scripts return before libs/DB). |
| 8 | **620–640** | Load procedural libraries in order: `setuplib.php`(620) → `filterlib`, `ajaxlib`, `weblib`, `outputlib`, `navigationlib`, `dmllib`(628), `datalib`, `accesslib`(630), `deprecatedlib`, `moodlelib`(632), `enrollib`, `pagelib`(634), `blocklib`, `grouplib`, `sessionlib`(637), `editorlib`, `messagelib`, `modinfolib`. |
| 9 | **649** | `$OUTPUT = new bootstrap_renderer();` — placeholder renderer so early errors can display. Exception/error handlers registered next. |
| 10 | **687** | `setup_DB();` — creates `$DB` and connects (see $DB layer). |
| 11 | — | bootstrap.php cache + `initialise_cfg()` — merge `config`/`config_plugins` table into `$CFG`. |
| 12 | **840** | `initialise_fullme();` — populate `$FULLME,$ME,$FULLSCRIPT,$SCRIPT` (before session). |
| 13 | — | `context_system::instance();` caches `SYSCONTEXTID`. |
| 14 | **849 / 861 / 863** | `$SITE = get_site();` → `$COURSE = clone($SITE);` → `define('SITEID', $SITE->id);` |
| 15 | **907** | `\core\session\manager::start();` — populates `$SESSION` and `$USER` (`$USER` lives in the session; anonymous requests get the guest/empty user). |
| 16 | — | Content-type headers, theme-change-on-URL, language/locale (`moodle_setlocale()`). |
| 17 | **1050** | `$PAGE = new moodle_page();` — "marks PAGE and OUTPUT fully initialised … MUST be done at the end of setup". `$OUTPUT` is still the placeholder here. |
| 18 | ~1208 | Dispatch the `\core\hook\after_config` hook; return to the page script. |

### The Frankenstyle autoloader (`lib/classes/component.php`)

- `register_autoloader()` (**:177**): `spl_autoload_register([self::class,'classloader'])`
  (unless `COMPONENT_CLASSLOADER` is defined), then `require_once`s a fixed list of
  Composer bootstrap files to mimic Composer's file autoloading.
- `classloader($classname)` (**:210**) resolves in order: precomputed `$classmap`
  → `$classmaprenames` (deprecated aliases via `class_alias` + debugging notice)
  → `psr_classloader()` → PHPUnit-only test paths.
- **Frankenstyle → file mapping** (`:192–207`): component name is the namespace
  prefix and its `classes/` dir is the PSR-4 root. Core: `\core\output\core_renderer`
  → `lib/classes/output/core_renderer.php`. Plugin: `\mod_forum\xx\yy` →
  `mod/forum/classes/xx/yy.php`.

### require_login() — the access gate (`lib/moodlelib.php:2254`)

Called at `course/view.php:85` as `require_login($course)`. Signature:
`require_login($courseorid=null, $autologinguest=true, $cm=null, $setwantsurltome=true, $preventredirect=false)`.
Lifecycle role (verified for the head of the function; deeper steps continue
further down and into `accesslib.php` — flagged as not fully read):

1. Force `$preventredirect` for byteserving / AJAX.
2. Resolve `$course` (and `$cm` via `get_fast_modinfo()` so activity access
   applies); default to `$SITE`.
3. Session-timeout handling: stash `$SESSION->wantsurl = qualified_me()` and
   `redirect(get_login_url())` (or throw if `$preventredirect`).
4. `if (!isloggedin())`: optional guest auto-login (`complete_user_login`), else
   run each enabled auth plugin's `pre_loginpage_hook()`
   (`get_enabled_auth_plugins()`/`get_auth_plugin()`), else
   `redirect(get_login_url())`.
5. Login-as checks, forced password change, user-not-fully-set-up, site policy,
   and enrolment / `can_access_course` / visibility checks (tail of function).

Net effect by the time it returns: `$USER` is authenticated-or-guest, course
context is set, and access is authorized; otherwise it redirected or threw.

### Output / rendering pipeline

Canonical shape: configure `$PAGE` → `echo $OUTPUT->header()` → content →
`echo $OUTPUT->footer()`.

- **`$PAGE`** (`moodle_page`, `lib/pagelib.php:110`) accumulates request/context
  state via `set_url` / `set_pagelayout` / `set_title` / `set_heading`. It also
  tracks a state machine: `STATE_BEFORE_HEADER → STATE_PRINTING_HEADER →
  STATE_IN_BODY → STATE_DONE`.
- **`$OUTPUT` (real renderer)** is created **lazily**, not in setup.php.
  `moodle_page::initialise_theme_and_output()` (`pagelib.php:1843`) loads the
  theme (`theme_config::load()`) and sets
  `$OUTPUT = $this->get_renderer('core', null, $target)` → a
  **`core_renderer`** (`lib/classes/output/core_renderer.php:64`,
  `extends renderer_base`). This replaces the `bootstrap_renderer` placeholder.
- **`header()`** (`core_renderer.php:854`): dispatch `before_http_headers` hook →
  add body classes → `theme->init_page()` → set `STATE_PRINTING_HEADER` →
  `render_page_layout(theme->layout_file(pagelayout))` → split the rendered
  layout on a "main content" token: return the part before as the header now,
  stash the part after for `footer()`. Throws if the layout lacks the
  `$OUTPUT->main_content()` placeholder.
- **`footer()`** (`core_renderer.php:983`): pop the stashed footer, append perf
  info / JS end-code, set `STATE_DONE`.
- **Mustache**: `renderer_base::render_from_template($name, $context)`
  (`renderer_base.php:165`) loads/caches a template via the Mustache engine and
  returns `trim($template->render($context))`. Renderables are dispatched by
  `renderer_base::render()` to a `render_<widget>()` method or a named template.

### $DB layer

- `$DB` is an instance of a driver subclass of abstract `moodle_database`
  (`lib/dml/moodle_database.php:70`).
- `setup_DB()` (`lib/dmllib.php:297`, called at `setup.php:687`) calls
  `moodle_database::get_driver_instance($CFG->dbtype, $CFG->dblibrary)`
  (`moodle_database.php:196`), which builds the class name
  `"{$type}_{$library}_moodle_database"`, `require_once`s
  `"$CFG->libdir/dml/$classname.php"`, and returns `new $classname()`.
  With our config (`dbtype=pgsql`, `dblibrary=native`) this is
  **`pgsql_native_moodle_database`**.
- Then `$DB->connect($CFG->dbhost, $CFG->dbuser, …, $CFG->prefix, $CFG->dboptions)`.
  The `$CFG->prefix` (`m_`) is applied by the driver, so query code uses
  unprefixed table names (`$DB->get_record('course', …)`).

## Diagram

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant V as course/view.php
    participant C as config.php
    participant S as lib/setup.php
    participant CC as core_component
    participant DB as $DB (pgsql_native)
    participant SM as session\manager
    participant P as $PAGE (moodle_page)
    participant O as $OUTPUT (core_renderer)

    B->>V: GET /course/view.php?id=1
    V->>C: require_once ../config.php  (view.php:25)
    C->>C: build $CFG (db, wwwroot, dataroot, prefix m_)
    C->>S: require_once lib/setup.php
    S->>S: define MOODLE_INTERNAL (437)
    S->>CC: require component.php (441)
    S->>CC: register_autoloader() (592)
    S->>S: load procedural libs 620-640
    S->>O: $OUTPUT = bootstrap_renderer (placeholder, 649)
    S->>DB: setup_DB() -> connect pgsql (687)
    S->>S: initialise_cfg(), initialise_fullme() (840)
    S->>S: $SITE = get_site(); $COURSE = clone($SITE); SITEID (849-863)
    S->>SM: session\manager::start() -> $SESSION, $USER (907)
    S->>P: $PAGE = new moodle_page() (1050)
    S-->>V: return (globals ready)

    V->>DB: $DB->get_record('course', ...) (57)
    V->>P: set_url / context_course::instance (70,74)
    V->>V: require_login($course) (85) -- auth/context/enrolment gate
    V->>P: set_pagelayout('course'), set_heading (120,308)

    V->>O: echo $OUTPUT->header() (308)
    O->>P: initialise_theme_and_output() -> real core_renderer (pagelib 1843)
    O->>O: render_page_layout(theme layout) + Mustache templates
    O-->>B: <html> ... up to main content
    V->>V: echo course format content (format.php)
    V->>O: echo $OUTPUT->footer()
    O-->>B: ... closing HTML, JS end-code
```

## Verified findings

All confirmed by reading source at the cited paths/lines (re-checked with
`grep -n`). Where Graphify was used it was only for orientation; the facts below
come from source.

- `config.php` only builds `$CFG` and then `require_once lib/setup.php`
  (moodle-docker template, final line). `lib/setup.php` is the real bootstrap
  engine and is not meant to be edited. **[verified: config.docker-template.php,
  course/view.php:25]**
- Globals are born at distinct points: `$DB` at `setup.php:687` (`setup_DB`),
  `$SESSION`/`$USER` at `setup.php:907` (`session\manager::start`), `$SITE` at
  `:849`, `$COURSE` at `:861`, `$PAGE` at `:1050`; `$OUTPUT` starts as a
  `bootstrap_renderer` placeholder at `:649` and is swapped for the real
  `core_renderer` lazily in `moodle_page::initialise_theme_and_output()`
  (`pagelib.php:1843`). **[verified]**
- `MOODLE_INTERNAL` is defined at `setup.php:437`; library files guard on it so
  they cannot be requested directly over HTTP. **[verified]**
- The autoloader is Moodle's own Frankenstyle PSR loader registered at
  `setup.php:592` via `core_component::register_autoloader()`, not raw Composer
  autoloading (though Composer *file* autoloads are pulled in). Namespace prefix =
  component, `classes/` = PSR-4 root. **[verified: component.php:177,192-207,210]**
- `$DB` resolves to `pgsql_native_moodle_database` for our config via the
  `"{type}_{library}_moodle_database"` naming convention in
  `moodle_database::get_driver_instance()` (`moodle_database.php:196`); the
  `m_` prefix is applied inside the driver. **[verified]**
- Rendering splits a single theme layout render into header/footer around a
  "main content" token (`core_renderer::header()` at `:854`, `footer()` at
  `:983`); the page runs a state machine `BEFORE_HEADER→…→DONE`
  (`pagelib.php:110`). **[verified]**
- Graphify (code-only, offline) parses this PHP correctly: it reported
  `core_renderer extends renderer_base` and the output layer as 1048 nodes /
  2023 edges; the `auth/` probe spot-check (`core_auth_external extends
  external_api` at `classes/external.php:46`) matched source exactly.
  **[verified against source]**

## Assumptions & open questions
- ~~The **tail of `require_login()`** (site-policy, enrolment /
  `can_access_course` / visibility checks)~~ — **CLOSED** in
  `modules/access-control.md` §6: order is login → course visibility → enrolment
  → activity availability, then the activity's own `require_capability`.
- ~~**`\core\session\manager::start()` internals**~~ — **CLOSED** in
  `modules/access-control.md` §7: pluggable handlers (file/DB/redis/memcached),
  `$USER` rehydrated from the session store each request, sid regenerated on login. and which session handler (file / DB / redis) is used — not yet read.
  *(open)*
- Whether any `ABORT_AFTER_CONFIG` / AJAX / WS entry points materially change
  this order for non-page requests — only the standard web-page path was traced.
  *(assumption: the DB/session/page ordering holds; fast paths return earlier)*

## Lessons for a Node.js / TypeScript LMS

1. **No front controller; every script re-bootstraps via a shared include.**
   Moodle has no central router — each `*.php` file is an entry point that
   `require`s `config.php`. A Node LMS would instead use a single app entry +
   router + middleware chain. Moodle's model is a product of PHP's
   script-per-request history, not an ideal to copy. *(Moodle-specific)*
2. **Global mutable singletons (`$CFG,$DB,$USER,$PAGE,$OUTPUT`) vs dependency
   injection.** Moodle leans on request-global state; it's convenient but makes
   testing and reasoning about data flow harder. The reusable idea is the *set*
   of concerns (config, db handle, current user, page/response context, renderer)
   — in Node these map cleanly to an injected request context / DI container
   rather than globals. *(principle worth reusing, mechanism to avoid)*
3. **Convention-based autoloading + a component registry is powerful.** The
   Frankenstyle `component → classes/` mapping gives a uniform, discoverable
   plugin layout. A Node LMS can get the same win with a clear package/module
   convention and a manifest, without Moodle's hand-rolled classloader. *(reusable)*
4. **A response/page abstraction with an explicit state machine** (`$PAGE` +
   `BEFORE_HEADER→IN_BODY→DONE`) cleanly separates "accumulate page metadata" from
   "render". That separation is worth keeping; the lazy renderer swap and
   token-splitting of a single layout is an implementation detail driven by PHP's
   echo-as-you-go output model. *(principle reusable, mechanism PHP-specific)*
