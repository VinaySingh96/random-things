# Core React Hooks

## `useState`
Stores component state. Setter schedules a render. Use functional updates when relying on previous state. Keep state minimal and avoid redundant derived state.

## `useEffect`
Synchronizes a component with an external system: subscriptions, timers, imperative APIs or network interactions.
- Runs after commit; cleanup runs before re-running with changed dependencies and on unmount.
- Dependency array describes reactive values used by the effect.
- Empty array means no reactive dependencies, not a universal guarantee of exactly one setup in development Strict Mode.
- Do not use effects just to calculate derived render data or handle direct user events.

## Race conditions in effects
A slower old request can overwrite a newer result. Abort obsolete requests or use a cleanup guard; also handle loading/error states.

## `useRef`
Stores a mutable value across renders without triggering a render when changed. Common uses: DOM references, timer IDs and imperative handles.
- Do not use refs for data that must appear in rendered UI.

## `useLayoutEffect`
Runs after DOM mutations but before browser paint. Useful for layout measurement that must avoid visible flicker. It can block painting; prefer `useEffect` when possible.

## `useId`
Creates stable IDs for accessibility relationships; do not use it as a list key or data identifier.
