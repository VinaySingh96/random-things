# Transitions and Deferred Values

## `startTransition`
Marks state updates inside its callback as non-urgent:
```jsx
startTransition(() => setSelectedTab(nextTab));
```
Use when an update may trigger expensive rendering but should not block urgent interaction.

## `useTransition`
Returns `isPending` and `startTransition`. Useful for showing pending state while a non-urgent update is prepared.

## `useDeferredValue`
Lets a part of the UI lag behind a rapidly changing value. Example: keep the input responsive while a costly results list renders the deferred query.

## Difference from debounce
- Debounce waits a time interval before running work.
- Deferred rendering prioritizes responsiveness; it does not inherently delay by a fixed duration or reduce HTTP requests.
Use request debouncing/throttling separately if network call volume must be limited.

## Limitations
Transitions do not move rendering to a worker thread. Updates after an `await` may need to be wrapped in another transition depending on the API/version behavior. Keep user-visible urgent state outside the transition.
