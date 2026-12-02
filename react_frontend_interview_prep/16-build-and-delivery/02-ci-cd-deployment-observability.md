# CI/CD, Deployment and Frontend Observability

## Pipeline
Install reproducibly → lint/typecheck → unit/integration tests → security checks → production build → deploy → smoke tests → monitor/rollback.

## Deployment
Static frontend assets can be hosted on object storage/CDN. Backend APIs are deployed separately or behind a reverse proxy. Configure HTTPS, compression, cache headers and SPA fallback.

## Release strategies
- Rolling: gradually replace instances; mixed versions coexist.
- Blue/green: switch traffic between two environments; quick rollback but higher resource cost.
- Canary: route a small share first; needs metrics and routing support.

## Error monitoring
Track JS exceptions, unhandled rejections, route failures, API failures and release version. Scrub tokens/PII from telemetry.

## Web performance monitoring
Measure real-user Core Web Vitals by route, device/network and release. Lab performance alone may not represent users' actual experience.

## Rollback
Keep previous immutable assets and compatible backend versions. Beware old cached HTML referencing deleted chunks; deploy assets before HTML and retain old chunks during rollout.
