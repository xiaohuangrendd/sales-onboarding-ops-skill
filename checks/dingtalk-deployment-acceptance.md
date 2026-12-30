# DingTalk deployment acceptance checklist

## Preview

- [ ] The customer selected the intended workspace.
- [ ] The adapter uses private workspace references, not public hard-coded IDs.
- [ ] Tables, fields, views, records, and automations are listed before writing.
- [ ] Recipient roles resolve to exactly one authorized target.
- [ ] The rollback manifest is visible.

## Schema

- [ ] Onboarding Records exists with a stable identity field.
- [ ] Stage Catalog contains task, trigger, due, evidence, reminder, and stop rules.
- [ ] Role Mapping and Role Defaults resolve responsible people.
- [ ] Holiday Calendar supports working-day calculation.
- [ ] Task Events stores push, reminder, submission, writeback, retry, and error evidence.
- [ ] Graduation Archive stores final decision and handoff.
- [ ] Field Dictionary documents private mappings outside the public package.

## Runtime dry-run

- [ ] A synthetic new-hire record can be created.
- [ ] Roles resolve without ambiguous matches.
- [ ] Tasks are generated with stable idempotency keys.
- [ ] One task is pushed to the intended synthetic recipient.
- [ ] A synthetic assignee submission is collected and validated.
- [ ] Completion is written back exactly once.
- [ ] An incomplete task produces one reminder and no duplicate.
- [ ] A blocked or invalid submission enters review rather than advancing.
- [ ] A completed task advances the next node.
- [ ] Day30 report generation has the expected evidence categories.

## Production enablement

- [ ] The customer approved the dry-run report.
- [ ] The customer confirmed message wording and recipients.
- [ ] The customer confirmed retention and deletion rules.
- [ ] Production notifications are enabled only after explicit confirmation.
- [ ] The deployment manifest is stored for support and rollback.
