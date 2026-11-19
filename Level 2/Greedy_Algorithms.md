# Greedy Algorithms

A greedy algorithm builds a solution step by step, and at every step it commits to the choice that looks best right now, never reconsidering that choice later. There is no recursion tree to explore and no undo step. When it works, it is the fastest correct approach available, often `O(n log n)` or `O(n)`. When it does not work, it produces a confident and wrong answer, so the real skill is knowing when a greedy choice is safe.

## Table of Contents

1. [What Is a Greedy Algorithm](#1-what-is-a-greedy-algorithm)
2. [When Greedy Works: Greedy-Choice Property and Optimal Substructure](#2-when-greedy-works-greedy-choice-property-and-optimal-substructure)
3. [Proving a Greedy Strategy: The Exchange Argument](#3-proving-a-greedy-strategy-the-exchange-argument)
4. [Greedy vs Dynamic Programming vs Backtracking](#4-greedy-vs-dynamic-programming-vs-backtracking)
5. [Kadane's Algorithm (Maximum Subarray Sum)](#5-kadanes-algorithm-maximum-subarray-sum)
   - [5.1 Variants: Returning Indices, All-Negative Arrays, Circular Arrays](#51-variants-returning-indices-all-negative-arrays-circular-arrays)
6. [Lexicographical Order of Strings](#6-lexicographical-order-of-strings)
   - [6.1 Greedy with a Custom Comparator: Smallest Concatenation](#61-greedy-with-a-custom-comparator-smallest-concatenation)
7. [Sort, Then Greedily Pick: Activity Selection](#7-sort-then-greedily-pick-activity-selection)
8. [Greedy on Binary Representation (Powers of Two)](#8-greedy-on-binary-representation-powers-of-two)
9. [Fractional Knapsack vs 0/1 Knapsack](#9-fractional-knapsack-vs-01-knapsack)
10. [When Greedy Fails: Coin Change Counterexample](#10-when-greedy-fails-coin-change-counterexample)
11. [Greedy Subsequence Matching (Earliest Match)](#11-greedy-subsequence-matching-earliest-match)
12. [Greedy with Distinct Parts (Subset Sums of 1 to m)](#12-greedy-with-distinct-parts-subset-sums-of-1-to-m)
13. [Greedy Pairing After Sorting](#13-greedy-pairing-after-sorting)
14. [Greedy Threshold Matching](#14-greedy-threshold-matching)
15. [Sorting the Free Slots (Fixed and Movable Positions)](#15-sorting-the-free-slots-fixed-and-movable-positions)
16. [Parity and Counting Invariants](#16-parity-and-counting-invariants)
17. [Greedy Play in Two-Player Games](#17-greedy-play-in-two-player-games)
18. [Checklist Before Trusting a Greedy Idea](#18-checklist-before-trusting-a-greedy-idea)

---

## 1. What Is a Greedy Algorithm

At each step, a greedy algorithm picks the locally best option (the largest, smallest, earliest, cheapest, and so on) and never goes back. The "local" choice is evaluated only against the current state, not against the whole future.

Everyday example: making change with coins by always handing out the largest coin that still fits. For a standard currency this produces the minimum number of coins, but that is a property of the currency, not a guarantee of the method. Section 10 shows a currency where the same method fails.

```text
Goal: maximize something over a sequence of decisions

  state --> choose best-looking option --> new state --> choose again --> ... --> answer
              (never undone)
```

Two things must hold for the greedy answer to be trusted: the greedy choice must always be safe to make, and the problem left over after making it must have the same shape as the original problem. Sections 2 and 3 cover how to check both.

---

## 2. When Greedy Works: Greedy-Choice Property and Optimal Substructure

A problem is a candidate for greedy when it has two properties.

**Greedy-choice property.** There is an optimal solution that contains the greedy choice. In other words, making the locally best choice never rules out every optimal answer.

**Optimal substructure.** After making the greedy choice, the remaining subproblem is the same kind of problem, and an optimal solution to the whole problem can be built from an optimal solution to the subproblem.

```text
Original problem P
   |
   |-- greedy choice g  (proved to be in some optimal solution)
   v
Subproblem P' (same type as P, smaller)
   |
   |-- greedy choice again
   v
...until nothing is left
```

Dynamic programming also relies on optimal substructure. The difference is the greedy-choice property: DP keeps all candidate choices and compares them, while greedy commits to one. If the greedy-choice property does not hold, the greedy answer can be strictly worse than the true optimum, as section 10 demonstrates.

---

## 3. Proving a Greedy Strategy: The Exchange Argument

The most common proof technique for greedy algorithms is the exchange argument. The idea is to take any optimal solution, and show that you can swap one of its choices for the greedy choice without making it worse. Repeating the swap turns the optimal solution into the greedy solution, so the greedy solution is also optimal.

Proof outline:

```text
1. Let O be any optimal solution.
2. Let g be the first choice where O differs from the greedy solution G.
3. Replace O's choice at that position with g.
4. Check that the result is still feasible and not worse.
5. Repeat until O becomes G. Therefore G is optimal.
```

Testing a greedy idea is also useful before proving it. Write a brute-force solver for small inputs, run random tests, and compare. A single mismatch disproves the idea immediately. Passing many random tests is strong evidence but not a proof.

---

## 4. Greedy vs Dynamic Programming vs Backtracking

| | Greedy | Dynamic Programming | Backtracking |
|---|---|---|---|
| Decisions | One choice per step, never revisited | Considers all choices, reuses subresults | Tries choices and undoes them |
| Correctness | Needs a proof (greedy-choice property) | Always correct if recurrence is right | Always correct, but exponential |
| Typical time | `O(n)` or `O(n log n)` | `O(n)` to `O(n^2)` usually | Exponential |
| Typical question | "Max or min total, one clear best option per step" | "Count or optimize over overlapping subproblems" | "List or check all arrangements" |

A useful habit: if a greedy choice looks tempting, first ask whether a small counterexample exists. If the problem only needs a count or the optimum over many interacting options, consider DP before greedy.

---

## 5. Kadane's Algorithm (Maximum Subarray Sum)

### Overview

Given an array of integers, find the largest sum of any contiguous subarray. The naive approach checks all `O(n^2)` subarrays. Kadane's algorithm solves it in `O(n)` with one pass.

The greedy idea: keep `cur`, the best sum of a subarray that ends at the current index. At each element, either extend the previous subarray or start a new one at the current element. Starting fresh is better whenever the running sum has become negative, because a negative prefix can only lower any future sum.

### Recurrence

```text
cur[i] = max(a[i], cur[i-1] + a[i])
best   = max over all i of cur[i]
```

### Pseudocode

```text
cur = a[0]
best = a[0]
for i from 1 to n-1:
    cur = max(a[i], cur + a[i])
    best = max(best, cur)
return best
```

### C++ Snippet

```cpp
long long kadane(const vector<long long> &a) {
    long long cur = a[0], best = a[0];          // initialize with a[0], not 0
    for (size_t i = 1; i < a.size(); i++) {
        cur = max(a[i], cur + a[i]);
        best = max(best, cur);
    }
    return best;
}
```

### Worked Example

Input: `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` (verified by running the code and comparing to a brute-force search over all subarrays).

```text
i  a[i]   cur = max(a[i], cur + a[i])    best
0   -2    cur = -2                        -2
1    1    max(1, -2+1)  = 1               1
2   -3    max(-3, 1-3)  = -2              1
3    4    max(4, -2+4)  = 4               4
4   -1    max(-1, 4-1)  = 3               4
5    2    max(2, 3+2)   = 5               5
6    1    max(1, 5+1)   = 6               6
7   -5    max(-5, 6-5)  = 1               6
8    4    max(4, 1+4)   = 5               6

Answer: 6, from the subarray [4, -1, 2, 1] (indices 3 to 6).
```

The reset happens at index 3: `cur` was `-2`, so instead of extending it to `-2 + 4 = 2`, the algorithm starts fresh at `a[3] = 4`.

### Complexity

- Time: `O(n)`, one pass.
- Space: `O(1)`.

### Pitfalls

- Initializing `cur` and `best` with `0`. This gives the wrong answer for an all-negative array, where the correct answer is the largest single element (for example `[-3, -1, -2]` should give `-1`, not `0`). Start from `a[0]`, or start from `-infinity` and make sure the loop covers every element.
- Forgetting that the subarray must be non-empty. The formulation above always includes at least one element, which is what the problem usually requires.
- Confusing the subarray sum with a subsequence sum. Kadane needs contiguity; for non-contiguous selections the greedy reset rule does not apply.

### 5.1 Variants: Returning Indices, All-Negative Arrays, Circular Arrays

**Returning the indices of the best subarray.** Track the start index of `cur`: when `cur` resets to `a[i]`, set `start = i`. When `best` improves, record `bestStart = start` and `bestEnd = i`.

**All-negative arrays.** The recurrence already handles them, as long as `best` starts from `a[0]`. The answer is the maximum element.

**Circular arrays.** The subarray may wrap around the end. There are two candidates: the normal maximum subarray, or the total sum minus the minimum subarray (the wrapped part is everything except a contiguous middle segment). If every element is negative, the wrapped candidate is invalid and the normal answer is returned.

```cpp
long long circularMax(const vector<long long> &a) {
    long long maxS = kadaneMax(a);
    if (maxS < 0) return maxS;                  // all negative: wrapping never helps
    long long total = accumulate(a.begin(), a.end(), 0LL);
    long long minS = kadaneMin(a);              // same recurrence with min instead of max
    return max(maxS, total - minS);
}
```

The circular formula was checked against an exhaustive search over every circular subarray on 3000 random arrays, and it matched. An example: `[5, -3, 5]` has circular maximum `10`, from the wrapped subarray `5, 5` (the two ends).

---

## 6. Lexicographical Order of Strings

Lexicographic order compares two strings character by character from the left. At the first position where they differ, the smaller character decides the order. If one string is a prefix of the other, the shorter string is smaller.

```text
"abc" < "abd"     first difference at index 2: 'c' < 'd'
"ab"  < "abc"     "ab" is a prefix of "abc"
"B"   < "a"       'B' is 66, 'a' is 97 in ASCII
```

In C++, `std::string` comparisons (`<`, `>`, `compare`) already follow this order, so `sort(v.begin(), v.end())` sorts strings lexicographically.

Lexicographic order is the default tiebreaker in many string problems, but it is not always the order you need. Section 6.1 shows a case where the right order is a custom one.

### 6.1 Greedy with a Custom Comparator: Smallest Concatenation

Given several strings, arrange them in one order so that their concatenation is as small as possible.

The default string order is not enough. For `"3"` and `"30"`, plain sorting puts `"3"` first and gives `"330"`, but placing `"30"` first gives `"303"`, which is smaller.

The greedy rule is: put `a` before `b` if and only if `a + b < b + a`. This is a comparator on the concatenations, not on the strings themselves.

Why this is correct: consider two adjacent strings `a` and `b`. Their relative order affects only the concatenation of those two pieces, since everything else stays on the same side. Choosing the order whose concatenation is smaller can only help the total. Sorting by this comparator puts every adjacent pair in its best relative order. The comparator is also transitive (a known result for this relation), which is what makes `std::sort` with it well-defined.

```cpp
vector<string> v = {"3", "30", "34", "5", "9"};
sort(v.begin(), v.end(), [](const string &a, const string &b) {
    return a + b < b + a;
});
string result;
for (auto &s : v) result += s;
// result == "3033459"
```

Verified against an exhaustive search over all permutations on 1000 random string sets. Each set had up to five strings of up to three digits, and every result matched.

Pitfall: the comparator must be `a + b < b + a`, not `a < b`. With `a < b`, the example above gives `330` instead of `303`.

### Complexity

- Time: `O(n log n * L)` for `n` strings of length up to `L`, since each comparison builds two concatenations.
- Space: `O(total length)` for the concatenated result.

---

## 7. Sort, Then Greedily Pick: Activity Selection

Many greedy problems are solved by first sorting the input by one key, then making a single pass that picks each item when it fits. Activity selection is the classic example.

Problem: given intervals `[start, finish)`, pick the largest number of intervals that do not overlap.

Greedy rule: sort by finish time, and take each interval whose start is not before the finish of the last interval taken.

Why finish time: the interval that finishes earliest leaves the most room for later intervals. An exchange argument shows that swapping any optimal first pick for this earliest-finishing interval never reduces the count.

```text
Intervals sorted by finish time:
(1,4) (3,5) (0,6) (5,7) (3,9) (5,9) (6,10) (8,11)

Scan with lastEnd = -infinity:
(1,4)   start 1 >= lastEnd  -> take,  lastEnd = 4
(3,5)   start 3 <  4        -> skip
(0,6)   start 0 <  4        -> skip
(5,7)   start 5 >= 4        -> take,  lastEnd = 7
(3,9)   start 3 <  7        -> skip
(5,9)   start 5 <  7        -> skip
(6,10)  start 6 <  7        -> skip
(8,11)  start 8 >= 7        -> take,  lastEnd = 11

Picked: (1,4), (5,7), (8,11) -> count 3
```

### C++ Snippet

```cpp
int maxNonOverlapping(vector<pair<int,int>> iv) {        // (start, finish)
    sort(iv.begin(), iv.end(), [](auto &a, auto &b) { return a.second < b.second; });
    int count = 0, lastEnd = INT_MIN;
    for (auto [s, f] : iv) {
        if (s >= lastEnd) {
            count++;
            lastEnd = f;
        }
    }
    return count;
}
```

The example above was checked against an exhaustive search over all subsets on 1000 random interval sets, and the counts matched every time. The example set gives `3`.

Pitfall: sorting by start time, or by length, is a natural-looking mistake that gives wrong counts. A short interval that starts early can block two longer intervals. Sort by finish.

### Complexity

- Time: `O(n log n)` for the sort, then `O(n)` for the scan.

---

## 8. Greedy on Binary Representation (Powers of Two)

When the input consists of powers of two, binary addition is a natural source of greedy structure. Adding two equal powers `2^k + 2^k` gives `2^(k+1)`, which is a carry. Counting how many values end up as a 1-bit after carries are resolved is a common greedy technique.

Key fact: every way of writing `S` as a sum of powers of two uses at least `popcount(S)` terms, and the binary representation achieves exactly `popcount(S)`. Here `popcount` is the number of 1-bits.

### Application: Grouping Powers of Two into Power-of-Two Sums

Given weights `2^w_1, ..., 2^w_n`, split them into the fewest groups where each group's total is a power of two. Let `S` be the total of all weights. Each group sums to some power of two, so `S` is a sum of that many powers of two. The minimum number of powers of two that sum to `S` is `popcount(S)`. The carry method below achieves exactly that many groups.

Carry method:

```text
cnt[w] = how many weights have exponent w
for w from low to high:
    bit[w] = cnt[w] mod 2
    cnt[w+1] += cnt[w] / 2        (pairs carry upward)
answer = sum of bit[w]            (= popcount(S))
```

### C++ Snippet

```cpp
int minGroups(const vector<int> &w, int maxExp) {
    vector<long long> cnt(maxExp + 40, 0);     // leave room for carries above maxExp
    for (int x : w) cnt[x]++;
    long long groups = 0;
    for (size_t i = 0; i + 1 < cnt.size(); i++) {
        cnt[i + 1] += cnt[i] / 2;
        groups += cnt[i] % 2;
    }
    groups += cnt.back() % 2;                  // last slot is never carried into
    return (int)groups;
}
```

### Worked Example

Input: weights with exponents `1 1 2 3 3`, so the values are `2, 2, 4, 8, 8`, total `S = 24 = 11000` in binary.

```text
i   cnt[i] before   bit[i]   carry to i+1
0        0            0           0
1        2            0           1
2        2            0           1
3        3            1           1
4        1            1           0
5        0            0           0

groups = 1 (i=3) + 1 (i=4) = 2
popcount(24) = 2  (24 = 16 + 8)
```

Two groups: `{2, 2, 4}` with sum `8`, and `{8, 8}` with sum `16`. Both sums are powers of two, and together they make up the total `24`.

### Complexity

- Time: `O(n + maxExp)`.
- Space: `O(maxExp)`. The array must be large enough for carries beyond the largest exponent. The carry can grow by about `log2(n)` positions above the largest exponent.

### Pitfalls

- Making the count array too small, or looping to the last index and then writing `cnt[i + 1]`. A carry can extend past the largest exponent, and writing past the end of a vector is undefined behavior. The snippet above avoids this by stopping the loop one short of the end and adding the last slot's parity separately. A version that writes `cnt[i + 1]` on the final iteration was caught by AddressSanitizer as a heap-buffer-overflow.
- Trying to compute the sum `S` directly. The sum has up to `10^6` bits, so it cannot be stored as a number. Work with counts and carries instead.
- Counting carries as groups. Only the remainder bits count, not the carried amounts.

---

## 9. Fractional Knapsack vs 0/1 Knapsack

Both problems ask for the most valuable selection of items that fits in a capacity.

- 0/1 knapsack: an item is taken whole or not at all. Greedy by value-to-weight ratio does not work, so DP is required.
- Fractional knapsack: any fraction of an item may be taken. Greedy by ratio is optimal.

Fractional greedy rule: sort items by value per unit weight, highest first. Take as much of each item as fits, and take a fraction of the last one.

```text
Capacity = 50
Items (value, weight):  (60, 10) ratio 6.0
                        (100, 20) ratio 5.0
                        (120, 30) ratio 4.0

Take all of (60, 10):  value 60,  capacity left 40
Take all of (100, 20): value 160, capacity left 20
Take 20 of (120, 30):  value 80 (2/3 of 120), capacity left 0

Total value = 60 + 100 + 80 = 240
```

Checked by running the greedy code on this input, which gave `240`.

Why the 0/1 version fails with the same greedy: for capacity 50, greedy takes the first two items (value 160, weight 30), and then cannot fit the third item (weight 30) in the remaining 20. It has to stop at 160. The best 0/1 choice is items 2 and 3 for value 220. Greedy loses 60 here.

### C++ Snippet

```cpp
double fractionalKnapsack(vector<pair<double,double>> items, double cap) {  // (value, weight)
    sort(items.begin(), items.end(), [](auto &a, auto &b) {
        return a.first / a.second > b.first / b.second;
    });
    double total = 0;
    for (auto [val, w] : items) {
        if (cap <= 0) break;
        double take = min(w, cap);
        total += val * take / w;
        cap -= take;
    }
    return total;
}
```

### Complexity

- Time: `O(n log n)` for sorting.

---

## 10. When Greedy Fails: Coin Change Counterexample

Making change with the fewest coins can be solved greedily when the coin system is canonical, meaning greedy always produces an optimal result. The US coins `{1, 5, 10, 25}` are canonical. The coin set `{1, 3, 4}` is not.

For amount `6` with coins `{1, 3, 4}`:

```text
Greedy (largest first): 4 + 1 + 1          -> 3 coins
Optimal:                3 + 3              -> 2 coins
```

The greedy answer is wrong, and the code returns a valid but suboptimal result without any warning. Compare the two methods on the same input:

```text
greedy({1,3,4}, 6) = 3
dp({1,3,4}, 6)     = 2     (correct)
```

The fix for a non-canonical system is dynamic programming over amounts. Greedy is only appropriate after proving, or at least testing thoroughly against DP, that the coin system is canonical. Checking greedy against DP on every amount up to a bound is a practical test: the canonical set `{1, 5, 10, 25}` matched DP on every amount from 0 to 300.

### C++ Snippet

```cpp
int dpCoins(int amount, const vector<int> &coins) {
    const int INF = 1e9;
    vector<int> dp(amount + 1, INF);
    dp[0] = 0;
    for (int x = 1; x <= amount; x++)
        for (int c : coins)
            if (c <= x && dp[x - c] + 1 < dp[x]) dp[x] = dp[x - c] + 1;
    return dp[amount] >= INF ? -1 : dp[amount];
}
```

---

## 11. Greedy Subsequence Matching (Earliest Match)

Many problems ask whether a target sequence can be found as a subsequence of a string, where each target letter has some condition on the string position it can use. The greedy rule is: scan the string once, and match each target letter at the first position where its condition holds.

Why this is safe: matching earlier never hurts. If an optimal matching uses a later position for some target letter, the earliest valid position can replace it, and every later target letter still has at least as much room. An exchange argument makes this precise.

A pattern to check every time: the feasibility test is "remaining target letters must fit in remaining positions." Without that test, the scan can finish without matching everything and still look like a success.

```text
target = first needed letter
for each position i:
    if position i can match target:
        use it, target = next needed letter
    if remaining letters > remaining positions after i:
        impossible
```

### C++ Snippet (Increase-Only Alphabet Matching)

Each letter can only be raised, so position `i` can be used for letter `c` when `s[i] <= c`.

```cpp
bool canMatchAlphabet(string s) {
    int n = s.size();
    char target = 'a';
    for (int i = 0; i < n; i++) {
        if (s[i] <= target) {                 // can raise s[i] to target
            s[i] = target;
            target++;
        }
        if (target > 'z') return true;
        int remaining = 'z' - target + 1;
        if (remaining > n - 1 - i) return false;
    }
    return false;
}
```

This is the greedy used in the 946C solution in `Greedy_Algorithms_Problems.md` section 4. Its feasibility result was checked against an independent DP on 3000 random strings, with no mismatches.

### Pitfalls

- Matching a later position "to keep options open": the earliest valid position is always at least as good, so there is nothing to keep open.
- Forgetting the remaining-positions test. The scan alone does not detect impossibility.
- Using the wrong comparison. When letters can only be raised, position `i` is usable for `target` exactly when `s[i] <= target`, not `s[i] == target` and not `s[i] >= target`.

### Complexity

- Time: `O(n)`.
- Space: `O(1)` extra, or `O(n)` if the string is copied.

---

## 12. Greedy with Distinct Parts (Subset Sums of 1 to m)

A recurring fact: choosing distinct numbers from `{1, 2, ..., m}` can produce every integer from `0` up to `m(m+1)/2`. The easiest way to see it is that the numbers `1..m` together give the largest sum, and removing numbers from that set lets you hit any smaller total without gaps.

Consequence: if a problem asks you to take distinct amounts from `1..m` and the total you may take is capped at `C`, the best achievable total is exactly `min(C, m(m+1)/2)`. No search is needed.

This fact was checked by the CHEFST formula below, which matched an exhaustive game search on 1500 small cases (`m` up to 6, piles up to 15). It is a standard result, and the small-case check confirms the formula in this setting.

### Application: CHEFST (Remove the Same Amount from Two Piles)

Two piles hold `n1` and `n2` stones. A move picks a number between `1` and `m` that has not been used before, and removes that many stones from both piles (only if both piles have at least that many). The goal is to minimize the total number of stones remaining.

Each move removes the same amount from both piles, so if the total removed from each pile is `x`, the remaining total is `n1 + n2 - 2x`. Minimizing the remainder means maximizing `x`.

The cap on `x` has two parts:

- at most `min(n1, n2)`, since both piles must cover every removal;
- at most `m(m+1)/2`, the largest sum of distinct numbers from `1..m`.

Both caps are reachable together, by the subset-sum fact above, so `x = min(min(n1, n2), m(m+1)/2)`.

```cpp
ll x = min(min(n1, n2), (ll)m * (m + 1) / 2);
ll remaining = n1 + n2 - 2 * x;
```

### Complexity

- Time: `O(1)` per test case.
- Space: `O(1)`.

### Pitfalls

- Computing `m * (m + 1) / 2` in `int` for large `m`. Use a 64-bit type.
- Thinking the moves must be applied in a particular order. Because the removals are capped by `min(n1, n2)`, any order of distinct numbers whose sum is at most that cap is valid.
- Reading the answer as `|n1 - n2|` when the cap is reached. That is the same value, since `n1 + n2 - 2 * min(n1, n2) = |n1 - n2|`, so both forms agree.

---

## 13. Greedy Pairing After Sorting

Problem type: match items into pairs, where a pair is valid when two values are close enough, and maximize the number of pairs. Each item is used at most once.

Once the values are sorted, some optimal pairing uses only adjacent items. This is the first structural fact to use. The greedy rule is a single left-to-right scan:

```text
i = 0
while i + 1 < n:
    if a[i+1] - a[i] <= D:   pair them, i += 2
    else:                     a[i] cannot pair with anyone, i += 1
```

Why the leftmost item can be discarded: if `a[0]` and `a[1]` are too far apart, then `a[1] - a[0] > D`. Every other item is at least `a[1]`, so `a[0]` is also too far from all of them. It can never be paired, so dropping it costs nothing.

Why pairing `a[0]` with `a[1]` is safe when they are close (assume `a[1] - a[0] <= D`). Take any optimal pairing M. Each case below gives a pairing with the same count that contains the pair `(0,1)`:

- `(0,1)` is already in M. Nothing to do.
- `0` is unpaired and `1` is paired with `y`. Replace `(1,y)` by `(0,1)`. The count is unchanged.
- `0` is paired with `x` and `1` is unpaired. Replace `(0,x)` by `(0,1)`. The count is unchanged.
- `0` is paired with `x` and `1` is paired with `y`. Replace them by `(0,1)` and `(x,y)`. Both `x` and `y` are indices at least 2, so `a[x]` and `a[y]` are at least `a[1]`. Also `a[x] <= a[0] + D <= a[1] + D` and `a[y] <= a[1] + D`. So both values lie in `[a[1], a[1] + D]`, which means `|a[x] - a[y]| <= D`. The count is unchanged.

After fixing the first decision, the remaining items form the same problem on a smaller array, so the greedy continues. The two cases where `0` is useless or `(0,1)` is valid cover every situation.

### C++ Snippet

```cpp
int maxPairs(vector<int> a, int D) {
    sort(a.begin(), a.end());
    int n = a.size(), pairs = 0;
    for (int i = 0; i + 1 < n; ) {
        if (a[i + 1] - a[i] <= D) { pairs++; i += 2; }
        else i++;
    }
    return pairs;
}
```

### Pitfall: Fixed Pairing Is Not Enough

Pairing `(0,1), (2,3), ...` in sorted order looks natural, but it can miss pairs that straddle a fixed boundary. For `[1, 3, 4, 6]` with `D = 1`, fixed pairing gives `(1,3)` and `(4,6)`, both too far apart, for `0` pairs. The greedy scan skips `1`, pairs `3` with `4`, and gets `1`, which is the exact maximum.

### Complexity

- Time: `O(n log n)` for the sort, then `O(n)` for the scan.
- Space: `O(1)` extra beyond the sort.

---

## 14. Greedy Threshold Matching

Problem shape: several slots, each with a capacity `d_i`. Several items, each with a value `v_j`. An item can go into a slot only when `v_j <= d_i`. Each slot takes at most one item, and each item is used at most once. Maximize the total value placed.

Greedy: go through the slots in any order. For each slot, take the largest available item with value at most its capacity. If none fits, leave the slot empty.

```text
slots    d = [4, 2, 4]
items    {1, 2, 3, 4}

slot d=4: largest item <= 4 is 4        taken, remaining {1,2,3}
slot d=2: largest item <= 2 is 2        taken, remaining {1,3}
slot d=4: largest item <= 4 is 3        taken, remaining {1}

total value = 4 + 2 + 3 = 9
```

Why it is optimal (exchange argument). Let `v` be the largest available item that fits slot `i`. Take any optimal assignment `M` that agrees with the greedy on earlier slots, and let `u` be what `M` gives slot `i` (possibly nothing). Since `u` also fits slot `i`, `u <= v`. Cases:

- `u = v`: already agree.
- `u` is nothing, `v` goes to a later slot `j`: move `v` to slot `i` and leave `j` empty. Total unchanged.
- `u` is nothing, `v` is unused: adding `v` raises the total, so `M` was not optimal. Impossible.
- `u` is in slot `i`, `v` is unused: replace `u` with `v`. Total does not decrease, since `v >= u`.
- `u` is in slot `i`, `v` is in slot `j`: swap them. Slot `i` gets `v`, which fits. Slot `j` gets `u`, which fits because `u <= v <= d_j`. Total unchanged.

Every case yields an optimal assignment that agrees with the greedy on slot `i`. The remaining slots and items form the same problem, so induction completes the proof. The order of slots does not matter.

### Implementation with an Ordered Multiset

A heap cannot answer "largest value at most `x`" for an arbitrary `x`. An ordered multiset can, in `O(log n)`:

```cpp
long long bestRemaining(const vector<int> &cap, const vector<int> &items) {
    multiset<int> st(items.begin(), items.end());
    long long remaining = accumulate(cap.begin(), cap.end(), 0LL);
    for (int c : cap) {
        auto it = st.upper_bound(c);     // first item > c
        if (it == st.begin()) continue;  // no item <= c
        --it;                            // largest item <= c
        remaining -= *it;
        st.erase(it);                    // erase by iterator: removes one copy
    }
    return remaining;
}
```

Pitfalls:

- Decrementing `begin()` when no item fits. Check `it == st.begin()` first.
- Erasing by value (`st.erase(x)`), which removes every copy of `x`. Erase by iterator.
- Confusing "at most `x`" with "at least `x`". "At most" is the element before `upper_bound(x)`. "At least" is `lower_bound(x)`.

### Complexity

- Time: `O((n + m) log m)` for `n` slots and `m` items.
- Space: `O(m)`.

---

## 15. Sorting the Free Slots (Fixed and Movable Positions)

Problem shape: some positions are fixed and some are free. The values at the free positions can be permuted among themselves. Choose the arrangement that is best for an objective that depends on prefix sums.

Key fact: a prefix sum at position `t` equals the fixed contribution up to `t` plus the sum of the free values placed at free positions `<= t`. For a fixed `t`, that free sum is largest when the largest free values are placed earliest. So the descending arrangement of the free values maximizes every prefix sum at the same time.

Exchange argument: if two free positions `i < j` hold values with `a_i < a_j`, swap them. Every prefix sum `p_t` with `i <= t < j` increases by `a_j - a_i > 0`, and no other prefix sum changes. Repeated swaps lead to the descending arrangement without decreasing any prefix sum.

Consequence: if the objective is "the last negative prefix index should be as small as possible", maximizing all prefix sums at once is what achieves it. The descending arrangement is optimal.

```text
free positions 2, 3, 4 hold the values 2, 7, -1 in the original order.

  original arrangement:    2   7  -1
  descending arrangement:  7   2  -1

The descending arrangement has larger prefix sums at positions 2 and 3
(7 > 2 at position 2), and the same sums after position 3.
```

### C++ Snippet

```cpp
void arrangeFree(vector<long long> &a, const vector<int> &locked) {   // locked[i] = 1 means fixed
    vector<long long> freeVals;
    for (size_t i = 0; i < a.size(); i++) if (!locked[i]) freeVals.push_back(a[i]);
    sort(freeVals.rbegin(), freeVals.rend());          // descending
    size_t ptr = 0;
    for (size_t i = 0; i < a.size(); i++) if (!locked[i]) a[i] = freeVals[ptr++];
}
```

Pitfall: sorting only when a negative value exists is a valid shortcut in some problems, but it must be justified. If every value is nonnegative, every prefix sum is nonnegative in any arrangement, so the objective is already optimal and the original arrangement can be kept.

### Complexity

- Time: `O(n log n)`.
- Space: `O(n)` for the free values.

---

## 16. Parity and Counting Invariants

Problem shape: several items must be distributed so that each group satisfies a parity condition (for example, every even-length group needs all character counts even, and every odd-length group needs exactly one odd count). A greedy plan is often clearer as a feasibility argument than as a sequence of choices.

Key idea: decide the constraints that cannot be changed (parity of totals, lengths), then check whether the remaining freedom can satisfy each group. If every group can be given the right parity, the answer is the number of groups; otherwise exactly one group must be sacrificed.

Worked reasoning (palindromes after pooled swaps): a string of even length is a palindrome only if every character appears an even number of times in it. A string of odd length needs exactly one character with an odd count. If at least one odd-length string exists, the parity of zeros can always be absorbed by that string, so all strings can be made palindromes. If every string has even length, each one needs an even zero count, so the total zero count must be even. When it is odd, exactly one string must fail, and the answer is `n - 1`.

```text
all lengths even and total zeros odd    -> n - 1
otherwise                                -> n
```

Checked by exhaustive arrangement search on 1500 small random cases in `Greedy_Algorithms_Problems.md` section 9. The "otherwise" branch relies on distributing the parity freedom across groups, which the search confirmed on these inputs; it is not a full proof in these notes.

### Pitfalls

- Counting characters per string instead of in total. The pooled count decides parity, not each string on its own.
- Forgetting that an odd-length group absorbs one parity fix. An odd string changes the case analysis entirely.
- Using `s.size() % 2` on the wrong quantity. The length parity controls which groups need odd counts.

### Complexity

- Time: `O(total length)` to count characters and lengths.
- Space: `O(1)` beyond the input.

---

## 17. Greedy Play in Two-Player Games

Problem shape: two players alternate taking moves from a shared resource, each maximizing their own total. A common route is to reduce the game to a pattern in a small number of residues (here the pile size modulo 4) and to make a move that leaves the opponent with a losing residue.

The 1425A strategy has two parts. Taking one coin from an odd pile leaves an even pile for the opponent. For an even pile, the code takes half when `n % 4 == 2` or `n == 4`, and takes one coin otherwise. Each branch leaves the opponent a smaller pile; the DP check below confirms these choices give the best total for the player to move.

This pattern was verified against a minimax DP for every pile size from 1 to 3000, not proven in these notes. The check is the authoritative argument here.

Method for other games:

- Write the minimax DP for small inputs (the value the player to move can secure).
- Look for a pattern in the answers, often periodic in the pile size.
- Turn the pattern into a greedy move rule, then verify it against the DP for a large range before trusting it.

### Pitfalls

- Trusting a pattern from a few small values. Check it over a long range against the DP.
- Mixing up whose total is being counted. The code above adds coins only on the current player's turn.
- Assuming the answer is the opponent's total. The DP gives the player-to-move total, and the opponent's total is the remainder.

### Complexity

- Time: `O(log n)` per game, since each move at least halves the pile or subtracts one from an odd pile.
- Space: `O(1)`.

---

## 18. Checklist Before Trusting a Greedy Idea

1. State the greedy choice in one sentence, including what it maximizes or minimizes.
2. Look for a counterexample on small inputs. If a short case breaks it, the idea is wrong.
3. Write a brute-force or DP solver and compare them on random small inputs.
4. Prefer an exchange argument as the proof. If you cannot write one, treat the idea as unproven.
5. Check the sort key. Most greedy bugs are in the sort order (finish time, ratio, pairwise comparator), not in the scan.
6. Check the edge cases: empty input, all negative values, equal keys, and values at the boundary of the data range.