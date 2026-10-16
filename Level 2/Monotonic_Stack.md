# Monotonic Stack — Concepts and Patterns

This file covers the monotonic stack technique: what it is, the two shapes it comes in, when to reach for it, and the family of "next/previous greater/smaller element" problems it solves in linear time. For worked, compiled, and verified problem solutions, see `Monotonic_Stack_Problems.md`.

## Table of Contents

1. [What a Monotonic Stack Is](#1-what-a-monotonic-stack-is)
2. [The Two Types: Increasing and Decreasing](#2-the-two-types-increasing-and-decreasing)
3. [The Four Query Variants](#3-the-four-query-variants)
4. [Worked Pattern: Next Greater Element (Linear Array)](#4-worked-pattern-next-greater-element-linear-array)
5. [Extending to Circular Arrays](#5-extending-to-circular-arrays)
6. [Storing Indices Instead of Values](#6-storing-indices-instead-of-values)
7. [When to Use a Monotonic Stack](#7-when-to-use-a-monotonic-stack)
8. [Complexity](#8-complexity)
9. [Common Pitfalls](#9-common-pitfalls)
10. [Reference Problems](#10-reference-problems)

---

## 1. What a Monotonic Stack Is

A monotonic stack is an ordinary stack with one extra invariant enforced on every push: the elements in the stack, read from bottom to top, always stay sorted — either entirely non-decreasing or entirely non-increasing. This ordering is not maintained by sorting; it is maintained by **popping every element that would violate the order** immediately before pushing a new one.

```
Pushing 5 onto a decreasing stack (bottom to top must stay non-increasing):

Before:  [9, 7, 4, 3]   (bottom -> top)
Push 5:  pop 4 (4 < 5, would violate decreasing order)
         pop 3 (3 < 5, would violate decreasing order)
After:   [9, 7, 5]
```

The name describes the *shape* of the data sitting in the stack at any moment, not a different data structure — underneath, it is the same push/pop stack as always. What makes it useful is a side effect of the popping rule: **every element that gets popped is being discarded because a "better" element (the one currently being pushed) has just made it permanently irrelevant to everything that comes after.** That discarding step is where the actual answer to "next greater/smaller element"-style questions comes from, as section 4 shows in detail.

## 2. The Two Types: Increasing and Decreasing

**Monotonic Increasing Stack** — bottom to top, values are non-decreasing. Maintained by popping every element **greater than or equal to** the incoming value before pushing it.

```
push order: 3, 1, 4, 2, 5
stack after each push (bottom -> top):
  push 3: [3]
  push 1: pop 3 (3 >= 1)           -> [1]
  push 4:                          -> [1, 4]
  push 2: pop 4 (4 >= 2)           -> [1, 2]
  push 5:                          -> [1, 2, 5]
```

**Monotonic Decreasing Stack** — bottom to top, values are non-increasing. Maintained by popping every element **less than or equal to** the incoming value before pushing it. This is the type used in the Next Greater Element solution covered in this file and verified in `Monotonic_Stack_Problems.md`.

```
push order: 1, 5, 3, 4, 2
stack after each push (bottom -> top):
  push 1: [1]
  push 5: pop 1 (1 <= 5)           -> [5]
  push 3:                          -> [5, 3]
  push 4: pop 3 (3 <= 4)           -> [5, 4]
  push 2:                          -> [5, 4, 2]
```

**Strict vs. non-strict popping.** Whether the comparison uses `<=`/`>=` (pop on equal) or `<`/`>` (keep equal elements) changes how duplicate values are handled, and this choice must match what the problem actually asks for:

- **Next *strictly* greater element:** an equal value does not count as "greater," so it must be popped and treated the same as any smaller value — use `<=` when popping from a decreasing stack (exactly what the verified solution in `Monotonic_Stack_Problems.md` does: `while (!st.empty() && st.top() <= nums[i % n]) st.pop();`).
- **Next greater-or-equal element:** an equal value counts as a valid answer — use `<` instead, keeping equal elements on the stack so they can be returned as the answer.

Getting this backwards is one of the most common monotonic-stack bugs — it does not crash anything, it just silently gives the wrong answer only on inputs containing duplicate values, which is exactly the kind of bug that slips past a test case with all-distinct numbers.

## 3. The Four Query Variants

The direction of traversal, combined with the stack type, determines exactly which of four related questions gets answered:

| Question | Traversal direction | Stack type |
|---|---|---|
| Next Greater Element (nearest greater element to the right) | Right to left | Decreasing |
| Previous Greater Element (nearest greater element to the left) | Left to right | Decreasing |
| Next Smaller Element (nearest smaller element to the right) | Right to left | Increasing |
| Previous Smaller Element (nearest smaller element to the left) | Left to right | Increasing |

The pairing is not a coincidence: to find something to an element's **right**, the stack must already contain the elements to the right by the time that element is processed — which only happens if the traversal runs **right to left**. Symmetrically, "previous" (something to the left) needs a **left to right** traversal.

## 4. Worked Pattern: Next Greater Element (Linear Array)

This is the foundational version — no wraparound, just a plain array, finding the nearest strictly greater element to the right of each position (or `-1` if none exists).

### Pseudocode

```text
function nextGreaterElements(nums):
    result = array of -1, same length as nums
    stack = empty

    for i from length(nums) - 1 down to 0:
        while stack is not empty and stack.top() <= nums[i]:
            stack.pop()

        if stack is not empty:
            result[i] = stack.top()

        stack.push(nums[i])

    return result
```

### C++ Snippet

```cpp
vector<int> nextGreaterElement(vector<int> &nums) {
    int n = nums.size();
    vector<int> res(n, -1);
    stack<int> st;

    for (int i = n - 1; i >= 0; i--) {
        while (!st.empty() && st.top() <= nums[i]) {
            st.pop();
        }
        if (!st.empty()) {
            res[i] = st.top();
        }
        st.push(nums[i]);
    }

    return res;
}
```

### Why Right-to-Left with a Decreasing Stack Finds the Answer

Think of the stack, at the moment index `i` is being processed, as holding a decreasing sequence of "surviving candidates" from everything already seen to the right of `i` (since the traversal is going right to left, everything already processed is to `i`'s right).

The popping step reasons as follows: if a candidate on the stack is `<= nums[i]`, it can never again be the answer for *anything further to the left*, because `nums[i]` itself is closer (further left indices will reach `nums[i]` before they could ever reach that smaller, farther candidate) and at least as large. That candidate has become permanently useless the moment a closer, equal-or-larger value appeared — so it is discarded for good, not just skipped for this one query.

After discarding every now-useless candidate, whatever remains on top of the stack (if anything) is the nearest element to the right of `i` that is still a valid "next greater" candidate — which is exactly `nums[i]`'s answer. `nums[i]` is then pushed, becoming a candidate for whatever comes further left.

### Worked Example

`nums = [2, 1, 2, 4, 3]`. Trace right to left:

```
i=4, nums[4]=3: stack=[] -> nothing to pop, no candidate -> res[4]=-1
                push 3 -> stack=[3]

i=3, nums[3]=4: pop 3 (3<=4) -> stack=[]
                no candidate -> res[3]=-1
                push 4 -> stack=[4]

i=2, nums[2]=2: 4<=2? no, keep -> candidate=4 -> res[2]=4
                push 2 -> stack=[4,2]

i=1, nums[1]=1: 2<=1? no, keep -> candidate=2 -> res[1]=2
                push 1 -> stack=[4,2,1]

i=0, nums[0]=2: pop 1 (1<=2) -> stack=[4,2]
                pop 2 (2<=2) -> stack=[4]
                4<=2? no, keep -> candidate=4 -> res[0]=4
                push 2 -> stack=[4,2]
```

Final `res = [4, 2, 4, -1, -1]`. Each element correctly finds the nearest strictly-greater value to its right, or `-1` if none exists. Index `0` (`nums[0]=2`) is the case worth double-checking by hand: its stack candidate `2` (from `nums[2]`) gets popped during `i=0`'s processing precisely because `2 <= 2` — not strictly greater — correctly disqualifying it. The surviving candidate `4` (from `nums[3]`) is the correct nearest strictly-greater value to the right of index `0`.

## 5. Extending to Circular Arrays

A common variation treats the array as circular — "the right of the last element wraps around to the first element." The standard trick: iterate over `2n` virtual positions (`i` from `2n - 1` down to `0`), but always index into the real array with `i % n`.

```
Virtual indices:  [n, n+1, ..., 2n-1, ..., n-1, n, ..., 2n-1]  (conceptually the array doubled)
Real access:       i % n maps every virtual index back to a real one
```

Running the exact same algorithm from section 4 over this doubled virtual range, but writing results into `res[i % n]`, means each real index's result gets computed **twice** — once during the `i` in `[n, 2n-1]` pass, and again during the `i` in `[0, n-1]` pass. The second write always overwrites the first with the correct answer, because by the time the second pass reaches a given index, the stack already contains everything from the first pass's traversal of the "wrapped" portion — meaning the circular lookahead is already baked into the stack's contents by the time it matters.

A full worked trace of this exact technique, applied to LeetCode 496 / 503 (Next Greater Element I and II), is verified in `Monotonic_Stack_Problems.md` section 1.

## 6. Storing Indices Instead of Values

The examples above push the array *values* onto the stack directly. A very common variation pushes **indices** instead, and looks up `nums[index]` whenever a value comparison is needed. This is necessary whenever the answer needs to be something other than the value itself — most commonly, the **distance** between the current position and its next greater element (as in "Daily Temperatures": how many days until a warmer day, not what the warmer temperature actually is).

```cpp
vector<int> dailyTemperatures(vector<int> &temps) {
    int n = temps.size();
    vector<int> res(n, 0);
    stack<int> st;   // stores INDICES, not temperatures

    for (int i = 0; i < n; i++) {
        while (!st.empty() && temps[st.top()] < temps[i]) {
            int j = st.top();
            st.pop();
            res[j] = i - j;      // distance, not the value itself
        }
        st.push(i);
    }

    return res;
}
```

Notice this version traverses **left to right** and resolves an answer for the popped index *at the moment it gets popped*, rather than reading `stack.top()` for the current index the way section 4's version does. Both are legitimate monotonic-stack shapes — resolve-on-pop (used here) versus resolve-on-push (used in section 4) — and the right one to reach for depends on whether the problem needs the answer for the *incoming* element or for the *outgoing* (popped) elements.

## 7. When to Use a Monotonic Stack

- Any "next/previous greater/previous smaller element" question, for every element in an array, all at once — a monotonic stack answers all `n` of these in one linear pass, where a naive per-element search would cost `O(n^2)`.
- Problems phrased around "how far until a bigger/smaller value" (Daily Temperatures) — track indices, resolve distances on pop.
- Problems built on the idea of a "largest rectangle that fits under a skyline" (Largest Rectangle in Histogram) — an increasing stack of indices identifies, for each bar, exactly how far it could expand left and right before hitting something shorter.
- Stock span-style problems (how many consecutive prior days had a price less than or equal to today) — a decreasing stack of indices, similar in shape to Previous Greater Element.
- Any greedy "remove some elements to make the rest as small/large/lexicographically optimal as possible while preserving relative order" problem (e.g., Remove Duplicate Letters, Create Maximum Number) — these use a monotonic stack as the mechanism for the greedy removal itself, popping characters that can safely be removed and replaced by a better one appearing later.

A useful signal: if a problem's naive solution is "for each element, scan forward/backward until you find X," and the array can be large, a monotonic stack is very likely to convert that into a single linear pass.

## 8. Complexity

- **Time: `O(n)` amortized**, despite the nested loop (`for` plus an inner `while`) appearing to suggest `O(n^2)`. The key fact: **every element is pushed onto the stack exactly once, and popped at most once**, across the *entire* run of the algorithm — not once per outer-loop iteration. Since the total number of pops across all iterations combined cannot exceed the total number of pushes (`n`), the inner `while` loop's cost sums to `O(n)` over the whole algorithm, not `O(n)` per outer iteration.
- **Space: `O(n)`** for the stack in the worst case (e.g., a strictly increasing array being fed into a decreasing stack never pops anything until the very end, leaving all `n` elements on the stack simultaneously at some point).

## 9. Common Pitfalls

- **Wrong comparison operator for strict vs. non-strict.** Using `<=`/`>=` when the problem wants "greater-or-equal counts as a match" (should be `<`/`>`), or vice versa — see the strict/non-strict discussion in section 2. This bug only manifests on inputs with duplicate values, making it easy to miss during testing.
- **Popping in the wrong direction relative to the traversal.** A decreasing stack paired with a left-to-right traversal finds *previous* greater elements, not *next* greater elements — mixing up which of the four combinations from section 3 the problem actually needs is a common source of a solution that looks reasonable but answers a subtly different question.
- **Pushing values when indices were needed** (or the reverse). Any problem asking for a distance, a count of elements, or anything other than the compared value itself needs indices on the stack, with the value looked up via `nums[index]` — see section 6.
- **Forgetting the circular wraparound requires exactly `2n` iterations, not more.** Iterating further than `2n - 1` does not help — by the time the first pass (`i` from `n` to `2n-1`) completes, the stack already contains everything relevant from one full lap; the second pass (`i` from `0` to `n-1`) is what produces the final correct answers, and continuing beyond that only repeats work without changing any results.
- **Assuming a monotonic stack works for all "next greater" style problems unconditionally.** It requires the "irrelevance" argument from section 4 to actually hold — that a smaller, farther candidate genuinely becomes useless once a closer, larger one appears. Problems with additional constraints (e.g., a maximum allowed distance, or a required parity/index-based condition) may invalidate this argument and require a different data structure, such as a monotonic deque with an explicit window-boundary check.

## 10. Reference Problems

- [496 - Next Greater Element I — LeetCode](https://leetcode.com/problems/next-greater-element-i/) — the non-circular foundational version from section 4.
- [503 - Next Greater Element II — LeetCode](https://leetcode.com/problems/next-greater-element-ii/) — the circular version; full verified solution in `Monotonic_Stack_Problems.md` section 1.
- [739 - Daily Temperatures — LeetCode](https://leetcode.com/problems/daily-temperatures/) — the index-stack, resolve-on-pop, distance-tracking variant from section 6.
- [84 - Largest Rectangle in Histogram — LeetCode](https://leetcode.com/problems/largest-rectangle-in-histogram/) — an increasing stack of indices used to find, for each bar, the widest rectangle it can anchor.
- [901 - Online Stock Span — LeetCode](https://leetcode.com/problems/online-stock-span/) — a streaming variant of the Previous Greater/Greater-or-Equal Element pattern.
- [402 - Remove K Digits — LeetCode](https://leetcode.com/problems/remove-k-digits/) — a greedy-removal problem where a monotonic stack is the mechanism for deciding which digits to discard.

---

*Notes: The single fact that makes every monotonic-stack problem click is the irrelevance argument in section 4 — a popped element isn't being "skipped for now," it is being declared permanently useless for everything that comes after, which is also exactly why the amortized complexity stays linear despite the nested loops.*
