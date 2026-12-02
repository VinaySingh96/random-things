# Memoization, Custom Hooks and External Stores

## `useMemo`
Caches a computed value while dependencies remain equal. Useful for measured expensive calculations or stable values passed to memoized children. It is an optimization, not a correctness guarantee.

## `useCallback`
Caches function identity. Useful when referential identity affects a memoized child or a Hook dependency. It does not make the function body execute faster.

## `React.memo`
Can skip a child render when props compare equal (shallow comparison by default). It does not prevent updates from the child's state or consumed context. Custom comparisons can cost more than rendering and must compare all relevant behavior.

## Custom Hooks
Extract reusable stateful behavior. Each call has independent Hook state unless it subscribes to shared external state. A custom Hook shares logic, not automatically the same state instance.

## `useSyncExternalStore`
Subscribes React to an external store with a subscribe function and snapshot getter. Helps integrate stores safely with concurrent rendering. The snapshot must be stable when the store has not changed; SSR needs a server snapshot strategy.

## Dependency arrays
Include all reactive values referenced. Fix dependency problems by restructuring code, stabilizing genuine external identities or moving non-reactive logic—not by suppressing lint warnings blindly.
