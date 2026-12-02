# React Frontend Interview Handbook

A deeper, folder-wise reference for React and frontend SDE interviews. It is designed as a revision repository: concise explanations, implementation notes, trade-offs, examples, and interview questions. It is not intended to replace the official docs or hands-on practice.

## Recommended order
1. JavaScript and TypeScript fundamentals.
2. React core: component model, state, rendering, reconciliation and keys.
3. Hooks: state, effects, refs, memoization and custom hooks.
4. Component patterns: HOC, render props, compound components, controlled/uncontrolled components and composition.
5. React internals: Fiber, scheduling, batching and concurrent rendering.
6. Advanced React: context, portals, error boundaries, Suspense, transitions and React 19 APIs.
7. State management and data fetching.
8. Performance, browser internals, HTML/CSS and accessibility.
9. Frontend architecture, SSR/hydration, testing, security and build tooling.
10. Project deep-dives and interview drills.

## Folder guide
| Folder | Coverage |
|---|---|
| `00-frontend-foundations` | Web platform, request lifecycle, rendering pipeline |
| `01-javascript` | Scope, closures, prototypes, async, modules, memory |
| `02-typescript` | Type system, generics, narrowing, React types |
| `03-react-core` | JSX, components, props/state, forms, events, reconciliation |
| `04-react-hooks` | Hook rules, effects, refs, memoization, external stores |
| `05-component-patterns` | HOC, render props, compound components, composition |
| `06-react-internals` | Fiber, scheduling, concurrent rendering, batching |
| `07-advanced-react` | Context, portals, boundaries, Suspense, transitions |
| `08-react-19` | Actions, new hooks, compiler, Server Components, 19.3 APIs |
| `09-state-and-data` | Context/Redux, server state, caching and data fetching |
| `10-performance` | Profiling, rendering, lists, bundles, Web Vitals |
| `11-browser-platform` | DOM, events, storage, workers, networking |
| `12-html-css-accessibility` | Semantics, CSS layout, accessibility and responsive UI |
| `13-frontend-architecture` | Routing, forms, API layer, SSR/SSG/CSR, hydration |
| `14-testing` | Unit, component, integration and browser tests |
| `15-security` | XSS, CSRF, CSP, auth and dependency safety |
| `16-build-and-delivery` | Vite, bundling, caching, CI/CD and deployments |
| `17-react-native-optional` | Related React Native concepts (optional for web interviews) |
| `18-project-deep-dives` | Project defence prompts and system-level trade-offs |
| `19-interview-drills` | Rapid revision, coding prompts and coverage checklist |

## How to revise each topic
- Explain the concept in your own words without reading.
- Draw the flow or lifecycle.
- Write a minimal code example.
- State when to use it and when not to use it.
- Explain the failure mode and the trade-off.
- Relate it to a real feature you worked on.

## Interview answer structure
**Definition → problem solved → how it works → example → trade-offs → edge cases → alternatives.**

## Version note
This pack uses modern function-component React concepts and includes a separate React 19/19.3 guide. Some APIs require a compatible React version, renderer, or framework. Always confirm the version used by the interviewer's codebase. See `08-react-19/05-version-and-migration-notes.md`.

## Official references
- React Learn: https://react.dev/learn
- React API reference: https://react.dev/reference/react
- React version history: https://react.dev/versions
- React blog/release notes: https://react.dev/blog
- MDN Web Docs: https://developer.mozilla.org/
