# Routing, Forms and API Integration

## Routing
Use route-level code splitting where useful. Protect routes for user experience, but always enforce authorization on the server. Support loading, not-found and error states.

## Forms
Choose controlled inputs for dynamic interaction/validation; uncontrolled or form libraries can simplify large forms. Validate client-side for feedback and server-side for correctness/security.

## API layer
Centralize base URL, auth headers, serialization, error mapping, timeout/abort and request IDs. Keep endpoint functions typed and avoid spreading raw fetch logic across components.

## Authentication UI
Model loading, authenticated, unauthenticated and expired states. Avoid assuming a hidden route or disabled button is a security boundary.

## Error handling
Distinguish validation, authorization, not-found, rate-limit and server failures. Give users actionable messages; log technical details safely without exposing secrets.

## Environment configuration
Frontend environment variables are generally bundled into client assets and are public. Never place private API keys or secrets in browser-exposed configuration.
