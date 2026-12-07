.. _credential-management:

MultiFlexi Credential Management System
=======================================

MultiFlexi implements a sophisticated three-tier credential management architecture that provides secure, flexible, and reusable authentication handling across the entire platform. This system separates credential definitions from their implementations and usage.

Three-Tier Architecture
------------------------

The credential management system follows a three-tier relationship pattern:

**CredentialPrototype → CredentialType → Credential**

.. code-block:: text

    CredentialPrototype (Template)
           ↓
    CredentialType (Company Instance) 
           ↓
    Credential (Application Usage)

1. **CredentialPrototype** (JSON-based Templates)
   - **Purpose**: Defines the schema and structure for credential types
   - **Storage**: Database tables: `credential_prototype` and `credential_prototype_field`
   - **Format**: JSON-based templates with field definitions, validation rules, and metadata
   - **Management**: Via `crprototype` CLI commands
   - **Scope**: Global templates available across all companies
   - **Reusability**: One prototype can be instantiated multiple times for different companies

2. **CredentialType** (PHP-based Company Instances)
   - **Purpose**: Company-specific implementations of credential prototypes
   - **Storage**: Database table: `credential_type` with UUID support
   - **Implementation**: PHP classes implementing `CredentialTypeInterface`
   - **Management**: Via `credential-type` CLI commands
   - **Scope**: Company-specific instances
   - **Relationship**: Each CredentialType references a CredentialPrototype

3. **Credential** (Application Usage)
   - **Purpose**: Actual credential values used by applications and jobs
   - **Storage**: Database table: `credentials` with encrypted sensitive data
   - **Usage**: Referenced by RunTemplates and Job executions
   - **Management**: Via web interface and CLI
   - **Scope**: Specific credential instances for actual use
   - **Relationship**: Each Credential references a CredentialType

Example Workflow
-----------------

.. code-block:: text

    1. Administrator creates AbraFlexi CredentialPrototype (JSON template)
       └── Defines: server, username, password, company fields
    
    2. Company A creates CredentialType instance from AbraFlexi prototype  
       └── Implements: PHP class with company-specific logic
    
    3. Job executor uses Credential based on Company A's CredentialType
       └── Contains: actual server URL, username, password for Company A

Benefits of Three-Tier System
------------------------------

**Template Reusability**
  - CredentialPrototypes serve as reusable templates
  - Standardized field definitions across companies
  - Consistent validation and schema enforcement

**Browsing from a prototype to its types**
  In the web interface, the *Code* column of the Credential Prototypes list
  (``credentialprototypes.php``) is a link. It opens the Credential Types list
  (``credentialtypes.php?prototype=<code>``) narrowed to the types based on that
  prototype and only for the companies you can access. A *Prototype* label above
  the table shows the active filter, and *Show all credential types* clears it.

  In the Credential Types list itself, the *Prototype* column shows the type's
  logo and prototype code and links to that prototype's page
  (``credentialprototype.php?id=<id>``).

  The prototype's own page shows how many credential types use it (counting
  only types of companies you can access) and links to the filtered list.

**Company Isolation**
  - Each company has its own CredentialType instances
  - Company-specific customizations and business logic
  - Secure multi-tenant credential management

**Flexible Implementation**
  - JSON-based templates for easy creation and modification
  - PHP-based instances for complex business logic
  - Clear separation of concerns between definition and implementation

.. _credential-type-schema:

Credential Type Schema
======================

The MultiFlexi Credential Type Schema (`credential-type.json`) defines the structure for credential types used in MultiFlexi. Credential types describe the required fields and metadata for authentication and integration with external systems (e.g., databases, cloud services, APIs).

Schema Location:
----------------

- Canonical URL: https://multiflexi.eu/schema/credential-type.json
- Source file: `php-vitexsoftware-multiflexi-core/schema/credential-type.json`

Schema Overview:
----------------

