# Open edX — Background Processing (Celery)

> Status: `done`
> Version: Open edX **Teak** (`edx-platform` @ `release/teak.3`, commit `233d6522`)
> Last updated: 2026-10-23
> Audience: full-stack developer; assumes the Open edX overview + request notes.
> Study method: source-first. Celery/kombu are **external pip packages** —
> documented from config + task definitions in-tree, flagged.
> Direct parallel to Moodle's **events-tasks-background (cron)** note.

## 1. Purpose

How does Open edX do slow and scheduled work off the request? With **Celery** — a
real distributed task queue, fundamentally different from Moodle's DB-polling
cron. This is one of the sharpest operational contrasts between the two platforms.

## 2. The model: broker-backed queue + persistent workers

```mermaid
flowchart LR
    REQ["web request / event\n task.delay(...) / apply_async(queue=...)"] --> BROKER
    BEAT["celery-beat (scheduler process)\nCELERYBEAT_SCHEDULE -> enqueue periodic tasks"] --> BROKER
    BROKER[("message broker\nRabbitMQ (AMQP) or Redis")]
    BROKER --> WH["worker pool: HIGH priority\n(edx.lms.core.high)"]
    BROKER --> WD["worker pool: DEFAULT\n(edx.lms.core.default)"]
    BROKER --> WM["worker pool: HIGH_MEM\n(edx.lms.core.high_mem)"]
    ROUTE["route_task(name) + EXPLICIT_QUEUES\n(route by task NAME to a queue)"] -.-> BROKER
    WH & WD & WM --> WORK["execute task\n(retries, time limits, idempotent)"]
    WORK --> RES[("result backend: django-cache")]
```

- Celery is a **singleton app** (`openedx/core/lib/celery/__init__.py`:
  `APP = Celery('proj')`, `config_from_object('django.conf:settings')` pulling all
  `CELERY_*` settings, `autodiscover_tasks()` finding every app's `tasks.py`).
  `lms/celery.py` / `cms/celery.py` are thin bootstraps. *(verified)*
- edx-platform **defines** tasks; separate long-running **worker processes**
  consume them off a **message broker**. The queue lives in the broker, **not** a
  DB table.

**The core contrast with Moodle:** Moodle's `cron` is a short-lived PHP process
run every minute that *polls DB tables* (`task_scheduled` for due periodic tasks,
drains the `task_adhoc` DB-table queue). Open edX's workers are *persistent
processes subscribed to broker queues*, pulling messages as they arrive. DB-queue
vs message-broker-queue is the defining difference.

## 3. Broker, queues & routing

Verified in `lms/envs/common.py` (CELERY block ~2817) + `production.py`:
- **Serialization:** JSON tasks/results, gzip compression.
- **Variant-scoped queues:** `QUEUE_VARIANT` = `lms`/`cms`, so LMS and CMS get
  *separate* queues (`edx.lms.core.*` vs `edx.cms.core.*`) — isolating their
  worker pools.
- **Three priority queues:** `HIGH_PRIORITY_QUEUE` (`.high`),
  `DEFAULT_PRIORITY_QUEUE` (`.default`), `HIGH_MEM_QUEUE` (`.high_mem`).
- **Routing by task name:** `CELERY_ROUTES = route_task`. `route_task(name, …)`
  (`openedx/core/lib/celery/routers.py`, verified) checks `EXPLICIT_QUEUES[name]`
  (a production.py map, e.g. `bulk_email.tasks.send_course_email → high`), else
  `ALTERNATE_ENV_TASKS`, else falls back to the default queue.
- **Broker URL** assembled in `production.py` from `CELERY_BROKER_*` (default
  transport `amqp` = RabbitMQ; devstack uses Redis), injected per-deployment.

So a task is published to a priority queue; operators run **independently-scaled
worker pools** per queue (a high-priority fleet, a default fleet, etc.). This is a
real message queue — Moodle has nothing like priority queues or independent worker
fleets.

## 4. Defining, calling & retrying tasks

Tasks use `@shared_task` (verified examples):

**Grade recompute** (`lms/djangoapps/grades/tasks.py`):
```python
@shared_task(bind=True, base=LoggedPersistOnFailureTask,
             max_retries=2, default_retry_delay=RETRY_DELAY_SECONDS)
def recalculate_subsection_grade_v3(self, **kwargs): ...
```
On failure it `raise self.retry(...)`. Notably it's built to be **idempotent /
re-runnable**: it verifies the writer's DB transaction committed (`ScoreNotFound`
→ retry) because the broker may redeliver — tasks must tolerate re-execution.

