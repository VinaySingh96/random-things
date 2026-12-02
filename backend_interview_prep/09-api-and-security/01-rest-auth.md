# REST APIs and Authentication

## REST basics
Use resources and HTTP semantics. GET reads; POST creates/actions; PUT replaces; PATCH partially updates; DELETE removes. Use correct status codes and consistent error bodies.

## Idempotency
An operation is idempotent if repeating it has the same intended effect. GET/PUT/DELETE are defined as idempotent by HTTP semantics; POST generally is not. Use idempotency keys for retryable payment/order-like requests.

## Pagination and versioning
Use cursor pagination for large/changing datasets. Version APIs only when compatibility cannot be maintained; prefer additive evolution and clear deprecation windows.

## Authentication vs authorization
Authentication establishes identity; authorization checks permission. Validate token signature, issuer, audience, expiry and intended use.

## Sessions vs JWT
- Server session: easy revocation/control; requires shared session store or sticky routing.
- JWT: stateless verification and good for distributed APIs; revocation, key rotation and token size/lifetime need care.
- JWT is signed, not necessarily encrypted; do not put secrets in claims.

## OAuth 2.0 / OIDC
OAuth 2.0 delegates authorization. OpenID Connect adds an identity layer. Use Authorization Code + PKCE for public clients; validate state/nonce and redirect URIs.
