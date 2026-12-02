# Routing, API Layer and Forms

## Routing
Use route-level splitting where useful. Handle loading, error, not-found and access-denied states. Route guards improve UX; the server must still authorize every request.

## API client
Centralize base URL, headers, serialization, errors, timeouts/abort, correlation IDs and auth behavior. Avoid duplicating fetch boilerplate across components.

## Error mapping
Distinguish validation (400/422), unauthenticated (401), forbidden (403), missing (404), rate-limited (429) and server errors (5xx). Return actionable user messages and log safe technical context.

## Forms
Use controlled inputs when per-keystroke behavior is needed. Large forms may benefit from a form library/uncontrolled strategy. Handle validation, dirty state, pending, success, server errors and duplicate submission.

## Environment variables
Frontend build-time variables are generally embedded in public assets. Never place private keys/secrets in browser-exposed configuration.

## Feature organization
Group code by feature when it improves ownership and discoverability. Keep truly shared UI primitives separate from feature-specific business components.
