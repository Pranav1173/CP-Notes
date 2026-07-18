# Algorithmic Pattern: Sort-and-Sweep

## Overview
**Name:** Sort-and-Sweep (Running minimum on second coordinate)

## What it is
A simple and powerful pattern for 2D problems: sort points by one coordinate (usually X), then "sweep" left-to-right while maintaining a small summary (here, the minimum Y seen so far). This eliminates the need to compare every pair of points and reduces many naive O(N²) checks to O(N log N).

## When to use
- You need to count or test dominance relations like "is there any previous point with both coordinates <= current?"
- You can sort by one coordinate to enforce an order and then only reason about the second coordinate incrementally.
- Typical in problems where one axis has unique values (permutation) or ties can be broken consistently.

## Intuition
After sorting by X ascending, all earlier points have X <= current.X. So to test whether any earlier point also has Y <= current.Y, you only need to know the smallest Y among earlier points. If that smallest Y < current.Y then the current point is "covered"; otherwise it isn't.

## Pseudocode

```pseudo
function count_not_covered(points):
    sort points by x ascending (break ties by y ascending)
    min_y = +INF
    count = 0
    for p in points:
        if p.y < min_y:
            count += 1
            min_y = p.y
    return count
```

## C++ Snippet

```cpp
sort(points.begin(), points.end()); // pair compares by first then second
int count = 0;
int min_y = INF;
for (auto &p : points) {
    if (p.second < min_y) {
        ++count;
        min_y = p.second;
    }
}
```

## Complexity
- **Sorting:** O(N log N)
- **Single pass:** O(N)
- **Total:** O(N log N) time, O(1) extra memory (besides input)

## Step-by-Step Example
**Problem:** `Not_Covered_Points`

**Input points:** (2, 1), (1, 3), (3, 2)

**Sort by X:** (1, 3), (2, 1), (3, 2)

Sweep with `min_y` starting +INF:
- (1,3): 3 < INF ➔ count = 1, min_y = 3
- (2,1): 1 < 3 ➔ count = 2, min_y = 1
- (3,2): 2 < 1 ➔ False, count unchanged

**Result:** 2 (matches expected)

## Common Pitfalls
- **Broken comparator:** Must implement strict-weak-ordering. Use `sort(points.begin(), points.end())` for `pair<int,int>` unless you have a reason to change tie-breaking.
- **Tie-breaking:** If X-values can be equal in general problems, decide tie-breaking carefully (usually by Y ascending or descending depending on problem semantics).

## Variants & Related Patterns
- Sweep line with an ordered set / Fenwick / segment tree when you need queries over ranges of the second coordinate.
- Offline sort+process techniques (sort queries or data to achieve better locality).

## Reference Problems
- [C - Not Covered Points](https://atcoder.jp/contests/abc462/tasks/abc462_c)
- [C - Not Covered Points (Editorial)](https://atcoder.jp/contests/abc462/tasks/abc462_c/editorial)

---

*Notes: This pattern is small but extremely common. When the second dimension needs more than a single scalar summary (min/max), upgrade to data-structures (Fenwick tree/segment tree / order-stat tree) or coordinate compression + prefix sums.*