- **uuid**: Universally unique identifier for the credential type.
- **id**: Unique identifier (string) for the credential type.
- **code**: Requirement name code (e.g., AbraFlexi, SQL, Office365).
- **name**: Human-readable name (localized string or object with language keys).
- **description**: Detailed description (localized string or object).
- **fields**: Array of field definitions, each with:
  - **keyword**: Internal reference name (e.g., DATABASE_PASSWORD)
  - **name**: Field name (localized)
  - **type**: Field type (string, password, number, boolean, secret, select)
  - **description**: Field description (localized)
  - **required**: Boolean, whether the field is required
  - **default**: Default value
  - **options**: Array of options (for select fields)

Field type ``password`` and ``secret``:
----------------------------------------

Fields declared with ``"type": "password"`` or ``"type": "secret"`` are
automatically marked redactable, equivalent to setting an explicit
``"secret": true``. Redactable fields never appear in plaintext in the web
UI, REST API, or CLI output — see :doc:`concepts/credential-management` for
the masking convention and the sole (CLI-only, audit-logged) way to reveal
an actual stored value.

On the credential edit form such a field is rendered as a password input.
Leave it blank to keep the stored value; enter a new value to replace it.

In the credential type editor, every user-defined field has a **Required** and
a **Secret** checkbox. A required field must be filled in before the credential
is usable. A secret field is masked in the UI, API and CLI exactly like a field
of type ``password``. Fields declared by the credential prototype keep the
flags the prototype defines; the editor can only add to them.

Localization Support:
---------------------

Fields like `name` and `description` can be either a string or an object with language keys (e.g., `{ "en": "Name", "cs": "Jméno" }`). This allows credential types to be presented in multiple languages.

Example Credential Type JSON:
-----------------------------

.. code-block:: json

    {
      "uuid": "123e4567-e89b-12d3-a456-426614174000",
      "id": "sql",
      "code": "SQL",
      "name": { "en": "SQL Database", "cs": "SQL Databáze" },
      "description": { "en": "Credentials for SQL DB", "cs": "Přihlašovací údaje pro SQL DB" },
      "fields": [
        {
          "keyword": "DATABASE_PASSWORD",
          "name": { "en": "Password", "cs": "Heslo" },
          "type": "password",
          "description": { "en": "Database password", "cs": "Heslo do databáze" },
          "required": true
        }
      ]
    }

Managing Credential Types with CLI
----------------------------------

Credential types can be managed using the MultiFlexi CLI with various operations including validation, import, export, and management.

**CLI Commands:**

.. code-block:: bash

    # List all credential types
    multiflexi-cli credential-type:list
    
    # Get specific credential type details
    multiflexi-cli credential-type:get --id=1
    multiflexi-cli credential-type:get --uuid="123e4567-e89b-12d3-a456-426614174000"
    
    # Create new credential type instance
    multiflexi-cli credential-type:create --company-id 1 --class AbraFlexi
    
    # Delete credential type
    multiflexi-cli credential-type:delete --id=1
    
    # Validate credential type JSON before import
    multiflexi-cli credential-type:validate-json --file example.credential-type.json
    
    # Import credential type from JSON file
    multiflexi-cli credential-type:import-json --file example.credential-type.json
    multiflexi-cli credential-type:import-json --file example.credential-type.json --format json
    
    # Export credential type to JSON file
    multiflexi-cli credential-type:export-json --id=1 --file exported-credential-type.json
    
    # Update existing credential type
    multiflexi-cli credential-type:update --id=1 --name="Updated Name"

Managing Credential Prototypes with CLI
---------------------------------------

Credential prototypes (templates) are managed separately using specialized commands:

**Credential Prototype CLI Commands:**

.. code-block:: bash

    # List all credential prototypes
    multiflexi-cli crprototype list
    
    # Get specific credential prototype details
    multiflexi-cli crprototype get --id=1
    
    # Create new credential prototype from JSON
    multiflexi-cli crprototype create --file template.json
    
    # Update existing credential prototype
    multiflexi-cli crprototype update --id=1 --file updated.json
    
    # Delete credential prototype
    multiflexi-cli crprototype delete --id=1
    
    # Validate prototype JSON before import
    multiflexi-cli crprototype validate-json --file template.json
    
    # Export prototype to JSON file
    multiflexi-cli crprototype export-json --id=1 --file exported-template.json

