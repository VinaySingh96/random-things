# Spring Web, JPA and Transactions

## Request lifecycle
Client → servlet container/filter chain → DispatcherServlet → handler mapping/controller → service → repository → response conversion.
- Keep controllers thin; business rules belong in services/domain layer.
- Use DTOs rather than exposing persistence entities directly.

## JPA vs Hibernate
- JPA is the persistence specification; Hibernate is a popular implementation.
- Entity represents persistent state; persistence context tracks managed entities.
- Dirty checking detects changes to managed entities and flushes SQL at flush/commit.

## Entity states
Transient (not managed) → managed (tracked) → detached (not tracked) → removed (scheduled for deletion).
- `persist` makes new entity managed.
- `merge` copies state into a managed instance; returned instance is the managed one.

## Fetching and N+1
- Lazy: association fetched when accessed; can cause N+1 if accessed repeatedly.
- Eager: association fetched eagerly, but does not guarantee one SQL join.
- Fix based on use case: fetch join, entity graph, DTO projection, batch fetching.
- Inspect generated SQL and query count; avoid making every relation eager.

## Pagination
- Offset pagination is simple but deep offsets can be expensive and results can shift during concurrent writes.
- Keyset/cursor pagination uses a stable ordered key and performs better for deep traversal.
- Always use deterministic ordering; include a unique tie-breaker.

## Transactions
- `@Transactional` usually applies through Spring proxies.
- ACID: atomicity, consistency, isolation, durability.
- Default rollback behavior is typically for unchecked exceptions and `Error`; configure rollback rules for checked exceptions when required.
- Keep transactions short; avoid remote calls while holding DB locks.

## Isolation levels
- Read Uncommitted: dirty reads may occur.
- Read Committed: prevents dirty reads; non-repeatable reads may occur.
- Repeatable Read: repeat reads stable under DB-specific semantics; phantom behavior varies by implementation.
- Serializable: strongest isolation, lower concurrency / more aborts.
- Know the actual database semantics rather than assuming all vendors behave identically.

## Optimistic vs pessimistic locking
- Optimistic: version column detects conflicting updates; good when conflicts are rare.
- Pessimistic: locks rows; useful for high-conflict critical sections but can reduce throughput and cause deadlocks.
