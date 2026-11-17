# Frontend Rendering & JavaScript

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Closes the loop on the request-lifecycle note (`$OUTPUT`/Mustache) and ties to
> the web-services note (`core/ajax`).

## 1. Purpose — what LMS problem does this solve?

An LMS UI has to be **themeable** (institutions rebrand it), **consistent** (the
same button looks the same everywhere), **translatable**, **interactive**
(drag-drop course editing, modals, async loads), and increasingly **shared with
a mobile app**. Doing all of that without a disciplined rendering layer leads to
HTML strings scattered through PHP and duplicated markup between server and
client.

Moodle's answer has one unifying idea: **renderable objects turn into plain data,
which Mustache templates turn into HTML — and the *same* templates render on both
the PHP server and the JavaScript client.** Theming is layered overrides on top
of that. This note traces that pipeline and the JS layer that adds behavior.

## 2. The rendering pipeline (server side)

Picking up from the request-lifecycle note (where `$OUTPUT` becomes a
`core_renderer` and `$OUTPUT->header()` renders the theme layout), here's the
full chain. A correction worth noting: in 4.5 the output classes live in the
**`core\output`** namespace under `lib/classes/output/` (autoloaded), with
legacy aliases — not the old `lib/outputrenderers.php`.

### Step 1 — renderable → plain data (`export_for_template`)

Moodle code builds a **renderable/templatable** object, which converts itself to
a pure array/stdClass of simple values via `export_for_template(renderer_base
$output)`. That plain "context" is the *only* thing the template ever sees — so
templates never touch live PHP objects. (Interfaces: `renderable` is a marker,
`templatable::export_for_template()`, `named_templatable::get_template_name()`.)

### Step 2 — the renderer dispatches (`$OUTPUT->render()`)

`renderer_base::render($widget)` (`lib/classes/output/renderer_base.php:215`,
verified) resolves markup in priority order:
1. a `render_<widget>()` **method** on the renderer if one exists (lets a
   theme/plugin fully override markup in PHP), else
2. if `named_templatable`, render `get_template_name()` with
   `export_for_template()`, else
3. if `templatable`, guess the template `component/classname` and render
   `export_for_template()`.

### Step 3 — Mustache turns context into HTML (`render_from_template`)

`renderer_base::render_from_template($name, $context)` (`:165`) uses a shared
`mustache_engine` (built once per renderer in `get_mustache()`, `:70`) with a
set of **custom helpers**:

| Helper | Does |
|--------|------|
| `{{#str}}key, comp{{/str}}` | `get_string()` — i18n |
| `{{#pix}}t/edit,comp{{/pix}}` | theme icon via the icon system (FontAwesome) |
| `{{#js}}…{{/js}}` | queue JS to run after render (nesting disallowed — XSS guard) |
| `{{#cleanstr}}`, `{{#quote}}`, `{{#shortentext}}`, `{{#userdate}}` | string/format helpers |
| `{{{output.main_content}}}` | calls `$OUTPUT->main_content()` (context includes `'output' => $OUTPUT`) |

The template file is resolved by `mustache_template_finder` (`:38`, `:90`) in a
**theme-override search order**: current theme → each parent theme → the
component's own `templates/` dir. So `core/notification` resolves to the first
existing `<theme>/templates/core/notification.mustache`, else the parent's, else
`lib/templates/notification.mustache`. This ordering *is* the template override
mechanism.

**Verified scale:** the codebase ships **1,227 `.mustache` templates**.

## 3. Themes & layouts

