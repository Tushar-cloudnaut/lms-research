# Plugin Architecture — How Moodle Extends Itself

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Consolidates the "plugins fill core's slots" idea seen in the
> project-structure, access-control, and course-management notes, and closes the
> plugin-wiring open question from project-structure.

## 1. Purpose — what LMS problem does this solve?

An LMS is never "done." Every institution wants a different login method, an
extra activity type, a custom report, a new grading workflow. If each of those
required editing core code, the product would fork into chaos and upgrades would
be impossible.

So the real problem this subsystem solves is: **let third parties add and change
behavior without touching (or breaking) core, and let core safely call into that
third-party code.** Moodle's answer is a plugin system where the core defines
*extension points* and plugins fill them — the "power grid and appliances"
analogy from the project-structure note. This note is about the *wiring*: how a
plugin is discovered, installed, and — the heart of it — **how core actually
calls into a plugin.**

## 2. The component system — how plugins are discovered

Everything starts with `\core\component` (`lib/classes/component.php`, aliased
`core_component`), the single source of truth that maps **Frankenstyle names**
(`mod_forum`, `auth_ldap`) to directories and autoloads classes.

- **The registry is `lib/components.json`** (verified): two keys — `plugintypes`
  (type → directory, e.g. `"mod": "mod"`, `"qtype": "question/type"`) and
  `subsystems` (core areas). `core_component` reads this at runtime, not the file
  tree, so the set of plugin *types* is fixed and declared, while the *plugins* of
  each type are discovered by scanning the type's directory.
- **Caching**: discovery results (plugin lists, the class→file map, the file map)
  are cached to a generated PHP file `$CFG->cachedir/core_component.php`,
  validated against the core version. Developers and the upgrade process bypass
  the cache so new code is picked up immediately. *(verified: `component.php`
  `init()`/`fill_all_caches()`)*
- **Autoloading**: a prebuilt `$classmap` lets `\mod_forum\event\post_created`
  resolve to `mod/forum/classes/event/post_created.php` with no per-request scan
  — the Frankenstyle convention from the project-structure note, implemented here.
- **Subplugins**: only four types support nested plugins (`mod`, `editor`,
  `tool`, `local`), declared via a plugin's `db/subplugins.json` (e.g.
  `mod_assign` declares `assignsubmission`/`assignfeedback`). *(verified)*

Key discovery APIs core uses everywhere: `get_plugin_list($type)`,
`get_plugin_list_with_class($type, $class, $file)`, and
`get_component_classes_in_namespace($component, $namespace)`.

## 3. Install & upgrade lifecycle — how a plugin "activates"

