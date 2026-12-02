# Frontend Architecture and Component Design

## Component boundaries
Split by responsibility, reuse and independent change—not arbitrary line count. Keep business logic out of presentation where it improves testability, but avoid unnecessary abstraction layers.

## Composition
Prefer composing smaller components and passing slots/children over adding many boolean props. Too many modes create hard-to-understand components.

## Container and presentational pattern
Separates data orchestration from rendering. Useful conceptually, but modern hooks often make rigid container/presentational layers unnecessary.

## Feature-based structure
Group related components, hooks, API functions, schemas and tests by feature. Shared folder should contain genuinely cross-feature primitives.

## Design system
Tokens (color, spacing, typography) plus accessible primitives and documented variants. Benefits consistency and speed; costs upfront governance and maintenance.

## Error and loading boundaries
Define behavior at route, feature and component levels. Keep failures localized where possible and provide retry/recovery paths.
