<!--
  Subsystem research note template.
  Copy this file into the appropriate architecture-notes/ subdirectory
  (overview/ modules/ database/ workflows/) and rename it.
  Keep each note concise and high-signal. Every architectural claim must be
  backed by a source path or official doc. Clearly separate what is VERIFIED
  (read in source / observed at runtime) from ASSUMPTIONS (interpretation).
-->

# <Subsystem name>

> Status: `draft` | `in-review` | `done`
> Moodle version: 4.5 (`MOODLE_405_STABLE`, commit `<sha>`)
> Last updated: <YYYY-MM-DD>

## Scope
What this note covers, and explicitly what it does NOT cover (to keep it bounded).

## How to reproduce
Exact steps to observe this subsystem yourself: URLs to hit, CLI commands,
log files, Graphify commands used (scoped directory + flags). Someone should be
able to re-run these and see the same thing.

## Entry points
Where execution enters this subsystem. List concrete files (with paths) and the
HTTP request / CLI command / event that triggers them.

## Request / data flow
How a request or piece of data moves through the subsystem, step by step.
Reference real functions and classes, not generalities.

## Key files, classes & functions
| Path | Symbol | Role |
|------|--------|------|
| `lib/xxx.php` | `some_function()` | ... |

Cite line numbers where a specific behavior is claimed, e.g. `lib/setup.php:123`.

## Diagram
```mermaid
%% Prefer sequence diagrams for request flows, graph/flowchart for structure.
```

## Verified findings
Facts confirmed by reading source or observing runtime behavior. Each bullet
should be traceable to a path/line, a command output, or an official doc URL.
Tag the origin where a Graphify graph was used: EXTRACTED (explicit in source)
vs INFERRED (resolved by the tool) — and note that INFERRED edges were checked
against source before being written here.

## Assumptions & open questions
Interpretations not yet confirmed, and things still to investigate. Keep these
clearly separate from verified findings above.

## Lessons for a Node.js / TypeScript LMS
2-4 concrete takeaways: engineering principles worth reusing, tradeoffs, and
choices that are specific to Moodle's history/ecosystem rather than inherently
good design. We are NOT designing the Node LMS yet — just capturing insight.
