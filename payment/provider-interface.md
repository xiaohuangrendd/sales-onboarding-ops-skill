# Payment architecture

This package is payment-ready by contract, not a payment processor. The public Skill does not collect money, store card data, or claim a platform-native payment API. A marketplace or merchant backend must bind a real payment provider before production use.

## Required flow

```text
request -> quote -> order_created -> payment_pending
payment provider confirms -> webhook verified -> paid
paid entitlement -> execute paid operation -> delivery recorded
```

The paid operation MUST NOT run from a browser success page or from an unverified client message. It runs only after a trusted server has verified the provider event or queried the provider and atomically granted the entitlement.

## Provider adapter contract

The private adapter must implement:

- `createOrder(input) -> { orderId, amount, currency, checkoutPayload, expiresAt }`
- `queryOrder(orderId) -> { providerStatus, paidAt, providerTradeId }`
- `verifyWebhook(request) -> { eventId, orderId, status, amount, currency, providerTradeId }`
- `refund(orderId, amount, reason) -> { refundId, status }`

Provider-specific signing, credentials, URLs, and merchant identifiers belong outside this public package.

## Safety requirements

- Use integer minor units for amounts; never use floating-point money arithmetic.
- Bind the order to product version, customer account, amount, currency, and a unique request key.
- Reject amount or currency mismatches.
- Make webhook processing idempotent by provider event ID and order ID.
- Grant an entitlement only once.
- Never log secrets, payment tokens, full webhook bodies, or unnecessary personal data.
- Keep a provider-neutral audit trail containing event ID, order ID, state transition, timestamp, and reason.
