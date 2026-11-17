# Events, Scheduled Tasks & Background Processing

> Status: `done`
> Moodle version: 4.5.15+ (`MOODLE_405_STABLE`, commit `cae172ee`)
> Last updated: 2026-10-21
> Audience: full-stack developer new to LMS internals and to Moodle.
> Closes the events/tasks open questions from the plugin-architecture note.

## 1. Purpose — what LMS problem does this solve?

An LMS constantly needs to do work that *shouldn't* happen inline with a user's
click:

- **React to things** without hard-wiring every feature together: when a user is
  deleted, the forum, calendar, and badges subsystems all need to respond — but
  the user-deletion code must not know about any of them.
- **Do slow work off the request**: sending 500 enrolment emails, backing up a
  course, or syncing LDAP users would make a web request time out.
- **Run recurring maintenance**: clean up expired sessions, send digest emails,
  refresh RSS feeds — on a schedule, forever.

Moodle solves these with **three distinct mechanisms**, and the most important
thing to understand is that they are *different tools for different jobs*:

| Mechanism | Nature | Used for |
|-----------|--------|----------|
| **Events** | synchronous, in-request notifications (observer pattern) | decoupled "X happened" signals |
| **Scheduled tasks** | recurring cron jobs | periodic maintenance |
| **Adhoc tasks** | a one-off job **queue** | deferred heavy work |

And one worker ties the two task types together: **cron** (`\core\cron`).

## 2. Events — the decoupling layer

### What an event is

An event is an **immutable value object** meaning "something happened"
(`\core\event\base`, `lib/classes/event/base.php`). You never `new` one — the
constructor is `final private`; you use the static factory `create()` and then
`trigger()`. Core ships hundreds: `\core\event\course_viewed`,
`\core\event\user_loggedin`, `\core\event\user_enrolment_deleted`, etc.

Each event carries a **standardized set of fields** (verified in `base.php`):
`eventname, component, action, target, crud` (create/read/update/delete),
`edulevel` (teaching/participating/other), `contextid`, `objectid`, `userid`,
`courseid`, `relateduserid`, `other`, `timecreated`. Cleverly, some are derived
from the class name itself: `\core\event\course_viewed` →
`component=core`, `target=course`, `action=viewed`. This naming discipline is
what makes events uniformly queryable later (it's the same Frankenstyle
convention from the plugin-architecture note, applied to events).

### The lifecycle: create → trigger → observers

```php
// in course/lib.php course_view():  (verified L3372-3382)
$event = \core\event\course_viewed::create(['context' => $context]);
$event->trigger();
```

`trigger()` (verified, `base.php`) validates the event, marks it triggered, and
hands it to `\core\event\manager::dispatch()`. The manager (verified,
`lib/classes/event/manager.php`) finds every registered **observer** for that
event class (and its parent classes), and calls each — **synchronously, during
the triggering request.** Observer exceptions are caught and downgraded to
debugging messages, so one broken observer can't break the user's request.

### How plugins observe (the plugin-system tie-in)

A plugin registers observers in **`db/events.php`** (the declarative-`db/`
pattern from the plugin-architecture note): a `$observers` array of
`['eventname' => '\core\event\xxx', 'callback' => 'class::method', 'priority' =>
N, 'internal' => bool]`. 30 `db/events.php` files ship. A special
`'eventname' => '*'` subscribes to *all* events.

Two subtleties that matter architecturally (verified):

- **`internal` vs external observers + transactions.** Internal observers (the
  default) fire immediately. External observers (`'internal' => false`) are *not*
  called while a DB transaction is open — the event is held in an in-memory
  `$extbuffer` and only dispatched when the transaction **commits** (or discarded
  on rollback). So external observers only ever see committed state.
- **Priority ordering**: observers run highest-priority-first.

### The canonical use of events: logging

The clearest real-world event use is **the logging pipeline** (verified
end-to-end):

```mermaid
flowchart LR
    T["any code: $event->trigger()"] --> M["event manager\n(observer dispatch)"]
    M --> O["tool_log observer\n(db/events.php: eventname '*',\ninternal=false, priority 1000)"]
    O --> LM["tool_log\\log\\manager::process()"]
    LM --> W["logstore_standard store\n(buffered_writer, 50 at a time)"]
    W --> DB["INSERT INTO logstore_standard_log"]
```

`admin/tool/log/db/events.php` registers a single `'*'` observer
(`internal=false`, so post-commit; priority 1000) that forwards every event to
the enabled log stores. The standard store buffers ~50 rows then bulk-inserts
into `logstore_standard_log`. **Verified live:** the running site's
`m_logstore_standard_log` already contains real rows —
`\core\event\course_viewed` (`action=viewed, target=course, crud=r`),
`\core\event\user_loggedin` — proving the create→trigger→observer→log pipeline
end to end. This is also how Moodle's activity reports and analytics get their
data: events in, log rows out, reports read the log.

> **Correction to a common assumption (verified):** the `events_queue` table is
> **vestigial in 4.5** — no active code reads or writes it. Event buffering is
> purely in-memory (`manager::$buffer`/`$extbuffer`) plus the logstore's write
> buffer; there is no persistent event queue or cron redelivery of events. Don't
> model events as a durable queue.

