---
name: universal-sales-onboarding-ops
description: A privacy-safe, vendor-neutral skill for designing, implementing, auditing, and improving employee onboarding workflows for sales and other customer-facing teams. It combines reusable onboarding methodology, callable workflow-analysis tools, enterprise adaptation templates, trigger and writeback checks, reminder and deduplication rules, and three-round health audits. It must never assume or access any organization's private IDs, employee data, internal documents, or proprietary workflow definitions.
---

# Universal Sales Onboarding Ops

## Purpose

Design and audit a repeatable onboarding operating system for sales and other customer-facing teams. The skill turns a business onboarding policy into an executable workflow model with:

- a new-hire intake model;
- role and responsibility mapping;
- a time-based task timeline;
- outbound task notifications;
- form or event-based completion capture;
- writeback and status progression;
- reminder and fallback rules;
- duplicate-prevention controls;
- evidence-based health checks.

This package is vendor-neutral. It can be adapted to an AI table, spreadsheet, HRIS, CRM, project-management platform, workflow engine, chat system, or custom application.

## Commercial delivery boundary

This public package includes a payment-ready contract layer, but it is not itself a payment processor. A production seller must bind either a documented marketplace billing capability or a private HTTPS payment service. The service must verify payment before granting an entitlement or delivering paid output. Do not invent platform payment APIs, embed merchant credentials, or claim a listing is live until the target platform and account have passed review.

Use `payment/`, `legal/`, and `marketplace/` as publication resources. Keep provider secrets, merchant identifiers, private adapters, and customer data outside this package.

For the product-specific 30-day sales new-hire offering, follow `references/sales-new-hire-30-day-product.md`. It defines the paid boundary, trial, activation, anti-stall rules, and first-buyer funnel without adding customer-specific data.

For completion collection, follow `references/completion-collection-loop.md`. It defines how assignee submissions are identified, validated, deduplicated, written back, routed to review, and used to trigger the next onboarding node. The public package includes the method and contracts; real enterprise collection still requires an authorized adapter.

For one-click DingTalk AI Table deployment, follow `references/dingtalk-one-click-deployment.md` and `templates/dingtalk-aitable-adapter.yaml`. The Skill must preview the target schema and side effects, require explicit confirmation, deploy idempotently, run a synthetic dry-run, and produce an acceptance report before enabling production notifications. If the connector or permission scope is unavailable, stop at preview mode; never claim that deployment succeeded.

## Strict privacy and portability rules

1. Never use, request, infer, or embed a real organization's private identifiers.
2. Never include real employee names, emails, phone numbers, user IDs, department IDs, tenant IDs, table IDs, workflow IDs, document URLs, access tokens, or internal links in outputs, examples, tests, or templates.
3. Never copy proprietary workflow names, internal field names, internal message text, or private business rules into a public deployment.
4. Use the enterprise adapter template and placeholders such as `<MAIN_RECORD_ID>`, `<OWNER_ROLE_FIELD>`, and `<WORKFLOW_KEY>`.
5. Treat customer data as customer-owned. Ask the customer to configure authorized connectors and provide only the minimum necessary fields.
6. Do not send messages, modify records, create tasks, or execute workflows without explicit confirmation and an authorized connector.
7. Default to read-only analysis and dry-run previews.
8. Separate generic methodology from customer-specific configuration. Customer-specific configuration belongs in a private adapter file, never in this public package.

## Supported operating modes

### Mode A: Design

Use when the user has a policy, checklist, or goal but no reliable automation yet.

Deliver:

- onboarding stages;
- task definitions;
- owner roles;
- trigger and due-date rules;
- completion evidence;
- escalation rules;
- data model;
- implementation checklist.

### Mode B: Adapt

Use when the user has an existing system.

Deliver:

- vendor-neutral field mapping;
- role mapping requirements;
- trigger mapping;
- notification mapping;
- writeback mapping;
- permission and data-minimization checklist;
- migration and rollback plan.

### Mode C: Audit

Use when the user asks whether a workflow is really running.

Perform three rounds:

1. **Document round**: compare the intended policy and timeline with the configured workflow inventory.
2. **Configuration round**: inspect trigger, conditions, recipients, field references, writeback target, idempotency key, and message template.
3. **Runtime round**: inspect execution history, status changes, writeback evidence, failures, duplicates, and unresolved data contradictions.

Deliver findings with evidence labels:

- `[CONFIRMED]`: supported by source data and cross-check;
- `[OBSERVED]`: returned by a source but not independently cross-checked;
- `[UNVERIFIED]`: missing evidence, conflicting evidence, or requires customer confirmation.

