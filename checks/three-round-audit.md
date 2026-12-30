# Three-round audit checklist

## Round 1: Policy and inventory

- [ ] The current policy source is identified and dated.
- [ ] Every intended stage is represented in the inventory.
- [ ] Each task has a unique public task key.
- [ ] Retired, duplicate, and alias entries are labeled.
- [ ] Owners and recipients are expressed as roles.
- [ ] Counts reconcile across policy, inventory, and deployment.

## Round 2: Configuration

- [ ] Trigger type and source are correct.
- [ ] Conditions use the intended fields and operators.
- [ ] Recipient resolution returns exactly one authorized target per role.
- [ ] Stable identity is required for every writeback.
- [ ] Sent, reminder, and completion markers are distinct.
- [ ] Writeback target is record-scoped, never broad by default.
- [ ] Value types match destination fields.
- [ ] Idempotency key and duplicate check exist.
- [ ] Failure and manual-review branches exist.
- [ ] Message title, body, and links match the policy.

## Round 3: Runtime

- [ ] Execution history is available for the audit window.
- [ ] Latest relevant execution status is checked.
- [ ] A send or task-creation event is cross-checked.
- [ ] A form or event submission is cross-checked.
- [ ] Writeback evidence is cross-checked.
- [ ] Successful execution with missing business state is investigated.
- [ ] Duplicate delivery is checked by idempotency key.
- [ ] No-run cases are classified as condition-not-met or no-runtime-evidence.
- [ ] Data contradictions are listed separately.
- [ ] Unverified claims are not presented as facts.