## 3. Scheduled tasks — recurring cron jobs

A scheduled task is a class extending `\core\task\scheduled_task`
(`lib/classes/task/scheduled_task.php`) with a **crontab-style schedule**
(`minute, hour, day, month, dayofweek`). Plugins declare them in **`db/tasks.php`**
(47 ship). Example (verified, `lib/db/tasks.php`):
`core\task\session_cleanup_task` runs every minute.

- At install/upgrade, `\core\task\manager::reset_scheduled_tasks_for_component()`
  loads the component's `db/tasks.php` into the **`task_scheduled`** table —
  honoring any admin customization (a task with a changed schedule isn't
  overwritten), and deleting tasks no longer declared.
- The scheduler computes the next run from the cron fields
  (`get_next_scheduled_time()`, which parses `*`, ranges, `/step`, lists), and
  `get_next_scheduled_task()` picks due tasks where `nextruntime < now`.
- A nice load-spreading touch: a schedule value of `'R'` means "random" (e.g. a
  daily task gets a random minute) so thousands of sites don't all hit an
  external service at midnight. *(verified)*

**Verified live:** `m_task_scheduled` holds **119** registered tasks (e.g.
`\block_rss_client\task\refreshfeeds` at `*/5` minutes, `\auth_db\task\sync_users`
at 01:13 daily) — confirming the `db/tasks.php` → table loading works.

## 4. Adhoc tasks — a one-off job queue

An adhoc task extends `\core\task\adhoc_task` and represents **one deferred unit
of work** with a JSON `customdata` payload and an optional `userid` (run *as*
that user). Code enqueues one with
`\core\task\manager::queue_adhoc_task($task)`, which inserts a row into
**`task_adhoc`** (verified). This is a genuine **job queue**:

- `nextruntime` defaults to "now" so it runs ASAP; cron drains the queue.
- **Retry/backoff** (verified in `manager::adhoc_task_failed`): on failure the
  delay starts at 60s and **doubles** each time, capped at 24h; `attemptsavailable`
  (default 12) decrements; when it hits 0 the task stops being retried. On
  success the row is **deleted**.
- Dedup: `reschedule_or_queue_adhoc_task()` avoids queuing an identical job twice.

Typical adhoc work: bulk email, course backup/restore, enrolment sync — anything
too slow for a web request.

## 5. Cron — the single background worker

Both task types are executed by **cron**: entry point `admin/cli/cron.php` →
`\core\cron::run_main_process()` (`lib/classes/cron.php`;
`lib/cronlib.php` is now just a deprecation shim). Moodle's recommended
deployment is a **system crontab running `php admin/cli/cron.php` every minute**;
a web-cron fallback (`admin/cron.php`) exists for hosts without shell access.

The runner loop (verified): run due **scheduled** tasks, then drain the
**adhoc** queue, optionally staying alive and polling for up to 15 minutes
(`keepalive`). Robustness comes from three lock layers via the `cron` lock
factory:

1. **Runner-pool locks** (`scheduled_task_runner_{0..N}`,
   `adhoc_task_runner_{0..N}`) cap how many parallel cron processes handle each
   task type.
2. **Per-task locks** (by classname for scheduled, by row id for adhoc) ensure
   two runners never grab the same task.
3. A brief **global `core_cron` lock**, held as little as possible.

Each task runs inside `run_inner_*_task()`: record start (`timestarted/pid/
hostname`), start logging, run `execute()`, and on completion/failure update the
table and write a **`task_log`** row (timing, db reads/writes, result, output). A
shutdown handler marks a task failed if the process dies mid-run (OOM/fatal), so
a crashed task is retried rather than stuck.

```mermaid
flowchart TD
    CRON["system crontab (every minute)\nphp admin/cli/cron.php"] --> RUN["core\\cron::run_main_process"]
    RUN --> SCHED["run_scheduled_tasks()\nget_next_scheduled_task (nextruntime < now)"]
    RUN --> ADHOC["run_adhoc_tasks()\nget_next_adhoc_task (drain queue)"]
    SCHED --> EXECS["execute() -> complete: reschedule by cron fields\n            fail: backoff x2 (cap 24h)"]
    ADHOC --> EXECA["execute() -> complete: DELETE row\n            fail: backoff, attemptsavailable--"]
    EXECS --> LOG["task_log row"]
    EXECA --> LOG
    LOCKS["cron lock factory:\nrunner-pool + per-task + global core_cron"] -.-> SCHED
    LOCKS -.-> ADHOC
```

## 6. How they interact — the key architectural pattern

The three mechanisms compose into one idiomatic pattern:

> **Event fires (sync) → an observer does light work OR queues an adhoc task →
> cron runs the adhoc task (async).**

Because observers run *inside* the user's request, heavy work must not live in an
observer — instead the observer **enqueues an adhoc task** and returns
immediately, deferring the slow work to cron. Scheduled tasks cover the recurring
maintenance that no event triggers. This is a clean separation:

