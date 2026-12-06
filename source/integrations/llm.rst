.. _llm-integration:

OpenAI-Compatible LLM Integration
=================================

``multiflexi-llm`` runs a prompt or processes a file through an OpenAI-compatible large language
model (LLM). You choose the model endpoint and instructions in a RunTemplate.
The application saves the answer as an artifact and writes a separate execution
report.

.. note::

   This guide describes the initial 0.1.0 implementation. The Trixie testing
   package ``0.1.0.2~trixie`` has been published through Jenkins.
   No production-repository release or deployment to an existing installation
   has been performed.

Applications
------------

The package includes two application definitions:

**LLM File Processor**
   Run a saved user prompt without a file, or process a UTF-8 text or JSON file
   using your own instructions. You can summarize, classify, translate, or
   extract structured data.

**LLM Operations Summary**
   Generate Czech recommendations from an explicitly supplied job/task export.
   The executable runs with ``--operations-summary``. It validates JSON output,
   rejects job IDs absent from the input ``jobs`` array, and requires
   ``review_required=true``.

The operations application does not retrieve production data or send mail.
Supply an authorized, company-scoped export through an upstream application.
Use :doc:`../concepts/job-chaining` to pass its artifact to ``INPUT_FILE``.
Use a separate downstream application to deliver the reviewed summary.

Credentials
-----------

The ``OpenAICompatibleLLM`` prototype provides the matching Topic and two fields:

* ``LLM_BASE_URL``: the HTTP(S) API URL, including the ``/v1`` suffix.
* ``LLM_API_KEY``: an optional password field containing a Bearer token.
  Leave it empty for a local server that does not require authentication.

Assign a credential to the RunTemplate through
:doc:`../howto/assigning-credentials`. The health check calls ``/models`` without
requesting a completion:

* A valid nonempty model list means ``available``.
* HTTP 429 means ``degraded``.
* Network failures, timeouts, HTTP 5xx and an empty model list mean
  ``unavailable``.
* Invalid configuration, authentication failures or malformed model metadata
  mean ``misconfigured``.

The successful check has a 300-second time to live (TTL). Transient failures
use 60 seconds. See :doc:`../concepts/topics` for the runner's gate and cache.
Model discovery does not prove that inference has enough free capacity.

Discover the model ID
---------------------

Query the configured server:

.. code-block:: bash

   curl --fail-with-body --connect-timeout 5 --max-time 15 \
     http://10.11.182.105:8080/v1/models

Set ``LLM_MODEL`` to an ID from ``data[].id``. The path to a GGUF file belongs
to the model server; it is not necessarily its published API ID.
If you leave ``LLM_MODEL`` empty, the application selects the sole listed model.
It fails when multiple models are listed rather than choosing one silently.

The processor calls ``/chat/completions`` with separate system and user
messages, ``stream=false``, ``temperature`` and ``max_tokens``. It does not
assume support for provider-specific structured-output options.

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Variable
     - Default
     - Meaning
   * - ``LLM_BASE_URL``
     - Required
     - HTTP(S) API URL ending in ``/v1``.
   * - ``LLM_API_KEY``
     - Empty
     - Optional Bearer token.
   * - ``LLM_MODEL``
     - Empty
     - Published model ID; required when more than one model is listed.
   * - ``LLM_SYSTEM_PROMPT``
     - Required for file-only jobs
     - System instructions, at most 64 KiB. The operations app supplies a default.
   * - ``LLM_PROMPT``
     - Empty
     - Default user request saved in the RunTemplate, at most 64 KiB.
   * - ``INPUT_FILE``
     - Optional with ``LLM_PROMPT`` in generic mode
     - Nonempty UTF-8 text or JSON file, at most 1 MiB. Always required for operations summaries.
   * - ``LLM_TEMPERATURE``
     - ``0.2``
     - Number from 0 to 2.
   * - ``LLM_MAX_TOKENS``
     - ``2048``
     - Integer from 1 to 131072. The server may impose a lower limit.
   * - ``LLM_TIMEOUT``
     - ``180``
     - Timeout per HTTP request in seconds, from 1 to 3600.
   * - ``LLM_RESPONSE_FORMAT``
     - ``text``
     - ``text`` or ``json``. A schema requires JSON mode.
   * - ``OUTPUT_SCHEMA_FILE``
     - Empty
     - Local JSON Schema object, at most 1 MiB.
   * - ``OUTPUT_FILE``
     - ``llm-output.txt``
     - Answer artifact filename.
   * - ``RESULT_FILE``
     - ``llm-report.json``
     - Separate MultiFlexi execution report.

