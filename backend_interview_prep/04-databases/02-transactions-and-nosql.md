# Transactions and NoSQL

## ACID
Atomicity (all or nothing), Consistency (invariants preserved), Isolation (concurrent transactions controlled), Durability (committed data survives failures).

## Concurrency anomalies
- Dirty read: read uncommitted data.
- Non-repeatable read: same row changes between reads.
- Phantom: repeated predicate query sees inserted/deleted matching rows.
- Lost update: concurrent writes overwrite one another without coordination.

## MVCC
Multi-Version Concurrency Control keeps multiple row versions so readers can often avoid blocking writers. It improves concurrency but creates version cleanup/storage overhead and does not eliminate all conflicts.

## SQL vs document database
- Relational: strong schemas, joins, constraints and transactional workflows.
- Document: flexible aggregate-shaped data and natural nested objects; denormalized duplication and cross-document consistency can be harder.
- Choose from access patterns, consistency needs, relationships and operational expertise—not trend.

## MongoDB indexes
Single-field, compound, multikey, text, geospatial and TTL indexes. Compound field order matters. Use `explain()` and monitor index usage.

## MongoDB embedding vs referencing
- Embed when data is bounded, read together and belongs to one aggregate.
- Reference when relationships are large, shared, independently updated or unbounded.
- Avoid unbounded arrays in a single document.