**Bulk email** (`lms/djangoapps/bulk_email/tasks.py`): `send_course_email` with
dynamic retry logic distinguishing transient (infinite-retry-capped) from normal
failures, routed to the high-priority queue.

Callers enqueue with `task.delay(...)` / `task.apply_async(args, queue=...,
task_id=...)`. In devstack/tests, `CELERY_ALWAYS_EAGER = True` runs tasks inline
(no broker/worker) — handy for development.

## 5. instructor_task — a DB-tracked layer ON TOP of Celery

The most interesting finding: Open edX's `lms/djangoapps/instructor_task/` is a
framework for long instructor operations (bulk email, grade/problem CSV reports,
rescoring) that keeps **DB rows tracking task state** — the conceptual analogue
of Moodle's `task_adhoc` — *but with Celery workers doing the execution*.

Verified flow:
- `InstructorTask` model stores `task_type`, `course_id`, `task_id` (the Celery
  UUID), `task_state`, `task_output` (JSON), `subtasks`. The **DB row is created
  before the task is enqueued** (`InstructorTask.create()` mints the `task_id`,
  state `QUEUING`).
- `submit_task()` dedupes (raises `AlreadyRunningError`), then
  `task_class.apply_async(args, task_id=task_id)` — **the DB row and the Celery
  job share the same id**, so status queries resolve `AsyncResult(task_id)`.
- `BaseInstructorTask.on_success/on_failure` write `task_state`/`task_output` back
  to the DB.
- `subtasks.py` splits a big operation into chunks, pre-storing the subtask list
  and tracking progress in the DB (with a cache lock to serialize updates).

So Open edX *does* keep Moodle-like DB task state — but only for this long-
operation layer, as **orchestration/progress on top of** the broker-backed queue,
not as the queue itself.

## 6. Scheduled (periodic) tasks — celery-beat vs Moodle cron

Periodic scheduling uses **celery-beat**: `CELERYBEAT_SCHEDULE` (empty in
`common.py`, populated per-deployment, e.g. `refresh-saml-metadata` every N hours
in `production.py`). **celery-beat is a separate scheduler process** that, on each
interval, *publishes the task to the broker* — a normal worker then executes it.

| | Moodle | Open edX |
|--|--------|----------|
| Scheduler | the per-minute cron process computes due tasks | a dedicated `celery-beat` process |
| Schedule def | cron-field rows in `task_scheduled` | `timedelta`/crontab entries in config/code |
| Who executes | the cron PHP process itself | a Celery worker (beat only *enqueues*) |

Open edX cleanly separates **scheduler (beat) → queue (broker) → executor
(worker)**; Moodle's cron process both decides *and* runs.

## 7. Reliability & operations (verified)

- Results in a Django-cache backend (`CELERY_RESULT_BACKEND='django-cache'`),
  `CELERY_TRACK_STARTED`, `CELERY_SEND_EVENTS` (Flower/monitoring).
- `CELERY_QUEUE_HA_POLICY='all'` (RabbitMQ mirroring), broker heartbeat.
- Per-task `max_retries`/`default_retry_delay`/`time_limit`/`rate_limit`.
- A heartbeat health-check task on the high-priority queue.
- Worker pools are **separate deployables scaled independently** by queue.

## Verified findings

- Celery singleton app (`Celery('proj')`, `config_from_object`,
  `autodiscover_tasks`); edx-platform defines tasks, separate workers consume them
  off a broker. **[verified: `openedx/core/lib/celery/__init__.py`, `lms/celery.py`]**
