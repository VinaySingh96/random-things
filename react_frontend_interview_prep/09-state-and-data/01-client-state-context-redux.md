# Client State: Local State, Context and Redux Toolkit

## Choose state by ownership
- Local UI state: open modal, selected tab, field text.
- Shared client state: cart, preferences, client workflow state.
- Server state: remote data with freshness, caching and invalidation.
- URL state: filters, pagination and shareable navigation state.

## Context + reducer
Good for modest shared state and state transitions. Built in and easy to reason about. Split contexts by update frequency; broad provider updates can rerender many consumers.

## Redux Toolkit
Provides slices, reducers, middleware, selectors and DevTools. It uses Immer so reducer code can use mutation-like syntax while producing immutable updates.
- Pros: predictable centralized state, traceability, middleware and mature tooling.
- Cons: additional concepts and operational structure; unnecessary for simple local state.

## Selectors
Derive values from normalized state. Memoize expensive selectors when needed. Avoid selecting a huge root object if components only need one field.

## State normalization
Store entities by ID with separate relationship IDs to avoid duplicate nested copies and simplify targeted updates.
