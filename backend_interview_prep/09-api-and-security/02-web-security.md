# Web Security

## OWASP-style risks
- Injection: parameterize queries; validate inputs.
- Broken access control: authorize every resource/action, including tenant boundaries.
- XSS: contextual output encoding, safe templating, CSP.
- CSRF: anti-CSRF tokens and SameSite cookies where cookie auth is used.
- SSRF: restrict outbound destinations, validate DNS/IP and block metadata/internal ranges.
- Sensitive data exposure: TLS, encryption at rest, least privilege, secret rotation and redacted logs.

## Password storage
Use a password hashing function designed for passwords (Argon2id, bcrypt or scrypt) with unique salts and appropriate work factors. Never store plaintext or fast hashes such as plain SHA-256.

## Rate limiting
Apply by identity, IP and/or tenant depending on threat model. Return 429 and retry guidance. Distributed systems need shared counters or partition-aware enforcement.

## Multi-tenancy
Derive tenant identity from trusted auth context, not arbitrary request fields. Enforce tenant scope in every query and cache key. Test cross-tenant access explicitly.
