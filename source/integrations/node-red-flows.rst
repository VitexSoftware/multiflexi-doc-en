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
GET     ``/flows.{suffix}`` — list flows
GET     ``/flow/{flowId}.{suffix}`` — flow + nodes/wires
GET     ``/flow/{flowId}/runs.{suffix}`` — run history
POST    ``/flow-run/{flowRunId}/cancel.{suffix}``
======= ===========================================

Manual sync from the editor: ``POST /multiflexi/flow/sync`` (Node-RED admin).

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
