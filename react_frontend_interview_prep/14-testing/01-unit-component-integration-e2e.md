# Frontend Testing

## Test pyramid
- Unit: pure utilities and isolated logic.
- Component/integration: component behavior with providers and mocked network boundaries.
- E2E: critical flows in a real browser.
Balance confidence, runtime and maintenance.

## React Testing Library
Test user-visible behavior with roles, labels, text and interaction. Avoid asserting private state or component implementation details.

## `act`
Ensures React updates related to an operation are processed before assertions. Testing Library helpers generally wrap common interactions.

## Test cases
Happy path, loading, empty, validation, authorization, error, retry, race/stale response, duplicate submit and keyboard access.

## Mocking
Mock external boundaries such as network or browser APIs. Avoid mocking every internal function; otherwise tests can pass while behavior is broken.

## Async tests
Wait for observable state instead of sleeping for arbitrary durations. Clean up subscriptions/timers and isolate test data.

## E2E reliability
Use stable selectors, deterministic data, isolated accounts and traces/screenshots. Avoid timing assumptions and shared mutable test environments.
