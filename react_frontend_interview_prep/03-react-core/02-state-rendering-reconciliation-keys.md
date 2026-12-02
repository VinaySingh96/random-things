# State, Rendering, Reconciliation and Keys

## What triggers a render?
- A component's state update.
- A parent renders and the child is not skipped.
- A consumed context value changes.
- An external-store subscription notifies React.

A render does not imply every DOM node changes. React computes a new description, compares it and commits necessary host changes.

## Render vs commit
Render calculates the next UI and should be pure. Commit applies mutations and runs relevant commit-phase work. Concurrent rendering may be restarted or abandoned before commit.

## State update model
A state setter schedules an update; it does not mutate the variable in the currently running render. Functional updates are safest when deriving from previous state:
```js
setCount(current => current + 1);
```
React may batch updates. Treat state objects/arrays immutably.

## Reconciliation
React matches old and new elements using type, position and keys. Same identity can preserve state; a different type or key can replace a subtree and reset its state.

## Keys
Keys identify sibling elements across renders. Use stable data IDs. Array indexes are risky when items can be inserted, removed or reordered. Random keys force remounts and lose local state.

## State preservation and reset
State belongs to a component's identity at a position in the rendered tree. Change a key when a deliberate state reset is required (e.g. switching between distinct editor records).

## Strict Mode
Development-only checks can re-render components and replay effect setup/cleanup to expose impurities and missing cleanup. Do not write effects that only work if they run exactly once.
