# SQL, Indexes and Query Performance

## Index basics
- Index is an auxiliary structure (commonly B-tree) that speeds reads at the cost of storage and write amplification.
- Index columns used in selective filters, joins and ordering after checking real query plans.
- Composite index order matters: leftmost-prefix behavior is common for B-tree indexes.
- Too many indexes slow inserts/updates and consume storage.

## Query plan
Use `EXPLAIN` / `EXPLAIN ANALYZE` to inspect scans, joins, row estimates and actual timing. Compare estimated vs actual rows; stale statistics or skew can mislead the optimizer.

## Join types
- INNER: matching rows only.
- LEFT: all left rows plus matching right rows.
- RIGHT: all right rows plus matching left rows.
- FULL: all rows from both sides, matched where possible (not supported by every database).

## Normalization
- 1NF: atomic values / no repeating groups.
- 2NF: no partial dependency on a candidate key (relevant to composite keys).
- 3NF: remove transitive dependencies of non-key attributes.
- Normalize for consistency; denormalize selectively for measured read-performance needs.

## Offset vs keyset pagination
Offset is easy but deep pages may scan/skip many rows. Keyset uses last-seen sort key and is efficient for large ordered datasets; requires stable ordering and is less flexible for jumping to arbitrary page numbers.

## Common performance checklist
Avoid `SELECT *`; filter early; index join/filter keys; batch writes; avoid N+1; inspect plans; keep transactions short; measure p95/p99, not only average latency.
