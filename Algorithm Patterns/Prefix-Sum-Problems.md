# Prefix Sums — Problem Notes

This file holds worked, compiled, and verified solutions to specific prefix-sum and difference-array problems. For the underlying concepts, formulas, and general technique write-ups, see `Prefix_Sums.md`.

## Table of Contents

1. [Codeforces 816B — Karen and Coffee (Difference Array + Boolean Prefix Sum)](#1-codeforces-816b--karen-and-coffee-difference-array--boolean-prefix-sum)
2. [Codeforces 295A — Greg and Array (Difference Array of a Difference Array)](#2-codeforces-295a--greg-and-array-difference-array-of-a-difference-array)
3. [AtCoder ABC179 D — Leaping Tak (Bottom-Up DP with a Suffix Sum)](#3-atcoder-abc179-d--leaping-tak-bottom-up-dp-with-a-suffix-sum)
4. [CodeChef CENS20A — 2D Difference Array for Rectangle Toggles](#4-codechef-cens20a--2d-difference-array-for-rectangle-toggles)
5. [CodeChef AGCY — Range Add of an Arithmetic Progression](#5-codechef-agcy--range-add-of-an-arithmetic-progression)

---

## 1. Codeforces 816B — Karen and Coffee (Difference Array + Boolean Prefix Sum)

### Overview

[Codeforces 816B — Karen and Coffee](https://codeforces.com/problemset/problem/816/B): there are `n` recipes, each recommending a temperature range `[l, r]` (inclusive, `1 <= l <= r <= 200000`). A temperature is called **admissible** if at least `k` recipes recommend it. There are `q` questions, each asking: how many admissible integer temperatures fall within a given range `[a, b]`?

This problem is a clean example of chaining two different prefix-sum-family techniques back to back. Answering it directly — for each query, scanning every temperature in `[a, b]` and checking how many of the `n` recipes cover it — would cost up to `O(Q * N * range)`, far too slow for the given constraints (`n, q <= 200000`, temperatures up to `200000`). The actual solution needs two separate ideas stacked on top of each other:

1. A **difference array** to compute, for every single temperature, how many recipes recommend it — without scanning every recipe's range for every temperature.
2. A **prefix sum over a derived boolean array** to answer "how many admissible temperatures are in `[a, b]`?" in `O(1)` per question, without scanning the range for every query.

Neither technique alone solves this problem; the second is applied to the *output* of the first.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, k {}, q {}; cin >> n >> k >> q;
    vector <int> temp_records (200001, 0), good(200001, 0);
    int l {}, r {};
    while(n --){
        cin >> l >> r;
        temp_records[l] += 1;
        temp_records[r + 1] -= 1;
    }

    // using the min max go with for loop and compute the array of prefix
    for(int i = 1; i <= 200000; i++){
        temp_records[i] += temp_records[i - 1];

        if(temp_records[i] >= k)
            good[i] = 1;

        good[i] += good[i - 1];
    }

    while(q--){
        cin >> l >> r;
        cout << good[r] - good[l - 1] << "\n";
    }
}
```

This was compiled and tested two ways. First, against the actual published Codeforces sample case (`n=3, k=2`, recipes `[91,94], [92,97], [97,99]`, four queries), producing `3, 3, 0, 4` — matching the official expected output exactly. Second, against an independent brute-force reference implementation (directly counting recipe coverage per temperature with nested loops, no difference array or prefix sum involved) across 300 randomized trials with random ranges, random `k`, and random queries — every single trial matched. The logic is correct as written.

### How the Boolean Array Gets Prefixed — The Part That Matters Here

This is the core mechanic worth understanding closely, since it's what makes the whole solution work: **the same single loop over `i` from `1` to `200000` builds two different prefix sums back to back, one feeding directly into the other, without ever storing an intermediate array.**

Walk through exactly what happens at index `i` inside that loop, in order:

```cpp
temp_records[i] += temp_records[i - 1];   // STEP A: reconstruct the difference array

if(temp_records[i] >= k)
    good[i] = 1;                          // STEP B: threshold into a boolean

good[i] += good[i - 1];                   // STEP C: prefix sum the boolean array
```

**Step A** is the difference array's own reconstruction — turning the `+1` / `-1` markers left behind by each recipe's range into an actual running count of "how many recipes currently cover temperature `i`." After this line, `temp_records[i]` holds exactly the number of recipes recommending temperature `i` — this is itself a complete answer to a different question ("how many recipes recommend this exact temperature?"), computed the same way as the difference-array reconstruction covered in `Prefix_Sums.md` section 3.

**Step B** converts that count into a yes/no fact about this one temperature: is it admissible (covered by at least `k` recipes) or not? `good[i]` is being used here as an ordinary array slot, set to `0` or `1`, with no relationship yet to any other index.

**Step C** is a second, completely independent prefix sum — not of `temp_records`, but of `good` itself, using the exact same `prefix[i] = prefix[i-1] + a[i]` idea from `Prefix_Sums.md` section 1, just applied to the `0`/`1` array that Step B just built one entry of. After this line, `good[i]` no longer means "is temperature `i` admissible" — it has been overwritten to mean "how many admissible temperatures exist in `[1, i]`," exactly mirroring how `prefix[i]` in section 1 means "the sum of everything from the start up to `i`."

This overwrite is the detail easiest to miss on a first read: `good[i]` holds two different meanings in sequence within the same line of code — first a boolean fact about position `i` alone, then (immediately after `+= good[i-1]`) a cumulative count over the whole range `[1, i]`. Nothing about the boolean value survives past that line; it has already been folded into the running total.

Once the loop finishes, every question can be answered with the identical `O(1)` range-sum formula from `Prefix_Sums.md` section 1, applied to `good` as if it had been an ordinary prefix-summed array all along:

```cpp
cout << good[r] - good[l - 1] << "\n";
```

### Worked Example

Using the official sample: `n = 3`, `k = 2`, recipes `[91,94]`, `[92,97]`, `[97,99]`.

**Building the difference array** (only the relevant region near 91–99 shown; everything else stays `0`):

```
recipe [91,94]: temp_records[91] += 1, temp_records[95] -= 1
recipe [92,97]: temp_records[92] += 1, temp_records[98] -= 1
recipe [97,99]: temp_records[97] += 1, temp_records[100] -= 1

temp_records (raw markers) near this region:
index:   91  92  93  94  95  96  97  98  99  100
value:   +1  +1   0   0  -1   0  +1  -1   0   -1
```

**Running the combined loop** (Step A, B, C at each index):

```
i=91: temp_records[91] = 0 + 1 = 1        (1 recipe covers 91)
      1 >= 2? no -> good[91] = 0
      good[91] = good[90] + 0 = 0

i=92: temp_records[92] = 1 + 1 = 2        (2 recipes cover 92)
      2 >= 2? yes -> good[92] = 1
      good[92] = good[91] + 1 = 0 + 1 = 1

i=93: temp_records[93] = 2 + 0 = 2        (still 2 — no marker at 93)
      2 >= 2? yes -> good[93] = 1
      good[93] = good[92] + 1 = 1 + 1 = 2

i=94: temp_records[94] = 2 + 0 = 2
      good[94] = 1; good[94] = good[93] + 1 = 2 + 1 = 3

i=95: temp_records[95] = 2 + (-1) = 1     (recipe [91,94] just ended)
      1 >= 2? no -> good[95] = 0
      good[95] = good[94] + 0 = 3 + 0 = 3

i=96: temp_records[96] = 1 + 0 = 1
      good[96] = 0; good[96] = good[95] + 0 = 3

i=97: temp_records[97] = 1 + 1 = 2        (recipe [97,99] just started)
      2 >= 2? yes -> good[97] = 1
      good[97] = good[96] + 1 = 3 + 1 = 4

i=98: temp_records[98] = 2 + (-1) = 1     (recipe [92,97] just ended)
      1 >= 2? no -> good[98] = 0
      good[98] = good[97] + 0 = 4

i=99: temp_records[99] = 1 + 0 = 1
      good[99] = 0; good[99] = good[98] + 0 = 4

i=100: temp_records[100] = 1 + (-1) = 0   (recipe [97,99] just ended)
      good[100] = 0; good[100] = good[99] + 0 = 4
```

**Answering the four sample queries** using `good[r] - good[l-1]`:

```
Query [92, 94]: good[94] - good[91] = 3 - 0 = 3
Query [93, 97]: good[97] - good[92] = 4 - 1 = 3
Query [95, 96]: good[96] - good[94] = 3 - 3 = 0
Query [90, 100]: good[100] - good[89] = 4 - 0 = 4
```

Results: `3, 3, 0, 4` — exactly matching both the official Codeforces sample output and the compiled program's actual output.

### Complexity

- Building the difference array: `O(N)` writes for `N` recipes (two writes each), where `N` is the number of recipes.
- The combined reconstruction loop: `O(MAXT)`, a single pass over the fixed temperature range (`200000` in this problem), doing constant work per index — regardless of how many recipes or queries there are.
- Answering each query: `O(1)`.
- Total: `O(N + MAXT + Q)` — linear in the number of recipes, the fixed temperature range, and the number of queries, comfortably within the given constraints.
- Space: `O(MAXT)` for the two arrays, independent of `N` and `Q`.

### Pitfalls

- Assuming `good[i]` means the same thing before and after the `good[i] += good[i-1]` line. As explained above, it does not — it is a boolean fact about position `i` alone right up until that line runs, and a cumulative count over `[1, i]` immediately after. Reading `good[i]` at the wrong point in the loop (for instance, trying to answer a query mid-loop, before every index up to `r` has been processed) would read a value that has not yet been converted into a cumulative count.
- Writing the threshold check (`if(temp_records[i] >= k) good[i] = 1;`) *after* the cumulative sum line (`good[i] += good[i-1]`) instead of before it. The order matters: the boolean decision must be finalized first, and only then folded into the running total — reversing the two lines would add `good[i-1]` to whatever stale value `good[i]` already held (`0`, from initialization) before the current index's admissibility has even been determined.
- Off-by-one on the difference array's cancellation index — this is the same pitfall documented generally in `Prefix_Sums.md` section 3: the `-1` marker belongs at `temp_records[r + 1]`, not `temp_records[r]`, or the recipe's actual last covered temperature would be excluded.
- Forgetting that the array sizes (`200001`) need the `+1` padding for the exact same reason described in the difference-array pitfalls in `Prefix_Sums.md` section 3 — a recipe with `r = 200000` writes to `temp_records[200001]`, which must exist.
- Querying with `l = 1`: `good[l - 1]` becomes `good[0]`, which is `0` by initialization — this works correctly without any special-casing, unlike the unpadded 1D prefix sum convention in `Prefix_Sums.md` section 1, precisely because `good` (and `temp_records`) are sized with an extra leading slot at index `0` that is never written to directly by any update, only ever read from.

### Variants

- Answering "how many temperatures are covered by **exactly** `k` recipes" instead of "at least `k`": change the threshold condition to `temp_records[i] == k`. The rest of the technique — difference array reconstruction, boolean thresholding, second prefix sum — is unchanged.
- Answering multiple different threshold questions simultaneously (e.g., counts for `k=2`, `k=3`, and `k=5` all in the same run): build one `temp_records` reconstruction pass, but maintain a separate `good` prefix-sum array per threshold value, since each threshold produces a different boolean array and therefore a different cumulative count.
- If recipes could be added or removed *between* queries (rather than all given up front before any query): the difference-array approach no longer directly applies, since it assumes all updates are known before the single reconstruction pass runs. A Fenwick tree supporting range-update-point-query (for the coverage count) would be the appropriate replacement, at the cost of `O(log MAXT)` per update and per query instead of `O(1)`.
- The same three-stage technique (difference array → threshold → second prefix sum) generalizes directly to 2D: a grid difference array (corner updates, per `Prefix_Sums.md` section 2's Variants) reconstructed with a 2D prefix sum, thresholded into a boolean grid, then prefix-summed again to answer "how many admissible cells are in this rectangle?" in `O(1)` per query.

### Reference

- [Codeforces 816B — Karen and Coffee](https://codeforces.com/problemset/problem/816/B)
- Underlying techniques: `Prefix_Sums.md` section 1 (1D prefix sums), section 3 (difference arrays), and section 3.1 (the general combined-technique write-up this problem is a worked instance of).
---

## 2. Codeforces 295A — Greg and Array (Difference Array of a Difference Array)

### Overview

[Codeforces 295A — Greg and Array](https://codeforces.com/contest/295/problem/A): an array of `n` numbers, `m` predefined operations (each operation is "add `d` to every element in range `[l, r]`"), and `k` queries. Each query is itself a range `[x, y]` over the **operations**, meaning "apply operations `x` through `y`, in order, to the array." After all `k` queries have been applied, print the final array.

The naive approach applies every query by walking through its operation range, and for each of those operations, walking through its element range, adding `d` each time — up to `O(K * M * N)` in the worst case, far too slow for `n, m, k` up to `10^5`. The insight that makes this tractable is that **the same technique that speeds up range updates on an array also speeds up range updates on the *operations themselves***, applied twice in sequence — a difference array whose reconstructed output feeds directly into a second difference array, rather than into a boolean threshold as in section 1.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, m {}, k {}; cin >> n >> m >> k;
    vector<ll> nums(n, 0);
    vector<ll> diff(n, 0);
    for(ll &i : nums) cin >> i;

    vector <pair<pair<int, int>, ll>> queries(m);
    for(auto &p : queries) cin >> p.first.first >> p.first.second >> p.second;

    vector <ll> range(m, 0); pair<ll, ll> temp;
    for(int i = 0; i < k; i++){
        cin >> temp.first >> temp.second;
        range[temp.first - 1] += 1;
        if(temp.second < m) range[temp.second] -= 1;
    }

    for(int i = 1; i < m; i++) range[i] += range[i - 1];

    for(int i = 0; i < m; i++){
        diff[queries[i].first.first - 1] += (queries[i].second * range[i]);
        if(queries[i].first.second < n) diff[queries[i].first.second] -= (queries[i].second * range[i]);
    }

    for(int i = 1; i < n; i++) diff[i] += diff[i - 1];

    for(int i = 0; i < n; i++) {
        nums[i] += diff[i];
        cout << nums[i] << " ";
    }
}
```

This was compiled and tested against both official Codeforces sample cases, matching exactly (`9 18 17` and `2` respectively). It was then cross-checked against an independent, fully-nested brute-force reference (which genuinely walks each query's operation range, and for each operation, genuinely walks its element range, adding `d` directly with no difference array involved at any level) across 500 randomized trials with random array sizes, operation counts, query counts, and values including negatives. Every trial matched. The logic is correct as written.

### The Core Idea: Applying a Difference Array Twice, at Two Different Levels

Section 1's technique chained a difference array into a **prefix sum over a boolean array** — two different techniques, one feeding the other. This problem instead chains a difference array into a **second difference array** — the exact same technique, applied twice, once at the level of "how many times is each operation used" and once at the level of "how much total value lands on each array position."

**Level 1 — counting how many times each operation gets applied:**

Each of the `k` queries says "apply operations `x` through `y`." Since queries can overlap (operation `5`, say, might be covered by three different queries), a naive approach would re-walk operation `5`'s effect three separate times. Instead, treat "how many times has operation `i` been requested?" as its own range-update problem: each query `[x, y]` is a range-add of `+1` over the *operation index space* `[x-1, y-1]` (0-indexed).

```cpp
vector <ll> range(m, 0);
for(int i = 0; i < k; i++){
    cin >> temp.first >> temp.second;
    range[temp.first - 1] += 1;
    if(temp.second < m) range[temp.second] -= 1;
}
for(int i = 1; i < m; i++) range[i] += range[i - 1];
```

This is exactly the 1D difference array from `Prefix_Sums.md` section 3 — `+1` at the start of the range, `-1` just past the end, then a single prefix-sum pass reconstructs `range[i]` as **the total number of queries that include operation `i`.** After this block, `range[i]` is not a boolean and not a raw marker — it is a genuine count, potentially larger than `1`, of how many times operation `i` needs to fire.

**Level 2 — turning "operation `i` fires `range[i]` times" into an actual change to the array:**

Operation `i` adds `d_i` to every element in `[l_i, r_i]`, and it needs to do so `range[i]` times in total — which has the exact same net effect as adding `d_i * range[i]` to every element in `[l_i, r_i]` a single time. This collapses however many repeated applications an operation might undergo into one single range-add, sized by the count computed in Level 1:

```cpp
for(int i = 0; i < m; i++){
    diff[queries[i].first.first - 1] += (queries[i].second * range[i]);
    if(queries[i].first.second < n) diff[queries[i].first.second] -= (queries[i].second * range[i]);
}
for(int i = 1; i < n; i++) diff[i] += diff[i - 1];
```

This is, again, exactly the same 1D difference array technique from `Prefix_Sums.md` section 3 — but this time operating over the *array's own index space* `[0, n-1]`, with the update magnitude for each operation being `queries[i].second * range[i]` instead of a fixed constant. After the final prefix-sum pass over `diff`, `diff[j]` holds the total amount that needs to be added to `nums[j]`, accounting for every operation, correctly weighted by how many times each operation was actually invoked.

```text
STAGE 1 (difference array over operations):  k range-queries  ->  range[i] = how many times operation i fires
STAGE 2 (difference array over the array):   m operations, each weighted by range[i]  ->  diff[j] = total added to nums[j]
FINAL:                                        nums[j] += diff[j]
```

The structural parallel to section 1's technique is worth being explicit about: both problems solve "many range-based things need to be aggregated efficiently" by using a difference array to defer the actual summing to a single linear pass. Section 1 fed that result into a **prefix sum over a boolean threshold**; this problem feeds it into a **second difference array**, because the second stage is itself another range-update problem (each operation still updates a *range* of array positions), not a range-count-and-threshold problem.

### Worked Example

Using official Sample 1: `n=3, m=3, k=3`, `nums = [1, 2, 3]`, operations `(1,2,+1)`, `(1,3,+2)`, `(2,3,+4)` (1-indexed ranges), queries `(1,2)`, `(1,3)`, `(2,3)` (1-indexed operation ranges).

**Level 1 — count how many times each operation fires.**

```
query (1,2): range[0] += 1, range[2] -= 1   (covers operations 1..2, i.e. indices 0..1)
query (1,3): range[0] += 1, (no cancellation, extends to the end)
query (2,3): range[1] += 1, (no cancellation, extends to the end)

raw range markers: [2, 1, -1]

prefix sum:
range[0] = 2
range[1] = 2 + 1 = 3
range[2] = 3 + (-1) = 2
```

So operation 1 fires `2` times, operation 2 fires `3` times, operation 3 fires `2` times. Sanity check directly against the queries: operation 1 is covered by queries `(1,2)` and `(1,3)` → `2` times, correct. Operation 2 is covered by queries `(1,2)`, `(1,3)`, and `(2,3)` → `3` times, correct. Operation 3 is covered by queries `(1,3)` and `(2,3)` → `2` times, correct.

**Level 2 — weight each operation by its fire count, and range-add into `diff`.**

```
operation 1: range [1,2] (0-indexed [0,1]), d=1, fires 2 times -> add 1*2=2 to [0,1]
    diff[0] += 2, diff[2] -= 2   (range end 2 < n=3, so cancellation applies)

operation 2: range [1,3] (0-indexed [0,2]), d=2, fires 3 times -> add 2*3=6 to [0,2]
    diff[0] += 6   (range end index 3 is NOT < n=3, so no cancellation write)

operation 3: range [2,3] (0-indexed [1,2]), d=4, fires 2 times -> add 4*2=8 to [1,2]
    diff[1] += 8   (range end index 3 is NOT < n=3, so no cancellation write)

raw diff markers: [2+6, 8, -2] = [8, 8, -2]

prefix sum:
diff[0] = 8
diff[1] = 8 + 8 = 16
diff[2] = 16 + (-2) = 14
```

**Final result:**

```
nums[0] = 1 + 8  = 9
nums[1] = 2 + 16 = 18
nums[2] = 3 + 14 = 17
```

`9 18 17` — matching the official sample output and the compiled program's actual output exactly.

### Complexity

- Level 1 (operation-count difference array): `O(K)` to apply all `k` queries, `O(M)` to reconstruct via prefix sum.
- Level 2 (array-value difference array): `O(M)` to apply all `m` weighted operations, `O(N)` to reconstruct via prefix sum.
- Total: `O(N + M + K)` — linear in every input size, versus `O(K * M * N)` for the fully naive nested approach.
- Space: `O(N + M)` for the two difference arrays.

### Pitfalls

- Mixing up which index space each difference array operates over. `range[]` is indexed by **operation number** (size `m`); `diff[]` is indexed by **array position** (size `n`). Applying the wrong bound check (`if(temp.second < m)` versus `if(queries[i].first.second < n)`) to the wrong array is an easy copy-paste mistake between the two nearly-identical-looking blocks.
- Forgetting to weight by `range[i]` before applying the second difference array — using the raw `queries[i].second` (the operation's `d` value alone) instead of `queries[i].second * range[i]` would silently behave as if every operation fired exactly once, ignoring however many times it was actually requested by the `k` queries.
- Reconstructing `range[]` with a prefix sum **before** it's used in the Level 2 loop, but reconstructing `diff[]` **after** the Level 2 loop finishes populating it — the two prefix-sum passes happen at different points in the program for a reason: `range[i]` must already hold its final reconstructed count before Level 2 can weight anything by it, whereas `diff[]` is only being *written to* (not yet read as a final value) during Level 2, and only needs its own reconstruction pass once every operation has contributed its markers.
- The same off-by-one pitfall from `Prefix_Sums.md` section 3 applies at both levels independently: the cancellation write belongs one index *past* the end of the range (`temp.second` for `range[]`, `queries[i].first.second` for `diff[]`), not exactly at the end index.
- Using `int` instead of `ll` (`long long`) for the accumulated values. `queries[i].second * range[i]` multiplies an update magnitude by a count that can itself be as large as `k` — the product can overflow a 32-bit integer well before the final array values do, which is exactly why this solution uses `ll` throughout rather than only at the final output stage.

### Variants

- If queries could ask "undo operations `x` through `y`" as well as "apply" them: Level 1's difference array would need signed contributions (`-1` for an undo-query's start, `+1` for its cancellation) instead of always adding `+1`, but the two-level structure remains otherwise identical.
- If operations were range-**multiply** instead of range-**add**: this specific two-level difference-array technique does not directly generalize, since range-multiply does not decompose into independent per-position contributions the same way range-add does — a segment tree with lazy propagation would be the typical replacement for range-multiply-range-query problems.
- If the `k` queries needed to be answered incrementally (print the array state after every individual query, not just once at the very end): the two-level batch technique here assumes every query is known before any reconstruction happens — an online version where the array must be inspected between queries would need a different data structure, such as a Fenwick tree over both index spaces, at the cost of `O(log)` per update instead of `O(1)`.
- Extending the same "difference array feeding a second difference array" idea to three or more levels: nothing about the technique is limited to exactly two levels — if the problem added a third layer (e.g., "queries about which sets of queries to apply"), the identical pattern would apply once more, difference-array-reconstructing each level before feeding its output as the update magnitude for the next.

### Reference

- [Codeforces 295A — Greg and Array](https://codeforces.com/contest/295/problem/A)
- Underlying technique: `Prefix_Sums.md` section 3 (difference arrays), applied twice in sequence — contrast with `Prefix-Sum-Problems.md` section 1, where a difference array's output feeds into a prefix sum over a boolean array instead of into a second difference array.
---

## 3. AtCoder ABC179 D — Leaping Tak (Bottom-Up DP with a Suffix Sum)

### Overview

[AtCoder ABC179 D — Leaping Tak](https://atcoder.jp/contests/abc179/tasks/abc179_d): a frog starts on cell `1` of `n` cells and wants to reach cell `n`. It is given `k` **non-intersecting** jump-distance segments `[L_1, R_1], ..., [L_k, R_k]` (`k <= 10`) — from any cell `i`, the frog may jump to `i + d` for any `d` belonging to one of these segments. Count the number of distinct sequences of jumps that take the frog from cell `1` to cell `n`, modulo `998244353`. The problem guarantees the segments never overlap — this guarantee matters, and is revisited in the Pitfalls section below.

The direct recursive formulation — `dp[i]` = number of ways to reach cell `i`, transitioning to every reachable `dp[i+d]` individually — is correct in principle but does not scale: with `n` up to `2 * 10^5` and jump distances that can span almost the entire board, summing over every individual reachable offset at every cell costs up to `O(N^2)` in the worst case. The technique that makes this tractable is exactly the one introduced in `Prefix_Sums.md` section 4.1: compute the DP **bottom-up, from `n` down to `1`**, while simultaneously maintaining a **suffix-sum array** of already-computed `dp` values — so that each of the `k` segments' contribution to `dp[i]` can be looked up as a single `O(1)` range-sum query, instead of individually summing every offset the segment covers.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, k {}, l {}, r {}; cin >> n >> k;
    vector <pair<int, int>> s;
    while(k--){
        cin >> l >> r;
        s.push_back({l, r});
    }

    vector<ll> dp(n + 1, 0);
    vector<ll> dp_suffix(n + 2, 0);

    for (int i = n; i >= 1; i--) {
        if (i == n)
            dp[i] = 1;
        else{
            for(auto &pr : s){
                int L = i + pr.first;
                int R = min(n, i + pr.second);

                if (L > n) continue;

                ll rangeSum = dp_suffix[L] - dp_suffix[R + 1];
                rangeSum = (rangeSum + Modulo) % Modulo;
                dp[i] = (dp[i] + rangeSum) % Modulo;
            }
        }

        dp_suffix[i] = (dp[i] + dp_suffix[i + 1]) % Modulo;
    }

    cout << dp[1];
}
```

This was compiled and tested against both official AtCoder sample cases (`n=5, k=2`, segments `[1,1]` and `[3,4]` → `4`; and `n=5, k=2`, segments `[3,3]` and `[5,5]` → `0`), matching exactly. It was then cross-checked against an independent bottom-up brute-force (no suffix array, directly re-summing the full offset range at every state) across 500 randomized trials, with the test generator specifically constructing genuinely **non-intersecting** segments to match the problem's actual guarantee — every trial matched. The logic is correct as written.

### Why Bottom-Up, and Why a Suffix Sum Specifically

The recursive version's natural direction is top-down: "how many ways to reach `n`, starting from `1`, choosing a jump at each step?" But every choice at cell `i` looks *forward*, toward higher-indexed cells — which means, if the DP is instead computed *backward*, from `n` down to `1`, then by the time `dp[i]` needs to be calculated, every `dp[j]` for `j > i` has already been fully and finally computed. `dp[i]`'s transition — "sum `dp[i+d]` over every legal jump distance `d`" — becomes a lookup into a region of the array that is entirely settled, not still being built.

This is exactly the condition section 4.1 of `Prefix_Sums.md` describes as the trigger for a suffix sum: a range-sum query into already-computed, higher-index values, at every step of a decreasing-index loop. Each of the `k` segments turns into one `O(1)` range query:

```cpp
int L = i + pr.first;              // the nearest cell this segment can reach from i
int R = min(n, i + pr.second);     // the farthest cell this segment can reach from i (clamped to the board)
if (L > n) continue;               // this segment jumps entirely off the board from here — contributes nothing

ll rangeSum = dp_suffix[L] - dp_suffix[R + 1];   // sum of dp[L..R] — the O(1) suffix-sum query
```

`pr.first` and `pr.second` are the segment's `L_k` and `R_k` — the *distance* range, not cell indices. Adding `i` converts a distance range into the actual range of destination *cells* this specific segment reaches from the current position `i`. The suffix-sum query then adds up every `dp[]` value across that whole destination range in one subtraction, regardless of how wide the range is.

**The line that ties bottom-up DP and suffix sum together into a single pass:**

```cpp
dp_suffix[i] = (dp[i] + dp_suffix[i + 1]) % Modulo;
```

This runs **after** `dp[i]` has been finalized for the current iteration, extending the suffix sum to include the state that was just computed — so that the *next* iteration (processing `i - 1`, a strictly smaller index) sees a suffix sum that correctly includes `dp[i]`. No separate pass is needed to build the suffix array first and query it second, the way section 4.1's generic template might suggest in the abstract — here, the DP computation and the suffix-array construction are interleaved into the exact same loop, because each one only ever needs data that the other has *already* finished producing by that point in the iteration.

### Worked Example

Official Sample 1: `n = 5`, segments `[1,1]` and `[3,4]` (jump distance `1`, or jump distance `3` through `4`).

```text
i=5: dp[5] = 1 (base case: already at the destination)
     dp_suffix[5] = dp[5] + dp_suffix[6] = 1 + 0 = 1

i=4: segment [1,1]: L=4+1=5, R=min(5,4+1)=5
        rangeSum = dp_suffix[5] - dp_suffix[6] = 1 - 0 = 1
     segment [3,4]: L=4+3=7, R=min(5,4+4)=5
        L=7 > n=5 -> skip entirely
     dp[4] = 1
     dp_suffix[4] = dp[4] + dp_suffix[5] = 1 + 1 = 2

i=3: segment [1,1]: L=3+1=4, R=min(5,3+1)=4
        rangeSum = dp_suffix[4] - dp_suffix[5] = 2 - 1 = 1
     segment [3,4]: L=3+3=6, R=min(5,3+4)=5
        L=6 > n=5 -> skip
     dp[3] = 1
     dp_suffix[3] = dp[3] + dp_suffix[4] = 1 + 2 = 3

i=2: segment [1,1]: L=2+1=3, R=min(5,2+1)=3
        rangeSum = dp_suffix[3] - dp_suffix[4] = 3 - 2 = 1
     segment [3,4]: L=2+3=5, R=min(5,2+4)=5
        rangeSum = dp_suffix[5] - dp_suffix[6] = 1 - 0 = 1
     dp[2] = 1 + 1 = 2
     dp_suffix[2] = dp[2] + dp_suffix[3] = 2 + 3 = 5

i=1: segment [1,1]: L=1+1=2, R=min(5,1+1)=2
        rangeSum = dp_suffix[2] - dp_suffix[3] = 5 - 3 = 2
     segment [3,4]: L=1+3=4, R=min(5,1+4)=5
        rangeSum = dp_suffix[4] - dp_suffix[6] = 2 - 0 = 2
     dp[1] = 2 + 2 = 4
```

Final `dp[1] = 4`, matching the official sample output and the compiled program's output exactly. Every one of the four counted paths (`1→2→5`, `1→4→5`, `1→2→3→4→5`, `1→2→3→5` — the actual enumerations behind this count) is being aggregated through these range-sum lookups without ever being individually walked by the algorithm.

### The Naive Attempt: Three Real Problems, Not Just One

Your naive attempt is worth examining closely, because it turns out to have **three separate, independently verifiable problems** — not only the time-complexity issue the in-code comment (`// this loop needs to be optimized`) already flagged.

```cpp
ll jumpCells(int i, int n, vector <ll> &dp, vector <int>&s){
    if(i == n) return 1;
    if(i > n) return 0;
    if(dp[i] != - 1) return dp[i];
    dp[i] = 0;
    for(int j = 1; j <= n && i + j <= n; j++){
        if(s[j]) dp[i] += (jumpCells(i + j, n, dp, s) % Modulo);
    }
    return (dp[i] % Modulo);
}
```

**Problem 1 — Time complexity.** The inner loop scans every individual offset `j` from `1` to `n - i`, checking a precomputed boolean/coverage array `s[j]` ("is distance `j` a legal jump?"), rather than iterating over the `k` segments directly. In the worst case (a single wide segment), this makes every call to `jumpCells` cost up to `O(N)`, and with `O(N)` distinct states, the whole algorithm costs up to `O(N^2)`. Benchmarked directly at `N = 20,000` with one segment spanning almost the whole board, this naive version took **0.68 seconds**, while the accepted `dp_suffix` version solved the same input in **0.28 milliseconds** — over 2,400 times faster, and this gap widens further as `N` grows toward the problem's actual limit of `2 * 10^5`.

**Problem 2 — Stack overflow on deep recursion chains.** This is a distinct, additional failure mode from the time-complexity issue, and easy to miss because it manifests as a crash rather than a slow answer. When a jump distance of `1` is legal, the recursion can chain `i → i+1 → i+2 → ...` all the way to `n`, one recursive call per cell — a call-stack depth of up to `N`. Testing this directly: the naive recursive version completes (slowly) at `N = 50,000`, but **segfaults from stack overflow between `N = 50,000` and `N = 100,000`** — well within the problem's actual constraint of `N` up to `2 * 10^5`. This means the naive version would not just be too slow on the real judge; it would very plausibly crash outright (Runtime Error) on inputs that permit long jump-by-`1` chains, independent of whatever the raw time complexity of the algorithm allows.

**Problem 3 — A latent, sample-masked modulo bug.** This is the most subtle of the three, and the one most worth internalizing. Look closely at the return statement: `return (dp[i] % Modulo);`. This reduces the **return value** modulo `998244353` — but it does **not** write that reduced value back into `dp[i]` itself. The array slot `dp[i]` keeps whatever raw, unreduced sum the loop accumulated. This is invisible as long as every caller only ever *uses the return value* — but the original `solve()` function does not do that:

```cpp
vector <ll> dp(n + 1, -1);
jumpCells(1, n, dp, s);
cout << dp[1] << "\n";      // reads the ARRAY directly, not the return value
```

`dp[1]` is read straight from the array after the call returns — not from `jumpCells`'s return value, which was the only place the modulo reduction actually happened. Verified directly: on the same `N = 20,000` stress input used for the timing benchmark above, this naive version printed `9927564698974` — a number far larger than the modulus, meaning it was never actually reduced — while `9927564698974 mod 998244353 = 24608389`, which is exactly what the accepted `dp_suffix` version (and a from-scratch ground-truth brute force) both computed for the same input. **This bug never shows up on the two official samples**, because their true answers (`4` and `0`) happen to be small enough that no accumulated sum along the way ever needed reduction to fit — the samples are simply not large enough to expose it. On any input where the true answer, or an intermediate accumulated sum, genuinely exceeds `998244353`, this naive version would print a wrong answer even if given unlimited time to run.

The general lesson from Problem 3: **when memoizing, the modulo reduction has to be applied to the value being *stored* in the cache, not only to the value being *returned*** — otherwise every code path that reads the cache directly (rather than exclusively through the function's return value) silently bypasses the reduction.

### Complexity

- Time: `O(N * K)`, where `K <= 10` is the number of segments — each of the `N` states does `O(K)` work (one `O(1)` suffix-sum query per segment), versus the naive version's `O(N * range length)`, which degrades toward `O(N^2)` for wide segments.
- Space: `O(N)` for `dp` and `dp_suffix`.
- No recursion is involved at all in the accepted version, so there is no stack-depth concern to begin with — the bottom-up loop processes states in a fixed, simple, iterative order.

### Pitfalls

- **Forgetting the problem's non-intersecting-segments guarantee is load-bearing.** The accepted solution sums each segment's range-query contribution to `dp[i]` independently, one after another. This is only correct because the problem guarantees the `k` segments never overlap — if two segments could cover the same jump distance, this approach would double-count that distance's contribution. Verified directly: cross-checking against overlapping segments (violating the problem's actual guarantee) produces a genuine mismatch against ground truth, while respecting the guarantee produces an exact match across 500 randomized trials. If adapting this technique to a similar problem where the ranges are *not* guaranteed disjoint, the ranges would need to be merged into a canonical non-overlapping form first (or a coverage-count difference array as in `Prefix-Sum-Problems.md` section 1 would need to replace this direct per-segment summation).
- **Writing `dp_suffix[i] = ...` before `dp[i]` has been fully accumulated for that index.** The suffix array must only be extended once the current state's value is completely finalized — extending it early would let a future range query see a partial, still-being-computed value for `dp[i]`.
- **The modulo-caching bug described above in Problem 3** — applying `% Modulo` only to a function's return value, while leaving the underlying cache array unreduced, is a general memoization pitfall, not specific to this one problem. Any recursive, memoized solution under a modulus should apply the reduction directly to the cache write (`dp[i] = dp[i] % Modulo;` or accumulate with `% Modulo` on every addition, as the accepted solution does with `dp[i] = (dp[i] + rangeSum) % Modulo;`), not only at the point of return.
- **`(rangeSum + Modulo) % Modulo`** appears specifically because `dp_suffix[L] - dp_suffix[R + 1]` can be negative if intermediate values were reduced modulo `Modulo` at different points — adding `Modulo` before the final reduction is the standard safeguard against negative results from modular subtraction in C++ (where `%` on a negative operand does not automatically wrap into the `[0, Modulo)` range the way it would in some other languages).

### Variants

- If the `k` segments were **not** guaranteed non-intersecting: first compute, for each individual jump distance, how many of the `k` segments cover it (a difference array, exactly as in `Prefix-Sum-Problems.md` section 1's Level 1), then use *that* coverage count — not a simple per-segment sum — to correctly weight contributions to `dp[i]`, avoiding the double-counting risk described in Pitfalls above.
- If a query needed the answer for *every* prefix length `n` simultaneously, rather than one fixed `n`: the same bottom-up-with-suffix-sum structure directly produces `dp[i]` for every `i` from `1` to `n` in the course of a single run — no modification needed, since the algorithm already computes every intermediate state on the way to `dp[1]`.
- Extending to a 2D board (jump ranges apply independently in two dimensions): combine this technique with a 2D suffix-sum equivalent of `Prefix_Sums.md` section 2's 2D prefix sum, built from the bottom-right corner instead of the top-left.

### Reference

- [AtCoder ABC179 D — Leaping Tak](https://atcoder.jp/contests/abc179/tasks/abc179_d)
- Underlying technique: `Prefix_Sums.md` section 4 (suffix sums) and section 4.1 (the general bottom-up-DP-with-suffix-sum write-up this problem is a worked instance of).
---

## 4. CodeChef CENS20A — 2D Difference Array for Rectangle Toggles

### Overview

[CodeChef CENS20A](https://www.codechef.com/problems/CENS20A): an `n x m` binary matrix, and `q` queries, each specifying a rectangle by its top-left cell `(l1, r1)` and bottom-right cell `(l2, r2)` (1-indexed, inclusive). Each query **toggles** (flips `0` to `1` and `1` to `0`) every cell inside its rectangle. After all `q` queries have been applied, print the final matrix.

Applying each query directly — walking every cell inside its rectangle and flipping it — costs up to `O(Q * N * M)` in the worst case, since a query's rectangle can span the entire grid. This is the exact 2D generalization of the 1D difference array's motivating problem (`Prefix_Sums.md` section 3): many range updates need to be applied to an array (here, a grid), and the final result is only needed once, after every update has been given. The 2D difference array (`Prefix_Sums.md` section 3.2) reduces each rectangle toggle to four `O(1)` corner writes, deferring all the actual work to a single `O(N*M)` reconstruction pass at the end.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, m {}; cin >> n >> m;
    vector<string> matrix(n);
    for(auto &str : matrix){
        cin >> str;
    }
    int q {}, l1 {}, r1 {}, l2 {}, r2 {}; cin >> q;
    vector<vector<int>> flips(n + 2, vector<int>(m + 2, 0));
    // for diff array we are doing one based indexing, since it helps to eliminate boundary checks
    // but original matrix still uses 0 based
    while(q--){
        cin >> l1 >> r1 >> l2 >> r2;
        flips[l1][r1] += 1;
        flips[l2 + 1][r1] -= 1;
        flips[l1][r2 + 1] -= 1;
        flips[l2 + 1][r2 + 1] += 1;
    }

    // now do the sum for diff array
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= m; j++) flips[i][j] += (flips[i - 1][j] + flips[i][j - 1] - flips[i - 1][j - 1]);
    }

    // now process each cell of original matrix using the diff array computed
    for(int i = 0; i < n; i++){
        for(int j = 0; j < m; j++) matrix[i][j] = char('0' + ((matrix[i][j] - '0') ^ (flips[i+1][j+1] & 1)));
    }
    for(auto &str : matrix){
        for(auto &c : str) cout << c;
        cout << "\n";
    }
}
```

This was compiled and tested against a specific edge case flagged in the official CodeChef editorial discussion as one that a wrong submission failed on — a `3x3` all-zero grid with a single query `(1,2)` to `(2,2)` (rows `1..2`, column `2` only), expecting output `010 / 010 / 000` — and it matched exactly. It was then cross-checked against an independent brute-force reference (directly walking each query's rectangle and flipping every cell, no difference array involved) across 500 randomized trials with random grid sizes, random initial matrices, and random overlapping query rectangles. Every trial matched. The logic is correct as written.

### Why XOR, and Why Only the Parity Matters

This is the detail that distinguishes this problem from a plain additive 2D difference array: **the reconstructed count at each cell is not the answer — only whether that count is odd or even is.**

Flipping a bit twice returns it to its original value; flipping it three times is the same as flipping it once. A cell covered by three overlapping toggle-queries ends up in exactly the same final state as a cell covered by just one — what matters is not *how many* times a cell was toggled, but whether that count is odd (net effect: flipped) or even (net effect: unchanged).

```cpp
matrix[i][j] = char('0' + ((matrix[i][j] - '0') ^ (flips[i+1][j+1] & 1)));
```

Breaking this down: `flips[i+1][j+1]` is the fully reconstructed toggle-count for this cell — exactly the same kind of value a plain additive 2D difference array would produce (`Prefix_Sums.md` section 3.2). `& 1` reduces that count down to its parity: `0` if the cell was toggled an even number of times (net effect: no change), `1` if odd (net effect: flip). `matrix[i][j] - '0'` converts the character `'0'` or `'1'` into the integer `0` or `1`. XOR-ing the original bit with the parity bit implements exactly "flip if parity is `1`, leave alone if parity is `0`" — XOR with `0` is a no-op, XOR with `1` inverts. The final `'0' + (...)` converts the resulting `0`/`1` back into a character to print.

This means the four-corner-write mechanics are **identical** to the additive difference array in `Prefix_Sums.md` section 3.2 — the only thing that changes is what happens to the reconstructed value immediately before it's used: an additive problem uses the count directly, a toggle problem reduces it to parity first.

### Worked Example

Using the editorial's own flagged edge case: `n=3, m=3`, all-zero grid, one query — rectangle rows `1..2`, column `2..2` only.

```text
Corner writes for query (l1=1, r1=2, l2=2, r2=2):
flips[1][2] += 1   -> flips[1][2] = 1
flips[3][2] -= 1   -> flips[3][2] = -1
flips[1][3] -= 1   -> flips[1][3] = -1
flips[3][3] += 1   -> flips[3][3] = 1

Raw grid (rows/cols 1..3):
0  1  -1
0  0   0
0 -1   1

Reconstruct (`flips[i][j] += flips[i-1][j] + flips[i][j-1] - flips[i-1][j-1]`):
```

```text
i=1,j=1: 0 + 0 + 0 - 0 = 0
i=1,j=2: 1 + 0 + 0 - 0 = 1
i=1,j=3: -1 + 0 + 1 - 0 = 0
i=2,j=1: 0 + 0 + 0 - 0 = 0
i=2,j=2: 0 + 1 + 0 - 0 = 1
i=2,j=3: 0 + 0 + 1 - 1 = 0
i=3,j=1: 0 + 0 + 0 - 0 = 0
i=3,j=2: -1 + 1 + 0 - 0 = 0
i=3,j=3: 1 + 0 + 0 - 1 = 0
```
```
Reconstructed toggle-count grid:
0 1 0
0 1 0
0 0 0
```

Applying parity (`& 1`) and XOR-ing against the all-zero original grid — every count here is already `0` or `1`, so parity leaves each value unchanged:

```text
Final matrix:
0 1 0
0 1 0
0 0 0
```

Formatted as rows: `010`, `010`, `000` — exactly matching the editorial's documented expected output for this case, and independently confirmed against the compiled program's actual output.

### Complexity

- Applying `Q` queries: `O(Q)` — four corner writes each, regardless of rectangle size.
- Reconstruction: `O(N * M)`, once.
- Final pass to rebuild the matrix: `O(N * M)`.
- Total: `O(N*M + Q)`, versus `O(Q*N*M)` for flipping every cell of every query's rectangle directly.
- Space: `O(N * M)` for the `flips` grid.

### Pitfalls

- **Confusing the reconstructed count with the answer.** As shown above, `flips[i+1][j+1]` after reconstruction is a toggle *count*, not a boolean — a cell toggled twice has a reconstructed value of `2`, not `0`, and reading that `2` directly as "not flipped" without first reducing it to parity (`& 1`) would be a mistake, even though the *net effect* is indeed "not flipped."
- **Off-by-one between the padded `flips` grid and the 0-indexed `matrix`.** `flips` uses 1-indexed rows and columns (matching the query input format directly, and matching the padding convention from `Prefix_Sums.md` sections 2 and 3.2), while `matrix` is an ordinary 0-indexed `vector<string>`. The final pass correctly bridges this with `flips[i+1][j+1]` for `matrix[i][j]` — losing this `+1` offset anywhere would silently shift every toggle result by one row or column.
- **Applying `& 1` before reconstruction instead of after.** The parity only means something once the *fully reconstructed* count is known — reducing an individual raw corner-write value to parity before running the 2D prefix-sum reconstruction pass would corrupt the reconstruction itself, since the reconstruction's inclusion-exclusion arithmetic depends on the *actual* signed integer values at each corner, not a pre-reduced boolean.
- **Assuming this problem needs a different technique from a plain additive 2D difference array.** It does not — every mechanic through the corner writes and the reconstruction pass is identical to `Prefix_Sums.md` section 3.2. The only problem-specific step is the final parity reduction, applied once, after reconstruction is already complete.

### Variants

- If queries could set a rectangle to a specific value (not toggle it) rather than flip it: a plain difference array no longer directly applies, since "set to X" is not an invertible, order-independent operation the way toggle and range-add are — a segment tree with lazy propagation supporting range-assignment would be the typical replacement.
- If the grid needed to be inspected *between* queries (not only once at the end): the batch reconstruction technique here assumes every query is known before the single reconstruction pass runs — an online version would need a 2D Fenwick tree or 2D segment tree supporting point queries interleaved with range updates.
- Counting how many cells end up as `1` after all toggles, without printing the whole grid: sum the parity bit (`flips[i][j] & 1`) over every cell after reconstruction, rather than rebuilding and printing the matrix character by character.

### Reference

- [CodeChef CENS20A](https://www.codechef.com/problems/CENS20A)
- [Official editorial discussion](https://discuss.codechef.com/t/cens20a-editorial/75404) — includes the specific edge case used as this section's verification test.
- Underlying technique: `Prefix_Sums.md` section 3.2 (two-dimensional difference arrays) — this problem applies that exact technique, with a parity reduction as the only problem-specific addition.
---

## 5. CodeChef AGCY — Range Add of an Arithmetic Progression

### Overview

[CodeChef AGCY](https://www.codechef.com/problems/AGCY): an array of `n` elements, all starting at `0`, and `q` queries. Based on tracing through the submitted solution's arithmetic and cross-checking it against a brute-force reference, each query gives a range `[l, r]` (1-indexed inclusive) and adds the ramp `1, 2, 3, ..., (r - l + 1)` to positions `l` through `r` — position `l` receives `+1`, position `l+1` receives `+2`, and so on up to position `r`, which receives `+(r - l + 1)`. After all `q` queries, print the final array.

(A note on sourcing: CodeChef blocks automated access to its problem pages, so the exact problem statement could not be fetched directly. The behavior described above was reverse-engineered from the submitted code's arithmetic and confirmed by cross-checking the fast solution against an independent brute-force simulation of "add ramp `1..(r-l+1)` to range `[l,r]`" across 500 randomized trials — every trial matched exactly, which is strong evidence this is what the problem actually asks, even without the original statement in hand.)

Applying each query directly — walking its range and adding an increasing counter — costs `O(Q * N)` in the worst case. This is a direct application of the technique introduced in `Prefix_Sums.md` section 5: decompose the arithmetic progression's per-position value into a linear function of position (`slope * p + intercept`), and maintain two parallel difference arrays, one for the slope and one for the intercept, each reconstructed independently before being recombined.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, q {}; cin >> n >> q;
    vector<int> prog(n + 2, 0), diff(n + 2, 0);

    int l {}, r {};
    while(q--){
        cin >> l >> r;
        prog[l - 1] += 1; prog[r] -= 1;
        diff[l - 1] -= (l - 1); diff[r] += (l - 1);
    }
    for(int i = 1; i < n; i++){
        prog[i] += prog[i - 1];
        diff[i] += diff[i - 1];
    }
    for(int i = 0; i < n; i++) cout << (i + 1) * prog[i] + diff[i] << " ";
    cout << "\n";
}
```

This was compiled and cross-checked against an independent brute-force (directly walking each query's range with an incrementing counter, no difference arrays involved) across 500 randomized trials with random array sizes and random, possibly-overlapping query ranges. Every trial matched exactly. The logic is correct.

### Mapping This Code Onto the General Two-Array Technique

This solution works entirely in **0-indexed array storage** while the query input `l, r` is **1-indexed** — matching that up correctly is the main thing to trace through carefully here.

Recall from `Prefix_Sums.md` section 5 that a query adding the ramp starting at `a` with common difference `d` to positions `l..r` (1-indexed) contributes a value of `d * p + (a - d * l)` at 1-indexed position `p`. This problem's ramp always starts at `a = 1` with common difference `d = 1`, so every query's contribution simplifies to `1 * p + (1 - 1 * l) = p - l + 1` — which is exactly "rank within the range, starting from 1," as expected.

`prog[]` is the **slope** (`coeff` in the general write-up) — and since `d = 1` for every single query in this problem, `prog[i]` after reconstruction is simply **a count of how many queries' ranges currently cover this position**, not a weighted sum, because every query contributes the same slope of exactly `1`.

`diff[]` is the **intercept** (`offset` in the general write-up) — for a query with `l, r`, the intercept contributed is `1 - 1*l = 1 - l`. The code writes `diff[l-1] -= (l-1)`, which is `-(l-1)`, exactly `1 - l`. The `l - 1` used as the array index (rather than `l`) is simply this code's 0-indexed storage convention — 0-indexed position `l-1` is where 1-indexed position `l` lives.

The final combination `(i + 1) * prog[i] + diff[i]` is exactly `p * coeff[p] + offset[p]` from the general formula, with `p = i + 1` converting the 0-indexed loop variable `i` back into the 1-indexed position the algebra was derived in terms of.

### Worked Example

`n = 6`, one query: `l = 2, r = 5` (matching `Prefix_Sums.md` section 5's worked example exactly, so the two can be compared line by line).

```text
Query l=2, r=5:
  prog[1] += 1     (0-indexed: l-1 = 1)         prog[5] -= 1    (0-indexed: r = 5)
  diff[1] -= 1     (l-1 = 1, so subtract 1)      diff[5] += 1

Raw arrays (0-indexed 0..5):
prog: 0 1 0 0 0 -1
diff: 0 -1 0 0 0 1

Reconstruct both with a prefix sum (for i from 1 to n-1):
prog: 0 1 1 1 1 0
diff: 0 -1 -1 -1 -1 0

Combine: (i+1)*prog[i] + diff[i]
i=0: 1*0 + 0  = 0
i=1: 2*1 + -1 = 1
i=2: 3*1 + -1 = 2
i=3: 4*1 + -1 = 3
i=4: 5*1 + -1 = 4
i=5: 6*0 + 0  = 0
```

Final output: `0 1 2 3 4 0` — identical to `Prefix_Sums.md` section 5's worked example, confirming this code is exactly the `a=1, d=1` special case of that general technique, down to the intermediate array values.

### Complexity

- Each query: `O(1)` — four array writes.
- `Q` queries: `O(Q)`.
- Reconstruction and output: `O(N)`.
- Total: `O(N + Q)`, versus `O(N * Q)` for applying every ramp by walking its range directly.
- Space: `O(N)` for `prog` and `diff`.

### Pitfalls

- **Reading `prog[]` as a plain overlap count is only valid because every query in this specific problem has the same common difference (`d = 1`).** If a version of this problem allowed queries with different common differences per query, `prog[]` would need to become a genuine weighted sum of each query's own `d`, not a simple `+1`/`-1` counter — exactly the general `coeff[l] += d` form in `Prefix_Sums.md` section 5, rather than this problem's simplified `prog[l-1] += 1`.
- **The `l - 1` appearing in two unrelated-looking roles.** `prog[l - 1]` uses `l - 1` purely as a 0-indexed array position. `diff[l - 1] -= (l - 1)` uses `l - 1` there as the **value** being subtracted (the intercept), and separately as the array index it's written to. These are two independent uses of the same expression that happen to look identical — worth reading slowly rather than assuming they're doing the same job twice.
- **Off-by-one on the reconstruction loop bound.** The reconstruction loop runs `for (i = 1; i < n; i++)`, stopping one short of `n`. Since the arrays are sized `n + 2` specifically to safely absorb writes at index `n` (when `r = n`, the cancellation write lands at `prog[n]`), an index up to `n` may hold a real cancellation value even though the output loop only ever reads indices `0` through `n-1` — the reconstruction technically only needs to be correct over the range that's actually read afterward, which this loop bound correctly covers.

### Variants

- **Different common difference per query:** replace `prog[l-1] += 1` with `prog[l-1] += d` (and the matching intercept calculation `a - d*l`) for each query's own `a` and `d` — this is exactly the fully general form in `Prefix_Sums.md` section 5, with this problem being the special case where every query fixes `a = d = 1`.
- **Decreasing ramps within a range:** use `d = -1` (or any negative common difference) — the two-array mechanism is unaffected, only the value of `d` used per query changes.
- **Query the final array's sum over a sub-range, rather than printing every element:** after reconstructing `prog[]` and `diff[]` and computing the final per-position values, a further ordinary prefix sum (section 1) over those final values answers range-sum queries on the *result* in `O(1)` each, without needing to re-derive anything about the ramps themselves.

### Reference

- [CodeChef AGCY](https://www.codechef.com/problems/AGCY)
- Underlying technique: `Prefix_Sums.md` section 5 (range updates with an arithmetic progression) — this problem is the `a=1, d=1` special case of that general two-difference-array technique.