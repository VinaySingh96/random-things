# Redis and Distributed Reliability

## Redis use cases
Cache, rate limiting, ephemeral state, counters, leaderboards, distributed coordination and lightweight queues. Do not treat cache as the source of truth unless explicitly designed for durability.

## Data structures
- String: values/counters.
- Hash: object fields.
- List: ordered queue-like operations.
- Set: unique membership.
- Sorted set: ranking by score.
- Stream: append-only event log with consumer groups.

## Persistence
- RDB: point-in-time snapshots; faster recovery, possible loss since snapshot.
- AOF: records write operations; better durability options, larger/rewrite overhead.
- Persistence configuration is a durability/latency trade-off.

## Cache invalidation
Write-through updates cache with DB write; write-behind delays DB persistence; cache-aside loads on miss.
Invalidation is difficult under concurrent writes. Use TTL, versioning, write ordering and explicit invalidation based on correctness needs.

## Cache stampede
Many requests simultaneously recompute an expired key. Mitigate with request coalescing, locks with safe leases, TTL jitter, stale-while-revalidate and prewarming.

## Distributed locks
Use unique ownership tokens and lease expiry; release only if token matches. A lock lease can expire while work continues, so fencing tokens are needed for stronger protection against stale lock holders.

## Resilience patterns
Timeouts, bounded retries with exponential backoff + jitter, circuit breakers, bulkheads, idempotency keys, DLQs and reconciliation. Retries without limits can amplify outages.
