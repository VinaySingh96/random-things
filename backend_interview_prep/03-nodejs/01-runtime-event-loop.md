# Node.js Runtime and Event Loop

## Node's execution model
- JavaScript runs on an event-loop thread by default; I/O is delegated to the OS or libuv facilities.
- This enables high concurrency for I/O-bound workloads without one JS thread per request.
- CPU-heavy synchronous work blocks the event loop and delays unrelated requests.

## Event loop (conceptual)
Phases include timers, pending callbacks, poll, check and close callbacks. Promise microtasks and `process.nextTick` have their own priority behavior. Avoid relying on simplistic universal ordering rules; know the runtime/version context.

## Async patterns
- Promises represent eventual completion; `async/await` is syntax over promises.
- Use `Promise.all` for independent tasks that must all succeed; it rejects when one rejects.
- Use `Promise.allSettled` when every outcome matters.
- Use bounded concurrency for large batches; unbounded fan-out can overload dependencies.

## Error handling
- Handle rejected promises at async boundaries.
- Express async handlers should pass errors to centralized middleware (behavior depends on Express version).
- Distinguish operational errors (timeouts, unavailable dependency) from programmer errors.

## Worker threads vs cluster
- Worker threads: parallel CPU work inside one process, with message passing/shared memory options.
- Cluster: multiple Node processes that can use multiple CPU cores; each has separate memory.
- Horizontal replicas behind a load balancer are often simpler operationally.
- Neither removes the need for shared external state (sessions, queues, cache).

## Streams and backpressure
- Streams process data incrementally, reducing memory use for large payloads.
- Backpressure prevents a fast producer from overwhelming a slow consumer.
- Respect `write()` return value and `drain`; use `pipeline()` to propagate errors and cleanup.

## Graceful shutdown
Stop accepting new work → drain in-flight requests → stop consumers/schedulers → close DB/cache connections → exit before orchestrator deadline.
