# Node.js Backend Practices

## Middleware
Middleware runs in sequence and can inspect/modify request and response. Keep authentication, validation, logging and error handling separate and ordered deliberately.

## Validation
Validate at the API boundary: types, required fields, ranges, enums and ownership. Never trust client-supplied tenant/user IDs without authorization checks.

## Connection pooling
Reuse database connections; creating one per request is expensive. Size pools against DB limits and total application replicas, not just one process.

## Caching
Cache-aside: read cache → on miss read DB → populate cache. Invalidate/update cache on writes.
- Pros: lower latency and DB load.
- Cons: stale data, invalidation complexity, memory cost, cache stampedes.
- Use TTLs, jitter, request coalescing and bounded cache size where appropriate.

## Background jobs
- Persist job intent before acknowledging critical work.
- Make handlers idempotent; retries can execute the same job more than once.
- Use exponential backoff with jitter, max attempts, DLQ and reconciliation.
- Track job state and expose operational metrics.

## Configuration and secrets
Validate configuration at startup. Keep secrets outside repository and logs. Fail fast on missing required config.
