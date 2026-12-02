# Closures, Functions and Memory

## Closure
A closure is a function together with access to its lexical environment.
```js
function createCounter() {
  let count = 0;
  return () => ++count;
}
const next = createCounter();
next(); // 1
next(); // 2
```
Uses: encapsulation, callbacks, factories, memoization and event handlers.

## Common stale-closure issue
A callback may capture values from the render/scope in which it was created. In React, an effect or timer can keep using an old state value if dependencies and update strategy are wrong. Use correct dependencies, functional state updates, or a ref for mutable non-rendering data.

## Memory lifecycle
- Allocation: objects, closures, arrays and buffers consume memory.
- Reachability: garbage collectors generally reclaim objects no longer reachable from roots.
- Leak: memory remains reachable unintentionally (e.g. listener, timer, cache, subscription or detached DOM node).

## Cleanup
Remove event listeners, cancel timers, abort obsolete requests, unsubscribe from streams and bound cache sizes. Garbage collection does not automatically remove an object that is still referenced.

## Debounce and throttle
- Debounce: wait until activity pauses; useful for search.
- Throttle: cap invocation frequency; useful for scroll/resize.
Consider leading/trailing behavior and cancellation/unmount cleanup.
