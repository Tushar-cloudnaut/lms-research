# Open edX — Architecture Study

The second reference implementation in our LMS research. Same method as the
Moodle study (set up locally → investigate subsystem by subsystem → document
with source-grounded notes), applied to **Open edX**.

> **Still the research phase.** We are studying Open edX as a reference to learn
> how a mature, architecturally *different* LMS is engineered. We are **not**
> building our own LMS. No application code of our own is written here.

## Why Open edX as a second reference

Moodle and Open edX are deliberately different in shape, which makes the
comparison valuable for our future Node.js/TypeScript LMS:

| Aspect | Moodle | Open edX |
|--------|--------|----------|
| Language / framework | PHP (no framework) | Python / Django |
| Shape | one monolith | monolith (`edx-platform`: LMS + Studio) **+** separate services **+** React micro-frontends (MFEs) |
| Content store | relational (PostgreSQL) | **split**: MySQL (relational) **+** MongoDB ("modulestore" for course content) |
| Extensibility | plugins (Frankenstyle) + Hooks API | **XBlocks** (content components) + Django-app plugins + events/filters |
| Background work | cron (adhoc/scheduled tasks) | **Celery** workers + Redis |
| Frontend | server-rendered Mustache + AMD + reactive editor | **React micro-frontends** calling REST/GraphQL APIs |
| Official local setup | `moodle-docker` | **Tutor** (Docker-based installer) |

## Reference versions (to be pinned during setup)

| Component | Target |
|-----------|--------|
| Open edX release | **Teak** — `edx-platform` @ `release/teak.3` (commit `233d6522`) |
| Study method | **source-first** (shallow clone of `edx-platform`, no running stack) |

> **Setup note:** we evaluated the official **Tutor** installer but a full local
> deployment needs ~6-9 GB RAM and ~15-25 GB disk for what is fundamentally a
> read-and-understand exercise. We chose instead to **study the source directly**
> (same as how the Moodle findings were actually derived — from source, not the
> running site). `edx-platform` is shallow-cloned at `release/teak.3` under
> `openedx/edx-platform`. Anything that would need a running instance to confirm
> (live MongoDB document shapes, service-to-service wiring) is documented from
> source + official docs and explicitly flagged.

## Workspace layout

```text
LMS/
├── openedx/                      # Tutor project/root + any config (this study)
├── moodle/ , moodle-docker/      # the earlier Moodle study (reference)
└── architecture-notes/
    ├── _template.md              # shared note template
    ├── moodle/                   # the earlier Moodle study's notes
    └── openedx/                  # THIS study's notes
        ├── _template.md
        ├── overview/
        ├── modules/
        ├── workflows/
        ├── database/
        └── diagrams/
```

## Research methodology (same as Moodle)

- **Set up locally via Tutor** (the official tool), running in the browser.
- **Source-grounded**: every architectural claim confirmed by reading actual
  `edx-platform` / service source, or the live databases, with references.
- **Graphify** (code-only, offline) for orientation on the Python codebase,
  scoped per subsystem, validated against source.
- **Hand-authored Mermaid** diagrams for the validated understanding.
- Findings split into **Verified / Interpretations / Open questions / Lessons**.
- Incremental: one subsystem at a time, not the whole repo at once.

## Topics to investigate (planned order)

- [x] High-level architecture: how the monolith, services, and MFEs fit together (`overview/architecture-overview.md`)
- [x] Request lifecycle & Django app structure (`workflows/request-lifecycle.md`)
- [x] Authentication & authorization (incl. cross-service / OAuth2) (`modules/auth-and-authorization.md`)
- [x] Course & content model — **XBlocks + modulestore (MongoDB)** (`modules/xblocks-and-modulestore.md`)
- [x] Enrollment & the learner experience (`modules/enrollment-and-learner-experience.md`)
- [x] Extension model — XBlocks, Django-app plugins, Open edX events/filters (hooks) (`modules/extension-model.md`)
- [x] Data model (the MySQL + MongoDB split) (`database/data-model.md`)
- [x] Background processing (Celery + Redis) (`modules/background-processing-celery.md`)
- [x] APIs & the MFE ↔ backend contract (`modules/apis-and-mfe-contract.md`)
- [x] Frontend (React micro-frontends) (`modules/frontend-react-mfes.md`)
- [x] Synthesis: **Moodle vs Open edX → sharpened lessons for our Node LMS** (`synthesis-moodle-vs-openedx.md`)

## Setup / environment

See `docs/setup-openedx-mac.md` at the repo root (the Tutor setup and operations
guide). Quick status is tracked in the checklist above.

## Guardrails (same as the Moodle study)

- No destructive Docker/volume operations without explicit approval.
- Prefer read-only investigation; don't modify Open edX core as research.
- Third-party installs (Tutor, Graphify) explained before running.
- All claims grounded in source or official docs; verified vs. assumption marked.
