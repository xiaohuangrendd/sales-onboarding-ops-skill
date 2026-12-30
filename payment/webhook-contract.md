# Webhook contract

The private server endpoint should accept the provider's HTTPS notification and return the provider-required acknowledgement only after basic parsing. It must verify the signature before changing order state.

## Processing sequence

1. Parse a bounded request body.
2. Verify timestamp, nonce, signature, and certificate/key according to the selected provider.
3. Check event ID has not already been processed.
4. Load the order by the provider order reference.
5. Match amount, currency, product snapshot, and merchant account.
6. Apply one allowed state transition in a transaction.
7. Create one entitlement if and only if the transition is to `paid`.
8. Record event ID, provider trade ID, transition, and timestamp.
9. Return the provider's success acknowledgement.

## Failure behavior

- Invalid signature: reject; do not acknowledge as success.
- Unknown order: record a redacted diagnostic; do not grant access.
- Duplicate event: return the same safe acknowledgement without repeating side effects.
- Mismatch: hold the order for manual review; do not deliver.
- Temporary database failure: return a retryable failure if the provider supports retries.

Do not put provider credentials, webhook URLs, certificates, or real merchant identifiers in this public package.
