# Prefix Sums Notes

Prefix sums precompute cumulative values so that range queries can be answered quickly. For sums, the preprocessing takes linear time in the size of the array or grid, and each later range query takes `O(1)` time by subtracting the contribution before the queried range.

This note covers both **unpadded** and **padded** prefix arrays. The unpadded form uses the direct 0-based formula and requires boundary handling. The padded form adds one extra row or column of zeroes, removing those special cases.

## Table of Contents

1. [One-Dimensional Prefix Sums](#1-one-dimensional-prefix-sums)
2. [Two-Dimensional Prefix Sums](#2-two-dimensional-prefix-sums)
   - [2.1 Without Padding](#21-without-padding)
   - [2.2 With Padding](#22-with-padding)
3. [Difference Arrays](#3-difference-arrays)
   - [3.1 Combining a Difference Array with a Second Prefix Sum](#31-combining-a-difference-array-with-a-second-prefix-sum)
   - [3.2 Two-Dimensional Difference Arrays](#32-two-dimensional-difference-arrays)
4. [Suffix Sums](#4-suffix-sums)
   - [4.1 Combining Suffix Sums with Bottom-Up DP](#41-combining-suffix-sums-with-bottom-up-dp)
   - [4.2 Memoization (Top-Down) vs Tabulation (Bottom-Up)](#42-memoization-top-down-vs-tabulation-bottom-up)
5. [Range Updates with an Arithmetic Progression (Two Difference Arrays)](#5-range-updates-with-an-arithmetic-progression-two-difference-arrays)

---

## 1. One-Dimensional Prefix Sums

### Overview

For an array `a` of size `n`, define `prefix[i]` as the sum of elements from the beginning of the array through index `i`:

```text
prefix[i] = a[0] + a[1] + ... + a[i]
```

Therefore, `prefix` has the **same size as `a`** and uses the same 0-based indexing:

```text
a:       [4, -1, 3, 2, -5, 6]
index:    0   1   2  3   4   5

prefix:  [4,  3, 6, 8,  3, 9]
index:    0   1  2  3   4   5
```

Once this array is built, the sum of any inclusive range `[l, r]` can be obtained in `O(1)` time.

If `l == 0`:

```text
sum(l, r) = prefix[r]
```

Otherwise:

```text
sum(l, r) = prefix[r] - prefix[l - 1]
```

Without prefix sums, a query may scan every element in `[l, r]`. With `Q` queries, that can take `O(QN)` time in the worst case. Prefix sums reduce the query work to constant time after one `O(N)` preprocessing pass.

### When to use

- The array does not change, or changes rarely enough that rebuilding the prefix array is acceptable.
- There are many queries asking for the sum of an inclusive range `[l, r]`.
- You need to compare sums of different subarrays or count subarrays satisfying a sum-related condition.
- The operation has an inverse that lets a prefix be removed, such as addition or XOR.

If point updates and range queries are both frequent, a Fenwick tree or segment tree is usually more appropriate because a normal prefix array becomes stale after an update.

### How it works

Build the array from left to right.

The first prefix contains only the first element:

```text
prefix[0] = a[0]
```

Every subsequent prefix is the previous prefix plus the current element:

```text
prefix[i] = prefix[i - 1] + a[i]
```

For example:

```text
a:       [4, -1, 3, 2, -5, 6]

prefix:
prefix[0] = 4
prefix[1] = 4 + (-1) = 3
prefix[2] = 3 + 3 = 6
prefix[3] = 6 + 2 = 8
prefix[4] = 8 + (-5) = 3
prefix[5] = 3 + 6 = 9
```

Now consider an inclusive range `[l, r]`.

The prefix at `r` contains:

```text
a[0] + a[1] + ... + a[l-1] + a[l] + ... + a[r]
```

The prefix at `l - 1` contains:

```text
a[0] + a[1] + ... + a[l-1]
```

Subtracting them removes everything before `l`:

```text
prefix[r] - prefix[l-1] = a[l] + ... + a[r]
```

Therefore:

```text
if l == 0:
    sum(l, r) = prefix[r]

otherwise:
    sum(l, r) = prefix[r] - prefix[l-1]
```

### Pseudocode

```text
function build_prefix(arr):
    n = size(arr)
    prefix = array of n elements

    prefix[0] = arr[0]

    for i from 1 to n - 1:
        prefix[i] = prefix[i - 1] + arr[i]

    return prefix

function range_sum(prefix, l, r):
    if l == 0:
        return prefix[r]

    return prefix[r] - prefix[l - 1]
```

### C++ Snippet

```cpp
vector<long long> build_prefix(const vector<int> &a) {
    vector<long long> prefix(a.size());

    prefix[0] = a[0];

    for (int i = 1; i < (int)a.size(); i++) {
        prefix[i] = prefix[i - 1] + a[i];
    }

    return prefix;
}

long long range_sum(const vector<long long> &prefix, int l, int r) {
    if (l == 0)
        return prefix[r];

    return prefix[r] - prefix[l - 1];
}
```

### Worked Example

For:

```text
a = [4, -1, 3, 2, -5, 6]
```

The prefix array is:

```text
index:   0   1   2   3   4   5
a:       4  -1   3   2  -5   6
prefix:  4   3   6   8   3   9
```

Consider the inclusive range `[1, 4]`:

```text
a[1] + a[2] + a[3] + a[4]
= -1 + 3 + 2 - 5
= -1
```

Using the prefix array:

```text
range_sum(1, 4)
= prefix[4] - prefix[0]
= 3 - 4
= -1
```

Because `l = 1`, we subtract `prefix[l - 1] = prefix[0]`.

Now consider a range starting at zero:

```text
range_sum(0, 2)
= a[0] + a[1] + a[2]
= 4 - 1 + 3
= 6
```

Since `l == 0`, there is no prefix before the range to subtract:

```text
range_sum(0, 2)
= prefix[2]
= 6
```

### Important Boundary Rule

With this **0-based, same-size prefix array**, there is exactly **one special case**:

```cpp
if(l == 0)
    return prefix[r];
```

Otherwise:

```cpp
return prefix[r] - prefix[l - 1];
```

There is **no `prefix[0] = 0` padding convention in this section**. Padding is a separate implementation technique and should not be mixed with this definition.

### Complexity

- **Preprocessing:** `O(N)`
- **Each range query:** `O(1)`
- **`Q` queries:** `O(N + Q)`
- **Space:** `O(N)` for the prefix array.

### Pitfalls

- **Forgetting the `l == 0` case:** `prefix[l - 1]` would become `prefix[-1]`.
- **Using the wrong prefix index:** For `[l, r]`, use `prefix[r]`, not `prefix[r - 1]`.
- **Mixing conventions:** This section uses `prefix[i] = sum(a[0..i])`. A padded prefix array uses a different indexing convention.
- **Using an insufficient integer type:** The total sum can be much larger than an individual array element, so use `long long` when required by the constraints.


### Variants

- **Prefix sums in place:** Replace `a[i]` with `a[i] + a[i - 1]` when the original values are not needed later.

- **Prefix sums of a transformed array:** Store `1` or `0` for each element to answer frequency or condition-count queries in a range.

- **Prefix XOR:** Build `prefix[i]` as the XOR of `a[0..i]`:
  ```text
  prefix[i] = prefix[i - 1] ^ a[i]
  ```
  with `prefix[0] = a[0]`.

  For an inclusive range `[l, r]`:
  ```text
  if l == 0:
      xor(l, r) = prefix[r]
  else:
      xor(l, r) = prefix[r] ^ prefix[l - 1]
  ```
  because XOR is its own inverse.

- **Count subarrays with sum `K`:** If `prefix[j] - prefix[i] == K`, then the subarray between those prefix positions sums to `K`. A frequency map of earlier prefix sums turns the standard solution into `O(N)` time.

- **Dynamic range sums:** Use a Fenwick tree for point updates plus prefix/range sums, or a segment tree for more general range operations.

---

## 2. Two-Dimensional Prefix Sums

### Overview

Two-dimensional prefix sums extend the same idea from an array to a grid. A prefix value represents the sum of a rectangle from the top-left corner to the current cell.

There are two common ways to implement the prefix table:

1. **Without padding:** keep the prefix array the same size as the grid and handle the first row and first column separately.
2. **With padding:** add one extra row and one extra column containing zeroes so the same formula works everywhere.

Both approaches are mathematically equivalent. The padded version is usually cleaner for competitive programming because it removes boundary special cases.

### When to use

- The grid is static and there are many queries asking for the sum of an axis-aligned submatrix.
- A problem asks for the number of marked cells, empty cells, or cells satisfying a property inside many rectangles. Convert the property to `0` or `1` first, then build a 2D prefix sum.
- You need to preprocess a grid once and answer each rectangular query in constant time.

For frequent updates to cells or rectangles, a 2D Fenwick tree, 2D segment tree, or 2D difference array may be a better fit depending on the update and query requirements.

### 2.1 Without Padding

Here the prefix array has exactly the same dimensions as the grid.

For every cell `(i, j)`:

```text
pref[i][j] = grid[i][j]
           + pref[i-1][j]
           + pref[i][j-1]
           - pref[i-1][j-1]
```

This is the original 2D prefix formula.

The problem is that when `i == 0` or `j == 0`, some of the referenced cells do not exist.

So the boundaries need separate handling.

#### First cell

For `(0, 0)`:

```text
pref[0][0] = grid[0][0]
```

#### First row

When `i == 0`, there is no `pref[i-1][j]` or `pref[i-1][j-1]`:

```text
pref[0][j] = grid[0][j] + pref[0][j-1]
```

#### First column

When `j == 0`, there is no `pref[i][j-1]` or `pref[i-1][j-1]`:

```text
pref[i][0] = grid[i][0] + pref[i-1][0]
```

#### General cell

When `i > 0` and `j > 0`, use the full formula:

```text
pref[i][j] = grid[i][j]
           + pref[i-1][j]
           + pref[i][j-1]
           - pref[i-1][j-1]
```

So the implementation becomes:

```cpp
for(int i = 0; i < n; i++) {
    for(int j = 0; j < m; j++) {

        if(i == 0 && j == 0) {
            pref[i][j] = grid[i][j];
        }
        else if(i == 0) {
            pref[i][j] = grid[i][j] + pref[i][j-1];
        }
        else if(j == 0) {
            pref[i][j] = grid[i][j] + pref[i-1][j];
        }
        else {
            pref[i][j] = grid[i][j]
                       + pref[i-1][j]
                       + pref[i][j-1]
                       - pref[i-1][j-1];
        }
    }
}
```

This works perfectly, but the boundary cases make the code more cumbersome.

### 2.2 With Padding

Instead of having the prefix array start immediately at the first grid cell, create one extra row and one extra column filled with zeroes.

For an `n x m` grid:

```cpp
vector<vector<long long>> pref(n + 1, vector<long long>(m + 1, 0));
```

Conceptually:

```text
        0   0   0   0
        0   ?   ?   ?
        0   ?   ?   ?
        0   ?   ?   ?
```

The actual grid cell `grid[i][j]` corresponds to `pref[i+1][j+1]`.

Now we can use one formula for every cell:

```text
pref[i+1][j+1] = grid[i][j]
               + pref[i][j+1]
               + pref[i+1][j]
               - pref[i][j]
```

Notice how this is exactly the same inclusion-exclusion idea as the unpadded formula. The indices are simply shifted by one.

For example, when `i == 0`:

```text
pref[i][j+1] = pref[0][j+1] = 0
```

and when `j == 0`:

```text
pref[i+1][j] = pref[i+1][0] = 0
```

So no special cases are required.

```cpp
for(int i = 0; i < n; i++) {
    for(int j = 0; j < m; j++) {
        pref[i+1][j+1] = grid[i][j]
                       + pref[i][j+1]
                       + pref[i+1][j]
                       - pref[i][j];
    }
}
```

### Prefix Calculation: The Difference Between the Two

The two conventions represent the same mathematical rectangle.

**Without padding:**

```text
pref[i][j]
```

means:

> sum of the rectangle from `(0,0)` to `(i,j)`.

Formula:

```text
pref[i][j] = grid[i][j]
           + pref[i-1][j]
           + pref[i][j-1]
           - pref[i-1][j-1]
```

with boundary cases for `i == 0` or `j == 0`.

**With padding:**

```text
pref[i+1][j+1]
```

means:

> sum of the rectangle from `(0,0)` to `(i,j)`.

Formula:

```text
pref[i+1][j+1] = grid[i][j]
               + pref[i][j+1]
               + pref[i+1][j]
               - pref[i][j]
```

The padded version is usually preferable because the formula never changes.

### Rectangle Sum Without Padding

Suppose the query rectangle is the inclusive range:

```text
(r1, c1) → (r2, c2)
```

Start with:

```text
pref[r2][c2]
```

This contains everything from `(0,0)` to `(r2,c2)`.

Remove the part above the query:

```text
pref[r1-1][c2]
```

Remove the part to the left:

```text
pref[r2][c1-1]
```

The top-left region was removed twice, so add it back:

```text
pref[r1-1][c1-1]
```

Therefore, when `r1 > 0` and `c1 > 0`:

```text
sum =
    pref[r2][c2]
    - pref[r1-1][c2]
    - pref[r2][c1-1]
    + pref[r1-1][c1-1]
```

Again, boundary cases are needed when `r1 == 0` or `c1 == 0`.

### Rectangle Sum With Padding

With the padded prefix array, the same query becomes:

```text
sum =
    pref[r2+1][c2+1]
    - pref[r1][c2+1]
    - pref[r2+1][c1]
    + pref[r1][c1]
```

No boundary special cases are needed.

This is one of the biggest practical advantages of padding.

### Worked Example

For:

```text
grid = [ [1, 2, 3],
         [4, 5, 6],
         [7, 8, 9] ]
```

#### Without padding

The prefix table is:

```text
1   3   6
5  12  21
12 27  45
```

For the rectangle:

```text
4  5
7  8
```

which is rows `1..2` and columns `0..1`, the direct sum is:

```text
4 + 5 + 7 + 8 = 24
```

Because `c1 == 0`, the left-side prefix does not exist. Therefore:

```text
sum = pref[2][1] - pref[0][1]
    = 27 - 3
    = 24
```

For a rectangle where both boundaries are greater than zero, for example rows `1..2`, columns `1..2`:

```text
5  6
8  9
```

the formula is:

```text
sum = pref[2][2]
    - pref[0][2]
    - pref[2][0]
    + pref[0][0]

    = 45 - 6 - 12 + 1
    = 28
```

#### With padding

The prefix table becomes:

```text
0   0   0   0
0   1   3   6
0   5  12  21
0  12  27  45
```

The same rectangle, rows `1..2`, columns `1..2`, is:

```text
5  6
8  9
```

Using the padded formula:

```text
sum = pref[3][3]
    - pref[1][3]
    - pref[3][1]
    + pref[1][1]

    = 45 - 6 - 12 + 1
    = 28
```

The result is identical. Padding only changes how the prefix table is indexed and eliminates boundary special cases.

### C++ Snippet

```cpp
vector<vector<long long>> build_prefix_2d(const vector<vector<int>> &grid) {
    if (grid.empty()) return {};

    int n = grid.size();
    int m = grid[0].size();
    vector<vector<long long>> prefix(n + 1, vector<long long>(m + 1, 0));

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            prefix[i + 1][j + 1] = grid[i][j]
                                  + prefix[i][j + 1]
                                  + prefix[i + 1][j]
                                  - prefix[i][j];
        }
    }

    return prefix;
}

long long rectangle_sum(const vector<vector<long long>> &prefix,
                        int r1, int c1, int r2, int c2) {
    return prefix[r2 + 1][c2 + 1]
         - prefix[r1][c2 + 1]
         - prefix[r2 + 1][c1]
         + prefix[r1][c1];
}
```

The query coordinates above are zero-based and inclusive.

### Complexity

- **Preprocessing:** `O(NM)` time for an `N x M` grid.
- **Each rectangle query:** `O(1)` time.
- **Total for `Q` queries:** `O(NM + Q)` time.
- **Space:** `O(NM)` for the prefix table.
- Padding adds only one extra row and one extra column, so it does not change the asymptotic complexity.

### Pitfalls

- **Mixing the two conventions:** Do not use the unpadded formula with padded indices or vice versa.
- **Forgetting the overlap correction:** The top-left outside region is included in both subtractions, so it must be added back once.
- **Forgetting boundary cases without padding:** `pref[i-1][j]` and `pref[i][j-1]` do not exist when `i == 0` or `j == 0`.
- **Forgetting the index shift with padding:** `grid[i][j]` corresponds to `pref[i+1][j+1]`.
- **Using an insufficient integer type:** A grid of individually small values can still have a large total. Use `long long` when required by the constraints.

### Variants

- **Rectangle counting:** Build the grid with `1` for cells that satisfy a condition and `0` otherwise. A rectangle sum then counts qualifying cells.
- **Binary or character grids:** For problems such as counting trees, obstacles, or marked cells, convert the input into a numeric grid and apply the same formula.
- **2D prefix XOR:** Replace addition and subtraction with XOR when the query asks for the XOR of a rectangle.
- **Multiple statistics:** Build separate prefix tables for different properties, such as the number of `1`s and the sum of their weights.
- **Rectangle updates:** A 2D difference array applies corner updates and uses a 2D prefix sum at the end to reconstruct the final grid — the full corner-update formula, derivation, and a worked example are in section 3.2.
- **Dynamic 2D queries:** Use a 2D Fenwick tree or 2D segment tree when point updates and rectangle queries must be interleaved.

### Reference Problems

- [1652 - Forest Queries](https://cses.fi/problemset/task/1652) — count marked cells inside many rectangular regions using a 2D prefix sum.
- [More Prefix Sums](https://usaco.guide/silver/more-prefix-sums?lang=cpp) — additional 1D and 2D prefix-sum techniques.

---

## 3. Difference Arrays

### Overview

A difference array solves the opposite problem from a prefix sum. Instead of answering range *queries* quickly on a fixed array, it applies range *updates* quickly to an array that starts at all zeroes (or some known initial state), deferring the actual cost of materializing those updates until the very end.

The situation: you are given `Q` updates, each of the form "add value `v` to every index in the inclusive range `[l, r]`." The array starts filled with zeroes. What does the array look like after all `Q` updates are applied?

Applying each update directly — walking from `l` to `r` and adding `v` to every position — costs `O(r - l + 1)` per update, or `O(NQ)` total in the worst case. A difference array reduces the cost of *each individual update* to `O(1)`, deferring all of the actual summing to a single `O(N)` pass at the very end.

### When to use

- Many range-add updates need to be applied to an array, and the actual final values are only needed once, after every update has been given.
- The array either starts at all zeroes, or you are comfortable adding the difference-array reconstruction on top of an already-known initial array.
- You do **not** need to read intermediate values of the array while updates are still being applied — a difference array only reflects the correct values after its own reconstruction pass runs. If updates and point-reads need to be interleaved, this technique does not directly apply; a Fenwick tree (Binary Indexed Tree) supporting range-update-point-query is the usual fit instead.

### How it works

Define a difference array `d` of size `N + 1` (the `+1` avoids a bounds check when a range extends all the way to the end of the array), initialized to all zeroes.

To add `v` to every index in the inclusive range `[l, r]`:

```text
d[l]     += v
d[r + 1] -= v
```

That is the *entire* cost of one update — two array writes, regardless of how large the range `[l, r]` is.

After every update has been applied this way, reconstruct the final array with an ordinary prefix sum over `d`:

```text
d[0]  = d[0]
d[i]  = d[i - 1] + d[i]     for i from 1 to N - 1
```

The value at `d[i]` after this pass is exactly the sum of every update whose range covers index `i` — which is precisely what a direct application of all updates would have produced, just computed in a single linear pass instead of one pass per update.

### Why the `+v` / `-v` Pair Works

Think of the difference array not as the final values themselves, but as a record of where each update's effect *starts* and *stops*. Adding `v` at `d[l]` means "starting from index `l`, add `v` to the running total from here onward." Subtracting `v` at `d[r + 1]` means "starting from index `r + 1`, cancel that same `v` back out, since the update's range ended at `r`."

When the prefix sum pass runs, it accumulates every `+v` it has passed and every `-v` it has passed, at every index. At any index `i`, the running total is exactly the sum of `v` for every update whose range `[l, r]` satisfies `l <= i <= r` — the updates that haven't started yet contribute nothing (their `+v` hasn't been reached), and the updates that have already ended contribute nothing net (their `+v` and `-v` have both been passed and cancel out).

### Pseudocode

```text
function apply_range_update(d, l, r, v):
    d[l] += v
    d[r + 1] -= v

function reconstruct(d, n):
    result = array of n elements
    result[0] = d[0]
    for i from 1 to n - 1:
        result[i] = result[i - 1] + d[i]
    return result
```

### C++ Snippet

```cpp
vector<long long> apply_range_updates(int n, const vector<array<int,3>> &updates) {
    vector<long long> d(n + 1, 0);

    for (auto &[l, r, v] : updates) {
        d[l] += v;
        d[r + 1] -= v;
    }

    vector<long long> result(n);
    result[0] = d[0];
    for (int i = 1; i < n; i++) {
        result[i] = result[i - 1] + d[i];
    }

    return result;
}
```

### Worked Example

Array size `n = 6`, three updates:

```text
add 3 to [1, 3]
add 2 to [0, 2]
add -1 to [3, 5]
```

Building the difference array (size `7`, indices `0` through `6`):

```text
update 1: d[1] += 3   -> d[4] -= 3
update 2: d[0] += 2   -> d[3] -= 2
update 3: d[3] += -1  -> d[6] -= -1

d after all updates:
index:  0   1   2   3   4   5   6
d:      2   3   0  -3  -3   0   1
```

Reconstructing with a prefix sum:

```text
result[0] = d[0]                = 2
result[1] = result[0] + d[1]    = 2 + 3  = 5
result[2] = result[1] + d[2]    = 5 + 0  = 5
result[3] = result[2] + d[3]    = 5 - 3  = 2
result[4] = result[3] + d[4]    = 2 - 3  = -1
result[5] = result[4] + d[5]    = -1 + 0 = -1
```

Verify directly against the three update ranges: index `0` is covered only by update 2 (`+2`) → `2`. Index `1` is covered by updates 1 and 2 (`+3 +2`) → `5`. Index `3` is covered by updates 1 and 3 (`+3 -1`) → `2`. Index `4` is covered only by update 3, whose range is `[3, 5]` (`-1`) → `-1`. Every value matches the direct computation.

### Complexity

- **Each update:** `O(1)`.
- **`Q` updates:** `O(Q)` total, versus `O(NQ)` for applying each update directly.
- **Final reconstruction:** `O(N)`, done once after all updates.
- **Total:** `O(N + Q)`, versus `O(NQ)` for the naive approach — the same shape of improvement a prefix sum gives for range *queries*, mirrored here for range *updates*.
- **Space:** `O(N)` for the difference array.

### Pitfalls

- **Reading the array before reconstruction:** `d` itself is not the final array at any point before the prefix sum pass runs over it — indexing into `d` directly and expecting a meaningful value is a common mistake when first learning this technique.
- **Forgetting the `+1` sized array:** without the extra slot at index `N`, an update with `r == N - 1` (touching the last real index) would write `d[N]` out of bounds when doing `d[r + 1] -= v`.
- **Off-by-one on the cancellation index:** the subtraction goes at `d[r + 1]`, not `d[r]` — subtracting at `d[r]` would cancel the update one index too early, excluding index `r` itself from the range.
- **Using an insufficient integer type:** repeated updates can accumulate to a value larger than any individual update, so use `long long` when the constraints allow the total to grow large.

### 3.1 Combining a Difference Array with a Second Prefix Sum

A difference array's reconstruction pass is itself just a prefix sum — which means the *result* of that reconstruction can immediately be fed into a second, independent prefix-sum-based technique, without needing to store or re-scan the array in between. This combination shows up naturally whenever a problem needs range *updates* first, and then range *queries* over a *derived* property of the updated array (rather than the raw values themselves).

A concrete and common version of this: after reconstructing coverage counts with a difference array, threshold each position into a boolean (`1` if the coverage meets some condition, `0` otherwise), and take a **second** prefix sum over that boolean array. This answers "how many positions in `[l, r]` satisfy the condition?" in `O(1)` per query, using exactly the same `prefix[r] - prefix[l-1]` formula from section 1 — just applied to a `0`/`1` array built from the difference array's output instead of to raw input values.

```text
STAGE 1 (difference array):   many range-add updates  ->  coverage[i] = how many updates cover index i
STAGE 2 (threshold):          coverage[i]              ->  good[i] = 1 if coverage[i] >= k else 0
STAGE 3 (prefix sum):         good[i]                  ->  goodPrefix[i] = running count of good positions
QUERY:                        goodPrefix[r] - goodPrefix[l-1]  ->  count of good positions in [l, r]
```

The important realization is that stages 1 through 3 can all be computed in a **single linear pass**, since stage 1's prefix-sum reconstruction, stage 2's thresholding, and stage 3's prefix sum are all simple `O(1)`-per-index operations that only ever look at the position immediately before the current one.

A fully worked, compiled, and verified example of this exact three-stage technique — applied to a real competitive programming problem — is in `Prefix_Sums_Problems.md`, section 1 (Codeforces 816B — Karen and Coffee).

### 3.2 Two-Dimensional Difference Arrays

The same idea from section 3's main body — mark where a range update starts and where it cancels, then reconstruct once at the end — extends directly to a grid. Instead of a rectangle update needing to touch every cell inside it, it needs exactly **four** corner writes, regardless of how large the rectangle is.

**The update.** To add `v` to every cell in the inclusive rectangle from `(r1, c1)` to `(r2, c2)` (1-indexed):

```text
diff[r1]     [c1]     += v
diff[r1]     [c2 + 1] -= v
diff[r2 + 1] [c1]     -= v
diff[r2 + 1] [c2 + 1] += v
```

**The reconstruction** is exactly the 2D prefix-sum formula from section 2:

```text
diff[i][j] += diff[i-1][j] + diff[i][j-1] - diff[i-1][j-1]
```

run over the whole grid once, in row-major (or any top-to-bottom, left-to-right) order, after every update has been applied.

**Why four corners, with alternating signs.** Think of each of the four writes as an independent 1D-style "turn on starting here" or "turn off starting here" instruction, one for each axis, and let the 2D prefix sum's own inclusion-exclusion structure combine them correctly:

- `diff[r1][c1] += v` — turn the update **on**, starting at row `r1` and column `c1`, extending infinitely down and to the right from this point.
- `diff[r1][c2+1] -= v` — cancel it again, but only in the *columns* from `c2+1` onward (the row condition hasn't been touched, so this cancels the horizontal extent past the rectangle's right edge, for every row from `r1` downward).
- `diff[r2+1][c1] -= v` — symmetrically, cancel the *rows* from `r2+1` onward (the vertical extent past the rectangle's bottom edge, for every column from `c1` rightward).
- `diff[r2+1][c2+1] += v` — the two cancellations above both independently turned off a region that overlaps outside the rectangle in the bottom-right corner, on the diagonal past both edges — this quadrant has now been subtracted **twice**, so it needs to be added back once, exactly the same inclusion-exclusion correction already familiar from the rectangle-sum formula in section 2.

This is worth comparing directly against section 2's rectangle-sum query, `P[r2][c2] - P[r1-1][c2] - P[r2][c1-1] + P[r1-1][c1-1]` — the same four-term, alternating-sign structure appears in both directions: there, four corner *reads* combine to isolate a rectangle's sum; here, four corner *writes* combine to apply an update to a rectangle. They are inverses of the same idea.

### C++ Snippet

```cpp
void apply_rectangle_update(vector<vector<long long>> &diff,
                             int r1, int c1, int r2, int c2, long long v) {
    diff[r1][c1]         += v;
    diff[r1][c2 + 1]     -= v;
    diff[r2 + 1][c1]     -= v;
    diff[r2 + 1][c2 + 1] += v;
}

void reconstruct_2d(vector<vector<long long>> &diff, int n, int m) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            diff[i][j] += diff[i-1][j] + diff[i][j-1] - diff[i-1][j-1];
        }
    }
}
```

The grid must be sized `(n + 2) x (m + 2)` — one padding row and column on the near side (index `0`, exactly as in section 2's padded convention) and one padding row and column on the far side, to safely absorb writes at `r2 + 1` or `c2 + 1` when the rectangle reaches the grid's actual last row or column.

### Worked Example

`n = 3, m = 3`, starting grid of all zeroes, one update: add `1` to the rectangle `(1,1)` to `(2,2)`.

```text
Apply the four corner writes:
diff[1][1] += 1   -> diff[1][1] = 1
diff[1][3] -= 1   -> diff[1][3] = -1
diff[3][1] -= 1   -> diff[3][1] = -1
diff[3][3] += 1   -> diff[3][3] = 1

Raw grid (1-indexed rows/cols 1..3, rest is 0):
      c1  c2  c3
r1:    1   0  -1
r2:    0   0   0
r3:   -1   0   1

Reconstruct with the 2D prefix sum (diff[i][j] += diff[i-1][j] + diff[i][j-1] - diff[i-1][j-1]):

i=1,j=1: 1 + 0 + 0 - 0 = 1
i=1,j=2: 0 + 0 + 1 - 0 = 1
i=1,j=3: -1 + 0 + 1 - 0 = 0
i=2,j=1: 0 + 1 + 0 - 0 = 1
i=2,j=2: 0 + 1 + 1 - 1 = 1
i=2,j=3: 0 + 0 + 1 - 1 = 0
i=3,j=1: -1 + 1 + 0 - 0 = 0
i=3,j=2: 0 + 1 + 0 - 1 = 0
i=3,j=3: 1 + 0 + 0 - 1 = 0

Final reconstructed grid:
1 1 0
1 1 0
0 0 0
```

The `1`s correctly cover exactly the rectangle `(1,1)`–`(2,2)`, and nowhere else — every cell outside the rectangle, including the corner at `(3,3)` where the fourth write's inclusion-exclusion correction was applied, reconstructs cleanly back to `0`. This is worth checking by hand at least once: it confirms the fourth corner term isn't just "needed in principle" but actually does cancel out perfectly, leaving no artifact anywhere outside the intended rectangle.

### Complexity

- Each rectangle update: `O(1)` — four writes, regardless of rectangle size.
- `Q` updates: `O(Q)` total.
- Final reconstruction: `O(N * M)`, once.
- Total: `O(N*M + Q)`, versus `O(Q * N * M)` for applying every update by walking its full rectangle directly.
- Space: `O(N * M)`.

### Pitfalls

- **Forgetting the fourth corner term**, or getting one of the four signs backwards. Three corners alone leave an incorrectly-signed region in the reconstructed grid — this is the 2D analogue of forgetting the single cancellation write in the 1D difference array, just easier to get wrong because there are four terms instead of two, and their signs must alternate correctly (`+`, `-`, `-`, `+`) around the rectangle.
- **Sizing the grid without the trailing padding.** A rectangle update reaching the grid's actual last row or column writes to `r2 + 1` or `c2 + 1`, which must exist — the grid needs to be `(n + 2) x (m + 2)`, mirroring the `n + 1` sizing already required for the 1D difference array in the main part of this section.
- **Applying the reconstruction pass in the wrong order.** The 2D prefix-sum reconstruction depends on `diff[i-1][j]`, `diff[i][j-1]`, and `diff[i-1][j-1]` already being finalized — the loop must run with `i` and `j` both increasing, exactly as in section 2, or the reconstruction reads stale, unprocessed values.
- **Treating a toggle/XOR update as if it needed the same corner values as an additive update.** They use the identical four-corner-write structure, but the "value" being written is different in nature: an additive update writes `+v`/`-v` and the final reconstructed value is the actual accumulated sum; a toggle update writes `+1`/`-1` (a plain count), and the final reconstructed value must be reduced to its parity (`count & 1`) before it means anything — the reconstructed count itself is not the answer, only its evenness or oddness is. A fully worked example of this exact distinction, verified against a real problem, is in `Prefix-Sum-Problems.md` section 4.

### Reference Problems

- [CodeChef CENS20A](https://www.codechef.com/problems/CENS20A) — a 2D difference array used for rectangle **toggles** rather than additive updates; full solution in `Prefix-Sum-Problems.md` section 4.

### Variants

- **Difference array of a 2D grid (rectangle updates):** covered in full in section 3.2 immediately above.
- **Difference array for multiplicative or other invertible updates:** the technique generalizes to any update whose effect can be "started" at `l` and exactly "cancelled" at `r + 1` — range-add is the most common case, but range-XOR-update follows the identical `d[l] ^= v; d[r+1] ^= v;` pattern, since XOR is its own inverse.
- **Difference array combined with a threshold and a second prefix sum:** see section 3.1 immediately above — this is the technique used in `Prefix_Sums_Problems.md` section 1.
- **Difference array with an already-nonzero starting array:** if the array does not start at all zeroes, initialize `result[i]` to the original value before adding the reconstructed difference-array contribution on top, rather than overwriting it.

### Reference Problems

- [Codeforces 816B — Karen and Coffee](https://codeforces.com/problemset/problem/816/B) — the combined difference-array-plus-boolean-prefix-sum technique from section 3.1; full solution in `Prefix_Sums_Problems.md`.
- [HackerRank — Crush](https://www.hackerrank.com/challenges/crush/problem) — a direct application of the plain 1D difference array from this section.
- [CSES 1652 — Forest Queries](https://cses.fi/problemset/task/1652) — for contrast: this one is a pure 2D prefix-sum query problem with no updates, not a difference-array problem.

---

## 4. Suffix Sums

### Overview

A suffix sum is the mirror image of a prefix sum: instead of `prefix[i]` holding the running total of everything **up to and including** index `i` (built left to right), `suffix[i]` holds the running total of everything **from index `i` to the end of the array** (built right to left).

```text
prefix[i] = a[0] + a[1] + ... + a[i]           (built left -> right)
suffix[i] = a[i] + a[i+1] + ... + a[n-1]       (built right -> left)
```

Everything about prefix sums in section 1 has a direct mirror-image counterpart here — the same `O(N)` build cost, the same `O(1)` range-sum query once built, just running in the opposite direction.

### When to Use

- Any range-sum query where it is more natural, or more efficient, to build the running total from the right end of the array instead of the left.
- **Bottom-up dynamic programming that processes states in decreasing index order**, where a state's transition depends on a *range* of already-computed, higher-index DP values. This is by far the most common reason to reach for a suffix sum specifically (rather than just using a prefix sum on a reversed array, which would work but reads far less naturally) — see section 4.1.

### How It Works

```text
suffix[n-1] = a[n-1]
suffix[i]   = a[i] + suffix[i+1]     for i from n-2 down to 0
```

A common convention, matching the padded-array style already used for prefix sums and difference arrays in this file, is to size the suffix array with one extra trailing slot (`suffix[n] = 0`) so that a range query touching the very end of the array needs no special-casing:

```text
suffix[n]   = 0                       (padding — nothing beyond the last real index)
suffix[i]   = a[i] + suffix[i+1]     for i from n-1 down to 0
```

### Range Sum Query in O(1)

To find the sum of `a[l..r]` (inclusive), take the suffix total starting at `l`, and remove the part that extends past `r`:

```text
sum(l, r) = suffix[l] - suffix[r + 1]
```

This is the exact mirror of section 1's `prefix[r] - prefix[l-1]` — the roles of `l` and `r` swap sides of the subtraction, since a suffix sum's "everything before this point" direction is reversed relative to a prefix sum's.

### C++ Snippet

```cpp
vector<long long> build_suffix_sum(vector<int> &a) {
    int n = a.size();
    vector<long long> suffix(n + 1, 0);   // suffix[n] = 0, the padding slot
    for (int i = n - 1; i >= 0; i--) {
        suffix[i] = a[i] + suffix[i + 1];
    }
    return suffix;
}

long long range_sum(vector<long long> &suffix, int l, int r) {
    return suffix[l] - suffix[r + 1];
}
```

### Worked Example

`a = [3, 1, 4, 1, 5, 9, 2]` (`n = 7`).

```text
suffix[7] = 0                              (padding)
suffix[6] = 2 + 0  = 2
suffix[5] = 9 + 2  = 11
suffix[4] = 5 + 11 = 16
suffix[3] = 1 + 16 = 17
suffix[2] = 4 + 17 = 21
suffix[1] = 1 + 21 = 22
suffix[0] = 3 + 22 = 25
```

Query `sum(2, 4)` (should be `a[2] + a[3] + a[4] = 4 + 1 + 5 = 10`):

```text
sum(2, 4) = suffix[2] - suffix[5] = 21 - 11 = 10
```

Matches directly.

### Complexity

- Build: `O(N)`.
- Each range query: `O(1)`.
- Space: `O(N)`.

Identical to prefix sums in every respect — the only thing that changes is the direction of construction.

### Pitfalls

- **Reusing the prefix-sum formula by accident.** `suffix[r] - suffix[l-1]` (the prefix-sum shape, applied to a suffix array) computes the wrong thing — the subtraction needs to go the other way: `suffix[l] - suffix[r+1]`. Mixing up which formula belongs to which array is an easy slip when both techniques are used in the same program (as in section 4.1).
- **Off-by-one on the padding slot.** The padding lives at index `n` (`suffix[n] = 0`), mirroring where a prefix sum's padding would conceptually sit at index `-1` — losing this slot means a query with `r = n - 1` (touching the last real element) reads out of bounds.
- **Confusing "suffix sum" with "reversed prefix sum" as if they always need separate code.** They compute the same numbers if the array is reversed first, but in problems where suffix sums are combined with a right-to-left DP pass (section 4.1), building the suffix array in its natural, unreversed index space is what lets the same loop populate both the DP array and the suffix array together, without a separate reversal step.

### 4.1 Combining Suffix Sums with Bottom-Up DP

Suffix sums show up constantly in dynamic programming problems structured like this: `dp[i]` depends on a *range* of `dp[i+1 .. n]` values (states with a **higher** index than `i`), and the DP is computed in decreasing order of `i` (from `n` down to `1`). Since every `dp[j]` for `j > i` is already fully computed by the time `dp[i]` is being calculated, a suffix-sum array built alongside the DP array — one entry at a time, in the very same loop — can answer "what is the sum of `dp` over this range of higher indices?" in `O(1)`, instead of re-summing that range from scratch at every single `i`.

```text
for i from n down to 1:
    dp[i]      = (compute using range-sum queries into dp_suffix, covering indices > i)
    dp_suffix[i] = dp[i] + dp_suffix[i + 1]      <- extend the suffix sum by one, AFTER dp[i] is finalized
```

The ordering here matters and is easy to get backwards: `dp_suffix[i]` must be written **after** `dp[i]` has been fully computed for this index, and `dp_suffix[i]` only ever gets *read* (via range queries) by future iterations working on indices **smaller** than `i` — never by the current iteration computing `dp[i]` itself, since `dp[i]` is not yet part of its own dependency range.

This is precisely the shape of the technique used in a real competitive programming problem — a frog-jump path-counting DP where each state's transition sums over several *ranges* of future states, with the number of ranges kept small (bounded by a small constant `K`) so that iterating over the ranges directly, rather than over every individual future index, keeps the whole algorithm linear instead of quadratic. A fully worked, compiled, and verified walkthrough of this exact technique is in `Prefix-Sum-Problems.md` section 3 (AtCoder ABC179 D — Leaping Tak).

### 4.2 Memoization (Top-Down) vs Tabulation (Bottom-Up)

Every dynamic programming solution needs to compute a set of states exactly once each, but there are two structurally different ways to actually visit those states — and the choice between them is exactly what separated the naive attempt from the accepted solution in `Prefix-Sum-Problems.md` section 3.

**Memoization (top-down):** write the DP as an ordinary recursive function that mirrors the recurrence directly, and cache each result the first time it's computed. Later calls for the same state check the cache and return immediately instead of recomputing.

```cpp
vector<long long> memo;

long long topDown(int n) {
    if (n <= 1) return 1;
    if (memo[n] != -1) return memo[n];
    return memo[n] = topDown(n - 1) + topDown(n - 2);
}
```

**Tabulation (bottom-up):** write the DP as an explicit loop that fills a table in a fixed, deliberately chosen order — smallest state to largest, or largest to smallest, whichever direction the dependencies actually flow — so that every value a given step needs has already been computed by the time that step runs.

```cpp
long long bottomUp(int n) {
    vector<long long> dp(n + 1);
    dp[0] = 1;
    if (n >= 1) dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}
```

Both were compiled and checked against each other for `n = 0` through `30`, producing identical results at every value — as expected, since they compute the exact same recurrence, just via two different traversal strategies over the same set of states.

**The core difference:**

| | Memoization (Top-Down) | Tabulation (Bottom-Up) |
|---|---|---|
| Control flow | Recursive — the call stack drives execution | Iterative — an explicit loop drives execution |
| Which states get computed | Only the states actually needed to answer the query (lazy) | Every state in the chosen range, whether or not the final answer strictly needs all of them (eager) |
| Order of computation | Determined implicitly by the recursion's call pattern | Chosen explicitly and deliberately by the loop |
| Stack usage | `O(depth)` call-stack frames — can overflow on deep chains | None beyond the loop itself — no recursion, no stack risk |
| Natural fit | Sparse state spaces, or when only a few states are ever actually reached | Dense state spaces where every state gets visited anyway |
| Auxiliary running structures (prefix/suffix sums, sliding windows) | Awkward — the recursion's call order isn't a simple, predictable sequence, so there's no clean single point to update a running total | Natural — the loop's fixed, known order is exactly what lets a prefix-sum or suffix-sum array be built incrementally, one entry per iteration, alongside the DP itself |

**Why this distinction was not just academic in `Prefix-Sum-Problems.md` section 3.** The naive attempt used memoization — a direct, recursive translation of "sum over every reachable future cell." This is a completely reasonable first way to write the recurrence down, and it is correct. But two of the three problems verified in that section trace directly back to having chosen the top-down approach:

- The **stack overflow**, confirmed to crash between `N = 50,000` and `N = 100,000`, is a direct consequence of recursion depth — a purely iterative bottom-up loop has no call stack to overflow in the first place, regardless of how large `N` gets.
- The **suffix-sum optimization itself was only reachable at all because the accepted solution was bottom-up.** A suffix sum requires visiting states in a fixed, known, decreasing order so that `dp_suffix[i]` can be extended by exactly one entry per step, immediately after `dp[i]` is finalized. Top-down memoization's call order is driven by the recursion tree, not a simple linear sweep — there is no single, well-defined moment to say "now extend the suffix sum by one" the way a bottom-up loop provides for free. This is precisely the "natural fit" row in the table above, made concrete: the *reason* the accepted solution could use a suffix sum at all was that it had already committed to tabulation.

The modulo-caching bug (Problem 3 in that section) is not really a top-down-versus-bottom-up issue on its own — it is possible to write that same mistake in a bottom-up loop too, by reducing a temporary sum but forgetting to write the reduced value back into the table. But it is worth noting that bottom-up code tends to make the "the value in the table is the real value, full stop" invariant more visually obvious, since there is no separate return-value path to accidentally treat as authoritative instead of the array itself.

**When to reach for which:**

- Prefer **memoization** when the state space is large but only sparsely visited by the actual recursion (many states are never reached at all for a given input), or when the recurrence is easiest to think about and verify in its natural recursive form, and recursion depth is provably bounded to something safe.
- Prefer **tabulation** whenever recursion depth could plausibly approach the language's stack limit, whenever every state needs to be computed anyway (so laziness buys nothing), and — as section 3's real example demonstrates directly — whenever the DP can be sped up by maintaining a running aggregate (a prefix sum, a suffix sum, a sliding window, a monotonic structure) alongside the table, since that kind of optimization depends on a predictable, fixed visitation order that only tabulation naturally provides.

### Reference Problems

- [AtCoder ABC179 D — Leaping Tak](https://atcoder.jp/contests/abc179/tasks/abc179_d) — the combined bottom-up-DP-with-suffix-sum technique from section 4.1; full solution in `Prefix-Sum-Problems.md`.

---

## 5. Range Updates with an Arithmetic Progression (Two Difference Arrays)

### Overview

Section 3's difference array handles range updates that add the **same constant** to every position in a range. This section extends that idea to updates that add a **different** value to every position in the range, as long as those values form an arithmetic progression — position `l` gets `+a`, position `l+1` gets `+a+d`, position `l+2` gets `+a+2d`, and so on up to position `r`, for some starting value `a` and common difference `d`.

A single difference array cannot represent this directly, because the amount being added is no longer constant across the range. The fix is to notice that the value added at any position `p` inside the range is a **linear function of `p`**, and a linear function is fully described by exactly two numbers: its coefficient (slope) and its constant term (intercept). Maintaining **two** difference arrays — one for the slope, one for the intercept — lets each one be reconstructed independently with an ordinary difference array, and then recombined at the very end.

### When to Use

- A range update needs to add a steadily increasing or decreasing sequence of values across the range, rather than the same value everywhere.
- The progression is arithmetic (constant common difference) — this technique does not directly extend to a geometric or other non-linear progression, since those are not expressible as `slope * position + intercept`.
- Many such updates need to be applied before any values are read — exactly the same batching assumption section 3's plain difference array relies on.

### How It Works

The value added at 1-indexed position `p`, for a query covering range `[l, r]` with starting value `a` and common difference `d`, is:

```text
value(p) = a + (p - l) * d
         = d * p + (a - d * l)
```

This is `slope * p + intercept`, with `slope = d` (the same for every position in the range) and `intercept = a - d*l` (also the same for every position in the range, since `l`, `a`, and `d` are all fixed for this one query).

Both the slope and the intercept are **constant across the whole range** for a given query — which means each one can be applied with an ordinary 1D difference array (section 3), completely independently of the other:

```text
coeff[l]     += d              coeff[r + 1]     -= d
offset[l]    += (a - d * l)    offset[r + 1]    -= (a - d * l)
```

After reconstructing **both** arrays with their own separate prefix-sum pass, the final value added at position `p` is:

```text
total(p) = p * coeff[p] + offset[p]
```

Every query's contribution to `coeff[]` and `offset[]` is independent and additive, so this combines correctly even when many overlapping progressions, with different slopes and starting points, are applied to overlapping ranges — each one just adds its own `d` to the relevant span of `coeff[]` and its own `a - d*l` to the relevant span of `offset[]`.

### Pseudocode

```text
function apply_progression(l, r, a, d):
    coeff[l]      += d
    coeff[r + 1]  -= d
    intercept = a - d * l
    offset[l]     += intercept
    offset[r + 1] -= intercept

function reconstruct_and_combine(n):
    for i from 1 to n:
        coeff[i]  += coeff[i - 1]
        offset[i] += offset[i - 1]
    for p from 1 to n:
        result[p] = p * coeff[p] + offset[p]
```

### C++ Snippet

```cpp
void apply_progression(vector<ll> &coeff, vector<ll> &offset, ll l, ll r, ll a, ll d) {
    coeff[l] += d;
    coeff[r + 1] -= d;
    ll intercept = a - d * l;
    offset[l] += intercept;
    offset[r + 1] -= intercept;
}

vector<ll> reconstruct(int n, vector<ll> &coeff, vector<ll> &offset) {
    for (int i = 1; i <= n; i++) {
        coeff[i] += coeff[i - 1];
        offset[i] += offset[i - 1];
    }
    vector<ll> result(n + 1, 0);
    for (int p = 1; p <= n; p++) {
        result[p] = (ll)p * coeff[p] + offset[p];
    }
    return result;
}
```

The most common special case — and the one used in a real verified problem below — is `a = 1, d = 1`: each query adds the simple ramp `1, 2, 3, ..., (r - l + 1)` to its range, which is exactly "rank within the range, starting from 1."

### Worked Example

`n = 6`, one query: range `[2, 5]`, starting value `a = 1`, common difference `d = 1` (a simple ramp starting at `1`).

```text
Per-position intended values: position 2 -> 1, position 3 -> 2, position 4 -> 3, position 5 -> 4

Applying the update:
coeff[2] += 1          coeff[6] -= 1
intercept = 1 - 1*2 = -1
offset[2] += -1        offset[6] -= -1

Reconstructing both arrays and combining (p * coeff[p] + offset[p]):

p=1: coeff=0, offset=0                     -> 1*0 + 0    = 0
p=2: coeff=1, offset=-1                    -> 2*1 + (-1) = 1
p=3: coeff=1, offset=-1                    -> 3*1 + (-1) = 2
p=4: coeff=1, offset=-1                    -> 4*1 + (-1) = 3
p=5: coeff=1, offset=-1                    -> 5*1 + (-1) = 4
p=6: coeff=0, offset=0                     -> 6*0 + 0    = 0
```

Final result: `0 1 2 3 4 0` — positions `2` through `5` correctly received the ramp `1, 2, 3, 4`, and positions `1` and `6` (outside the range) are untouched, exactly matching a compiled, independently cross-checked reference implementation.

### Complexity

- Each range-progression update: `O(1)` — four array writes total (two per difference array), regardless of range size.
- `Q` updates: `O(Q)`.
- Final reconstruction: `O(N)` — two prefix-sum passes plus one combination pass, all linear.
- Total: `O(N + Q)`, versus `O(N * Q)` for applying every progression by walking its range directly.
- Space: `O(N)` for the two difference arrays.

### Pitfalls

- **Forgetting that both arrays need their own independent reconstruction pass.** `coeff[]` and `offset[]` are two separate difference arrays that happen to be combined only at the very last step — each one needs the exact same prefix-sum reconstruction section 3 describes, applied on its own, before the final `p * coeff[p] + offset[p]` combination step means anything.
- **Computing the intercept with the wrong indexing convention.** `intercept = a - d * l` uses whatever indexing (`0`-indexed or `1`-indexed) the position `p` in the final combination step also uses — mixing the two (for instance, computing the intercept assuming 1-indexed `l` but then combining with a 0-indexed `p`) shifts every result by a consistent but wrong offset.
- **Assuming this generalizes directly to non-arithmetic progressions.** A geometric progression (each position multiplied by a common ratio rather than incremented by a common difference) is not expressible as `slope * p + intercept`, so this exact two-array decomposition does not apply — a different technique would be needed, and range updates involving multiplication generally push toward a segment tree with lazy propagation instead (see the Variants note in section 3's `2D Difference Arrays` subsection for a related comment on non-invertible update types).
- **Sign errors when the range's starting position is large.** `a - d * l` can be a large negative number when `l` is large and `d` is positive — this is expected and correct (it is exactly compensating for the `d * p` term once `p` reaches into the range), but it is easy to second-guess a large negative intercept as a bug when first verifying this technique by hand.

### Variants

- **Ramp starting at a value other than `1`, or with a common difference other than `1`:** the general formula above already covers this — only `a` and `d` change per query, the two-array mechanism is unaffected.
- **Decreasing ramps:** use a negative `d` — the algebra is identical, since `d` was never assumed to be positive.
- **Combining with the threshold-plus-second-prefix-sum technique from section 3.1:** once `result[p]` is reconstructed here, it can be fed into a further boolean-threshold-and-prefix-sum pass exactly as in section 3.1, if the eventual question is "how many positions in `[l, r]` ended up above some value?" rather than the raw values themselves.
- **Extending to a full polynomial (quadratic or higher) range update:** the same idea generalizes by using one difference array per coefficient of the polynomial (a quadratic update would need three parallel difference arrays — one each for the `p^2`, `p`, and constant coefficients), reconstructing each independently and recombining at the end. The two-array version here is the `degree-1` case of that general pattern.

### Reference Problems

- [CodeChef AGCY](https://www.codechef.com/problems/AGCY) — the `a=1, d=1` ramp-add special case of this technique; full solution in `Prefix-Sum-Problems.md`.

---

*Notes: The central idea is to precompute the contribution of every prefix once, then answer a range by removing the parts that lie outside it. The padded zero convention is the most reliable implementation choice: it turns boundary cases into the same formula used for every other query.*