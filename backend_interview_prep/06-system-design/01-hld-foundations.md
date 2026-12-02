# High-Level Design Foundations

## Start with requirements
1. Functional requirements: core user journeys and operations.
2. Non-functional: scale, latency, availability, durability, consistency, security, cost.
3. Estimate traffic, storage and bandwidth with explicit assumptions.
4. Define APIs and data model.
5. Draw components and data flow.
6. Identify bottlenecks, failure modes and trade-offs.

## Capacity estimation
Requests/sec = daily requests ÷ 86,400 (then apply peak factor). Storage = records/day × average record size × retention × replication/overhead factor. State assumptions; rough order of magnitude is enough.

## Core components
- Load balancer: distributes traffic and health-checks instances.
- Stateless service: horizontally scalable business logic.
- Database: durable source of truth.
- Cache: accelerates hot reads.
- Queue/stream: decouples asynchronous work.
- Object storage: large blobs/files.
- CDN: caches static/edge content.

## Scaling
Vertical scaling is simple but bounded. Horizontal scaling improves capacity and fault isolation but requires statelessness, coordination and operational maturity.

## Consistency and availability
Strong consistency simplifies reads but may increase latency/coordination. Eventual consistency improves availability/latency for some workflows but clients must tolerate stale reads and reconciliation.

## Partitioning
Shard by a key with even distribution and query locality. Risks: hot partitions, cross-shard transactions, resharding and global queries. Choose key from access patterns.

## Reliability
Design for partial failure: timeouts, retries, idempotency, circuit breakers, health checks, replication, backups, DLQ and recovery runbooks.
