Raiffeisenbank Webhook
======================

The Raiffeisenbank (RB) Premium API can notify you when the balance of an account changes.
The ``rb-webhook-acceptor`` package receives these notifications, downloads the new
transactions of the account and stores each of them as a change event. The MultiFlexi
event processor (``multiflexi-eventor``) turns the events into jobs. A payment can then be
imported into your accounting system minutes after it arrives, instead of at the next
scheduled run.

.. note::

   **Testing phase.** The integration exists and is being tested against the RB Premium
   API. The ``rb-webhook-acceptor`` packages and the ``php-vitexsoftware-rbczpremiumapi``
   1.7 library it requires are published only in the testing repository
   ``repo.vitexsoftware.com``. They are not yet available in the production repository
   ``repo.multiflexi.eu``. Do not mix packages from the two repositories on one host.
   Commands and configuration described here may still change before the production
   release.

How it works
------------

RB sends a short call to the URL you register in the RB developer portal:

.. code-block:: http

   POST /rb-webhook-acceptor/ HTTP/1.1
   Authorization: <Security token>
   Content-Type: application/json

   {"accountNumber":"1234567890","currencyId":"CZK"}

The call contains no transaction data. The acceptor therefore:

#. Compares the ``Authorization`` header with the Security token of a registered portal
   application. A wrong token gets ``401`` and nothing is stored.
#. Stores a notification and answers ``200`` at once. RB does not repeat a call that was
   answered with ``200``.
#. Downloads the account's transactions through the Premium API. It uses the client
   certificate that can read the account. The download starts at the time of the previous
   download minus an overlap (60 minutes by default).
#. Stores every transaction it has not stored before (identified by ``entryReference``) as
   one row in its ``changes_cache`` table.

Under PHP-FPM, steps 3 and 4 run right after the answer. The ``rb-webhook-fetch.timer``
systemd timer also runs them every minute. The timer retries downloads that failed because of
a rate limit or a bank outage, and it does the work when Apache runs PHP as ``mod_php``.
Several notifications for one account lead to one download.

Installation
------------

Install the acceptor together with one database backend:

.. code-block:: bash

   sudo apt install rb-webhook-acceptor rb-webhook-acceptor-mysql
   # or rb-webhook-acceptor-pgsql, rb-webhook-acceptor-sqlite

The package:

- creates the database with dbconfig-common and runs the migrations,
- writes ``/etc/rb-webhook-acceptor/.env``,
- creates the certificate encryption key ``/etc/rb-webhook-acceptor/acceptor.key``,
- enables the Apache configuration ``rb-webhook-acceptor`` (``Alias /rb-webhook-acceptor``),
- enables ``rb-webhook-fetch.timer``.

RB calls the acceptor from the internet. Publish
``https://<your host>/rb-webhook-acceptor/`` over **HTTPS** with a valid certificate.

.. warning::

   Back up ``/etc/rb-webhook-acceptor/acceptor.key``. The stored client certificates are
   encrypted with it. Without the key they cannot be read, and you have to add them again.

Setup
-----

1. Register the portal application
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A webhook is configured per application in the RB developer portal, which is identified by
its ``X-IBM-Client-Id``. Register the application. The command prints a new Security token
once:

.. code-block:: bash

   sudo rb-webhook-acceptor app:add main 0123456789abcdef0123456789abcdef

Only a hash of the token is stored. If you lose it, create a new one with
``rb-webhook-acceptor app:rotate-token main`` and enter it in the portal.

2. Add the client certificate
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Add the ``.p12`` client certificate that reads the accounts. The command asks for the
certificate password; alternatively set ``RB_CERT_PASS`` in the environment.

.. code-block:: bash

   sudo rb-webhook-acceptor cert:add main /path/to/client.p12 /tmp/client.pem

The output shows the values the portal asks for and writes the public part of the
certificate to ``/tmp/client.pem``:

.. code-block:: text

   Certificate #1 stored for app "main".
   Enter in the developer portal (Webhook → Certificates):
     Certificate Serial Number: 1A2B3C4D  (decimal 439041101)
     Certificate Subject/Note:  C=CZ, O=Example s.r.o., CN=Example

The certificate and its password are stored encrypted in the database.

3. Find the accounts
~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo rb-webhook-acceptor account:sync main
   sudo rb-webhook-acceptor account:list

``account:sync`` asks the Premium API which accounts and currencies the certificates can
read. Each account and currency gets an address such as ``rb://1234567890/CZK``. A
notification for an account that is not known yet is answered with ``200`` and kept. The next
``account:sync`` picks it up.

4. Configure the RB developer portal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the developer portal, open your application and then **Webhook**:

#. Tick **Webhook enabled**.
#. Enter **Your URL**: ``https://<your host>/rb-webhook-acceptor/``.
#. Enter the **Security token** printed by ``app:add``.
#. Click **+ UPLOAD CERTIFICATE (.PEM)** and upload ``/tmp/client.pem``. The certificate
   serial number is filled in. Enter a note and click **+ ADD TO LIST**.
#. Click **SAVE CHANGES**.

RB sends notifications for the accounts reachable through the certificates in the list.

Connecting to MultiFlexi
------------------------

Register the acceptor database as an event source. Use one event source per account when
different accounts should trigger different jobs; ``--server_url`` limits the source to one
account:

.. code-block:: bash

   multiflexi-cli event-source:create --name "RB 1234567890 CZK" --adapter_type rb-webhook \
       --db_connection mysql --db_host localhost --db_port 3306 \
       --db_database rbwebhookacceptor --db_username rbwebhookacceptor --db_password ... \
       --server_url rb://1234567890/CZK

Without ``--server_url`` the source sees the transactions of all accounts in the acceptor.
Take the database credentials from ``/etc/rb-webhook-acceptor/.env``. With the SQLite backend
the user running ``multiflexi-eventor`` needs read and write access to the database file;
prefer MariaDB or PostgreSQL when the event processor runs on another host or as another
user.

Then add a rule that runs a RunTemplate for every new transaction. For example, run the
*Raiffeisenbank transactions for Pohoda* or *Raiffeisenbank Transactions importer for
AbraFlexi* RunTemplate of the account with today's scope:

.. code-block:: bash

   multiflexi-cli event-rule:create --event_source_id 3 --evidence rb-transaction \
       --operation create --runtemplate_id 42 \
       --env_mapping '{"ACCOUNT_NUMBER":"accountNumber"}'

Use ``creditDebitIndication`` in your job, or in a dedicated application, to react only to
incoming (``CRDT``) or outgoing (``DBIT``) payments.

Event fields
~~~~~~~~~~~~

Every transaction is one ``changes_cache`` row:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Value
   * - ``evidence``
     - ``rb-transaction``
   * - ``operation``
     - ``create``
   * - ``externalids``
     - ``rb:<entryReference>``
   * - ``document_uri`` (``EVENT_DOCUMENT_URI``)
     - ``rb://<accountNumber>/<currency>/<entryReference>``
   * - ``accountNumber``, ``currency``
     - the notified account
   * - ``entryReference``
     - unique transaction reference of the bank
   * - ``creditDebitIndication``
     - ``CRDT`` (incoming) or ``DBIT`` (outgoing)
   * - ``transaction``
     - the complete transaction object of the Premium API (``getTransactionList``)

The event processor merges these fields into the event, so ``env_mapping`` can address
nested values with a dot path:

.. code-block:: json

   {
     "ACCOUNT_NUMBER": "accountNumber",
     "PAYMENT_AMOUNT": "transaction.amount.value",
     "PAYMENT_CURRENCY": "transaction.amount.currency",
     "PAYMENT_REFERENCE": "entryReference",
     "PAYMENT_VS": "transaction.entryDetails.transactionDetails.remittanceInformation.creditorReferenceInformation.variable"
   }

Configuration
-------------

``/etc/rb-webhook-acceptor/.env`` (dbconfig-common rewrites the ``DB_*`` lines on upgrade):

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Variable
     - Default
     - Meaning
   * - ``RB_ACCEPTOR_KEY_FILE``
     - ``/etc/rb-webhook-acceptor/acceptor.key``
     - file with the certificate encryption key (``RB_ACCEPTOR_KEY`` sets the key directly)
   * - ``RB_FETCH_OVERLAP_MINUTES``
     - ``60``
     - minutes downloaded again before the previous download, for late bookings
   * - ``RB_INITIAL_LOOKBACK_HOURS``
     - ``24``
     - hours downloaded at the first download of an account (at most 89 days)
   * - ``RB_MAX_ATTEMPTS``
     - ``1000``
     - failed downloads after which a notification is marked ``failed``
   * - ``RB_WEBHOOK_ALLOWED_IPS``
     - empty
     - comma-separated addresses allowed to call the webhook; empty allows any caller with
       the token
   * - ``RB_ACCEPTOR_LOCK``
     - ``/var/lib/rb-webhook-acceptor/fetch.lock``
     - lock file that keeps downloads from running in parallel
   * - ``RBAPI_RATE_LIMIT_JSON_FILE``
     - ``/var/lib/rb-webhook-acceptor/rbczpremiumapi_rates.json``
     - rate-limit store of the Premium API client; point it to the store of your MultiFlexi
       RB jobs on the same host to share the per-certificate budget
   * - ``RB_MOCKING``
     - ``false``
     - use the RB sandbox instead of the production API

Operation
---------

.. code-block:: bash

   rb-webhook-acceptor notification:list   # received calls and their state
   rb-webhook-acceptor cert:list           # certificates, expiry and last error
   rb-webhook-acceptor fetch               # process pending notifications now
   journalctl -u rb-webhook-fetch.service  # timer runs

Notification states:

``pending``
    waiting for a download; a failed download leaves it pending and records ``last_error``
``done``
    the account was downloaded after the notification arrived
``unknown_account``
    the account is not known; run ``account:sync``
``failed``
    the download failed ``RB_MAX_ATTEMPTS`` times

``cert:list`` warns about certificates that expire within 30 days and about certificates the
bank reported as blocked. RB blocks a client certificate once a year until you unblock it in
Internet Banking.

Processed notifications are removed after 30 days. Remembered transaction references are
removed after 120 days.

Security
--------

- Only HTTPS should reach the acceptor; the Security token travels in every call.
- Each portal application has its own token. The token is compared in constant time and only
  its SHA-256 hash is stored.
- Client certificates and their passwords are encrypted in the database. A certificate is
  written to a private temporary file only while the Premium API is called.
- The request body is limited to 4 KiB and must contain only an account number and a
  three-letter currency code.