Development Workflow Example
----------------------------

Here's a complete example of the credential management workflow:

**Step 1: Create Credential Prototype (Template)**

.. code-block:: bash

    # Create AbraFlexi credential prototype template
    cat > abraflexi-prototype.json << EOF
    {
        "name": "AbraFlexi Connection",
        "description": "Standard AbraFlexi server connection template",
        "fields": [
            {
                "keyword": "SERVER_URL",
                "name": "Server URL",
                "type": "string",
                "description": "AbraFlexi server URL",
                "required": true
            },
            {
                "keyword": "USERNAME", 
                "name": "Username",
                "type": "string",
                "description": "AbraFlexi username",
                "required": true
            },
            {
                "keyword": "PASSWORD",
                "name": "Password", 
                "type": "password",
                "description": "AbraFlexi password",
                "required": true
            },
            {
                "keyword": "COMPANY",
                "name": "Company",
                "type": "string", 
                "description": "AbraFlexi company code",
                "required": true
            }
        ]
    }
    EOF
    
    # Import the prototype
    multiflexi-cli crprototype create --file abraflexi-prototype.json

**Step 2: Create Company-Specific CredentialType**

.. code-block:: bash

    # Create credential type instance for Company ID 1
    multiflexi-cli credential-type:create --company-id 1 --class AbraFlexi
    
    # Verify creation
    multiflexi-cli credential-type:list

**Step 3: Use in Applications**

Once the CredentialType is created, it becomes available for selection in:

- Web interface credential management
- RunTemplate configuration
- Job execution setup
- Application configuration

**Import Features:**

- **Schema Validation**: All JSON files are automatically validated against the MultiFlexi credential type schema before import
- **Duplicate Detection**: The system prevents importing credential types with existing UUIDs
- **Localization Support**: Full support for multi-language names and descriptions
- **Field Definition Import**: Automatically creates field definitions with proper types, validation, and requirements
- **Error Reporting**: Comprehensive error messages for validation failures and import issues
- **Output Formats**: Support for both human-readable text and JSON output formats

**Validation Process:**

Before importing, you can validate your credential type JSON:

.. code-block:: bash

    multiflexi-cli credential-type:validate-json --file new-credential-type.json

This command will check:

- JSON syntax and structure
- Compliance with MultiFlexi credential type schema
- Required field presence and format
- Field type validity and constraints
- UUID format and uniqueness

**Standalone Import Script:**

For direct import operations, you can also use the standalone script:

.. code-block:: bash

    php /path/to/MultiFlexi/lib/json2credential-type.php example.credential-type.json

This script provides:

- Schema validation with detailed error reporting
- WYSIWYG-style output showing what will be imported
- Duplicate detection and prevention
- Comprehensive success and error messages

Database Schema and Relationships
----------------------------------

The three-tier credential system uses the following database tables:

**credential_prototype Table**
  - Stores JSON-based credential templates
  - Contains prototype metadata and field definitions
  - Global scope across all companies

**credential_prototype_field Table**
  - Stores individual field definitions for each prototype
  - Links to credential_prototype via foreign key
  - Contains field validation rules and types

**credential_type Table**
  - Stores company-specific credential type instances
  - References credential_prototype as template
  - Contains PHP class implementation details
  - Company-scoped with UUID support

**credentials Table**
  - Stores actual credential values for use by applications
  - References credential_type for schema and validation
  - Contains encrypted sensitive field values
  - Links to specific companies and applications

**Entity Relationships:**

.. code-block:: text

    credential_prototype (1) ←→ (∞) credential_prototype_field
            ↓ (1)
            ↓
    credential_type (∞) ←→ (1) company
            ↓ (1)
            ↓ 
    credentials (∞) ←→ (1) runtemplate
                   ←→ (1) application

Security Features
------------------

The credential management system implements several security features:

**Encryption at Rest**
  - Sensitive credential fields are encrypted in the database
  - Passwords and API keys are never stored in plain text
  - Encryption keys are managed separately from credential data

**Multi-Tenant Isolation**
  - Credential types are company-scoped
  - Companies cannot access each other's credential instances  
  - Database-level access controls enforce isolation

**Access Control**
  - Role-based permissions for credential management
  - API token authentication for programmatic access
  - Audit logging for all credential operations

**Validation and Sanitization**
  - JSON schema validation for all imports
  - Field type enforcement and sanitization
  - Required field validation before credential usage

.. _credential-availability-checks:

Credential Availability Checks
================================

MultiFlexi performs a live availability check on each credential assigned to a RunTemplate
before starting a job. This is **Phase 2** of the two-phase resolution model (Phase 1 is
the static binding — does a credential of the right type exist and is it assigned?).

How It Works
-------------

Each credential prototype can implement ``checkAvailability(): CredentialCheckResult``.
The base class returns ``Unknown`` (do not block) so all existing credential types are
backward compatible.

When the executor picks up a job, it asks for the availability of every assigned
credential. The answer comes from a shared cache (see :ref:`credential-check-cache`);
the prototype's ``checkAvailability()`` runs only when no fresh result is stored. If any
result is a non-satisfied state, the job is not run:

- ``Available`` — job proceeds.
- ``Unknown`` — no check implemented; job proceeds (backward compatible).
- ``Degraded`` — service reachable but impaired (e.g. mServer busy); job is deferred
  and re-queued after the check's TTL.
- ``Unavailable`` — transient failure (timeout, connection refused); job is deferred
  and re-queued after the check's TTL.
- ``Misconfigured`` — permanent fault (bad token, unreadable certificate, missing
  field); job is blocked without retry. User action required.

All blocked checks are reported to the SQL log, Zabbix (when ``ZABBIX_SERVER`` is
configured), and OpenTelemetry (when ``OTEL_ENABLED`` is set).

Built-in Checks
---------------

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Credential Type
     - What is checked
   * - **mServer**
     - Live connection via ``mServer\Client`` (same library apps use). HTTP 401 →
       Misconfigured; timeout/refused → Unavailable; server busy → Degraded.
   * - **Fio Bank**
     - Token presence + host reachability of ``fioapi.fio.cz`` (no token-scoped call —
       avoids the 30 s rate limit and cursor side effect).
   * - **Raiffeisen Bank**
     - Offline: client ID set, certificate opens with ``CERT_PASS``, not expired
       (expiry within 30 days is reported). Online: one account-list call over mTLS
       with the same library the applications use (``php-vitexsoftware-rbczpremiumapi``).
       HTTP 401/403 → Misconfigured with the bank's reason, e.g.
       ``Certificate is blocked``. API outage or network error → Unavailable.
       An exhausted daily rate budget skips the online call. The certificate's public
       metadata is stored with the result (see :ref:`credential-check-secrets`).
   * - **Czech Data Box (Datovka)**
     - Authenticates via ``getSimpleApi()->getDataBoxInfo()`` (login/password or
       certificate). Auth rejected → Misconfigured; SOAP/network failure →
       Unavailable; wrong ``DATABOX_ID`` → Misconfigured.
   * - **AbraFlexi**
     - Authenticated HEAD to server root; maps HTTP 401/403 → Misconfigured.
   * - **Database Connection**
     - ``new PDO(dsn, user, pass)`` with 5 s timeout; auth errors → Misconfigured.
   * - **Mail (SMTP)**
     - Offline only: ``MAIL_DSN`` must parse and its host must resolve in DNS. No
       connection to the mail server is opened (see the warning below). Use **Test SMTP
       connection** in the credential form for an interactive banner/``EHLO``/``QUIT``
       check.
   * - **VaultWarden**
     - Authentication via ``BitwardenServiceDelegate``; auth failure → Misconfigured.

The Credential Configuration Form
-----------------------------------

The credential configuration form runs a fresh ``checkAvailability()`` only when you click
**Check availability**. The result is shown in the form and also stored in the shared
cache, so the executor and the RunTemplate badges use it until it expires. Opening the form
or the RunTemplate page never contacts the external service.