- Variant-scoped priority queues (`.high`/`.default`/`.high_mem`), name-based
  routing (`route_task` + `EXPLICIT_QUEUES`), broker = RabbitMQ/Redis.
  **[verified: `common.py`, `production.py`, `routers.py`]**
- Tasks via `@shared_task` with retries/time-limits; designed idempotent for
  broker redelivery; enqueued via `delay`/`apply_async`. **[verified: `grades/
  tasks.py`, `bulk_email/tasks.py`]**
- `instructor_task` is a DB-status-tracked orchestration layer (InstructorTask
  model, shared `task_id`, subtask progress) on top of Celery — the Moodle
  `task_adhoc` analogue. **[verified: `instructor_task/models.py`, `api_helper.py`,
  `tasks_base.py`]**
- Periodic tasks via celery-beat (`CELERYBEAT_SCHEDULE`), a separate scheduler
  process that enqueues onto the broker. **[verified]**
- Independent, priority-scoped worker pools; results/monitoring/HA config present.
  **[verified]**

## Architectural observations & interpretations

- **Open edX's is the industry-standard, scalable async architecture.** Broker-
  backed delivery, priority queues, name-based routing, independently-scaled worker
  fleets, and a dedicated periodic scheduler are exactly what a high-throughput
  platform wants. The cost is operational complexity: you must run and maintain a
  broker + beat + multiple worker fleets. *(interpretation, strongly supported)*
- **Moodle's cron is simpler and cheaper** (no broker, just a crontab line; the DB
  is the queue) — great for the "runs on shared hosting" heritage, but it couples
  the queue to the DB and doesn't scale workers the way a broker does.
  *(interpretation)*
- **`instructor_task` is the convergence point:** both platforms end up keeping
  **DB task-state rows** for long, user-visible operations (progress, status,
  dedup). Open edX just backs execution with a broker+workers rather than cron.
  This shows DB-tracked *status* and broker-backed *execution* are complementary,
  not mutually exclusive — a useful insight. *(interpretation)*
- **Idempotency is a first-class requirement here** (brokers redeliver) — the
  grade task's "did the DB commit yet?" retry guard is a good example to learn
  from. Moodle's cron, being DB-driven and more linear, leans on this less.
  *(interpretation)*

## Open questions / not yet investigated

- Worker/supervisor startup config (lives at the deployment/Tutor level, not in
  this repo). *(open)*
- Celery/kombu internals (external packages). *(open)*
- The event bus (openedx-events over Kafka/Redis) is a *separate* async path from
  Celery — covered in the extension-model note; worth a combined picture in the
  synthesis. *(open)*

## Lessons for our Node.js / TypeScript LMS

1. **Use a real broker-backed job queue, not a DB-table queue.** Open edX's
   Celery vs Moodle's `task_adhoc` is the clearest statement of this trade-off. In
   Node, **BullMQ (Redis)** gives us Open edX's benefits — priority queues,
   retries/backoff, independent workers, delayed/repeatable jobs — with far less
   operational weight than RabbitMQ.
2. **Separate scheduler from executor** (beat → queue → worker). Use a
   scheduler/repeatable-jobs mechanism that *enqueues*, and let the same workers
   execute — cleaner than Moodle's cron-does-both.
3. **Make tasks idempotent and retry-safe by design** — assume redelivery. Open
   edX's "verify the write committed before acting" pattern is a good default.
4. **Keep a DB-tracked status layer for long, user-visible operations** (like
   `instructor_task`): a job row with progress/state the UI can poll, *on top of*
   the broker-backed queue. Best of both worlds.
5. **Route by job type to priority/resource queues** and scale worker pools
   independently — design the queue topology (fast vs slow vs memory-heavy) early.
6. **Keep a distinct event bus for notifications** separate from the job queue
   (Open edX does: openedx-events on a bus vs Celery for work). Don't overload one
   mechanism with both "notify" and "do heavy work."
