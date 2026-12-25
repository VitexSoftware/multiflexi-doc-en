Tasks
=====

.. contents:: Contents
   :local:
   :depth: 2

Overview
--------

MultiFlexi introduces the **Task** concept to answer a question that Jobs alone cannot: *"was the periodic obligation actually fulfilled within its window?"*

A Task is the unit of obligation for one scheduling window. A Job is a single attempt at fulfilling it. When a RunTemplate has an hourly interval, 24 Tasks are produced per day. Each Task is fulfilled by the first successful Job. If a Job fails, retry Jobs are spawned within the same window until one succeeds or the budget is exhausted.

Headline metric: ``23/24 tasks fulfilled on time, 1 late`` instead of raw job counts.

.. note::

   Tasks are only materialized for RunTemplates on a **fixed interval** (hourly/daily/weekly/monthly/yearly). Custom cron schedules have no fixed cadence window to anchor a Task to and are scheduled as plain Jobs. See :doc:`execution-architecture` for where this happens in the scheduler daemon.

Data Model
----------

.. code-block:: text

   RunTemplate  1 ── N  Task  1 ── N  Job

- **RunTemplate** — unchanged role; gains retry and SLA configuration fields.
- **Task** — one scheduling window. Holds 1..N Jobs. Fulfilled when one succeeds.
- **Job** — one execution attempt. Gains a ``task_id`` foreign key.

Task States
-----------

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - State
     - Meaning
   * - ``open``
     - Window open, no successful job yet.
   * - ``running``
     - A job is currently executing.
   * - ``fulfilled``
     - A job succeeded on or before the deadline.
   * - ``fulfilled_late``
     - A job succeeded after the deadline but within the window (requires ``allow_late = true``).
   * - ``failed``
     - The retry budget was exhausted or the window expired without a successful job.
   * - ``missed``
     - The window expired with zero job attempts (scheduler was down).

State Machine
~~~~~~~~~~~~~

.. code-block:: text

   open
   ├─► running ──► fulfilled          (success ≤ deadline)
   │           ──► fulfilled_late     (deadline < success ≤ window_end, allow_late=true)
   │           ──► open               (job failed, retry budget remains)
   │           ──► failed             (budget exhausted or window expired)
   └─► missed                         (window_end reached, zero attempts)

Only jobs which really ran count as attempts. A job blocked by a temporarily
unavailable credential is deferred until the deadline without using
``max_attempts`` — see :doc:`topics`.

.. _job-time-limit:

Which Jobs Have a Time Limit
----------------------------

Only periodic work has a time limit, because its successor does the same work:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Job
     - May be launched until
   * - Fixed interval
     - The Task deadline, or the window end when ``allow_late = true``
   * - Custom cron
     - The next cron tick (or the Task deadline, if ``deadline_offset`` sets an
       earlier one)
   * - Event-triggered
     - No limit. The Task has no window end and no deadline.
   * - Started by hand (web, CLI, API)
     - No limit

The executor checks this before it launches a job. A periodic job which missed
its window, for example because the executor was not running, is not launched.
It is closed with exit code ``75``, its Task becomes ``failed`` and the next
scheduled job takes over. A grace period of 60 seconds applies.

A ``deadline_offset`` which resolves to a time before the window start (for
example ``08:00`` for a window starting at 14:00) is ignored.

Cadence vs Deadline
-------------------

A periodic obligation has two independent time anchors:

- **Cadence (interval)** — how often a new Task is born. Defines Task *identity*.
- **Deadline (SLA)** — by when the result must be ready to be *useful*. Defaults to the window end, can be set earlier.

Example — daily bank-statement download with an 08:00 deadline:

.. list-table::
   :header-rows: 1
   :widths: 25 25 25 25

   * - Scenario
     - Window
     - Deadline
     - Retry budget
   * - Minute interval
     - 1 min
     - = window end
     - ~0 (no real retry)
   * - Hourly interval
     - 1 h
     - = window end
     - 60 min → 4–8 tries
   * - Daily, morning
     - 24 h
     - e.g. 08:00
     - 08:00 − window start

RunTemplate Retry/SLA Configuration
------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Field
     - Default
     - Description
   * - ``deadline_offset``
     - null
     - Offset from window start (``+3h``) or absolute time-of-day (``08:00``). ``null`` = window end.
   * - ``max_attempts``
     - 1
     - Maximum number of job attempts per task window.
   * - ``retry_backoff``
     - ``none``
     - Strategy: ``none`` | ``fixed`` | ``linear`` | ``exponential``.
   * - ``retry_min_gap``
     - 0
     - Minimum seconds between retry attempts.
   * - ``allow_late``
     - false
     - Whether a post-deadline success counts as ``fulfilled_late``.

If ``retry_min_gap × max_attempts > (deadline − window_start)``, the scheduler caps ``max_attempts`` and emits a warning.

REST API
--------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Endpoint
     - Description
   * - ``GET /tasks.json``
     - List tasks. Query params: ``state``, ``runtemplate_id``, ``from``, ``to``, ``limit``.
   * - ``GET /task/{id}.json``
     - Single task with embedded ``jobs`` array (attempt history).

The existing ``GET /job/{id}.json`` response now includes a ``task_id`` field.

CLI Commands
------------

task:list
~~~~~~~~~

List tasks::

   multiflexi-cli task:list [options]

Options:

.. list-table::
   :header-rows: 1

   * - Option
     - Description
   * - ``--runtemplate=ID``
     - Filter by RunTemplate ID
   * - ``--state=STATE``
     - Filter by state (open, running, fulfilled, …)
   * - ``--from=DATETIME``
     - Window start from
   * - ``--to=DATETIME``
     - Window end to
   * - ``--limit=N``
     - Limit results (default 50)
   * - ``--format=text|json``
     - Output format

task:get
~~~~~~~~

Get a single task with its job history::

   multiflexi-cli task:get --id=42
   multiflexi-cli task:get --id=42 --format=json

task:retry
~~~~~~~~~~

Re-open a terminal task (``failed`` or ``dead``) and make it due now. An event
task is dispatched again by the eventor on its next cycle; use it after the
service a task depends on is available again::

   multiflexi-cli task:retry --id=42

Event tasks are an obligation without a successor window, so they get a much
bigger retry budget than periodic tasks: 30 failed attempts, or
``max_attempts`` of the RunTemplate when it is higher. The gap doubles from
60 seconds to 1 hour, which covers an outage of about one day. A task that
still fails is then marked ``dead``. ``task:retry`` or a redelivery of the
same event gives such a task one more attempt.

A job blocked before it ran (credential unavailable) does not count as an
attempt. The task stays ``open`` and is dispatched again with a gap growing
from 60 seconds to 15 minutes. This has no limit; disable the RunTemplate to
stop it.

See Also
--------

- :doc:`job-lifecycle` — Job state transitions
- :doc:`execution-architecture` — How the scheduler daemon works
