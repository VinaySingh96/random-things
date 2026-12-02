# How the Web Works

## Navigation and request flow
1. Browser resolves the URL and checks caches.
2. DNS resolves the hostname to an IP address.
3. Connection is established (TCP + TLS for HTTPS; HTTP/3 uses QUIC).
4. Browser sends an HTTP request.
5. CDN/load balancer/reverse proxy may route or serve the request.
6. Server returns HTML, data, and/or assets.
7. Browser parses, fetches dependencies, builds the DOM/CSSOM, lays out and paints.
8. JavaScript hydrates or mounts the application and attaches behavior.

## DNS
DNS maps names to records (A/AAAA, CNAME, etc.). Results may be cached at multiple layers. DNS failure, stale records and propagation/caching can affect availability.

## HTTP request anatomy
Method + path + headers + optional body. Response contains status, headers and optional body. Headers carry content type, cache directives, authentication metadata, CORS policy and more.

## HTTPS
TLS provides encryption in transit, integrity and server authentication (with certificates). It does not prove that an application is trustworthy or secure by itself.

## CDN and reverse proxy
- CDN caches content near users and can absorb traffic spikes.
- Reverse proxy receives client traffic and forwards it to application servers; it can terminate TLS, route, compress and enforce limits.
- Cached personalized responses need careful cache-control rules.

## Frontend implications
Understand where latency occurs: DNS, connection setup, TTFB, download, parsing, execution, hydration, rendering or API waterfalls. Measure before optimizing.
