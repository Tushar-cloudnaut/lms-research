# lms-research

Research notes from studying two mature learning platforms, **Moodle** and
**Open edX**, as reference designs for a future Node.js / TypeScript LMS.

This repo holds the **notes and setup guides only**. It does not contain the
Moodle or Open edX source, Docker data, or any credentials. You re-create the
running systems on a new machine by following the guides below.

> Status: research phase complete. No application code of our own yet.

## Start here

| I want to... | Read |
|--------------|------|
| Understand both systems in plain English | [`docs/walkthrough.html`](docs/walkthrough.html) (open in a browser) |
| Run Moodle on my Mac | [`docs/setup-moodle-mac.md`](docs/setup-moodle-mac.md) |
| Run Open edX on my Mac | [`docs/setup-openedx-mac.md`](docs/setup-openedx-mac.md) |
| Read the architecture notes | [`architecture-notes/`](architecture-notes/) |
| Get the "what should we copy / avoid" conclusions | [Moodle synthesis](architecture-notes/moodle/overview/synthesis-lessons-for-node-lms.md) and the [Moodle vs Open edX synthesis](architecture-notes/openedx/synthesis-moodle-vs-openedx.md) |

## Repo map

```text
lms-research/
├── README.md
├── docs/
│   ├── walkthrough.html          plain-English tour of both systems
│   ├── setup-moodle-mac.md       reproduce the Moodle setup
│   └── setup-openedx-mac.md      reproduce the Open edX setup
└── architecture-notes/
    ├── _template.md              shared note template
    ├── moodle/                   13 notes (Moodle 4.5)
    └── openedx/                  11 notes (Open edX Teak) + comparison
```

## Versions studied

| System | Version | Source |
|--------|---------|--------|
| Moodle | 4.5 LTS, branch `MOODLE_405_STABLE` (studied at commit `cae172ee4ae`) | https://github.com/moodle/moodle |
| moodle-docker | commit `f0583ec` | https://github.com/moodlehq/moodle-docker |
| Open edX | Teak, `edx-platform` tag `release/teak.3` | https://github.com/openedx/edx-platform |
| Tutor | 20.0.5 | https://docs.tutor.edly.io |

Line numbers cited in the notes refer to those exact commits. A newer
`MOODLE_405_STABLE` tip may differ slightly.

## How the notes were made

- Source-first: every claim was checked against the real source with file paths.
- Each note separates **Verified findings** from **Assumptions & open questions**.
- Moodle was studied against a running instance plus source. Open edX was studied
  from source (the running Tutor stack came afterwards).

## Recommended order on a new machine

1. Read `docs/walkthrough.html`.
2. Set up **Moodle** (light, about 5 containers).
3. Set up **Open edX** only when you want to click around. It is heavy, so run it
   on its own, not alongside Moodle.
