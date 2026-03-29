# Sliding Window

Used for problems like: "Given an array of integers, find the maximum sum of any subarray of size k."

## Example

Consider `n = 5` and the array: `[1, 3, 5, 2, 7]`. Let `k = 2`.

Compute the first window's sum:

- Window `[1, 3]` → current_sum = 1 + 3 = 4. Set `max_sum = 4`.

Slide the window one step at a time and update the sum in `O(1)`:

current_sum = current_sum - element_leaving + element_entering

Step-by-step:

- `[3, 5]`: current_sum = 4 - 1 + 5 = 8 → `max_sum = 8`
- `[5, 2]`: current_sum = 8 - 3 + 2 = 7 → `max_sum stays 8`
- `[2, 7]`: current_sum = 7 - 5 + 7 = 9 → `max_sum = 9`

So the `maximum sum for k = 2 is 9, from the window [2, 7]`.

Complexity:

- Time: `O(n)` — each element is visited at most once.
- Space: `O(1)` — only a constant amount of extra memory is used.

C++ implementation (0-based indices):

```cpp
#include <vector>
#include <algorithm>
#include <cstddef>

long long maxSubarraySumSizeK(const std::vector<int>& arr, int k) {
    int n = static_cast<int>(arr.size());
    if (k <= 0 || k > n) return 0; // handle invalid k

    long long current_sum = 0;
    for (int i = 0; i < k; ++i) current_sum += arr[i];

    long long max_sum = current_sum;
    for (int i = k; i < n; ++i) {
        current_sum += arr[i] - arr[i - k];
        if (current_sum > max_sum) max_sum = current_sum;
    }
    return max_sum;
}

// Example usage:
// std::vector<int> arr = {1, 3, 5, 2, 7};
// long long result = maxSubarraySumSizeK(arr, 2); // result == 9
```

## Sliding Window Problems Categories:
1. Fixed Size Window
- Subarray, Substring is given along with the size of window and you have to calculate something like sum, avg, mean or could be anything.

2. Dynamic / Variable Size Window


>**Note :** The Dynamic or Variable sized Window problems are also known famously as **Two Pointer Problems**. 


# Practice Example
You are given an array `[-3, 2, 7, -1, 2, -3, 5, 8, 9]`. Find the first negative integer in every subarray of size `3`.

In this approach, the deque stores **indices** of negative numbers in the current window.
We store indices instead of values so we can quickly remove elements that move out of the window.

Process windows step-by-step:

1. Window `[-3, 2, 7]`
   - Negative indices in deque: `[0]`
   - First negative = `-3`

2. Window `[2, 7, -1]`
   - Remove index `0` because it is outside the window
   - Add index `3` because `arr[3] = -1`
   - Deque: `[3]`
   - First negative = `-1`

3. Window `[7, -1, 2]`
   - Index `3` is still inside the window
   - Deque: `[3]`
   - First negative = `-1`

4. Window `[-1, 2, -3]`
   - Index `3` is still inside the window
   - Add index `5` because `arr[5] = -3`
   - Deque: `[3, 5]`
   - First negative = `-1`

5. Window `[2, -3, 5]`
   - Remove index `3` because it leaves the window
   - Deque: `[5]`
   - First negative = `-3`

6. Window `[-3, 5, 8]`
   - Index `5` is still inside the window
   - Deque: `[5]`
   - First negative = `-3`

7. Window `[5, 8, 9]`
   - Remove index `5` because it leaves the window
   - Deque becomes empty
   - First negative = `0`

Final answer: `[-3, -1, -1, -1, -3, -3, 0]`

Algorithm (deque-based):
- Iterate `i` from `0` to `n - 1`.
- If `arr[i] < 0`, push `i` to the back of the deque.
- Remove indices from the front if they are outside the current window.
- When `i >= k - 1`, the front of the deque is the first negative in the current window; if the deque is empty, answer `0`.

Complexity:
- Time: `O(n)` — each element is pushed and popped at most once.
- Space: `O(k)` worst-case for the deque.