When you invoke the CLI directly without ``LLM_RESPONSE_FORMAT``, it selects
JSON mode if you provide a schema. Its corresponding default output filename
is ``llm-output.json``. The imported generic application explicitly defaults
to text mode; set both the format and output filename when you change it.
The operations application already supplies JSON mode, its schema and the
JSON output filename.
It also uses a 4096-token budget and a 300-second timeout. Reasoning models
may spend their token budget before producing an answer. If generation is
truncated, increase ``LLM_MAX_TOKENS``; the processor never substitutes
internal reasoning for an answer. The synthetic helper accepts token-budget,
timeout and temperature overrides through the same environment variables.

This complete example uses only bundled synthetic data:

.. code-block:: bash

   mkdir -m 700 -p build/pilot
   export LLM_BASE_URL=http://10.11.182.105:8080/v1
   export LLM_API_KEY=''
   export LLM_MODEL=''
   export LLM_SYSTEM_PROMPT='Summarize the supplied synthetic jobs in Czech.'
   export LLM_PROMPT=''
   export INPUT_FILE="$PWD/examples/operations.json"
   export LLM_TEMPERATURE=0.2
   export LLM_MAX_TOKENS=2048
   export LLM_TIMEOUT=180
   export LLM_RESPONSE_FORMAT=json
   export OUTPUT_SCHEMA_FILE="$PWD/examples/operations.schema.json"
   export OUTPUT_FILE="$PWD/build/pilot/llm-output.json"
   export RESULT_FILE="$PWD/build/pilot/llm-report.json"
   php bin/multiflexi-llm

Save your default request in the RunTemplate's ``LLM_PROMPT`` field.
It is a user message and does not replace ``LLM_SYSTEM_PROMPT``.
If you provide both a prompt and ``INPUT_FILE``, the processor sends the
request and labelled source document as separate user messages.
Leaving ``LLM_PROMPT`` empty preserves existing file-based processing.
The operations application still requires its export and validates source Job IDs.

You can run the generic processor without a source file. If you omit
``LLM_SYSTEM_PROMPT`` with a user prompt, it uses the built-in instruction
to respond clearly and accurately:

.. code-block:: bash

   mkdir -m 700 -p build/pilot
   env LLM_BASE_URL=http://10.11.182.105:8080/v1 \
     LLM_PROMPT='Describe three practical uses of LLMs in MultiFlexi.' \
     LLM_SYSTEM_PROMPT='' INPUT_FILE='' OUTPUT_SCHEMA_FILE='' \
     LLM_RESPONSE_FORMAT=text OUTPUT_FILE="$PWD/build/pilot/llm-output.txt" \
     RESULT_FILE="$PWD/build/pilot/llm-report.json" \
     php bin/multiflexi-llm

For the full operations pilot, use the bundled helper from the project root.
It applies the operations application's default instructions and always uses
the bundled synthetic input:

.. code-block:: bash

   mkdir -m 700 -p build/pilot
   php examples/run-synthetic-pilot.php \
     http://10.11.182.105:8080/v1 build/pilot

Input and output
----------------

The operations input must contain a ``jobs`` array with positive integer IDs.
You can also include task states and other non-secret context:

.. code-block:: json

   {
     "synthetic": true,
     "jobs": [
       {"id": 91001, "exitcode": 75, "error": "Upstream API timed out."}
     ],
     "tasks": [
       {"id": 92001, "state": "failed", "job_ids": [91001]}
     ]
   }

The answer has this shape:

.. code-block:: json

   {
     "summary": "Job 91001 selhal. Příčina vyžaduje ověření.",
     "job_ids": [91001],
     "recommendations": ["Prověřte dostupnost zdrojové služby."],
     "review_required": true
   }

The processor parses JSON locally and validates it against the supplied schema.
It rejects Markdown-fenced JSON, schema violations, truncated generations,
refusals, tool calls and empty answers. It never treats those responses as
partial successes. The maximum HTTP response size is 8 MiB.

The ``answer`` output is declared in ``produces``. The operations definition
also exposes ``summary`` and ``review_required`` as scalar mapping fields.
Keep the answer basename ``llm-output.json`` or ``llm-output.txt`` and the
report basename ``llm-report.json`` when running through MultiFlexi.
If you use custom basenames, update the application artifact patterns.

The report follows the canonical application-report schema. It contains
execution status, timestamp, artifact references, the selected model and
available token/elapsed-time metrics. It does not contain the prompt, input,
answer or authentication token.

An operations job succeeds when you obtain a valid summary. Its success
does not fulfil or repair the source jobs or their Tasks.

Exit codes and retries
----------------------

