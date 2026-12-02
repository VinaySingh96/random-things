# React Performance

## Measure first
Use React DevTools Profiler and browser Performance panel. Identify whether cost is JS execution, React render, DOM/layout/paint, network or large assets.

## Common causes
Unnecessary state high in tree, unstable props, expensive calculations, large lists, repeated requests, oversized bundles and layout thrashing.

## Reduce rendering cost
- Keep state local.
- Split components by update frequency.
- Use memoization only where profiling justifies it.
- Avoid recreating large derived structures unnecessarily.
- Virtualize long lists.

## Code splitting
Use dynamic imports and route/component-level splitting. Smaller initial bundle can improve startup, but too many tiny chunks add request and coordination overhead.

## Images and assets
Use appropriately sized responsive images, modern formats, lazy loading below the fold and explicit dimensions to reduce layout shift.

## Core Web Vitals
- LCP: loading performance of main content.
- INP: responsiveness to interactions.
- CLS: unexpected layout shifts.
Measure real-user data as well as lab tests.

## Debounce vs useDeferredValue
Debounce delays invoking work until activity pauses. `useDeferredValue` lets React render a lower-priority version of a value; it is not a fixed-delay debounce and does not reduce network calls by itself.