- **Events** = "tell interested parties something happened" (decoupling, sync).
- **Adhoc tasks** = "do this heavy thing soon, off the request" (queue, async).
- **Scheduled tasks** = "do this regularly, forever" (cron schedule).
- **Cron** = the worker that executes both task types.

## Verified findings

- Events are immutable objects created via `create()` and fired via `trigger()`,
  dispatched **synchronously** to observers registered in plugins' `db/events.php`.
  **[verified: `event/base.php`, `event/manager.php`]**
- External observers (`internal=false`) only fire after the surrounding DB
  transaction commits (in-memory `$extbuffer`). **[verified: `event/manager.php`]**
- The logging pipeline is a `'*'` observer → log manager → buffered logstore →
  `logstore_standard_log`; the running DB contains real event rows.
  **[verified: `admin/tool/log/*` + live `m_logstore_standard_log`]**
- `events_queue` is unused/vestigial in 4.5 — no active reader/writer.
  **[verified: sub-agent code search]**
- Scheduled tasks declared in `db/tasks.php`, loaded into `task_scheduled`,
  picked by `nextruntime`; the live site has 119 registered.
  **[verified: `task/manager.php` + live `m_task_scheduled`]**
- Adhoc tasks are a queue in `task_adhoc` with JSON `customdata`, exponential
  backoff (60s→×2→24h cap) and `attemptsavailable` (default 12), deleted on
  success. **[verified: `task/adhoc_task.php`, `task/manager.php`]**
- Cron (`admin/cli/cron.php` → `\core\cron`) runs both task types with a
  three-layer lock scheme and writes `task_log` rows. **[verified:
  `admin/cli/cron.php`, `lib/classes/cron.php`]**

## Architectural observations & interpretations

- **The event system is a textbook observer/pub-sub for decoupling** — and it's
  *older and separate from* the Hooks API we studied in the plugin-architecture
  note. Moodle now has **two** publish/subscribe systems: events (data/logging,
  "something happened") and hooks (extension points, "let plugins alter
  behavior"). Worth noting the overlap and the potential confusion. *(interp.)*
- **Synchronous observers are a deliberate trade-off**: simple and immediate, but
  they run in the request and swallow exceptions, which pushes the "do heavy work
  via an adhoc task" discipline onto developers rather than enforcing it.
  *(interp./trade-off)*
- **The adhoc queue is a real job queue built on the relational DB**, not a
  dedicated broker (Redis/SQS/RabbitMQ). Simple to operate and transactional with
  the app data, but polling-based and bounded by DB throughput/locking under high
  volume. *(interp./trade-off)*
- **Cron-every-minute + keepalive polling** is a pragmatic worker model without a
  long-running daemon — fitting Moodle's "runs on cheap shared hosting"
  heritage, at the cost of up-to-a-minute latency for scheduled work.
  *(interp.)*
- **`task_log` + the event log give strong observability** (per-task timing, db
  read/write counts; every event persisted) — a genuinely good operational
  property. *(interp.)*

## Open questions / not yet investigated

- `\core\task\logmanager` internals (exact `task_log` write path) were inferred
  from call sites + schema, not read line-by-line. *(open)*
- The web-cron fallback (`admin/cron.php`) and `cronclionly` gating were
  referenced but not read. *(open)*
- `\core\task\adhoc_task` concurrency limits (`get_concurrency_limit`,
  per-class locks) were noted but not studied as a workflow. *(open)*
- The relationship/overlap between the **event** system and the **Hooks API**
  (when to use which) deserves a short comparative note. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Separate "notifications" from "deferred work" from "scheduled work" — as
   three concepts.** Moodle's clean split (events vs adhoc queue vs scheduled
   tasks) is worth copying directly; conflating them is a common mistake.
2. **Use a real job queue for deferred work, with typed payloads, retries, and
   backoff.** Moodle's adhoc model (customdata + attemptsavailable + exponential
   backoff + delete-on-success) is a good spec. In Node we'd likely use a
   dedicated queue (BullMQ/Redis or a Postgres-backed queue) — Moodle shows the
   semantics we need, and we can choose a stronger backend than DB polling.
3. **Prefer async handlers for events that do heavy work.** Moodle's sync
   observers force a "queue it" discipline by convention; in TypeScript we can
   design the event bus so that heavy handlers are explicitly async jobs,
   enforced by types rather than developer discipline.
4. **Persist an event/audit log from day one.** The events→`logstore` pipeline is
   the backbone of Moodle's reporting and analytics. Designing a structured,
   queryable event log early (with standardized fields like actor/action/target/
   context) pays off hugely for auditing and reporting. This is a strong,
   portable idea.
5. **Build operational observability into the worker** (per-job timing, success/
   failure, retry state) like Moodle's `task_log`. Cheap to add early, painful to
   retrofit.
6. **Consider one unified pub/sub rather than two.** Moodle carries both an event
   system and a hooks system for historical reasons; a greenfield LMS can likely
   serve both "something happened" and "let a plugin alter this" with a single,
   well-designed event/hook bus — avoiding Moodle's dual-mechanism overlap.