.. list-table::
   :header-rows: 1
   :widths: 10 65 25

   * - Code
     - Meaning
     - Retry declared
   * - 0
     - Answer generated and validated.
     - No
   * - 64
     - Configuration, model selection, schema or API endpoint error.
     - No
   * - 65
     - Invalid input, JSON, schema result or incomplete model answer.
     - No
   * - 66
     - Input or schema file is unreadable.
     - No
   * - 73
     - Cannot save the answer or report.
     - No
   * - 75
     - Temporary network, timeout, rate-limit or server error.
     - Yes
   * - 77
     - Authentication failed.
     - No

The client does not retry internally. Configure scheduling and retry policy
in MultiFlexi. Keep downstream delivery idempotent so a retry cannot send the
same notification twice.

Safety and limitations
----------------------

* There is no automatic cloud fallback, HTTP redirect following, ambient
  proxy use, shell execution or model tool execution.
* Transport errors do not print raw server response bodies.
* TLS verification remains enabled. Use HTTPS unless the endpoint is on an
  isolated trusted network.
* Input, schema, output and report must use different files. Output writes
  are atomic and use private temporary-file permissions. The processor
  refuses symbolic-link output targets.
* An unsafe path collision fails without writing an error report, so it
  cannot overwrite the source document or schema.
* Use a fresh working directory for each job. If you reuse a directory, an
  older answer remains unchanged after a failed run. Check the current report
  before consuming any answer.
* The answer artifact may reproduce sensitive source data. Restrict access
  and retention, and send only authorized data to an approved endpoint.
* System/user-message separation is not a guarantee against prompt injection
  or hallucinations. Local validation proves structure and allowed job IDs,
  not the truth of every sentence.
* Review recommendations before applying business changes. Invoice
  classification and reminder drafting are possible additional RunTemplates,
  not automatic accounting or sending features.

Build and register
------------------

The local package requires PHP 8.1+, curl, Opis JSON Schema 2.6+ and MultiFlexi
core 2.12+. Build it in the appropriate distribution environment:

.. code-block:: bash

   composer test
   composer lint
   dpkg-buildpackage -us -uc -b

The Debian package supplies a static autoloader. Composer is not required
at runtime or during package installation. Core loading is lazy so the
standalone CLI does not construct a database-backed engine.

The package's configuration script synchronizes credential prototypes and
imports both application definitions. It surfaces registration failures
rather than silently claiming success. You can register them manually after
installing the package:

.. code-block:: bash

   multiflexi-cli credential-prototype:sync
   multiflexi-cli application:import-json \
     --file /usr/lib/multiflexi-llm/multiflexi/llm.multiflexi.app.json
   multiflexi-cli application:import-json \
     --file /usr/lib/multiflexi-llm/multiflexi/operations-summary.multiflexi.app.json

Do not mix production and testing packages. Publish the new package and any
missing dependencies into the same APT repository already used by the target
host. This implementation does not change any deployed installation.

Jenkins packaging pipeline
--------------------------

The package's ``debian/Jenkinsfile`` follows the canonical BuildImages test
template. The initial build matrix contains Debian 13 (Trixie) only.
The Trixie build image supplies PHPUnit 11 and its configured testing
repository supplies Opis JSON Schema and MultiFlexi core.
The application's 34 tests also pass with Trixie's PHP 8.4.
Older suites are not enabled because the build requires PHPUnit 10 or newer.
Forky remains disabled.

The pipeline uses node-local checkout, mirror and build directories to avoid
cross-agent collisions on the shared Network File System (NFS) workspace.
It retains the global build blocker for repository rebuilds, installs the
single produced package without special ordering, and archives build artifacts.
It follows the template's Aptly publication step.
Unlike the template's ``debuild-pbuilder`` wrapper, it installs build
dependencies with ``apt-get build-dep .`` and invokes ``debuild`` directly.
This avoids an aptitude resolver loop around the versioned ``php-cli``
dependency when a concrete PHP CLI provider is already installed.
The dependencies remain unchanged. The dependency/build step has a
20-minute Jenkins timeout.

The SCM job is configured to use ``Foregin/multiflexi-llm``, the
``VitexSoftware/multiflexi-llm`` repository, its ``main`` branch and
``debian/Jenkinsfile``. GitHub push events trigger builds.
Registering it in ``Foregin/ADD deb2repo`` schedules a repository rebuild after
successful packaging builds. These are testing-repository pipelines, not a
production release pipeline. Never use their dependencies to mix testing and
production packages on a deployed host.

Build 2 passed all 34 tests and the package installation test. Its successful
upstream ``ADD deb2repo`` build published
``multiflexi-llm_0.1.0.2~trixie_all.deb`` to the testing repository.
On a Trixie host that already uses that repository, install it with:

.. code-block:: bash

   sudo apt update
   sudo apt install multiflexi-llm

Do not add the testing repository to a host that uses production packages.
