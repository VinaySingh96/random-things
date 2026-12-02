# Common HLD Exercises

For each exercise, cover requirements, APIs, schema, architecture, bottlenecks, failures and trade-offs.

## URL shortener
- API: create short code; redirect by code.
- Store code → long URL, owner, expiry, creation time.
- Read-heavy: cache hot mappings; use unique ID generation and collision handling.
- Discuss expiry, abuse prevention, analytics and redirect latency.

## Notification service
- API accepts notification intent; persist request and enqueue.
- Workers fan out by channel/provider; retries, DLQ and delivery status.
- Idempotency prevents duplicate sends; provider rate limits require throttling.
- Discuss user preferences, templates, scheduling and observability.

## Rate limiter
- Fixed window: simple, boundary bursts.
- Sliding log: accurate, memory-heavy.
- Sliding counter: approximate, efficient.
- Token bucket: allows controlled bursts; leaky bucket smooths output.
- Distributed enforcement needs shared state or carefully partitioned limits.

## Chat system
- Persistent messages, conversation membership, WebSocket connections, delivery/read receipts.
- Partition by conversation; preserve per-conversation order.
- Offline delivery via durable store and push notifications.
- Discuss fan-out-on-write vs fan-out-on-read for large groups.

## File upload
- Client requests pre-signed upload URL; uploads directly to object storage.
- Validate metadata, scan file, persist status and publish processing event.
- Multipart/resumable upload for large files; enforce size/type/quota limits.
