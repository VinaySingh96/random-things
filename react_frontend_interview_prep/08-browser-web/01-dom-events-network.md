# Browser, DOM and Events

## DOM
The DOM is the browser's object representation of the document. React updates it during commit; direct manual mutation of React-owned nodes can conflict with React.

## Event propagation
- Capture: ancestor toward target.
- Target: event target.
- Bubble: target toward ancestors.
`stopPropagation` stops propagation; `preventDefault` prevents a cancelable default action. They are not interchangeable.

## Event delegation
Attach one handler to a common ancestor and inspect the event target. Useful for many dynamic children; ensure target matching and accessibility behavior are correct.

## Browser rendering
A simplified path: JS/style changes → style calculation → layout → paint → compositing. Layout-affecting changes can be expensive; batch reads/writes and avoid forced synchronous layout.

## Fetch and CORS
CORS is a browser-enforced cross-origin access policy based on server response headers; it is not authentication. Preflight OPTIONS requests are used for certain non-simple requests.

## HTTP caching
Cache-Control, ETag and Last-Modified influence caching and revalidation. Correct cache headers improve speed but must not expose personalized data to shared caches.
