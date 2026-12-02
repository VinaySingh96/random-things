# Asynchronous JavaScript and Event Loop

## Call stack and event loop
Synchronous JS executes on the call stack. Browser APIs / runtime facilities handle asynchronous work; callbacks are scheduled for later execution. The event loop runs queued work when the stack is clear.

## Tasks and microtasks
- Tasks include timers and many event callbacks.
- Microtasks include Promise reactions and `queueMicrotask`.
- Microtasks are generally drained before the next task; exact scheduling details depend on host/runtime.
- `setTimeout(fn, 0)` means eligible after a minimum delay, not immediate execution.

## Promises
States: pending → fulfilled or rejected. A promise settles once.
- `.then()` returns a new promise; returned values are adopted, thrown errors reject it.
- Handle errors at meaningful boundaries.
- Avoid floating promises that are neither awaited nor returned.

## `async/await`
`async` functions always return promises. `await` pauses that async function, not the whole JS thread.
- Sequential awaits are appropriate for dependent operations.
- Use `Promise.all` for independent operations that should fail together.
- Use `Promise.allSettled` to collect all outcomes.
- Limit concurrency for large batches.

## Debouncing vs throttling
- Debounce: run after activity stops for a delay; useful for search input.
- Throttle: run at most once per interval; useful for scroll/resize work.
- Both need cleanup/cancellation where lifecycle matters.

## AbortController
Pass an `AbortSignal` to supported APIs such as `fetch`. Abort obsolete requests when input changes or a component unmounts. Aborting client-side does not guarantee the server did no work.
