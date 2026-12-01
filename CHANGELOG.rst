===================================
infra.support\_assist Release Notes
===================================

.. contents:: Topics

v2.1.1
======

Bugfixes
--------

- rh_case - Fixed GraphQL case creation failure by updating the invalid cluster ID field to `OpenshiftClusterID__c`
- rh_case - Fixed REST v3 JSON response handling in 3-post_validation.yml

v2.1.0
======

Minor Changes
-------------

- sos_report - Add ``sos_report_tmp_dir`` (default ``/var/tmp``) to control the sos ``--tmp-dir`` destination on target hosts. Disk-space pre-flight, find, fetch, and cleanup now use the same path across standard, ocp_ssh, ocp_debug, and SSH fallback modes. OCP container runs pass ``--tmp-dir=/host{{ sos_report_tmp_dir }}``. The value is validated as an absolute path with no trailing slash.

Bugfixes
--------

- sos_report - Fix the ``ocp_debug`` cleanup step deleting nothing on the node. The remote path already carries the ``/host`` prefix from the discovery step, so prefixing it again produced ``/host/host/...`` and the ``rm`` matched no file. Reports are now removed from the node when ``sos_report_cleanup`` is enabled.
- sos_report - Remove the ``.sha256`` checksum file alongside the archive during ``ocp_debug`` cleanup. Only ``.md5`` was listed, which sos 4.x no longer writes, so the checksum was left behind on the node. Both suffixes are now passed to ``rm -f``.

v2.0.0
======

Major Changes
-------------

- rh_case - Add ``0b-salesforce-lookup.yml`` task file for GraphQL-based Salesforce ID resolution (product, contact, record type) used by the GraphQL fallback path.
- rh_case - Migrate to CRM API v3 as the only code path. Case creation uses ``POST /v3/cases`` (REST primary) with GraphQL ``CreateNewCase`` as fallback when REST returns 4xx/5xx. Comments use ``POST /v3/cases/{n}/comments`` with GraphQL fallback.
- rh_case - Replace the legacy ``curl`` multipart attachment upload with a v3 presigned URL flow - initiate via ``POST /v3/cases/attachments/upload``, PUT the file to the presigned S3 URL, then poll for ``COMPLETED`` status.

Minor Changes
-------------

- rh_case - Add ``rh_case_attachment_poll_retries`` (default 30) and ``rh_case_attachment_poll_delay`` (default 10s) variables for configurable attachment status polling.
- sos_report - Add 13 new CLI parameter variables mapping to ``sos report`` flags - ``--clean``, ``--case-id``, ``--low-priority``, ``--since``, ``--only-plugins``, ``--skip-plugins``, ``--log-size``, ``--journal-size``, ``--threads``, ``-z``, ``--keywords``, ``--domains``, ``--usernames``.
- sos_report - Add SSH fallback for ``ocp_debug`` mode when ``oc debug`` fails on a node, with bastion/ProxyJump support.
- sos_report - Add ``sos_report_mode`` validation assert that fails fast on unrecognised values instead of silently running nothing.
- sos_report - Add auto-discovery of cluster nodes via ``oc get nodes`` with optional label selector filtering (``sos_report_ocp_node_selector``).
- sos_report - Add new ``sos_report_ocp.yml`` playbook for OCP node collection via ``oc debug``.
- sos_report - Add per-node disk space pre-flight check before SOS collection.
- sos_report - Add per-node summary report template with collection details.
- sos_report - Add sos version pre-flight check requiring >= 4.0.
- sos_report - Add three collection modes for OCP/RHCOS nodes - ``ocp_ssh`` (SSH via support-tools container) and ``ocp_debug`` (oc debug node from localhost) in addition to the existing ``standard`` mode for RHEL hosts.
- sos_report - Enable ``--low-priority`` by default (``sos_report_low_priority`` now defaults to ``true``) to reduce I/O and CPU impact on target hosts during collection. Override with ``-e sos_report_low_priority=false`` to restore previous behavior.
- sos_report - Restructure tasks into subdirectories by mode (``standard/``, ``ocp_ssh/``, ``ocp_debug/``, ``common/``).
- sos_report - Wire ``sos_report_case_id`` to fall back to the shared ``case_id`` pipeline variable so callers do not need to pass both.

Breaking Changes / Porting Guide
--------------------------------

