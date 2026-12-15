Node-RED as MultiFlexi flow editor
==================================

MultiFlexi uses **Node-RED as a visual editor** for automation diagrams.
**multiflexi-eventor** stores and **executes** those diagrams. Node-RED does
not need to be running for chained jobs to continue.

Architecture
------------

1. You draw a flow in Node-RED (event → RunTemplate → map → switch → …).
2. On **Deploy**, ``node-red-contrib-multiflexi`` syncs the Multiflexi subgraph
   to ``POST /api/.../flow/``.
3. MultiFlexi stores an immutable ``flow_version`` (nodes + wires + ports).
4. Eventor starts a ``flow_run`` when a ``multiflexi-event`` trigger matches
   (for example AbraFlexi ``banka/create`` via the webhook acceptor).
5. ``FlowInterpreter`` advances steps: schedule jobs, wait for completion,
   apply ``env_mapping``, branch on ``switch``, honour ``delay``.

Legacy pairwise ``event_rule`` A→B chaining still works beside flows. It is
being replaced by flows: see :doc:`../concepts/job-chaining`.

Executable node catalog
-----------------------

Only these node types are stored and executed (capability ``1.0.0``):

* ``multiflexi-event``, ``multiflexi-runtemplate``, ``multiflexi-map``,
  ``multiflexi-artifact``, stamp nodes (company / application / credential)
* ``switch``, ``delay``, ``link in``, ``link out``, ``catch``

Other Node-RED palette nodes are ignored or rejected on Deploy so the graph
cannot silently fail at runtime. Arbitrary ``function`` / ``http request``
nodes are out of scope for the PHP interpreter.

How a flow starts
-----------------

A flow starts in one of three ways:

* **Webhook change** — a ``multiflexi-event`` node matches an event
  (for example AbraFlexi ``banka/create``).
* **Job finished** — tick **Trigger** on a ``multiflexi-runtemplate`` node.
  The node then does not schedule the RunTemplate. Instead, a flow run starts
  every time a job of that RunTemplate finishes outside of a flow. The node
  emits the job result on its outputs like a normal step. Jobs started by a
  flow never trigger a flow, so a flow cannot start itself.
  The eventor scans for finished jobs each cycle and keeps its position in
  ``/var/lib/multiflexi-eventor/last_flow_trigger_job``
  (override with ``FLOW_TRIGGER_STATE_FILE``). On first start it begins at the
  newest job, so history is not replayed.
* **Manual** — start the flow by hand with the flow API (see below).

RunTemplate node outputs and exit codes
---------------------------------------

A ``multiflexi-runtemplate`` node has two outputs:

======= ==============================================
Output  Used when
======= ==============================================
0       the job finished with exit code ``0`` (success)
1       the job finished with any other exit code, or none
======= ==============================================

The message carries ``meta.exitcode``, ``meta.job_id`` and ``payload.exitcode``
in both cases. Wire only output 0 to continue on success. Use output 1 for
error handling. Flows with a single wired output keep working.

Switch node
-----------

The ``switch`` node follows the Node-RED rules, so a diagram behaves the same in
the editor and in the eventor. Supported rule types: ``==``, ``!=``, ``<``,
``<=``, ``>``, ``>=``, ``between``, ``contains``, ``matches regex``, ``is true``,
``is false``, ``is null``, ``is not null``, ``is empty``, ``is not empty``,
``is of type`` and ``otherwise``. With *check all rules* every matching rule
fires. Otherwise evaluation stops at the first match. The JSONata, ``head``,
``tail`` and ``index`` rules are not supported and never match.

The default property ``msg.payload`` resolves to the **exit code** when the
message comes from a job. To test other data, set the property to
``produced.<name>``, ``payload.<key>``, ``meta.<key>`` or ``env.<key>``.

Design-only RunTemplate nodes
-----------------------------

``multiflexi-runtemplate`` defaults to **Design only**: it does not call
``POST /job/``. Uncheck Design only only for ad-hoc Inject → schedule from
Node-RED.

API
---

======= ===========================================
Method  Path
======= ===========================================
POST    ``/flow/`` — upsert from Deploy (new version)
GET     ``/flows.{suffix}`` — list flows (``?nodered_tab_id=`` filters one tab)
GET     ``/flow/{flowId}.{suffix}`` — flow + nodes/wires
GET     ``/flow/{flowId}/runs.{suffix}`` — run history
POST    ``/flow/{flowId}/run.{suffix}`` — start manually (optional body ``{"payload": {}, "node": "<id>"}``)
POST    ``/flow/{flowId}/enable.{suffix}``, ``/flow/{flowId}/disable.{suffix}``
GET     ``/flow-run/{flowRunId}.{suffix}`` — run with its steps and jobs
POST    ``/flow-run/{flowRunId}/cancel.{suffix}``
GET     ``/nodered/catalog.{suffix}`` — companies, RunTemplates with the data contract of their application
======= ===========================================

Manual sync from the editor: ``POST /multiflexi/flow/sync`` (Node-RED admin).

Editor behaviour
~~~~~~~~~~~~~~~~