C++ solution:

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<long long> firstNegativeInWindow(const vector<int>& arr, int k) {
    int n = (int)arr.size();
    vector<long long> ans;
    deque<int> dq; // stores indices of negative numbers

    for (int i = 0; i < n; ++i) {
        if (arr[i] < 0) dq.push_back(i);

        // remove indices that are out of current window
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();

        if (i >= k - 1) {
            if (!dq.empty()) ans.push_back(arr[dq.front()]);
            else ans.push_back(0); // no negative in window
        }
    }
    return ans;
}

// Example usage:
// int main() {
//     vector<int> arr = {-3, 2, 7, -1, 2, -3, 5, 8, 9};
//     int k = 3;
//     vector<long long> res = firstNegativeInWindow(arr, k);
//     for (long long x : res) cout << x << " "; // prints: -3 -1 -1 -1 -3 -3 0
//     cout << '\n';
// }
```

---

# Sliding Window Median & Cost — Two Heap + Lazy Deletion

## Problem

**Sliding Window Median (CSES 1076):** For each window of size k, find the median.

**Sliding Window Cost (CSES 1077):** For each window of size k, find the minimum total cost to make all elements equal (cost = sum of absolute differences from median).

---

## Key Insight — Why Median Minimizes Cost

The optimal target value that minimizes `sum |a[i] - x|` for all elements in a window is always the **median**. This is a standard result — mean minimizes squared error, median minimizes absolute error.

---

## Key Insight — Cost Formula via LHS/RHS Split

Naive: `sum |a[i] - median|` — can't be derived from just total sum because absolute value breaks linearity.

Fix: split the window at the median into two halves.

- **Left half** (elements ≤ median): all terms are `median - a[i]`, same sign
  - Cost\_L = `lcount * median - lsum`
- **Right half** (elements ≥ median): all terms are `a[i] - median`, same sign
  - Cost\_R = `rsum - rcount * median`
- **Total cost** = Cost\_L + Cost\_R

This is exact because within each half, all differences have the same sign so absolute value is just signed arithmetic.

---

## Data Structure — Two Heaps

Maintain two heaps at all times:

| Heap | Type | Contains | Size |
|------|------|----------|------|
| L (lpq) | max-heap | smaller half including median | `⌈k/2⌉` |
| R (rpq) | min-heap | larger half | `⌊k/2⌋` |

**Invariant:** every element in L ≤ every element in R. Median = `L.top()`.

**Size rule:** `|L| = (k+1)/2`, `|R| = k/2` — works for both even and odd k with no special casing.

> **Even k note:** both middle values give the same total cost, so always picking L.top() (lower median) is valid.

Each heap also tracks:
- `lsum`, `rsum` — running sums of live elements
- `lcount_live`, `rcount_live` — count of live (non-ghost) elements

---

## Lazy Deletion

Standard heaps don't support arbitrary deletion. When an element leaves the window, mark it as deleted in a map instead of removing it physically. Evict ghosts only when they surface at the top during rebalancing.

**Critical: use two separate delete maps — `delL` for L, `delR` for R.**

Using a single shared map causes **duplicate cross-cancellation**: if value `5` exists in both heaps and you mark one for deletion, the ghost may be evicted from the wrong heap during cleaning.

```
delL[val]++  →  evicted only during clean_lpq
delR[val]++  →  evicted only during clean_rpq
```

Sum adjustments happen **immediately at lazy-delete time**, not when the ghost is physically evicted.

---

## Operation Order Per Slide (Critical)

Getting this order wrong corrupts state:

```
1. clean_lpq, clean_rpq        — ensure tops are valid before any decisions
2. decide heap membership      — use rpq.top() as boundary: if outgoing >= min(R), it's in R, else L
3. lsum or rsum -= outgoing    — immediate sum correction
4. lcount_live or rcount_live  — immediate live count decrement
5. delL or delR += 1           — mark in correct heap's map
6. add incoming element        — compare with lpq.top() to route to L or R
7. balance()                   — restore |L| = ⌈k/2⌉, |R| = ⌊k/2⌋
8. clean_lpq                   — ensure median read is from a live element
9. read lpq.top() for median / compute cost
```

---

## Balance Function Logic

```
if lcount_live < lcount:
    while lcount_live != lcount:
        clean_rpq top (evict ghosts — no sum change)
        move rpq.top() to lpq
        rsum -= ele, lsum += ele
        rcount_live--, lcount_live++

