# Frontend Security

## XSS
Untrusted content rendered as HTML can execute script.
- Prefer text rendering.
- Sanitize rich HTML with a maintained sanitizer.
- Avoid unsafe HTML APIs unless input is sanitized.
- Use CSP and Trusted Types as defense in depth.

## CSRF
Relevant when browser credentials are attached automatically (often cookies). Use SameSite cookies appropriately, anti-CSRF tokens and Origin/Referer checks. CSRF and XSS are different threats.

## Token storage
HttpOnly Secure cookies reduce JS token access but need CSRF protection. localStorage is convenient but exposed to injected scripts. Choose based on threat model and architecture; never claim either is universally safe.

## CSP
Restricts allowed script/resource sources. Roll out via report-only first, then enforce. Avoid permissive `unsafe-inline`/`unsafe-eval` where possible.

## CORS
Server policy controlling browser access to cross-origin responses. It does not prevent direct non-browser clients or replace authentication.

## Authorization
Hiding a button is not authorization. Backend must check permissions and tenant boundaries on every operation.

## Dependencies
Lock versions, scan advisories, minimize packages, review install scripts and update regularly. Client code and bundled config are visible to users.
