# Refs and Imperative APIs

## `useRef`
Stores a mutable value across renders without causing a render when `.current` changes. Use for DOM nodes, timeout IDs, previous values and imperative handles—not for UI state.

## DOM refs
Use refs for focus, scroll, measurement or connecting to non-React widgets. Avoid mutating React-managed DOM structure directly.

## `useImperativeHandle`
Customizes the value exposed through a component ref. Use to expose a small imperative API (e.g. `focus`, `scrollToError`) rather than leaking internal DOM details.

## `forwardRef` and React 19
Before React 19, function components commonly used `forwardRef` to receive and pass a ref. React 19 lets function components receive `ref` as a prop; `forwardRef` is no longer necessary for new React 19 components, though older code and library compatibility still matter.

## `useLayoutEffect`
Runs after DOM mutations but before paint. Use for measurements or imperative layout adjustments that must avoid flicker. It blocks paint, so prefer `useEffect` otherwise.

## `useId`
Generates stable IDs for accessibility relationships. Do not use it for list keys or domain IDs.