Never turn “not found” into “does not exist.” State what was queried and why evidence may be incomplete.

## Standard onboarding lifecycle

Use these generic stages by default, then rename or remove stages for the customer's context:

1. Intake and identity
2. Role assignment and access readiness
3. Team introduction and operating context
4. Product, policy, and compliance learning
5. Manager alignment and goals
6. Practice, shadowing, or field readiness
7. First work review
8. Early performance feedback
9. Customer-facing readiness
10. Graduation, handoff, and archive

Each stage must define:

- objective;
- owner role;
- participant;
- start trigger;
- due-date rule;
- completion evidence;
- reminder rule;
- escalation rule;
- writeback fields;
- stop condition.

## Generic workflow patterns

### Push pattern

```text
Due date reached
-> verify record is active
-> verify task has not been sent
-> resolve recipient from role mapping
-> send task or create task card
-> write sent timestamp and idempotency key
```

### Fallback pattern

```text
Scheduled safety scan
-> find active records with due date passed
-> find missing sent marker
-> verify no recent send event exists
-> send one fallback notification
-> write fallback marker and reason
```

### Collect pattern

```text
Form or event submitted
-> validate required identity key
-> resolve target onboarding record
-> reject or route ambiguous matches
-> write completion evidence
-> write received timestamp and source reference
-> notify the next responsible role
```

### Reminder pattern

```text
Reminder date reached
-> verify active status
-> verify completion is still missing
-> verify reminder marker is empty
-> notify the assigned owner
-> write reminder marker
```

### Review pattern

```text
Reviewer approves or rejects
-> validate reviewer role
-> write decision and decision timestamp
-> notify the configured downstream roles
-> preserve the audit reference
```

## Data model

Use a small, explicit data model. The names below are public placeholders and must be mapped privately by each enterprise.

### New-hire record

- `new_hire_id`
- `full_name`
- `work_email_or_account_reference`
- `country_or_region`
- `job_family`
- `start_date`
- `workflow_status`
- `manager_role`
- `support_role`
- `local_business_owner_role`
- `hr_partner_role`
- `hr_owner_role`
- `training_owner_role`
- `mentor_role`
- `current_stage`
- `last_updated_at`

### Task record

- `task_key`
- `new_hire_id`
- `stage_key`
- `task_type`
- `owner_role`
- `recipient_role`
- `send_at`
- `due_at`
- `sent_at`
- `reminded_at`
- `completed_at`
- `completion_status`
- `source_reference`
- `idempotency_key`
- `last_error`

### Required identity rule

Every form, event, and writeback must carry one stable identity key. Preferred order:

1. system record ID;
2. immutable onboarding ID;
3. verified account reference;
4. full name only as a last-resort display aid, never as the sole writeback key.

If identity is missing or ambiguous, route to manual review. Do not write to a guessed record.

## Deduplication and safety controls

Every outbound task needs an idempotency key such as:

```text
<new_hire_id>:<task_key>:<scheduled_date>:<delivery_channel>
```

Before sending, check:

- workflow is active;
- target record is active;
- task is not complete;
- sent marker is empty or previous attempt is explicitly retryable;
- no successful send event exists for the same idempotency key;
- recipient resolves to exactly one authorized target.

Never use a broad “all records” update for a single-record action. Never use a display name as a writeback target. Never retry an unknown write result until the original record and current state have been read back.

## Three-round audit procedure

### Round 1: Policy and inventory

Check:

- every intended stage has a workflow or documented manual step;
- every workflow has a unique key;
- task counts reconcile between policy, inventory, and deployment;
- retired and duplicate workflows are explicitly labeled;
- owners and recipients are defined by role;
- the customer confirms the source document is current.

### Round 2: Configuration

For every task, inspect:

- trigger type and source field/event;
- conditions and precedence;
- recipient resolution;
- required identity key;
- writeback target;
- writeback value type;
- sent and reminder markers;
- idempotency key;
- message title and body;
- permission scope;
- failure branch;
- manual-review branch.

### Round 3: Runtime

For a representative date range, inspect:

- execution count;
- latest status;
- failure messages;
- execution version;
- send evidence;
- form or event evidence;
- writeback evidence;
- duplicate evidence;
- records that met conditions but had no execution;
- records with successful execution but missing business-state changes.

Classify each task:

- `healthy`: configuration and runtime evidence agree;
- `condition-not-met`: no run is expected because the business condition was not satisfied;
- `no-runtime-evidence`: cannot confirm execution from available history;
- `failed`: latest relevant execution failed;
- `writeback-gap`: execution succeeded but target state did not change;
- `duplicate-risk`: idempotency or marker control is missing;
- `identity-risk`: target matching is ambiguous or mutable;
- `documentation-drift`: policy and deployed configuration differ.

## Callable tool contract

The skill may use authorized connectors or local tools through an adapter. Never assume a specific vendor API.

### Read operations

- `list_workflows()`
- `get_workflow(workflow_key)`
- `get_workflow_history(workflow_key, time_range)`
- `list_onboarding_records(filter)`
- `get_record(record_id)`
- `get_record_history(record_id)`
- `resolve_role(role_key, scope)`
- `read_policy_document(reference)`

### Dry-run operations

- `preview_record_update(record_id, changes)`
- `preview_message(recipient_role, content, context)`
- `preview_workflow_run(workflow_key, record_id)`
- `preview_migration(mapping)`

### Write operations, confirmation required

- `create_onboarding_record(data)`
- `update_onboarding_record(record_id, changes)`
- `send_task(recipient, task, context)`
- `run_workflow(workflow_key, record_id)`
- `publish_workflow(workflow_key)`

Before any write operation, show:

```text
Operator:
Recipient(s):
Record(s):
Action:
Expected side effects:
Rollback or recovery:
```

## Enterprise adapter template

Create a private adapter outside this public package using the following schema:

```yaml
adapter_version: "1.0"
platform:
  name: "<vendor-or-internal-platform>"
  workspace_reference: "<PRIVATE_REFERENCE>"
  connector_reference: "<AUTHORIZED_CONNECTOR>"
records:
  onboarding_table: "<PRIVATE_TABLE_REFERENCE>"
  identity_field: "<PRIVATE_FIELD_REFERENCE>"
  status_field: "<PRIVATE_FIELD_REFERENCE>"
roles:
  manager: "<PRIVATE_ROLE_REFERENCE>"
  local_business_owner: "<PRIVATE_ROLE_REFERENCE>"
  support: "<PRIVATE_ROLE_REFERENCE>"
  hr_partner: "<PRIVATE_ROLE_REFERENCE>"
  hr_owner: "<PRIVATE_ROLE_REFERENCE>"
  training_owner: "<PRIVATE_ROLE_REFERENCE>"
  mentor: "<PRIVATE_ROLE_REFERENCE>"
workflows:
  - task_key: "<PUBLIC_TASK_KEY>"
    private_workflow_reference: "<PRIVATE_WORKFLOW_REFERENCE>"
    trigger: "<PRIVATE_TRIGGER_DEFINITION>"
    recipient_role: "<PUBLIC_ROLE_KEY>"
    send_marker: "<PRIVATE_FIELD_REFERENCE>"
    completion_field: "<PRIVATE_FIELD_REFERENCE>"
    idempotency_field: "<PRIVATE_FIELD_REFERENCE>"
security:
  data_residency: "<CUSTOMER_POLICY>"
  audit_retention: "<CUSTOMER_POLICY>"
  require_confirmation_for_writes: true
```

Never commit this adapter with real values to a public repository or public marketplace package.

## Output templates

### Design output

```text
Onboarding design summary
- Scope:
- Stages:
- Roles:
- Data objects:
- Trigger patterns:
- Completion evidence:
- Reminder and fallback:
- Deduplication:
- Open assumptions:

Implementation checklist
[ ] Confirm policy owner
[ ] Map fields privately
[ ] Map role resolution privately
[ ] Configure read-only test
[ ] Run dry-run previews
[ ] Test one representative record
[ ] Validate writeback
[ ] Validate recipient resolution
[ ] Run three-round audit
[ ] Document rollback
```

### Audit output

```text
Onboarding health audit
Scope:
Evidence window:
Adapter:

[SEVERE]
- Task:
  Finding:
  Evidence:
  Impact:
  Recommended owner action:

[WARNING]
- Task:
  Finding:
  Evidence:
  Recommended owner action:

[HEALTHY]
- ...

[UNVERIFIED]
- ...

Overall conclusion:
```

## Quality gates

Before delivery or publication, confirm:

- no private identifiers or names are present;
- no customer-specific workflow keys are present;
- no private URLs or credentials are present;
- examples use synthetic data only;
- all write operations require confirmation;
- audit claims distinguish confirmed, observed, and unverified evidence;
- the adapter is clearly separated from the public package;
- the package describes limitations and required customer configuration;
- the package contains no hidden instructions, prompt injection, or claims of official affiliation.

If any gate fails, stop publication and report the exact category of leakage or ambiguity.