Implementing a Check in a Custom Prototype
------------------------------------------

Add ``implements \MultiFlexi\checkableCredentialInterface`` to your prototype class and
override ``checkAvailability()``:

.. code-block:: php

    namespace MultiFlexi\CredentialProtoType;

    class MyService extends \MultiFlexi\CredentialProtoType
        implements \MultiFlexi\credentialTypeInterface,
                   \MultiFlexi\checkableCredentialInterface
    {
        #[\Override]
        public function checkAvailability(): \MultiFlexi\CredentialCheckResult
        {
            $token = (string) ($this->configFieldsInternal
                ->getFieldByCode('MY_SERVICE_TOKEN')?->getValue() ?? '');

            if ($token === '') {
                return new \MultiFlexi\CredentialCheckResult(
                    \MultiFlexi\CredentialState::Misconfigured,
                    _('MY_SERVICE_TOKEN is not set'),
                    time(),
                );
            }

            // ... live check ...

            return new \MultiFlexi\CredentialCheckResult(
                \MultiFlexi\CredentialState::Available,
                '',
                time(),
                300,   // cache TTL in seconds
            );
        }
    }

Field values are read from ``$this->configFieldsInternal`` (or ``$this->configFieldsProvided``
for prototypes that copy internal fields there) after the prototype has been loaded via
``load(int $credTypeId)``.

The ``ttl`` value in ``CredentialCheckResult`` controls how long the result stays in the
shared cache. During that time no caller (executor, housekeeper, Zabbix item, web UI)
runs your check again. Return a long ``ttl`` for a healthy result and a short one for a
transient failure.

.. _credential-check-cache:

Shared Cache and Passive Health
-------------------------------

Results are stored per credential in the ``credential_check`` table (added by
``multiflexi-database`` 2.5.10) through ``MultiFlexi\CredentialAvailabilityCache``
(``php-vitexsoftware-multiflexi-core`` 2.13.0):

- **Active probe** (``source = probe``): the prototype's ``checkAvailability()`` result,
  reused by every caller until ``checked_at + ttl``.
- **Passive success** (``source = job``): when a job finishes with exit code ``0``, the
  executor records each of its credentials as ``available`` for 15 minutes. A credential
  that real jobs keep using successfully is therefore never probed at all.
- A failed job does **not** mark its credentials unavailable. A non-zero exit code does
  not say which credential, if any, was at fault.
- The housekeeper's credential health duty checks each credential once per cycle, however
  many RunTemplates share it.

Without the table (database not yet migrated) every caller falls back to a live check,
as in earlier versions.

.. _credential-check-secrets:

Secrets and the web UI
~~~~~~~~~~~~~~~~~~~~~~

Some checks need secret material, for example the Raiffeisen Bank ``.p12``
certificate in ``/var/lib/multiflexi/secrets/``. That file belongs to the
``multiflexi`` user. The web UI runs as ``www-data`` and must not be able to read it.

- The check runs in the executor and in ``multiflexi-housekeeper``. Both run as the
  ``multiflexi`` user.
- The check stores only public metadata with its result: subject, issuer, serial
  number and validity. It stores them as ``cert_*`` keys in ``credential_check.details``.
  The private key and the password are never stored.
- The credential page renders the certificate panel from the stored result. It never
  opens the certificate.
- Certificate files are read only from the directories in ``MULTIFLEXI_SECRETS_DIRS``.
  The default is ``/var/lib/multiflexi/secrets``. Symbolic links are resolved first.
  The credential form lets users enter any path, but the check runs with more
  privileges. For a path outside these directories the check therefore does not reveal
  whether the file exists.
- A process that cannot read the secret gets the ``Unknown`` state. So does a path
  outside the allowed directories. ``Unknown`` is not stored and does not block jobs.
  A missing file inside an allowed directory, or a wrong password, is ``Misconfigured``.
- When the **Check availability** button gets ``Unknown``, the stored result is
  expired. The next background check then verifies the credential again.

