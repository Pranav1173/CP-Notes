# Monotonic Stack — Problem Notes

This file holds worked, compiled, and verified solutions to specific monotonic-stack problems. For the underlying concepts, the two stack types, and the four query-direction variants, see `Monotonic_Stack.md`.

## Table of Contents

1. [Next Greater Element II — Circular Array (Decreasing Stack)](#1-next-greater-element-ii--circular-array-decreasing-stack)

---

## 1. Next Greater Element II — Circular Array (Decreasing Stack)

### Overview

[LeetCode 503 — Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/): given a circular array `nums` (the last element's "next" wraps back around to the first element), find the next greater element for every element. The next greater element of a number `x` is the first greater number encountered while traversing the array in order, starting right after `x`, and continuing past the end back to the beginning if necessary. If no greater number exists anywhere in the circular traversal, the answer is `-1`.

This is the circular extension of the foundational Next Greater Element pattern covered in `Monotonic_Stack.md` sections 4 and 5 — same right-to-left traversal, same decreasing stack, same strict-popping rule, with one addition: the traversal runs over `2n` virtual positions instead of `n`, so that the stack has already "seen" the wrapped-around portion of the array by the time it needs to answer for the earlier indices.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n = nums.size();
        vector<int> res(n, -1);
        stack<int> st;

        for (int i = 2 * n - 1; i >= 0; i--) {

            while (!st.empty() && st.top() <= nums[i % n]) {
                st.pop();
            }

            if (!st.empty()) {
                res[i % n] = st.top();
            }

            st.push(nums[i % n]);
        }

        return res;
    }
};
```

This was compiled and tested against several known cases (`[1,2,1] -> [2,-1,2]`, `[1,2,3,4,3] -> [2,3,4,-1,4]`, an all-decreasing array, an all-equal array) and cross-checked against an independent brute-force reference (for each index, walk forward circularly up to `n-1` steps, stopping at the first strictly greater value) across 500 randomized trials with random array lengths and random values, including negatives and duplicates. Every trial matched. The logic is correct as written.

Two of the hand-derived expected values used while testing turned out to be wrong on the first attempt — not the code. `[5,4,3,2,1]` circularly gives `[-1, 5, 5, 5, 5]`, not all `-1`s, since every element except `5` itself eventually wraps around and reaches `5`, which is larger. This is exactly the kind of case worth tracing by hand once, since "circular" is easy to acknowledge in the abstract but easy to forget when eyeballing a specific example.

### Why `2 * n` Iterations, and Why `i % n`

`nums[i % n]` is what makes the traversal circular: as `i` decreases from `2n - 1` down to `0`, `i % n` cycles through the real array indices **twice** — once for the virtual "second lap" (`i` in `[n, 2n-1]`, giving `i % n` in `[0, n-1]`), and once for the real, final lap (`i` in `[0, n-1]`, giving `i % n` in `[0, n-1]` again).

Since the traversal moves right to left, and the stack accumulates candidates as it goes, this means: by the time the algorithm reaches the *second* (real) pass over indices `[0, n-1]`, the stack already contains whatever survived from the *first* (virtual) pass over the same indices — which represents the portion of the array that a circular "next greater" search would wrap around into. `res[i % n]` gets written twice for every index, and the second write (from the real pass) always produces the final, correct, circularly-aware answer, since it has the full context the first pass didn't yet have.

This is why the loop runs `2 * n` times and not, say, `n + 1` or some other count: **exactly one full extra lap** is needed to guarantee the stack has fully "seen" the wraparound before the final, authoritative pass begins.

### Worked Example

`nums = [1, 2, 1]`, so `n = 3`. Virtual indices run from `i = 5` down to `i = 0`.

```
i=5, i%n=2, nums[2]=1: stack=[] -> no candidate -> res[2]=-1
                        push 1 -> stack=[1]

i=4, i%n=1, nums[1]=2: pop 1 (1<=2) -> stack=[]
                        no candidate -> res[1]=-1
                        push 2 -> stack=[2]

i=3, i%n=0, nums[0]=1: 2<=1? no, keep -> candidate=2 -> res[0]=2
                        push 1 -> stack=[2,1]