if lcount_live > lcount:
    while lcount_live != lcount:
        clean_lpq top (evict ghosts — no sum change)
        move lpq.top() to rpq
        lsum -= ele, rsum += ele
        lcount_live--, rcount_live++
```

Ghost eviction during clean touches **no sums and no live counts** — those were already adjusted at lazy-delete time.

---

## Simulation Example — k=3 (odd), array `[2, 4, 3, 5, 8, 1]`

`|L| = 2, |R| = 1`, median = L.top()

**Window [2,4,3]:** After insert + balance → L:[3,2], R:[4]
- median=3, cost = (2×3−5) + (4−1×3) = **2**

**Slide remove 2, add 5:** delL[2]++, lcount_live--. Add 5→R. Rebalance pulls 4 to L.
- L:[4,3], R:[5], median=4, cost = (2×4−7) + (5−1×4) = **2**

**Slide remove 4, add 8:** delL[4]++, lcount_live--. Add 8→R. Rebalance pulls 5 to L.
- L:[5,3], R:[8], median=5, cost = (2×5−8) + (8−1×5) = **5**

---

## Complexity

- Time: `O(n log k)` — each element inserted and deleted once, heap ops are O(log k)
- Space: `O(n)` — heaps hold at most O(n) ghost elements total across all slides

---

## C++ Implementation — Sliding Window Median (CSES 1076)

```cpp
void clean_lpq(priority_queue<int>& lpq, map<int,int>& delL) {
    while (!lpq.empty() && delL[lpq.top()] > 0) {
        delL[lpq.top()]--;
        lpq.pop();
    }
}

void clean_rpq(priority_queue<int,vector<int>,greater<int>>& rpq, map<int,int>& delR) {
    while (!rpq.empty() && delR[rpq.top()] > 0) {
        delR[rpq.top()]--;
        rpq.pop();
    }
}

void balance(priority_queue<int>& lpq, priority_queue<int,vector<int>,greater<int>>& rpq,
             map<int,int>& delL, map<int,int>& delR,
             int lcount, int& lcount_live, int& rcount_live) {
    if (lcount_live < lcount) {
        while (!rpq.empty() && lcount_live != lcount) {
            clean_rpq(rpq, delR);
            if (rpq.empty()) break;
            int ele = rpq.top(); rpq.pop();
            rcount_live--; lpq.push(ele); lcount_live++;
        }
    }
    if (lcount_live > lcount) {
        while (!lpq.empty() && lcount_live != lcount) {
            clean_lpq(lpq, delL);
            if (lpq.empty()) break;
            int ele = lpq.top(); lpq.pop();
            lcount_live--; rpq.push(ele); rcount_live++;
        }
    }
}
```

---

## C++ Implementation — Sliding Window Cost (CSES 1077)

Same structure as median but additionally track `lsum` and `rsum`:

```cpp
// cost for current window:
ll cost = (ll)lcount * lpq.top() - lsum + rsum - (ll)rcount * lpq.top();
```

> **Gotcha:** use `(ll)` cast before multiplying `lcount * lpq.top()` to avoid int overflow when values reach 1e9.

---

## Common Bugs Checklist

| Bug | Symptom | Fix |
|-----|---------|-----|
| Single shared delete map | Negative costs, wrong medians with duplicates | Use `delL` and `delR` separately |
| Ghost eviction adjusts sums | Sum corruption accumulates over time | Clean functions only pop, never touch sums |
| Lazy delete before `add` uses stale top | Wrong heap membership for outgoing element | Clean both tops before the boundary check |
| `lcount_live` not decremented on delete | Balance loop runs incorrectly | Decrement live count immediately at lazy-delete |
| `ceil(k/2)` with integer k | Always computes floor | Use `(k+1)/2` |
| `rpq.pop()` missing after move in balance | Element lives in both heaps simultaneously | Always pop after reading top |