- ocp_must_gather - Change ``commentType`` from ``markdown`` to ``plaintext`` in the case update payload to match the v3 API.
- rh_case - Convert Jinja2 comment templates from markdown to plaintext. The v3 API no longer renders markdown in case comments.
- rh_case - Remove all v1 API code paths and the ``rh_case_crm_api_version`` variable. The Red Hat CRM platform decommissions v1 endpoints on 2026-09-21 (https://access.redhat.com/articles/7146730). The role now uses v3 exclusively.
- sos_report - Rename playbook ``sos_report.yml`` to ``sos_report_rhel.yml``. A backward-compatible alias at ``playbooks/sos_report.yml`` is provided for this release, but will be removed in a future version. Migration path - RHEL hosts use ``infra.support_assist.sos_report_rhel``; OCP nodes use ``infra.support_assist.sos_report_ocp``.

v1.2.0
======

Minor Changes
-------------

- rh_token_refresh - Prefer ``redhat_offline_token`` when providing the Red Hat offline token. Resolution order is ``redhat_offline_token``, then ``offline_token``, then the ``REDHAT_OFFLINE_TOKEN`` environment variable.

Deprecated Features
-------------------

- The ``offline_token`` extra-var is deprecated in favor of ``redhat_offline_token``. ``offline_token`` remains supported as a fallback for backward compatibility.

Bugfixes
--------

- rh_token_refresh - Read and timestamp the token cache on the target host (``slurp`` / ``command``) instead of controller-side ``lookup('file')`` / ``lookup('pipe')``, which failed when the role ran against a remote host or from an execution environment.

v1.1.3
======

Bugfixes
--------

- README - Updated support wording to reflect Ansible Validated Content status.

v1.1.2
======

Bugfixes
--------

- ocp_must_gather - Removed unused variable `case_id`.

v1.1.1
======

Minor Changes
-------------

- Added ``bindep.txt`` declaring ``curl`` and ``openshift-clients`` (``oc``) for Automation Hub certification / EE builds
- CI runs extra sanity matrix entry ``sanity-py3.12-2.16``; Molecule uses Python 3.12
- Fixed some ansible-lint warnings
- Fixed some ansible-test warnings
- README adds a **Support** section for entitled Red Hat customers (Automation Hub **Create issue**)
- README fixes broken URLs (AAP 2.6 Hub CLI procedure on docs.redhat.com, Ansible Forum search for ``infra-support-assist``)
- README role/docs/template links now use absolute GitHub URLs for Automation Hub rendering
- Raised ``requires_ansible`` to ``>=2.16.0`` in ``meta/runtime.yml`` (AAP / Python alignment)

v1.1.0
======

Minor Changes
-------------

- README installation section documents Ansible Galaxy and Automation Hub (UI and CLI) for published releases, with Git on ``devel`` as an optional source for latest development commits.

v1.0.1
======

Major Changes
-------------

- Added the `aap_api_gather` role to gather diagnostic output from AAP component APIs (Controller, Hub, Gateway, EDA).
- Added the `ocp_must_gather` role to log into an OpenShift cluster, run `oc adm must-gather`, and archive the result.
- Added the `rh_case` role (unified) to create cases, add comments, and/or upload files to the Red Hat Support Case Portal.
- Added the `rh_token_refresh` role to handle Red Hat token refresh logic.
- Added the `sos_report` role to gather SOS reports from managed hosts.
- Created the `sos_report.yml` playbook to gather and upload SOS reports to Red Hat Support Case Portal.
- Implement the OCP Support Autopilot Pipeline for end-to-end automated diagnostic submission, handling token refresh, case creation, collection, and upload.
- Introduce unified role `rh_case` for programmatic Red Hat Support Case creation and updates, combining functionality from `rh_case_create` and `rh_case_update` roles.

Minor Changes
-------------

- 'ocp_must_gather': Implemented **Acronym-based Component Selection** (e.g., AAP, ODF) for Must-Gather image lookup, simplifying user input.
- 'ocp_must_gather': Implemented **Disconnected/Air-Gapped** environment support via `ocp_must_gather_disconnected_mode` and `ocp_must_gather_disconnected_registry`.
- 'ocp_must_gather': Implemented **Disk Space** and **Cluster-Admin Privilege** safety assertions for pre-flight validation.
- 'rh_case': Added logic for **Generalized Case Creation** payload (conditionally includes OpenShift fields).
- 'rh_case': Implemented **Structured JSON Logging (`to_nice_json`)** in handlers for clean AAP output.
- 'rh_case': Introduced custom Jinja templates for initial case comment and final summary.
- 'rh_case': Unified case management with automatic mode detection (create, update, or hybrid).
- 'rh_token_refresh': Refactored for highly reliable token retrieval using semantic sorting.
- Added `# noqa: var-naming[no-role-prefix]` to some tasks to enforce variable naming conventions.
- Declared ``ansible.controller`` and ``ansible.platform`` in ``galaxy.yml`` dependencies for ``aap_api_token`` token modules.
- Renamed role variables to include the role name as a prefix to avoid precedence conflicts.
- Standardize internal variable naming to use two underscores instead of one.

Bugfixes
--------

- Corrected ``aap_api_token`` role metadata description text.
- Corrected variable precedence issues that led to 'undefined variable' errors in handlers when mixing role defaults and dynamic facts.
- Resolved ambiguous role resolution by enforcing the FQCN where necessary (or clarifying search path).
- Set ``galaxy.yml`` ``documentation`` to the collection README (there is no top-level ``docs/`` directory on GitHub).
- ocp_must_gather - Added more robust error handling and messaging for authentication failures in `2-login.yml`.
- ocp_must_gather - Fixed disk space validation variable mismatch (`__df_result`).
- ocp_must_gather - Fixed undefined variable `must_gather_result` in async generation task by aligning with `__must_gather_result`.
- ocp_must_gather - Fixed undefined variable `must_gather_result` in the async generation task by aligning it with `__must_gather_result`.
- ocp_must_gather - Fixed undefined variable `oc_whoami` and enhanced `cluster-admin` validation logic to support `kube:admin` users.
- ocp_must_gather - Resolved authentication validation logic to correctly support `kube:admin` users.
