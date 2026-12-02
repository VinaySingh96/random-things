# DSA Edge-Case Checklist

- Empty input and single element.
- All values equal; duplicates.
- Negative values and zero.
- Already sorted / reverse sorted.
- Minimum and maximum constraints; integer overflow.
- Answer absent; answer at first/last position.
- Disconnected graph, cycle, self-loop.
- Very deep recursion / stack depth.
- Unicode or case sensitivity for string problems.
- Mutating input: allowed or not?
- Stable ordering required?
- For binary search: prove loop invariant and termination.
- For intervals: clarify whether touching endpoints overlap.
- For trees: null root, one child, skewed tree.
