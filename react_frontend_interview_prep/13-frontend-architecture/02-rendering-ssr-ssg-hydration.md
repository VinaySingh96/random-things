# CSR, SSR, SSG, Streaming and Hydration

## Client-Side Rendering (CSR)
Server returns a minimal shell and JavaScript builds the page in the browser.
- Pros: rich client interactions, straightforward client navigation.
- Cons: JS download/execution delays content; SEO/initial content depends on setup.

## Server-Side Rendering (SSR)
Server renders HTML for each request; client hydrates it to attach interactivity.
- Pros: faster meaningful initial HTML in many cases, request-specific rendering.
- Cons: server cost, caching complexity, hydration constraints and environment differences.

## Static Site Generation (SSG)
HTML is generated at build time.
- Pros: fast CDN delivery and low per-request compute.
- Cons: content freshness requires rebuild/revalidation strategy.

## Incremental/static regeneration
Framework-specific mechanisms regenerate static output after a time or event. Exact semantics differ by framework.

## Hydration
React attaches behavior to server-rendered HTML. Initial client output must match server HTML closely; mismatch can cause warnings and recovery work.

## Hydration mismatch causes
Time/random values, browser-only APIs, locale/timezone differences, invalid HTML nesting, data changing between server and client, and non-deterministic rendering.

## Streaming SSR
HTML can be sent in chunks as Suspense boundaries become ready in compatible renderers/frameworks. Improves progressive delivery but requires thought about fallback boundaries and error handling.

## Server Components vs SSR
SSR describes rendering HTML on the server then hydrating. Server Components describe components rendered on the server whose implementation is not sent to the browser. They are related but not the same feature.
