# Messaging and Kafka

## Why a message broker?
Decouples producers and consumers, buffers bursts, enables asynchronous workflows and independent scaling.
Trade-offs: operational complexity, eventual consistency, duplicate delivery and harder debugging.

## Kafka model
- Topic: logical stream.
- Partition: ordered append-only log; ordering is guaranteed within a partition.
- Offset: position within a partition.
- Consumer group: partitions are assigned across group members; one partition is consumed by one member in a group at a time.
- Replication improves availability; leader handles reads/writes for a partition.

## Ordering
Ordering is per partition, not across a whole topic. Use a stable key (e.g. entity ID) when events for that entity must remain ordered. Hot keys can create partition imbalance.

## Delivery semantics
- At-most-once: may lose messages, no duplicates from retry.
- At-least-once: retry until acknowledged; duplicates possible.
- Exactly-once: Kafka transactions/idempotent producer can provide scoped guarantees within Kafka workflows; end-to-end effects in external DBs still need coordination/idempotency.

## Consumer reliability
Commit offset after durable processing. If processing fails, retry with bounded backoff; route poison messages to DLQ with reason and metadata. Reprocessing must be safe.

## Scaling and operations
Partition count controls parallelism ceiling for a consumer group. More partitions add overhead and can affect ordering/key distribution. Monitor lag, throughput, rebalance frequency, under-replicated partitions and processing failures.
