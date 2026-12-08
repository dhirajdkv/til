# Idempotency keys

Send the same `Idempotency-Key` header on a retried POST and Stripe returns the first result instead of doing the work twice. Keys live for 24 hours.
