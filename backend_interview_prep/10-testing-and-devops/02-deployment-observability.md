# Deployment and Observability

## Docker
Image is a packaged filesystem/config; container is a running isolated process. Use small trusted base images, multi-stage builds, non-root users, pinned dependencies and no secrets in image layers.

## CI/CD
Build → test → security checks → package → deploy → health verification → rollback strategy. Prefer immutable artifacts and progressive rollout where justified.

## Deployment strategies
- Rolling: replace instances gradually; simple, but mixed versions coexist.
- Blue/green: switch traffic between two environments; fast rollback, higher resource cost.
- Canary: send small traffic share to new version; needs metrics and routing support.

## Observability
- Logs: discrete events with context/correlation IDs.
- Metrics: numeric time series (rate, errors, duration, saturation).
- Traces: request path across services.
- Track RED (Rate, Errors, Duration) for services and USE (Utilization, Saturation, Errors) for resources.

## SLI/SLO
SLI is measured service behavior; SLO is target for that behavior. Error budget is tolerated unreliability over a period; it helps balance feature velocity and reliability.
