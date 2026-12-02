# Context, Portals and Ref APIs

## Context
Passes a value through a subtree without manual prop threading.
- Consumers update when the provider value they read changes.
- Split unrelated contexts when update frequency differs.
- Memoize provider objects/functions only when it prevents measured unnecessary work.
- Context is not automatically a replacement for a dedicated store.

## Portals
`createPortal(children, domNode)` renders children into a different DOM location. Useful for dialogs, menus and tooltips that must escape clipping/stacking contexts. React event propagation still follows the React component tree.

## Error boundaries
Class-based boundaries (or framework equivalents) catch rendering errors in descendant trees and show fallback UI. They do not catch every event-handler, arbitrary async callback or server error. Add reset/retry behavior.

## Refs
Refs expose imperative access to DOM or child behavior. Keep the exposed API small. React 19 allows refs as props for function components; `forwardRef` is mainly relevant for older versions/compatibility.
