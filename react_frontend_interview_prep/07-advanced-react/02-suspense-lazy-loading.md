# Suspense and Lazy Loading

## `React.lazy`
Defers loading a component module until it is rendered:
```jsx
const Settings = lazy(() => import("./Settings"));
```
Wrap the lazy subtree in `<Suspense fallback={...}>`.

## Suspense
A boundary displays fallback UI while a supported child suspends. Nested boundaries let independent parts reveal separately. Choose fallback placement to preserve useful surrounding UI.

## What Suspense does not do automatically
A plain `fetch()` inside `useEffect` does not automatically suspend. Data suspension depends on a Suspense-compatible framework/library or a supported resource/promise pattern. Do not assume every async operation is detected.

## Error handling
Suspense handles waiting, not failed requests by itself. Pair with an Error Boundary or framework error handling to display and recover from failures.

## Streaming SSR
On supported server-rendering setups, Suspense boundaries can allow parts of HTML to stream as they become ready. Exact behavior depends on renderer/framework.

## Trade-offs
- Pros: declarative loading states, code splitting, coordinated reveal, streaming integration.
- Cons: boundary design, waterfalls if resources are requested sequentially, fallback flicker and framework-specific data integration.
