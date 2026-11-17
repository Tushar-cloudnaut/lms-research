# Graphify Suitability Evaluation (Task 6)

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Date: 2026-10-21

## Verdict: GO — adopt Graphify as the orientation/visualization tool, scoped per subsystem, with findings always validated against source.

## What was tested
- Installed `graphifyy` 0.9.93 via `uv tool install` (bundles `tree-sitter-php 0.24.1` — PHP is a first-class parsed language).
- Registered the Kiro integration: `graphify kiro install` wrote
  `.kiro/skills/graphify/SKILL.md` and an always-on steering file
  `.kiro/steering/graphify.md`.
- Built a **code-only, fully offline** graph of `moodle/auth/` (221 PHP files):
  ```bash
  GRAPHIFY_BACKEND=none graphify extract moodle/auth --code-only --out graphify-out/auth
  GRAPHIFY_BACKEND=none graphify cluster-only graphify-out/auth
  ```
  Result: 1396 nodes, 2469 edges, 169 communities. 0 tokens, 0 network calls.

## Evidence it works on Moodle's PHP

| Signal | Observation |
|--------|-------------|
| Parse coverage | 223 code files parsed; **95% EXTRACTED / 5% INFERRED** edges (INFERRED avg confidence 0.85). |
| Correct class hierarchy | `graphify explain auth_plugin_db` → `--> auth_plugin_base [inherits] db/auth.php:L34`. Confirmed in source. |
| Correct inheritance + API surface | `graphify explain core_auth_external` → `inherits core_external\external_api` at `classes/external.php:L46`, and enumerated every web-service method with exact line numbers. **Spot-checked `classes/external.php:46` in source: matches exactly** (`class core_auth_external extends external_api`). |
| Precise citations | Every edge carries a `file:line` reference and an `EXTRACTED`/`INFERRED` tag — maps directly onto our verified-vs-assumption requirement. |
| Integrity on ambiguity | Ambiguous names are refused with candidates listed, not guessed (e.g. two `auth_plugin_manual` nodes). |
| Honest truncation | `graphify query` reports BFS depth, node counts, and when output was truncated by a token budget. |

## Limitations observed (and how we handle them)

1. **Vendored-code noise.** The bundled phpCAS library under `auth/cas/vendor/`
   dominated community hubs (`CAS_*`, `phpCAS`, `CAS_Languages_*`). This is
   third-party code, not Moodle's design.
   → Mitigation: a `graphify-out/.graphifyignore` excludes `**/vendor/**`,
   `**/node_modules/**`, `**/amd/build/**`, `**/thirdpartylibs/**`, `**/*.min.js`.
2. **Community labels are placeholders** (`Community N`) in `GRAPHIFY_BACKEND=none`
   mode — naming needs an LLM pass we deliberately disable to stay offline/free.
   → Mitigation: we name subsystems ourselves in the notes; the graph is for
   structure, not prose.
3. **Static AST can't see Moodle's dynamic wiring.** Plugin-by-convention
   dispatch, callbacks, the Hooks API, and `component_class_callback()` style
   indirection are invisible to AST parsing (they'll be missing or `INFERRED`).
   → Mitigation: Graphify is used to *orient* ("where do I look?"), never as
   ground truth. Every architectural claim is confirmed by reading source.

## How we will use it

- **Scoped per subsystem**, never the whole 29k-file repo at once (scale + noise).
- **Code-only, offline** (`--code-only`, `GRAPHIFY_BACKEND=none`) — no API key,
  nothing leaves the machine.
- Outputs land under `graphify-out/<subsystem>/`.
- Workflow per subsystem: build scoped graph → `query`/`explain`/`path` to
  orient → **read the cited source to confirm** → draw a hand-authored Mermaid
  diagram of the validated understanding → write the note.
- Optional later: the `[postgres]` extra can introspect the live DB for the
  schema phase; `[sql]` can parse `install.xml`-derived schema.

## Rollback
`graphify uninstall --purge` removes the Kiro integration and `graphify-out/`;
`uv tool uninstall graphifyy` removes the CLI.
