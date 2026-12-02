# Server State, Fetching and Caching

## Server state differs from UI state
Remote data has loading/error states, freshness, retries, caching, invalidation, synchronization and possible concurrent updates. A server-state library handles these concerns more systematically than hand-written effects.

## TanStack Query concepts
- Query key identifies cached data.
- Query function fetches data.
- `staleTime` controls freshness classification.
- `gcTime` controls how long inactive cache data is retained.
- Invalidation marks matching queries stale and can trigger refetch.
- Mutations represent server-side changes.

## Cache invalidation
A mutation may update cached data directly or invalidate affected queries. Prefer targeted invalidation; broad invalidation can trigger unnecessary traffic.

## Request deduplication
Concurrent requests for the same query key can be shared by the data library. Ensure keys contain all variables affecting the result, including tenant/user filters where relevant.

## Race and cancellation
Cancel/ignore obsolete queries where supported. Correctly scope cache keys so one user's or tenant's data is not shown to another.

## Optimistic updates
Update the cache immediately, preserve prior data for rollback, perform the mutation, then reconcile or invalidate. Account for concurrent updates and out-of-order responses.

## Trade-offs
Caching improves responsiveness and reduces load, but stale data, invalidation bugs, memory growth and cross-user leakage are risks.
