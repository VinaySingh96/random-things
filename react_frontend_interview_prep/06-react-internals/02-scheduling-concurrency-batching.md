# Scheduling, Concurrent Rendering and Batching

## Scheduling
React assigns priority to updates. User input that must feel immediate should remain urgent; expensive view updates can be marked as non-urgent.

## Concurrent rendering
Concurrent rendering allows React to prepare UI work without blocking the main thread for the whole render. React can interrupt and restart render work. It does not mean components run in parallel on multiple JS threads.

## Render purity
Because render work can be restarted or abandoned, render functions must not mutate external state, send requests or perform side effects. Effects/commit-phase logic run only after a tree commits.

## Batching
React groups multiple state updates into fewer renders where supported. React 18 expanded automatic batching to updates from promises, timers and native events when using the modern root API.

## Transitions
Use `startTransition`/`useTransition` to mark non-urgent updates. The urgent state (e.g. typing) can remain responsive while a costly result view updates.

## Common misconceptions
- Concurrent features do not make CPU-heavy synchronous JavaScript run off-thread.
- A render can happen without a DOM mutation.
- `startTransition` does not debounce or cancel network requests by itself.
