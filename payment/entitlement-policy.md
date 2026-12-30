# Entitlement policy

An entitlement is the server-side proof that a customer may use a paid product unit.

## Grant

Grant only when:

- the order is bound to the authenticated customer;
- the provider evidence is verified;
- amount and currency match the order snapshot;
- the order has not already granted an entitlement;
- the product version is still deliverable;
- the request is not blocked by fraud, refund, or account policy.

## Consume

For an on-demand product, consume the entitlement atomically before delivery, or reserve it with a lease that can safely recover after a worker crash. For a subscription, check validity and usage quota on every paid operation.

## Reversal

A refund, chargeback, or confirmed payment reversal suspends or revokes unused entitlement according to the published refund policy. Already-delivered digital results require a separate customer-support decision; the public Skill must not silently erase customer data.

## Trial

A trial must have a server-side quota and a clear conversion boundary. Trial output must be labeled as trial output. Never treat an unpaid or expired trial as paid entitlement.
