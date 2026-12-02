# State Management Choices

## Classify state first
- Local UI state: modal open, selected tab, input value.
- Shared client state: cart, preferences, authenticated user view state.
- Server state: remote data with loading, caching, freshness and invalidation concerns.
- URL state: filters, pagination and shareable navigation state.

## Context + reducer
Good for modest shared state and low/moderate update frequency. Simple built-in solution; can cause broad consumer re-renders if provider values are not structured carefully.

## Redux Toolkit
Provides predictable centralized state, slices, reducers, middleware and DevTools. Useful for complex shared client state and workflows. Adds concepts and boilerplate compared with local state.

## Server-state libraries
TanStack Query manages fetching, caching, retries, invalidation and synchronization of server data. It is not a replacement for all client UI state.

## Normalization
Store entities by ID and relationships by IDs to avoid duplicated nested copies. Update one canonical record and derive views.

## State design principles
Keep state as close as practical to its consumers; derive values rather than storing duplicates; make ownership clear; avoid putting every value in a global store.