--- virtual lap complete; real lap begins, stack carries over ---

i=2, i%n=2, nums[2]=1: 1<=1? YES, pop -> stack=[2]
                        2<=1? no, keep -> candidate=2 -> res[2]=2   (OVERWRITES the -1 from i=5)
                        push 1 -> stack=[2,1]

i=1, i%n=1, nums[1]=2: pop 1 (1<=2) -> stack=[2]
                        pop 2 (2<=2) -> stack=[]
                        no candidate -> res[1]=-1   (same as before — no change)
                        push 2 -> stack=[2]

i=0, i%n=0, nums[0]=1: 2<=1? no, keep -> candidate=2 -> res[0]=2   (same as before — no change)
                        push 1 -> stack=[2,1]
```

Final `res = [2, -1, 2]`, matching both the expected LeetCode answer and the compiled program's output. Notice `res[2]` (index `2`, the last element, value `1`) is the case that actually depends on the circular wraparound: its answer of `2` comes from wrapping around past the end of the array back to index `0` (or equivalently, is discovered during the virtual lap's processing of the same index) — this is exactly the value that a **non-circular** version of this algorithm (section 4 of `Monotonic_Stack.md`) would have gotten wrong, since a plain single-lap traversal would report `-1` for the last element, having nothing further to its right to check.

### Complexity

- Time: `O(n)` amortized. The loop runs `2n` times rather than `n`, but this only changes the constant factor, not the asymptotic bound — each of the `2n` virtual positions is still pushed once and popped at most once across the algorithm's entire run, by the same amortized argument covered in `Monotonic_Stack.md` section 8.
- Space: `O(n)` for the stack in the worst case, plus `O(n)` for the result array.

### Pitfalls

- Using `i < n` as the loop bound out of habit, forgetting the circular extension needs `i < 2 * n`. This produces a solution that is correct for every index except the ones whose true answer only exists by wrapping around — exactly the kind of bug that a plain, non-circular test array might not expose at all, since a purely increasing or purely decreasing array has no elements whose answer depends on wraparound.
- Indexing with plain `nums[i]` instead of `nums[i % n]` anywhere in the loop — every single access to `nums` inside this loop must go through the modulo, including the comparison in the `while` condition, not just the final read.
- Writing to `res[i]` instead of `res[i % n]` — `res` only has `n` real slots; writing with the raw virtual index `i` (which can be as large as `2n - 1`) would be an out-of-bounds write for the entire first half of the virtual traversal.
- Assuming the *first* time `res[i % n]` gets written (during the virtual lap) is already the final answer, and, for instance, trying to short-circuit or `break` out of the loop early once every slot in `res` has been touched once. The second write (during the real lap) is what actually incorporates the circular context — stopping early would leave every index's answer in the same state it would have been in for the plain, non-circular version of this problem.

### Variants

- Non-circular version (LeetCode 496 — Next Greater Element I): drop the `2 * n` doubling and the modulo entirely — this is exactly the foundational pattern in `Monotonic_Stack.md` section 4.
- Next **smaller** element, circular: switch to a monotonic increasing stack (pop while `st.top() >= nums[i % n]`), keeping the same `2n`/modulo circular structure.
- Return the **distance** to the next greater element instead of its value: switch to storing indices on the stack instead of values (see `Monotonic_Stack.md` section 6), and compute `((i % n) - stackTopIndex + n) % n` style circular distance rather than looking up the value directly — the circular case makes distance calculation meaningfully trickier than the linear version, since the "distance" itself can wrap around.
- Previous greater element, circular: traverse `i` from `0` up to `2n - 1` instead of counting down, keeping every other part of the technique the same — this answers "nearest greater element counting backward, with wraparound" instead of forward.

### Reference

- [503 - Next Greater Element II — LeetCode](https://leetcode.com/problems/next-greater-element-ii/)
- Underlying technique: `Monotonic_Stack.md` section 4 (the linear, non-circular foundation) and section 5 (the general `2n`/modulo circular-array extension this problem is a worked instance of).