Each plugin carries a `version.php` declaring a `$plugin` object:
`version` (a `YYYYMMDDXX` integer), `component` (must match its directory),
`requires` (minimum core version), and `dependencies`. *(Official docs note
`version.php` must be a side-effect-free data file — no `require_once` — because
it's parsed on performance-sensitive bootstrap paths.)*

How core decides what to do (verified in `lib/upgradelib.php` `upgrade_plugins()`):

```mermaid
flowchart TD
    A["read plugin version.php\n($plugin->version)"] --> B["read installed version\nfrom config_plugins table"]
    B --> C{compare}
    C -->|not installed| I["INSTALL:\nrun db/install.xml (schema)\nthen db/install.php xmldb_*_install()"]
    C -->|installed < code| U["UPGRADE:\nrun db/upgrade.php\nxmldb_component_upgrade(old)"]
    C -->|installed == code| N["nothing to do"]
    C -->|installed > code| D["downgrade_exception"]
    I --> P["upgrade_component_updated():\ncapabilities, events, tasks,\nmessage providers, web services"]
    U --> P
```

- The persistent record of "what's installed" is the **`config_plugins`** table
  (`name='version', plugin='<component>'`), not a cache.
- Schema is defined declaratively in `db/install.xml` (XMLDB) and migrated by
  `db/upgrade.php`'s `xmldb_<component>_upgrade($oldversion)`, a series of
  `if ($oldversion < NNNN) { …; upgrade_plugin_savepoint(…); }` blocks.
- After install/upgrade, `upgrade_component_updated()` loads the plugin's *other*
  declarative files (capabilities, events, tasks, services, messages) — so a
  plugin's permissions, observers, and scheduled jobs register automatically.
- `core_plugin_manager` (+ the per-type `plugininfo/*` classes, 40+ of them) is
  the higher-level API for listing plugins, checking dependencies, and
  install/uninstall. *(verified)*

This is the project-structure note's "self-contained plugin" claim made concrete:
a plugin owns its schema, migrations, permissions, and jobs, and core activates
them through a uniform lifecycle.

## 4. The heart: three ways core calls into a plugin

This is the most important part of the note. Moodle has **three mechanisms** for
core-to-plugin calls, representing an *evolution* over 20 years from implicit
conventions toward explicit, typed contracts. Understanding why three exist is
more valuable than any one of them.

### (a) Legacy `lib.php` function callbacks (convention by name)

The oldest mechanism: core calls a function **named by convention**,
`{component}_{callbackname}()` (e.g. `forum_extend_navigation`). Two entry points
(verified, `lib/moodlelib.php`):

- `get_plugins_with_function($function)` — "broadcast": find the function in
  *every* plugin and return them all (used for things like "let every plugin add
  to the navigation / page head").
- `component_callback($component, $function, …)` — "targeted": call it in *one*
  named plugin, returning a default if absent.

**Weaknesses:** implicit (nothing declares the function must exist), untyped,
discovered by string matching, and core must `include` plugin files to find them.

### (b) Class-based callbacks (`component_class_callback`)

A step up: core asks each plugin for a **well-known class** (autoloaded, often
implementing a core interface) and calls a static method on it. Verified:
`component_class_callback($classname, $methodname, …)` guarded by
`class_exists`/`method_exists`, combined with
`get_plugin_list_with_class()`/`get_component_classes_in_namespace()`.

Used by, e.g.: privacy providers (`\{component}\privacy\provider`), search areas
(`\{component}\search\{area}`), scheduled tasks
(`\{component}\task\{name}`). **Better:** autoloaded and interface-typed. **Still
limited:** it's "pull" — core discovers and calls a conventionally-named symbol;
the plugin can't register *multiple* independent listeners, and coupling is still
by convention.

### (c) The Hooks API (Moodle 4.3+) — the modern direction

The current, intended replacement for (a) and (b). It's a **PSR-14 event
dispatcher** (`\core\hook\manager`, `lib/classes/hook/manager.php`) — the same
publish/subscribe pattern used across modern frameworks. Mapping: Event → **Hook
class**, Listener → **callback**, Dispatcher → `dispatch()`.

How it works (all verified in `manager.php`):

- **A hook is a plain class** (by convention under `\{component}\hook\…`; core's
  live in `lib/classes/hook/` — e.g. `output/before_http_headers`,
  `after_config`, `access/after_role_assigned`, `di_configuration`). It carries
  data and may be stoppable (PSR-14 `StoppableEventInterface`).
- **A plugin registers a listener declaratively in `db/hooks.php`**, returning
  `['hook' => SomeHook::class, 'callback' => Listener::class.'::method',
  'priority' => 100]`. (14 `db/hooks.php` files ship in core 4.5.) Official docs
  confirm the canonical pattern: a *local plugin* registers a `db/hooks.php`
  callback to customize core or other plugins without editing them.
- **Core dispatches** with
  `di::get(\core\hook\manager::class)->dispatch($hook)`. Verified call sites: the
  `after_config` hook at the end of `lib/setup.php`, and `before_http_headers` /
  `before_standard_top_of_body_html_generation` in `core_renderer` — exactly the
  hooks we saw mentioned in the request-lifecycle note. The manager sorts
  callbacks by priority, validates them (class/method exists, is static), caches
  the registry, and respects propagation-stopping.

```mermaid
flowchart LR
    subgraph Plugin
        H["db/hooks.php\n{hook: X, callback: L::m, priority}"]
        L["Listener class\nstatic m(X hook)"]
    end
    subgraph Core
        E["core builds a hook object\n(e.g. before_http_headers)"]
        M["hook manager\n(PSR-14 dispatcher)"]
    end
    H -->|registers at boot| M
    E -->|di::get(manager)->dispatch| M
    M -->|calls, by priority| L
    L -->|mutates hook / adds output| E
```

**The migration bridge (why this is "the replacement"):** a new hook can declare
which legacy `lib.php` callbacks it supersedes (via the
`deprecated_callback_replacement` interface or the `#[…\replaces_callbacks]`
attribute). The legacy entry points (a)/(b) take a `$migratedtohook` flag: if a
plugin has registered the modern hook, core **skips** the old callback; if not,
it still calls the old one but emits a developer warning. This lets a single
plugin codebase work across multiple Moodle versions during the transition.
*(verified in `manager.php` + the `$migratedtohook` logic in `moodlelib.php`)*

### Why three mechanisms — the architectural arc

| | (a) lib.php functions | (b) class callbacks | (c) Hooks API |
|---|---|---|---|
| Discovery | string name match | autoloaded well-known class | explicit registration (`db/hooks.php`) |
| Typing | none | interface-typed | typed hook object |
| Direction | core pulls | core pulls | plugin subscribes (push/pub-sub) |
| Multiple listeners | no | no | yes, prioritized |
| Decoupling | low | medium | high (emitter unaware of listeners) |
| Admin override / testable | no | no | yes (`hooks_callback_overrides`, redirect in tests) |

The trajectory is the general lesson: **from implicit convention → explicit,
typed, registered contracts.** Moodle can't delete (a)/(b) without breaking
thousands of contrib plugins, so all three coexist with a deprecation bridge.

## 5. Dependency injection (the modern plumbing)

Moodle 4.x added a PSR-11 DI container, `\core\di` (`lib/classes/di.php`), backed
by PHP-DI. `di::get(SomeClass::class)` resolves a service; the container
registers core services (`\moodle_database` → the global `$DB`,
`\core_string_manager`, `\core\clock`, and crucially the hook manager itself).
Verified: the container's own construction *dispatches* a `di_configuration`
hook, so plugins can register their own services into the container via a
`db/hooks.php` callback. Official docs confirm `\core\di` is PSR-11 over PHP-DI.

This is the forward-looking part of Moodle's architecture: the hooks + DI
combination is a recognizable modern design (pub-sub + a container), layered on
top of the historical global-singleton/convention model.

## 6. The other declarative extension files (breadth)

Beyond wiring, a plugin's `db/` folder is largely a set of **declarations** that
core loads at install/upgrade — reinforcing the "self-contained plugin" idea:

| File | Declares |
|------|----------|
| `db/install.xml` | tables (XMLDB schema) |
| `db/upgrade.php` | schema migrations (`xmldb_*_upgrade`) |
| `db/access.php` | capabilities (see access-control note) |
| `db/events.php` | event observers |
| `db/tasks.php` | scheduled (cron) tasks |
| `db/services.php` | web-service functions |
| `db/messages.php` | message providers |
| `db/hooks.php` | hook callbacks (§4c) |
| `db/subplugins.json` | dynamic subplugin types |
| `settings.php` | admin settings tree |

Events and scheduled tasks (`db/events.php`, `db/tasks.php`) are their own
subsystem worth a dedicated note later — flagged as the natural next topic.

## Verified findings

- `core_component` discovers plugins from `lib/components.json` (types) + a
  directory scan (plugins), caches the result to
  `$CFG->cachedir/core_component.php`, and autoloads via a Frankenstyle class
  map. **[verified: `lib/classes/component.php` + `components.json`]**
- Install vs upgrade is decided by comparing `version.php`'s `$plugin->version`
  against the `config_plugins` table; schema comes from `db/install.xml` and
  migrations from `db/upgrade.php`. **[verified: `lib/upgradelib.php`]**
- Three core→plugin mechanisms exist: `get_plugins_with_function` /
  `component_callback` (legacy lib.php), `component_class_callback` (class-based),
  and the PSR-14 Hooks API (`\core\hook\manager`, `db/hooks.php`,
  `dispatch()`). **[verified: `moodlelib.php` + `manager.php`]**
- Hooks are dispatched via `di::get(hook_manager::class)->dispatch($hook)`;
  confirmed sites include `after_config` (`setup.php`) and
  `before_http_headers` (`core_renderer`). **[verified]**
- A deprecation bridge (`$migratedtohook`, `replaces_callbacks`) lets hooks
  supersede legacy callbacks while keeping contrib plugins working across
  versions. **[verified]**
- Moodle has a PSR-11 DI container (`\core\di`, PHP-DI) that holds the hook
  manager and dispatches a `di_configuration` hook for plugin service
  registration. **[verified: `lib/classes/di.php`; official docs]**
- 14 core `db/hooks.php` files and 40+ `plugininfo/*` classes ship.
  **[verified: directory listing]**

## Architectural observations & interpretations

- **The three-mechanism coexistence is honest legacy management, not
  indecision.** Moodle can't break its ecosystem, so it evolves the *mechanism*
  while bridging the old one. The clear direction (hooks + DI) is what matters for
  learning. *(interpretation)*
- **Declarative `db/` files are a strong pattern**: capabilities, schema, tasks,
  observers, and hooks are *data* core reads, not code core must call in a special
  order. This keeps plugins self-describing. *(interpretation)*
- **Convention-based discovery (a/b) is the flip side of the "no front
  controller / globals" theme** from earlier notes: powerful and flexible, but
  implicit and invisible to static tooling — which is exactly why our Graphify
  graphs can't see these links and we validate against source. *(interpretation,
  consistent across notes)*
- **The Hooks API is Moodle catching up to mainstream framework design**
  (PSR-14 events + PSR-11 DI). That it's *recent* (4.3+) tells us a lot about the
  codebase's age and trajectory. *(interpretation)*

## Open questions / not yet investigated

- The upgrade *orchestration* entry points (`admin/index.php`,
  `admin/cli/upgrade.php`) were described from `upgradelib.php`, not read
  directly. *(open)*
- `core_plugin_manager`'s dependency-resolution methods were seen by signature,
  not read in full. *(open)*
- Events (`db/events.php` + `\core\event`) and scheduled tasks
  (`db/tasks.php` + `\core\task`) are only named here — they deserve their own
  note (the natural next subsystem). *(open)*
- The full set of core hook classes under `lib/classes/hook/` and subsystem
  `\*\hook\` namespaces wasn't enumerated. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Build the extension system on explicit, typed contracts from day one.**
   Moodle's arc (convention → class → typed hook) is a 20-year lesson we can skip
   to the end of: define TypeScript interfaces for each extension point and a
   registry/manifest so the compiler and tooling enforce the contract. This is the
   single biggest takeaway.
2. **Adopt a pub/sub hook/event bus for cross-cutting extension.** The PSR-14
   shape (typed event object, prioritized listeners, stoppable propagation,
   registered not discovered) is exactly what a modern Node LMS wants for "let
   plugins react to X." Node has mature libraries for this; the design is proven.
3. **Use a DI container instead of global singletons.** We already flagged this
   in earlier notes; the plugin system is where it pays off most — plugins get
   their dependencies injected and can register services, without reaching for
   globals.
4. **Keep plugins self-describing with declarative manifests** (schema/migrations,
   permissions, jobs, event subscriptions) that the platform reads and activates
   through a uniform install/upgrade lifecycle. Moodle's `db/` + `version.php` +
   `config_plugins` model is a good blueprint; in Node this maps to a package
   manifest + a migrations framework + a plugin registry table.
5. **Plan for versioned coexistence of plugins.** Even greenfield, an LMS will
   outlive its first plugin API. Moodle's deprecation bridge shows the value of a
   migration path; design the extension API with versioning in mind.
