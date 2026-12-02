# React Testing

## Testing pyramid
- Unit: pure functions and isolated logic.
- Component/integration: interactions across components and providers.
- E2E: critical user flows in a real browser.
Balance speed, confidence and maintenance cost.

## React Testing Library
Test through user-visible behavior: roles, labels, text and interactions. Avoid asserting internal state or implementation details.

## `act`
Ensures React updates related to an interaction are processed before assertions. Testing Library helpers generally wrap common interactions appropriately.

## Mocking
Mock network boundaries or unstable external dependencies, not every internal function. Use realistic response fixtures and test error/empty/loading states.

## Async tests
Wait for observable UI changes; avoid arbitrary sleeps. Ensure tests fail if the expected state never appears.

## E2E
Cover high-value flows such as sign-in, checkout or key workflows. Keep selectors stable (roles/test IDs where needed), isolate test data and capture traces/screenshots on failure.