* Deploy syncs every tab that holds MultiFlexi nodes. A tab that was deleted, or
  no longer holds any MultiFlexi node, disables its flow in MultiFlexi.
* A rejected tab does not stop the others. Errors and warnings (no RunTemplate
  selected, no trigger, wire to a node MultiFlexi does not execute, cycle) appear
  as an editor notification.
* Nodes show the newest run: job number and exit code, green for exit code 0,
  red for failure (refreshed every 10 seconds).
* Action ``multiflexi:run-flow`` starts the flow of the active tab manually.
  Bind it to a key or use the command palette. Admin endpoints:
  ``GET /multiflexi/flow/status``, ``GET /multiflexi/flow/run-status/{id}``,
  ``POST /multiflexi/flow/run``.
* The example ``examples/pipeline-a-map-b.flow.json`` shows RT A (trigger) →
  map → RT B on success and RT C on failure.

Migrating event rules to flows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Job-chaining event rules (``event_rule`` rows with a source RunTemplate) can be
converted to flows, so they become visible and editable in Node-RED:

.. code-block:: bash

   multiflexi-cli flow:migrate-event-rules            # dry run, only reports
   multiflexi-cli flow:migrate-event-rules --apply    # create flows, disable rules

Each rule becomes a flow with the tab id ``migrated-event-rule-<id>``:
RunTemplate A (trigger) → ``multiflexi-map`` (the rule's ``env_mapping``) →
RunTemplate B. The original rule is disabled, not deleted, so it can be
re-enabled. The command is idempotent; a rule whose flow already exists is
reported as ``exists``. Always run the dry run first on production hosts.

.. warning::

   Event-rule chaining supports fan-out (a list-valued selector starts one
   target job per element). Flows do not. Keep fan-out rules as event rules;
   ``multiflexi-eventor`` continues to process every rule that is still enabled.

Importing a stored flow into Node-RED
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Run the editor action ``multiflexi:import-flow`` (command palette, or bind a
key), pick a flow and review it. The nodes are added to the workspace; press
Deploy to store them as a Node-RED-owned flow. The editor action uses
``GET /flow/{id}/nodered.json``, which returns the flow in Node-RED import
format and respects the caller's company access.

Flows in the MultiFlexi UI
~~~~~~~~~~~~~~~~~~~~~~~~~~

The web interface (``multiflexi-web5`` and ``multiflexi-web``) shows flows
without Node-RED:

* **Flows** (menu *Events → Flows*, ``flows.php``) lists the flows you may
  see, with the state of the newest run. Administrators see all flows; other
  users see flows of their companies.
* **Flow detail** (``flow.php?id=N``) shows a read-only graph, the recent runs
  and the steps of the selected run. Nodes are coloured by step status. You can
  enable or disable the flow, start a run (**Run now**) and cancel a running
  run. The graph is drawn from the node coordinates stored on Deploy.
* **Job detail** shows "Started by flow …", "Received data from job #N" and
  "Triggered jobs", taken from ``job.flow_run_id`` and ``job.source_job_id``.
* **RunTemplate detail** shows the flows the RunTemplate is part of, with its
  predecessors and successors and whether it is a trigger.

``multiflexi-tui`` lists ``source_job_id`` (*From job*) and ``flow_run_id``
(*Flow run*) in the job list.

The panels are hidden when a job or RunTemplate has no flow relation, or when
the flow tables are not present.

Access control
~~~~~~~~~~~~~~

Users with the ``admin`` or ``super_admin`` role see all flows. Other users see
and change only flows of companies they are assigned to; flows without a
company are admin-only. Deploy is rejected with ``403`` when the graph uses a
RunTemplate of a company the user cannot access, and with ``400`` when a
RunTemplate does not exist or is inactive. The flow ``company_id`` is taken from
its RunTemplates when they all belong to one company. A manual start returns
``202`` with ``flow_run_id``, or ``409`` when the flow is disabled or has no
node to start from.

Map node and the data contract
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``multiflexi-map`` editor takes the source and target RunTemplates from the
nodes wired before and after it. It offers what the source application
``produces`` (whole file or a declared field, plus ``exitcode`` and ``job_id``)
and pairs it with what the target application ``consumes`` or declares as
environment keys. The catalog returns ``produces``, ``consumes``, ``environment``
and ``exitcodes`` for each RunTemplate. The mapping is saved with the flow;
the node no longer writes ``event_rule`` rows.

Forward-compatible schema
-------------------------

* Immutable ``flow_version``; each ``flow_run`` pins a version.
* Step I/O envelope: ``{payload, env, produced, meta}``.
* Wires carry ``from_port`` / ``to_port``.
* Idempotency key on ``flow_run`` (for example ``change:{source}:{inversion}:…``).
* Job provenance: ``source_job_id``, ``flow_run_id``, ``flow_step_id``.

Node-RED 5
----------

Upgrading Node-RED (including 5.x / Node.js 22+) is an **editor package**
concern. Live ``flow_run`` rows keep executing in eventor on the pinned
``flow_version``.

See also
--------

* :doc:`node-red-authentication`
* Design note: ``passing_data_between_jobs.md`` (workspace root)
