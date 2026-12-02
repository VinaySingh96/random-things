# Web Workers and Service Workers

## Web Worker
Runs JavaScript on a background thread separate from the main UI thread. Communicates through messages and structured cloning (or transferable objects/shared memory where appropriate).

Use for CPU-heavy parsing, calculations and image processing. It cannot directly manipulate the DOM. Messaging/serialization has overhead, so tiny tasks may not benefit.

## Shared Worker
Can be shared by multiple browsing contexts in supporting environments. Useful for coordinating shared work, but has browser support and lifecycle considerations.

## Service Worker
A special worker that can intercept fetches, manage caches and support offline/push features. It is event-driven and may be stopped/restarted by the browser.

## Difference
Web Worker is primarily a background computation thread. Service Worker is a network proxy/lifecycle mechanism for web applications. Neither is a replacement for a backend.

## Transferables
Transfer ownership of supported buffers to avoid copying large payloads. The original side may no longer be able to use the transferred object.
