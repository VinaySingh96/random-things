# `useEffect`: Lifecycle, Dependencies and Cleanup

## Purpose
`useEffect` synchronizes React with an external system: subscriptions, timers, browser APIs, sockets or imperative widgets. It is not the default tool for deriving values or responding to a particular click.

## Lifecycle
After commit, React runs setup. When dependencies change, it runs the previous cleanup then new setup. Cleanup also runs when the component unmounts. Development Strict Mode may run an extra setup/cleanup cycle.

## Dependency array
Dependencies are reactive values read inside the effect. Include all relevant values. Missing dependencies create stale closures; unstable object/function dependencies can cause repeated synchronization.

## Empty vs omitted dependencies
- No second argument: effect re-synchronizes after every commit.
- `[]`: no reactive dependencies; setup after mount and cleanup on unmount (with development Strict Mode checks).
- `[a, b]`: re-synchronize when dependencies change using `Object.is` comparisons.

## Race conditions
A slow request for an old search term can return after a newer request. Abort the previous request with `AbortController`, or ignore stale results in cleanup. Handle errors and loading state.

## Avoid unnecessary effects
- Calculate derived values directly during render.
- Handle user actions in event handlers.
- Use an effect only for synchronization with something outside React.
- Avoid effect chains where one state update triggers another effect unnecessarily.
