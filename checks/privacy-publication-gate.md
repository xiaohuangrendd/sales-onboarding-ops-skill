# Privacy publication gate

Run this gate before publishing the public Skill.

## Forbidden in a public package

- [ ] Real company names
- [ ] Real employee names
- [ ] Email addresses or phone numbers
- [ ] User, department, tenant, workspace, table, view, record, or workflow IDs
- [ ] Access tokens, secrets, cookies, or private connector configuration
- [ ] Private document URLs or internal workspace links
- [ ] Proprietary message text
- [ ] Customer-specific field IDs or formulas
- [ ] Customer-specific policy thresholds or escalation rules
- [ ] Screenshots containing private data
- [ ] Internal incident records that can identify a customer or employee

## Required in the public package

- [ ] Synthetic examples only
- [ ] Placeholder-based enterprise adapter
- [ ] Vendor-neutral terminology
- [ ] Explicit authorization and confirmation rules
- [ ] Read-only and dry-run defaults
- [ ] Clear data ownership and privacy limitations
- [ ] Separate private adapter instructions
- [ ] No claim of official affiliation with any platform

If any forbidden item is found, stop publication, remove it, and rerun the gate.
