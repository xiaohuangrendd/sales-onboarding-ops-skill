# 30-Day Sales New-Hire Skill Productization

## Recommended commercial model

Use **subscription pricing with a bounded free trial** for the 30-day onboarding product. It contains recurring value: guided tasks, updates, reminders, manager checkpoints, and audit evidence. A buyout would expose the complete public package and make updates harder to monetize.

The customer should receive a short trial that demonstrates the first outcome, not a vague preview:

- trial scope: synthetic demo or one real new-hire plan through the first checkpoint;
- paid scope: full 30-day plan, role mapping, daily task prompts, completion capture, reminders, weekly reviews, and final readiness report;
- clear stop point: the next paid action is shown before the trial is consumed.

If the marketplace only permits a one-time purchase for this first launch, sell a fixed `30_day_plan` package with an explicit version and a small price. Do not promise continuous updates under a buyout.

## Product promise

For a sales manager or enablement owner:

> Turn one new sales hire's start date and role context into a complete 30-day execution plan, with daily actions, owners, evidence, reminders, and a final readiness review.

The product page must show:

- who it is for;
- required inputs;
- the exact output;
- what happens during the trial;
- what is paid;
- examples of the delivered plan;
- what the Skill does not do;
- refund and support rules.

## 30-day delivery design

### Days 1-3: launch readiness

- confirm identity, role, region, manager, and start date;
- generate access and introduction checklist;
- create the first three tasks;
- collect acknowledgement evidence.

### Days 4-7: context and product foundation

- deliver role-specific context;
- define product, customer, and policy learning tasks;
- capture learning evidence;
- run the first manager checkpoint.

### Days 8-14: guided practice

- assign shadowing or practice tasks;
- require evidence rather than a simple completion tick;
- send one reminder only when the task remains incomplete;
- escalate to the configured role after the agreed threshold.

### Days 15-21: applied work

- assign controlled customer-facing practice;
- collect manager or mentor feedback;
- identify blockers and route them to the correct owner;
- produce a mid-point health summary.

### Days 22-28: readiness gate

- validate the required evidence set;
- separate missing evidence from failed evidence;
- require a named reviewer decision;
- prevent graduation when mandatory evidence is missing.

### Days 29-30: review and handoff

- generate the final readiness report;
- list completed, overdue, blocked, and unverified items;
- record manager decision and next-step owner;
- preserve an audit reference.

## Input guard

Ask only for the minimum required fields:

- new-hire display name;
- stable customer-owned record reference;
- job family or sales role;
- region or business context;
- start date;
- manager role reference;
- optional mentor/support references;
- existing policy or task catalog, if available.

Reject or pause when identity is ambiguous, the start date is invalid, mandatory role resolution fails, or the customer asks for a write without authorization.

## Payment and delivery experience

Use this sequence:

```text
landing page
-> synthetic preview
-> trial result
-> clear paid boundary
-> checkout
-> trusted payment confirmation
-> entitlement claim
-> guided onboarding setup
-> first useful output
-> progress checkpoints
-> final report
```

Never ask the buyer to configure a connector before showing the product value. First show a synthetic preview; then request the minimum private configuration after payment or after an explicit trial consent.

## Anti-stall rules

- Save a draft before every long generation step.
- Make each day independently resumable.
- Store a request key for every paid run.
- If a connector is unavailable, return a clear setup task rather than a blank report.
- If payment succeeds but delivery fails, keep the entitlement and offer retry; never ask the buyer to pay again for the same order.
- If payment status is unknown, do not deliver paid output and do not create a second order automatically.
- Show progress states: `received`, `validating`, `generating`, `waiting_for_customer`, `delivered`, `needs_attention`.
- Keep a compact delivery receipt with product version, order reference, input completeness, output reference, and retry status.

## First-order conversion funnel

### Awareness

Post a concrete before/after example: “from start date to a 30-day sales plan in one conversation.” Avoid generic claims such as “AI-powered onboarding.”

### Trial

Offer the first checkpoint as a free sample. The user should see:

- the first three tasks;
- the owner for each task;
- completion evidence;
- a sample reminder;
- the final report outline.

Do not expose the full reusable operating method if the chosen subscription mode protects the Skill remotely.

### Purchase

Use one low-friction product and one call to action. The buyer should know price, trial boundary, delivery format, and required inputs before opening payment.

### Activation

After payment, collect the minimum setup fields in one form or one guided turn. Confirm the first output immediately and show the next checkpoint.

### Referral

After the buyer receives the first useful plan, ask for a short result-based testimonial and provide a shareable preview. Do not request a referral before value is delivered.

## First-buyer outreach plan

Prioritize people who already feel the problem:

1. sales managers with a new hire starting soon;
2. sales enablement or HR operations practitioners;
3. founders of small B2B sales teams;
4. consultants who repeatedly build onboarding plans.

Send a short message with one concrete artifact, one trial instruction, and one price. Do not broadcast the entire Skill package. Use a small set of relevant communities and direct conversations, respecting each community's promotion rules.

## Success metrics

Track the funnel without collecting unnecessary personal data:

- listing view to trial start;
- trial start to first output;
- first output to checkout;
- checkout started to paid;
- paid to first successful delivery;
- delivery retry rate;
- refund rate;
- day-7 active use;
- testimonial or referral rate.

The first release is healthy only when a real buyer can complete: discover -> trial -> pay -> activate -> receive first output, without manual creator intervention.
