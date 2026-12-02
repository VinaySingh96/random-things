# Frontend Security

## XSS
Untrusted content rendered as HTML can execute script. Prefer text rendering, sanitize rich HTML with a maintained sanitizer, avoid unsafe HTML APIs and use CSP as defense in depth.

## CSRF
Relevant when browsers automatically attach credentials (commonly cookies). Use SameSite appropriately, anti-CSRF tokens and origin checks. Bearer tokens manually attached by JS have a different CSRF profile but remain vulnerable to XSS theft if exposed.

## Token storage
HttpOnly secure cookies reduce JavaScript access to tokens but require CSRF defenses. localStorage is convenient but exposed to injected scripts. Choose based on threat model and backend architecture.

## Content Security Policy
Restricts allowed script/resource sources and reduces impact of injection. Roll out carefully using report-only mode first; avoid broad unsafe directives.

## Dependency security
Pin/lock dependencies, review updates, scan vulnerabilities and minimize packages. A frontend bundle is public; never rely on hiding client code or secrets.

## Authorization
Hide controls for UX, but server must enforce every permission and tenant boundary. Treat all browser input as untrusted.
