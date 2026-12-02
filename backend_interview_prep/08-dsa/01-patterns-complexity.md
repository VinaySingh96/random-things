# DSA Patterns and Complexity

## Complexity
- Time: growth in operations as input grows.
- Space: auxiliary memory; state whether input storage is included.
- Drop constants/lower-order terms for asymptotic comparison, but constants matter in real systems.

## Common patterns
- **Two pointers:** sorted arrays, pairs, in-place partitioning; often O(n).
- **Sliding window:** contiguous subarray/substring; expand and shrink window; often O(n).
- **Prefix sum:** range sums and subarray-sum transformations; build O(n), query O(1).
- **Hashing:** frequency/count/lookup; average O(1) operations.
- **Binary search:** monotonic predicate or sorted search space; O(log n) checks.
- **Monotonic stack:** next greater/smaller element; each item pushed/popped once, O(n).
- **Heap:** top-K, streaming min/max; O(log k) per update.
- **BFS:** shortest path in unweighted graph; O(V+E).
- **DFS:** components, cycle detection, traversal; O(V+E).
- **Backtracking:** enumerate candidates with pruning; exponential in worst case.
- **Dynamic programming:** overlapping subproblems + optimal substructure; define state, transition, base case and evaluation order.

## DP checklist
1. What does `dp[state]` mean?
2. What choices/transitions reach this state?
3. What are base cases?
4. What is iteration order?
5. Can memory be compressed?
6. What is time/space complexity?

## Coding interview checklist
Clarify constraints → brute force → identify repeated work/order → optimize → prove correctness → complexity → test edge cases.
