# Java Collections

## Main interfaces
- `List`: ordered, allows duplicates. `ArrayList` gives fast indexed reads; middle insert/delete shifts elements.
- `LinkedList`: node-based; indexed access is slow and memory overhead is higher. Rarely preferable to `ArrayList`.
- `Set`: unique elements. `HashSet` average O(1) add/contains; `TreeSet` sorted O(log n).
- `Map`: key-value. `HashMap` average O(1); `TreeMap` sorted O(log n); `LinkedHashMap` preserves insertion/access order.

## HashMap internals
1. Compute key hash and spread bits.
2. Map hash to bucket index.
3. Resolve collisions using a bucket list; in modern Java, heavily collided bins may become balanced trees.
4. Resize when threshold (capacity × load factor) is exceeded.
- Average get/put: O(1); worst-case depends on collisions/treeification.
- Keys should have stable `equals()` and `hashCode()` while stored.

## ConcurrentHashMap
- Supports concurrent access with finer-grained coordination/CAS rather than locking the entire map for every operation.
- Use for shared concurrent maps; compound read-modify-write logic still needs atomic methods (`compute`, `merge`, `putIfAbsent`).
- Iterators are weakly consistent, not fail-fast snapshots.

## Comparable vs Comparator
- `Comparable`: natural ordering implemented by the type (`compareTo`).
- `Comparator`: external/custom ordering; supports multiple sort strategies.
- Ensure comparator consistency and avoid subtraction-based comparisons that can overflow.

## Complexity quick sheet
| Structure | Lookup | Insert | Notes |
|---|---:|---:|---|
| ArrayList by index | O(1) | end amortized O(1) | middle changes O(n) |
| LinkedList by index | O(n) | O(1) at known node | locating node O(n) |
| HashMap | avg O(1) | avg O(1) | collisions matter |
| TreeMap | O(log n) | O(log n) | sorted keys |
| PriorityQueue | peek O(1) | O(log n) | poll O(log n) |