Keep the certificate readable by its owner only:

.. code-block:: bash

    sudo chown multiflexi:multiflexi /var/lib/multiflexi/secrets/*.p12
    sudo chmod 600 /var/lib/multiflexi/secrets/*.p12

.. note::

    Raiffeisenbank blocks API certificates automatically every year. The holder unblocks
    them in Internet Banking. A blocked certificate is still a valid X.509 certificate.
    Only the online check detects the block.

For developers: obtain the secret through ``MultiFlexi\Security\SecretSource``
(today ``FileSecretSource``). Build the metadata with
``MultiFlexi\Security\CertificateInfo::fromBlob()`` and pass ``toDetails()`` as the
result's details. Catch ``SecretUnavailableException``: return ``Unknown`` when
``isAccessDenied()`` is true and ``Misconfigured`` otherwise. Other secret backends,
such as an encrypted field or Vaultwarden, can then be added without changing the
check or the UI.

.. warning::

    **Write checks that are polite to the remote service.** A check may run for many
    credentials on many hosts. Follow these rules:

    - Prefer offline validation: required fields, parsable URLs/DSNs, DNS resolution,
      certificate expiry.
    - When you must go online, use the protocol properly. Use the cheapest real request
      the applications themselves make, and complete the exchange.
    - Never open a bare TCP connection and close it without speaking the protocol.
    - Never contact a mail exchanger (MX) on port 25.
    - Treat HTTP ``429`` and ``Retry-After`` as ``unavailable`` with a matching ``ttl``.
      Do not retry immediately.
    - Do not repeat failing logins. Identity providers lock accounts and throttle clients
      after repeated failures.

    In 2026 the Mail check opened a bare connection to the SMTP port of the DSN host
    before every job and on every page render. Pointed at a Microsoft 365 MX, this made
    thousands of empty sessions a day. Microsoft treated them as address harvesting and
    blocked the whole IP range for Outlook.com delivery.

Credential Type page (web UI)
-----------------------------

When you open ``credentialtype.php?prototype=<Name>``, the page first shows an
overview of the selected Credential Prototype: name, description, class, UUID,
version, URL, tags, whether it implements a live availability check, and
tables of the fields it provides and its own settings.

The editor for remapping fields or adding custom fields, together with the
**Test** and **Remove** buttons, is collapsed. Expand
"Field mapping, custom fields, test and removal" to use it. **Apply** stays
visible.

After you create a **new** Credential Type, the UI continues straight to the
new-credential form for that type. If you started from a RunTemplate
configuration ("Create Credential type" in its requirements panel), the
``runtemplate_id`` is carried through both steps: once the first Credential is
saved, it is assigned to that RunTemplate for the requirement and you are
returned to the RunTemplate page.

Return to the originating form
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Every place that offers to create a Credential Type or a Credential passes a
``return`` link, so you always come back to where you started:

* **Activation Wizard** (step 4) returns to ``activation-wizard.php?step=4``.
* **RunTemplate** (requirements panel) returns to ``runtemplate.php?id=<id>``
  with the new Credential already assigned.
* **Credential form** ("new credential type") returns to the same credential
  form with the new Credential Type preselected.
* **Company credentials list** returns to ``companycreds.php?company_id=<id>``.

Both forms show a "Back to the previous form" button while a ``return`` link is
active. The link accepts only a relative ``*.php`` address.

The same mechanism works for the Activation Wizard. In step 4 ("Assign
Credentials") a missing Credential Type or Credential offers a button that
opens the creation form with a ``return`` link back to
``activation-wizard.php?step=4`` and the wizard's ``runtemplate_id``. After you
save, the new Credential is assigned to the RunTemplate and you land on step 4
again with it preselected. The ``return`` value accepts only a relative link to
a local ``*.php`` page. Step 4 cannot be left while any credential required by
the application is still unassigned, so every selected application ends with a
RunTemplate that can run.

See Also:
---------
- :doc:`reference/cli`
- :doc:`development/credential-prototype`
