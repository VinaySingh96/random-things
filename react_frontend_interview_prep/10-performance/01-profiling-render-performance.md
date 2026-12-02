# React Performance: Profiling and Rendering

## Measure first
Use React DevTools Profiler, browser Performance panel, network panel and real-user monitoring. Identify whether the bottleneck is scripting, React render, DOM/layout/paint, network, image loading or bundle parsing.

## React render performance
- Keep state near the component that owns it.
- Split unrelated update paths.
- Avoid creating huge derived data every render.
- Use stable keys.
- Avoid unnecessary context subscriptions.
- Memoize only when measurement indicates a benefit.

## `React.memo`
Shallowly compares props by default. New object/function references can defeat it. A custom comparator must account for every prop affecting behavior; returning true incorrectly can show stale UI.

## Long tasks
Long synchronous JS blocks input and paint. Break up work or move CPU-heavy processing to Web Workers. React concurrent rendering cannot interrupt a single long synchronous function executed by application code.

## Profiling workflow
1. Reproduce with realistic data and device.
2. Record a profile.
3. Find long commits/components and browser tasks.
4. Form one hypothesis.
5. Make one change.
6. Re-measure under same conditions.
