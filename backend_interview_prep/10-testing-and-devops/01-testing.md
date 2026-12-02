# Testing

## Test pyramid
- Unit: fast, isolated logic tests.
- Integration: real boundaries such as DB, broker or HTTP client.
- End-to-end: user journey across deployed components; slower and more fragile.
- Keep most tests focused and fast; use E2E for critical flows.

## Test doubles
- Dummy: passed but unused.
- Stub: returns canned data.
- Spy: records calls.
- Mock: verifies expected interactions.
- Fake: lightweight working implementation (e.g. in-memory repository).

## What to test
Happy path, validation, authorization, boundaries, duplicate requests, retries, timeout, dependency failure, concurrency and data consistency.

## Reliable tests
Control time/randomness, isolate data, avoid order dependence, use deterministic fixtures and clean up resources. Do not mock every internal method; test observable behavior.
