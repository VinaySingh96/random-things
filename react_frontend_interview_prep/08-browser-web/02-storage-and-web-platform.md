# Browser Storage and Web Platform

## Cookies
Automatically sent according to domain/path/SameSite/secure rules. Can be HttpOnly to prevent JS access. Useful for session identifiers; protect cookie-authenticated state-changing requests against CSRF.

## localStorage vs sessionStorage
- localStorage persists across browser sessions for an origin.
- sessionStorage is scoped to a tab/page session.
- Both are synchronous and accessible to JS; do not store sensitive tokens if XSS exposure is a concern.

## IndexedDB
Asynchronous browser database for larger structured data and offline use. More capable than Web Storage, but has a more complex API and lifecycle.

## Service workers
Run separately from a page and can intercept requests, enable offline caching and support push. Require HTTPS (localhost exception), have lifecycle/update complexity and can serve stale assets if caching is poorly designed.

## WebSocket vs SSE vs polling
- Polling: simple but repeated requests and latency.
- SSE: server-to-client event stream over HTTP; one-way, reconnect support.
- WebSocket: bidirectional persistent connection; more protocol/state management.
Choose from directionality, latency, infrastructure and scale requirements.
