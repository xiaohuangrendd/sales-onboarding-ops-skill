# One-click deployment contract

## Customer experience

```text
install Skill
-> choose DingTalk AI Table
-> authorize the minimum connector scopes
-> enter region, role, task policy, and manager rules
-> preview tables, fields, views, automations, recipients, and side effects
-> confirm deployment
-> create or reuse the schema
-> create task and response automations
-> run a synthetic dry-run
-> show acceptance report
-> enable production mode only after confirmation
```

## Required confirmation screen

Before any write, show:

- workspace or Base target;
- tables to create or reuse;
- fields and views to add;
- automations to create or update;
- message recipients and channels;
- records to create;
- permissions requested;
- rollback manifest;
- expected side effects;
- data retention and audit settings.

The Skill must not create tables, workflows, records, or send messages merely because it was installed. Installation and deployment are separate actions.

## Idempotent deployment

A deployment key is:

```text
<customer_workspace_reference>:<deployment_version>:<schema_key>
```

Before creation:

1. Resolve the target workspace using the authorized connector.
2. Search for a table by the private deployment marker, not only by display name.
3. If found, compare schema version and field signatures.
4. Reuse only when the schema matches.
5. If there is a conflict, stop and show a migration preview.
6. Record every created or reused resource in the deployment manifest.

## Minimum resource creation order

```text
workspace target
-> tables
-> fields
-> views
-> seed policy records
-> automations
-> test record
-> dry-run events
-> acceptance report
```

Do not enable production notifications until the synthetic test proves recipient resolution, deduplication, submission collection, writeback, reminder, and next-node advancement.

## Rollback

The deployment manifest must contain resource references, action type (`created`, `reused`, or `updated`), previous schema version, and rollback action. Rollback must disable newly created automations before removing resources. Never delete customer data automatically; require an explicit confirmation and follow the platform's recovery mechanism.

## Capability boundary

This is a platform adapter and deployment contract. Actual one-click creation requires a loaded, authorized DingTalk AI Table connector that exposes the required create/read/update/automation operations. If the connector is missing or lacks a scope, the Skill must stop at preview mode and provide the exact missing permission instead of claiming deployment succeeded.