A theme is a plugin (`theme/<name>/`); the site ships two: **boost** (the base,
`$THEME->parents = []`) and **classic** (`$THEME->parents = ['boost']`, so it
inherits boost's templates/renderers/SCSS and overrides selectively). The
`theme/<name>/config.php` populates a `$THEME` config (verified: `theme/boost/
config.php`).

- **Layouts**: `$THEME->layouts` maps a *pagelayout name* (set in PHP via
  `$PAGE->set_pagelayout('course')`, as seen in the course-management note) to a
  layout **file** + block **regions** + options. Boost routes almost everything
  (`standard`, `course`, `incourse`, `mydashboard`, `admin`, …) to
  `layout/drawers.php`; special cases use `login.php`, `embedded.php`,
  `maintenance.php`, `secure.php`. Resolution is `theme_config::layout_file()`
  (`lib/classes/output/theme_config.php:2194`, verified), searching theme →
  parents for the file.
- **A layout file is now mostly a context builder.** `theme/boost/layout/
  drawers.php` (verified) gathers blocks (`$OUTPUT->blocks('side-pre')`), nav
  (`primary/secondary ...->export_for_template()`), body attributes, etc. into a
  `$templatecontext` (including `'output' => $OUTPUT`), then ends with
  `echo $OUTPUT->render_from_template('theme_boost/drawers', $templatecontext);`.
  The real shell markup — including `{{{output.main_content}}}` (the token the
  bootstrap splits header/footer on) and the block regions — lives in
  `theme/boost/templates/drawers.mustache`.
- **Renderer overrides**: `$THEME->rendererfactory = theme_overridden_renderer_factory`
  lets a theme define `theme_<name>\output\<component>_renderer` which wins over
  the core renderer (verified: the factory tries theme-prefixed classes first).
- **CSS/SCSS**: `$THEME->scss` is a callback returning the main SCSS;
  pre/extra/precompiled callbacks inject variables/rules; `theme/styles.php`
  compiles (bundled scssphp) and serves revisioned, cached CSS. *(config
  callbacks verified; `styles.php` internals inferred, flagged below.)*

## 4. JavaScript — AMD, RequireJS, and the web-services tie-in

- **Modules**: JS is authored as ES modules in `lib/amd/src/*.js` (and each
  component's `amd/src/`). A Grunt build (babel + eslint) transpiles them to
  minified AMD with source maps in `amd/build/*.min.js`. **Verified scale:** 107
  core AMD source modules. (Legacy YUI is built separately by `shifter`.)
- **Serving**: `lib/requirejs.php` (verified) is the RequireJS backend. In
  production it concatenates **all** AMD modules into one revisioned, etag'd,
  cached response (round-trip saving); in dev mode it serves each module
  individually with source maps. `core/first` is an empty module required first
  to pull the combo.
- **Loading from PHP**: `$PAGE->requires->js_call_amd($module, $func, $params)`
  emits a `require([...], m => m.func(...))` into the footer.
- **`core/templates`** (`lib/amd/src/local/templates/renderer.js`, verified) is
  the **client-side Mustache renderer** — it fetches the *same* `.mustache` file
  (resolving the same theme-override order client-side), renders it with the JS
  Mustache engine and JS equivalents of the PHP helpers, then batch-resolves
  `{{#str}}`/`{{#userdate}}` placeholders via `core/str`/`core/user_date` and
  returns `{html, js}`. This is the crux: **one template, two runtimes.**
- **`core/ajax`** (`lib/amd/src/ajax.js`, verified) is the bridge to the
  **web-services layer** from the previous note. It takes an array of
  `{methodname, args}`, **batches** them into one POST to
  `lib/ajax/service.php?sesskey=…` (session + CSRF auth), and returns a promise
  per request. So browser JS calls the exact same `external_functions` the mobile
  app does — just over the session instead of a token.

## 5. The reactive editor (the modern direction)

The newest layer is `core/reactive` (`lib/amd/src/local/reactive/`): a
Redux-like, unidirectional state system used by the course editor. Verified:

- **StateManager** holds state as JS Proxies; it's read-only to components except
  during mutations, and ingests server "updates" that patch the client state.
- **Reactive** coordinates: components register `getWatchers()` (state-event →
  handler); the only way to change state is `async dispatch(actionName, …)` which
  runs a registered **mutation**.
- **BaseComponent** is the UI unit; `renderComponent()` re-renders via
  `core/templates` — the same Mustache templates again.

Used by the course editor (`course/format/amd/src/local/courseeditor/`,
`.../content/`, `.../courseindex/`). Editing a course: **dispatch a mutation →
the mutation calls a web service via `core/ajax` → the server returns state
updates → StateManager patches state → watchers surgically re-render components
via Mustache.** This replaces the old imperative YUI/jQuery + HTML-fragment
approach with declarative, state-driven rendering.

## 6. The whole picture

```mermaid
flowchart TD
    subgraph Server["PHP (server)"]
        R["renderable object"] -->|export_for_template| CTX["plain context data"]
        CTX --> MUS["render_from_template\n(mustache_engine + helpers)"]
        FIND["mustache_template_finder\ntheme -> parents -> component"] --> MUS
        MUS --> HTML["HTML"]
        LAYOUT["theme layout file\n(context builder)"] --> MUS
    end
    TPL[".mustache templates\n(1,227 files)"]
    TPL --- FIND
    HTML --> BROWSER["Browser"]
    BROWSER --> AMD["AMD modules (RequireJS combo)\nqueued via js_call_amd"]
    AMD --> CT["core/templates\n(client-side Mustache)"]
    CT --- TPL
    AMD --> AJAX["core/ajax -> lib/ajax/service.php"]
    AJAX --> WS["web service external functions\n(same registry as mobile app)"]
    WS -->|state updates / data| AMD
    AMD --> REACT["core/reactive\n(StateManager/mutations/components)\n= course editor"]
    REACT --> CT

    OVR["Theme overrides at 3 levels:\nSCSS/CSS, templates, renderers"]
    OVR -.-> MUS
```

## Verified findings

- Rendering pipeline: renderable → `export_for_template()` (plain data) →
  `renderer_base::render()` dispatch → `render_from_template()` → `mustache_engine`
  with custom helpers. **[verified: `lib/classes/output/renderer_base.php`,
  `mustache_engine.php`]**
- Template name → file resolves in theme → parents → component order (the
  override mechanism). **[verified: `mustache_template_finder.php`]**
- Themes are plugins; boost is the base, classic extends it; `$THEME->layouts`
  maps pagelayout → layout file; layout files are context builders that
  `render_from_template` a theme shell template containing
  `{{{output.main_content}}}`. **[verified: `theme/boost/config.php`,
  `theme/boost/layout/drawers.php`, `theme_config.php`]**
- Themes override at three independent levels: SCSS/CSS, templates, renderers
  (via `theme_overridden_renderer_factory`). **[verified]**
- JS is AMD, built by Grunt to `amd/build/`, served combined by
  `lib/requirejs.php`; queued via `$PAGE->requires->js_call_amd`. **[verified;
  107 core modules]**
- `core/templates` renders the *same* `.mustache` files client-side; `core/ajax`
  batches calls to the web-service AJAX endpoint — the tie to the web-services
  note. **[verified: `templates.js`/`renderer.js`, `ajax.js`]**
- `core/reactive` (StateManager/mutations/watchers/BaseComponent) is the modern
  state-driven layer behind the course editor. **[verified:
  `lib/amd/src/local/reactive/*`]**
- Scale: 2 themes, 1,227 Mustache templates, 107 core AMD modules. **[verified]**

## Architectural observations & interpretations

- **"One template, two runtimes" is the standout idea.** Sharing the exact
  `.mustache` files between PHP and JS eliminates server/client markup drift —
  the same reason the web-services layer shares functions across transports. A
  consistent Moodle theme. *(interpretation)*
- **export_for_template cleanly separates logic from markup** (data in PHP,
  presentation in logic-less Mustache). Genuinely good; portable. *(interp.)*
- **Three-level theme overrides** (CSS, templates, renderers) are powerful but
  mean "where does this markup come from?" can require checking several layers —
  the flip side of flexible theming. *(interp./trade-off)*
- **The combo-loaded AMD + RequireJS is dated but pragmatic** — it predates
  modern bundlers; a from-scratch build would use Vite/webpack + ES modules. The
  *patterns* (lazy modules, revisioned cache) are sound; the tooling is legacy.
  *(interp.)*
- **The reactive layer is Moodle modernizing its frontend** (a Redux-like model
  layered on the same templates), while older YUI/jQuery code persists — again
  the "evolving mechanism, bridged legacy" theme seen in plugins and events.
  *(interp.)*

## Open questions / not yet investigated

- `theme/styles.php` SCSS compile/cache internals and the exact Grunt task
  definitions (`Gruntfile.js`) — inferred from config callbacks and
  `requirejs.php`, not read line-by-line. *(open)*
- The icon system (`core\output\icon_system`, FontAwesome mapping) beyond the
  `{{#pix}}` helper. *(open)*
- `core/fragment` (server-rendered HTML fragments) as the bridge between pure
  AMD and reactive components. *(open)*
- Accessibility patterns in the template/component layer (ARIA via `uniqid`,
  etc.) — noticed but not studied. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Share templates/components between server and client.** Moodle's "one
   template, two runtimes" is exactly what modern SSR frameworks (Next.js/Nuxt,
   React/Vue with SSR) give natively — we'd get it for free, avoiding the
   PHP-vs-JS Mustache duplication Moodle maintains by hand.
2. **Keep a data/markup boundary like `export_for_template`.** Components receive
   plain, typed props; rendering stays logic-light. In TypeScript this is just
   typed component props — enforce it.
3. **Layered theming is worth designing deliberately** (tokens/CSS variables +
   component overrides) — but keep the override levels few and discoverable to
   avoid Moodle's "which layer?" problem.
4. **State-driven UI with a single writer** (Moodle's reactive mutations →
   web-service → state patch → re-render) is the right model for interactive
   features; we'd use a mainstream store (Redux/Zustand/Pinia) rather than a
   bespoke one.
5. **The frontend should call the same typed API as every other client** — which
   dovetails with the web-services lesson: `core/ajax` → external functions is
   Moodle already doing this. In our stack, a typed API client (tRPC/OpenAPI)
   makes it seamless and compile-time safe.
6. **Use a modern bundler and ES modules** from the start; adopt Moodle's good
   patterns (lazy loading, revisioned caching) via standard tooling rather than a
   hand-rolled RequireJS combo server.
