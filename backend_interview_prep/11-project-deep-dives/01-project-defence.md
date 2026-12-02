# Project Deep-Dive Preparation

Prepare one truthful, detailed narrative per major project. Be ready to draw the architecture and explain one difficult production issue.

## Wearables / event ingestion
Be ready to explain:
- External provider lifecycle: account/user linking, token refresh, credential storage and disconnect.
- SSE: long-lived connection behavior, reconnect, heartbeats, buffering and backpressure.
- Event pipeline: validation → normalization → deduplication/idempotency → persistence/analytics.
- Delivery guarantees: what happens on disconnect, duplicate, out-of-order event and process restart?
- Recovery: retry policy, replay/reconciliation window, checkpointing and DLQ.
- BigQuery: schema design, partitioning, clustering, batch size and ingestion latency.
- Scale assumptions: participants × events/user/hour × active hours; peak rate and payload size.
- Trade-offs: one org-level stream vs per-user streams; operational limits and tenant isolation.

## Migration framework
Explain:
- Why migration was slow; source/target schema and correctness constraints.
- Config-driven mapping, batching, parallelism and async queues.
- Idempotent checkpoints and restart behavior.
- How you validated completeness and consistency.
- Measured before/after result and workload assumptions.

## Notification service
Explain:
- Producer → Kafka → consumer → provider (FCM) flow.
- Partition key and ordering requirements.
- Retry, DLQ, provider throttling and token invalidation.
- Duplicate delivery behavior and observability.
- Difference between accepted, queued, sent and delivered.

## Project answer format
Context → problem → constraints → options considered → decision → implementation → measurable result → what you would improve.
