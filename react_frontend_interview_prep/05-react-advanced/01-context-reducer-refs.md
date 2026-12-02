# Context, Reducer and Advanced React APIs

## Context
Shares a value through a subtree without passing props at every level.
- Consumers re-render when the provider value they read changes.
- Split unrelated contexts and stabilize provider values when profiling shows unnecessary updates.
- Context is not automatically a full state-management solution; high-frequency global updates may need another approach.

## `useReducer`
Useful when state transitions are complex or action-driven. Reducer must be pure; return the next state rather than mutate it. Can make transitions easier to test.

## Portals
Render children into a DOM node outside the parent DOM hierarchy. Useful for dialogs and tooltips. React event propagation follows the React tree, not simply DOM ancestry.

## Error boundaries
Catch rendering/lifecycle errors in descendant trees and show fallback UI. They do not catch every async callback, event-handler or server-side error. Provide reset/retry behavior where appropriate.

## Suspense
Allows a subtree to show fallback UI while a supported child suspends (e.g. lazy-loaded component or compatible data source). Suspense support depends on the data-fetching integration; it does not automatically detect arbitrary fetch calls in effects.

## `lazy`
Defers loading a component module until rendered; typically used with Suspense. Helps split bundles but adds a loading state and chunk failure considerations.
