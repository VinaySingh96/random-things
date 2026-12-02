# DOM, Events, Networking and Storage

## DOM and React
DOM is the browser's document object model. React manages DOM changes during commit; direct structural mutation of React-owned nodes can desynchronize the DOM and React's model.

## CORS
CORS is a browser-enforced cross-origin access policy based on server response headers. It is not authentication or a server-side firewall. Some requests trigger an OPTIONS preflight.

## Cookies
Cookies are sent automatically according to domain, path, expiry, Secure and SameSite rules. HttpOnly prevents JavaScript access. Cookie-authenticated state-changing requests need CSRF protection.

## localStorage and sessionStorage
Synchronous string key-value storage accessible to JavaScript. `localStorage` persists; `sessionStorage` is scoped to a tab session. XSS can read both, so avoid storing sensitive credentials there.

## IndexedDB
Asynchronous browser database for structured data and offline workloads. More capable than Web Storage, but more complex.

## Service workers
Can intercept requests, cache assets and enable offline experiences/push. Require secure contexts (localhost exception) and have lifecycle/cache invalidation complexity.

## WebSocket vs SSE vs polling
- Polling: simplest, but repeated requests and detection latency.
- SSE: one-way server-to-client stream over HTTP; suitable for event updates.
- WebSocket: bidirectional persistent connection; requires connection lifecycle, heartbeat and backpressure handling.
