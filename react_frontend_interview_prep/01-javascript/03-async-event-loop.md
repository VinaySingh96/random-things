# Asynchronous JavaScript and Event Loop

## Runtime model
JavaScript executes synchronous work on a call stack. Browser/runtime facilities handle timers, network I/O and other asynchronous operations. The event loop schedules callbacks when execution can continue.

## Tasks and microtasks
- Tasks include timers and many user events.
- Microtasks include Promise reactions and `queueMicrotask`.
- Microtasks are generally drained before the next task.
- `setTimeout(fn, 0)` is not immediate; it schedules a task after a minimum delay.
Do not memorize output ordering without understanding the host runtime and API involved.

## Promise behavior
A Promise is pending, fulfilled or rejected. It settles once. `.then()` returns another Promise; returned values are adopted and thrown errors reject the chain.

## Async/await
An `async` function returns a Promise. `await` pauses that function, not the whole JS thread.
- Sequential awaits for dependent operations.
- `Promise.all` for independent operations that all must succeed.
- `Promise.allSettled` when every outcome matters.
- `Promise.race` for first settlement; `Promise.any` for first fulfillment.
Use bounded concurrency when processing large collections.

## Cancellation
`AbortController` can signal cancellation to `fetch` and other APIs that support `AbortSignal`. Client cancellation does not prove the server did no work.

## Common mistakes
Floating Promises, unhandled rejections, unbounded `Promise.all`, swallowing errors, and retries without timeout/backoff.
