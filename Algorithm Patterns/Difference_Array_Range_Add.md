# Algorithmic Pattern: Difference Array

## Overview
**Name:** Difference Array (also called prefix-difference trick / Range Add)

## What it is
A constant-time-per-update technique for applying additive updates to ranges. Instead of incrementing every element in `[L, R]`, you update two endpoints in an auxiliary array `diff[]` and later compute the actual array by taking a prefix sum.

## When to use
- Many range-add queries followed by computing the final array (or many point queries after all updates).
- Counting overlaps over integer time/indices (e.g. how many intervals cover time `t` for each `t`).
- Problems where Q (number of updates) is large and naive O(range_length) updates would TLE.

## How it works
To add value `v` to every element in `A[L..R]`:
1. `diff[L] += v`
2. `diff[R+1] -= v`

After processing all updates, reconstruct `A` with a prefix sum:
```pseudo
cur = 0
for i = 0..N-1:
    cur += diff[i]
    A[i] = cur
```

## Pseudocode

```pseudo
initialize diff[0..MAX_TIME+1] = 0
for each update (L, R, v):
    diff[L] += v
    diff[R+1] -= v

// Collapse into actual values
cur = 0
for t from 0 to MAX_TIME:
    cur += diff[t]
    A[t] = cur
```

## C++ Snippet

```cpp
vector<long long> diff(MAXT + 2, 0);
for each interval [L, R]:
    diff[L] += 1;
    diff[R + 1] -= 1;

long long cur = 0;
for (int t = 0; t <= MAXT; ++t) {
    cur += diff[t];
    // cur is the number of intervals covering time t
}
```

## Complexity
- **Each range update:** O(1)
- **Reconstructing final values:** O(MAXT)
- **Total Time:** O(Q + MAXT) where Q is the number of updates
- **Space:** O(MAXT)

## Worked Example
**Problem:** `Accomplice` (N = 3 suspects, Crime duration D = 2)

Intervals of valid start times for a suspect who is in mansion `[S, T]` are `[S, T - D]`.
- Person 1: `[9,17]` ➔ valid starts `[9,15]`
- Person 2: `[10,12]` ➔ valid starts `[10,10]`
- Person 3: `[13,20]` ➔ valid starts `[13,18]`

**Apply diff updates:**
```text
index:    8  9  10 11 12 13 14 15 16 17 18 19
initial : 0  0   0  0  0  0  0  0  0  0  0  0
P1(+1@9): 0 +1   0  0  0  0  0  0 -1  0  0  0 
P2(+1@10):0 +1  +1 -1  0  0  0  0 -1  0  0  0
P3(+1@13):0 +1  +1 -1  0 +1  0  0 -1  0  0 -1
```

**Take prefix sums to get coverage count:**
```text
time:      8  9 10 11 12 13 14 15 16 17 18 19
coverage:  0  1  2  1  1  2  2  2  1  1  1  0
```

For each time `t`, culprit pairs = `coverage * (coverage - 1) / 2`. Summing those over `t` gives the answer.

## Common Pitfalls
- **Off-by-one errors:** Remember to update `diff[R+1]`, not `diff[R]`.
- **Array size:** Choose `MAXT` large enough (e.g., times up to 1e6). Allocate `MAXT + 5` to be safe.
- **Overflows:** Use 64-bit integers (`long long`) for counts and final sums to avoid overflow.

## Variants & Related Patterns
- Difference array + offline processing (apply updates only for relevant ranges).
- When updates are not additive but min/max, consider segment trees or lazy propagation.

## Reference Problems
- [D - Accomplice](https://atcoder.jp/contests/abc462/tasks/abc462_d)
- [D - Accomplice (Editorial)](https://atcoder.jp/contests/abc462/tasks/abc462_d/editorial)

---

*Notes: The difference-array trick is extremely useful for many interval counting problems where you only need the final aggregated counts or coverage per integer coordinate/time. When coordinates are large but sparse, combine with coordinate compression to reduce `MAXT`.*
