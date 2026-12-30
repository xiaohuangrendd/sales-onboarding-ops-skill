# Payment state machine

Allowed transitions:

```text
created -> payment_pending -> paid -> delivery_in_progress -> delivered
payment_pending -> expired
payment_pending -> payment_failed
paid -> refunding -> refunded
created -> cancelled
```

Rules:

1. `created` is internal and contains the product snapshot and exact amount.
2. `payment_pending` is the only state that exposes checkout instructions.
3. `paid` requires verified provider evidence or a trusted provider query.
4. `delivery_in_progress` is entered atomically with a single entitlement claim.
5. `delivered` requires a delivery receipt or durable result reference.
6. Client-supplied `paid`, `success`, or screenshot messages never cause a transition.
7. Unknown webhook events are recorded and acknowledged safely; they do not grant access.
8. Any conflicting amount, currency, order, or product version is rejected and escalated.

A retry may repeat a safe transition, but it must not create a second entitlement or deliver the same paid unit twice.
