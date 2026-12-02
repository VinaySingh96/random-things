# List and Network Performance

## List virtualization
Render only visible rows plus a buffer. Reduces DOM nodes and render work. Adds complexity for dynamic heights, focus, accessibility and scroll restoration.

## Pagination vs infinite scroll
- Pagination: explicit navigation, easier position sharing and bounded data.
- Infinite scroll: continuous discovery, but can complicate footer access, restoration and accessibility.
- Cursor pagination is often safer for frequently changing datasets.

## Request deduplication
Share in-flight requests for the same resource. Cache responses with clear freshness/invalidation rules. Avoid duplicate fetches caused by effects or repeated component mounts.

## Waterfalls
Sequential dependent requests increase latency. Fetch independent data in parallel; move orchestration to a backend endpoint when it meaningfully reduces round trips.

## Optimistic UI
Update UI before server confirmation, then reconcile or roll back on failure. Good for low-risk reversible actions; risky when conflicts or irreversible operations are common.

## Loading states
Use skeletons for known layout, spinners for short unknown waits, and explicit empty/error states. Prevent stale responses from replacing current results.
