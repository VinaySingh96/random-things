# Memoization and Custom Hooks

## `useMemo`
Caches a calculated value between renders while dependencies are unchanged. Use for measured expensive calculations or stable derived values needed by memoized children. Adds complexity and is not a correctness mechanism.

## `useCallback`
Caches a function identity while dependencies are unchanged. Useful when function identity matters (e.g. memoized child or hook dependency). It does not make the function body execute faster.

## `React.memo`
Can skip a child render when props compare equal (shallow comparison by default). It does not block updates from the child's own state or consumed context. Custom comparisons can be expensive or incorrect.

## Dependency arrays
Include all reactive values referenced by the hook. Missing dependencies create stale closures; unnecessary dependencies can cause extra work. Restructure code rather than suppressing lint rules blindly.

## Custom hooks
Extract reusable stateful behavior, not merely code lines. Names start with `use`. Each call has independent hook state unless it connects to shared external state.

## When not to memoize
Do not wrap every function/value by default. Measure first; memoization has comparison, memory and maintenance costs.
