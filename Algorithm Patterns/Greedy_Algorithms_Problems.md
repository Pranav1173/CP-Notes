# Greedy Algorithms: Problem Notes

This file holds worked, compiled, and verified solutions to specific greedy problems. For the underlying concepts, the exchange argument, and the greedy-vs-DP discussion, see `Greedy_Algorithms.md`.

## Table of Contents

1. [Codeforces 33A — What is for dinner? (Sum of Row Minimums, Capped)](#1-codeforces-33a--what-is-for-dinner-sum-of-row-minimums-capped)
2. [Codeforces 587A — Duff and Weight Lifting (Binary Carries)](#2-codeforces-587a--duff-and-weight-lifting-binary-carries)
3. [CodeChef CHEFST — Remove the Same Amount from Two Piles](#3-codechef-chefst--remove-the-same-amount-from-two-piles)
4. [Codeforces 946C — String Transformation](#4-codeforces-946c--string-transformation)
5. [CodeChef TACHSTCK — Chopsticks (Sort, Then Pair Adjacent)](#5-codechef-tachstck--chopsticks-sort-then-pair-adjacent)
6. [CodeChef CHEFTMA — Chef and Time Machine (Threshold Matching)](#6-codechef-cheftma--chef-and-time-machine-threshold-matching)
7. [Codeforces 1418B — Negative Prefixes (Sort the Unlocked Values)](#7-codeforces-1418b--negative-prefixes-sort-the-unlocked-values)
8. [Codeforces 1425A — Arena of Greed (Game Strategy by Residue)](#8-codeforces-1425a--arena-of-greed-game-strategy-by-residue)
9. [Codeforces 1251B — Binary Palindromes (Parity Counting)](#9-codeforces-1251b--binary-palindromes-parity-counting)

---

## 1. Codeforces 33A — What is for dinner? (Sum of Row Minimums, Capped)

### Overview

[Codeforces 33A — What is for dinner?](https://codeforces.com/problemset/problem/33/A): a shark has `n` teeth arranged in `m` rows. Each tooth belongs to one row and has a viability value `c`. Eating one crucian uses exactly one row, and every tooth in that row loses one viability point. No tooth may go below zero, so a row with a tooth of viability `v` can supply at most `v` crucians. Given a portion of `k` crucians, output the maximum number that can be eaten.

The input gives `n, m, k` on the first line (`1 <= m <= n <= 1000`, `0 <= k <= 10^6`). Each of the following `n` lines has `r c`: the row of the tooth and its viability. Every row is guaranteed to have at least one tooth.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, m {}, k {}, r {}, c {}; cin >> n >> m >> k;
    vector <int> rowViability(m + 1, INT_MAX);
    int l = n;
    while(l--){
        cin >> r >> c;
        rowViability[r] = min(rowViability[r], c);
    }

    int cnt {0};

    for(int &i : rowViability){
        if(i != INT_MAX) cnt = min(cnt + i, k);
        if(cnt == k) break;
    }
    cout << cnt << nl;
}
```

This was compiled and run on both official samples: `4 3 18` (rows with minimums `2`, `3`, `6`) gives `11`, and `2 2 13` (rows with minimums `13`, `12`) gives `13`. Both match the expected output. It was then checked against an exhaustive search on 2000 random inputs (1 to 4 rows, up to 3 extra teeth, `k` up to 14). The exhaustive search tries every number of crucians for each row, which avoids relying on the greedy idea. Every case matched. The logic is correct as written.

### Why the Greedy Works

Rows do not interact. A crucian eaten from row `r` affects only the teeth of row `r`, so the problem splits into independent parts, one per row. Within a row, the only thing that matters is its weakest tooth: once that tooth reaches zero, the row is exhausted. So each row `r` has a fixed capacity, `min(c)` over its teeth.

This gives an upper bound and a matching construction:

```text
Upper bound:  total eaten <= sum over rows of cap(row)  and  total eaten <= k
Construction: feed each row up to its cap, in any order, until k crucians are eaten

Therefore the answer is min(k, sum of caps).
```

The loop does exactly this. `cnt = min(cnt + i, k)` adds the next row's capacity and stops at `k`. No choice is ever undone, and no ordering of rows changes the total, so the greedy step is safe.

### Worked Example

Sample 1: `n = 4, m = 3, k = 18`, teeth `(2,3) (1,2) (3,6) (2,3)`.

```text
Row     teeth viability     cap = min
1       2                   2
2       3, 3                3
3       6                   6

Process rows in order:
row 1:  cnt = min(0 + 2, 18)  = 2
row 2:  cnt = min(2 + 3, 18)  = 5
row 3:  cnt = min(5 + 6, 18)  = 11
Answer: 11
```

Sample 2: `n = 2, m = 2, k = 13`, teeth `(1,13) (2,12)`.

```text
row 1:  cnt = min(0 + 13, 13) = 13   -> equals k, loop breaks
Answer: 13
```

The second sample shows the cap at work: the total capacity is `25`, but the portion holds only `13`, so the answer is `13`.

### Complexity

- Time: `O(n + m)`. Reading the input is `O(n)`, and the final scan is `O(m)`.
- Space: `O(m)` for the row minimums.

### Pitfalls

- Summing every tooth's viability instead of taking the minimum per row. A row is limited by its weakest tooth, not by the sum of all its teeth.
- Forgetting to cap at `k`. The sum of capacities can exceed the portion.
- Using `0` as the starting value for each row's minimum. The `INT_MAX` sentinel is what distinguishes "no teeth seen yet" from "a tooth with viability 0". The sentinel check is safe here because every row is guaranteed to have at least one tooth.
- Overflow in `cnt + i`. This is safe here because `cnt` never exceeds `k <= 10^6` and each `i <= 10^6`, but it is worth checking when limits are larger.

### Variants

- If one crucian could use several rows at once, the per-row cap no longer describes the problem, and the answer needs a different model.
- If every row must eat at least a fixed number of crucians, the question becomes a feasibility check on the caps before any greedy filling starts.
- To report how many crucians each row supplies, fill rows in order and give the last used row whatever is left of `k`.

---

## 2. Codeforces 587A — Duff and Weight Lifting (Binary Carries)

### Overview

[Codeforces 587A — Duff and Weight Lifting](https://codeforces.com/problemset/problem/587/A): there are `n` weights (`1 <= n <= 10^6`), and the `i`-th weight is `2^(w_i)` pounds with `0 <= w_i <= 10^6`. In one step, Duff may remove a group of weights only if their total is a power of two. Output the minimum number of steps needed to remove all weights.

Sample 1: input `5` then `1 1 2 3 3`, output `2`. Here the weights are `2, 2, 4, 8, 8`, whose total is `24`. One step removes `2 + 2 + 4 = 8` and the other removes `8 + 8 = 16`.

### Your Solution (Correct Answers, One Bounds Issue)

```cpp
void solve() {
    int n {}, temp {}; cin >> n;
    vector <int> sum(1000100, 0);
    for(int i = 0; i < n; i++){
        cin >> temp;
        sum[temp] += 1;
    }
    int cnt {0};
    for(int i = 0; i <= 1000099; i++){
        sum[i + 1] += sum[i] / 2;
        sum[i] = sum[i] % 2;
        cnt += sum[i];
    }

    cout << cnt << nl;
}
```

The algorithm is correct. The counts match an exhaustive search on random inputs (described under Why the Greedy Works), and both official samples are handled correctly. The problem is the loop bound, shown next.

### The Bounds Issue

The loop runs `i` up to `1000099`, but `sum` has `1000100` elements, with valid indices `0` to `1000099`. On the last iteration, `sum[i + 1]` is `sum[1000100]`, which is outside the vector.

AddressSanitizer reports this on sample 1:

```text
ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 4 ... cf587a.cpp:12 in main
0 bytes after 4000400-byte region
```

Line 12 is `sum[i + 1] += sum[i] / 2;`. The value written there is `0` for every valid input, since the carries have already died out well before the last index. So the output does not change for valid input, and the bug may never show up in testing. It is still undefined behavior, and a different compiler, a larger array, or a different memory layout could turn it into a crash or a wrong answer.

### Fixed Version

Two changes: stop the loop one element short of the end, and add the parity of the last element directly. The array is still large enough, because carries from weights up to `10^6` extend only about 20 positions further, as shown below.

```cpp
void solve() {
    int n {}, temp {}; cin >> n;
    vector <int> sum(1000100, 0);
    for(int i = 0; i < n; i++){
        cin >> temp;
        sum[temp] += 1;
    }
    int cnt {0};
    for(int i = 0; i < (int)sum.size() - 1; i++){
        sum[i + 1] += sum[i] / 2;
        sum[i] = sum[i] % 2;
        cnt += sum[i];
    }
    cnt += sum.back() % 2;      // the last slot is never carried out of, so count its parity directly

    cout << cnt << nl;
}
```

The fixed version was run under AddressSanitizer and UBSan with no errors on sample 1, and on a maximum-size input: `n = 10^6` with every weight equal to `10^6`. That input's total is `10^6 * 2^(10^6)`, and the answer is the number of 1-bits in `10^6`, which is `7`. The program outputs `7`.

### Why the Greedy Works

Let `S` be the total weight, `S = sum of 2^(w_i)`. Every step removes a group whose sum is a power of two, so `S` is the sum of that many powers of two, one per step. Any sum of powers of two needs at least `popcount(S)` terms, since the binary representation is the sparsest form. So the number of steps is at least `popcount(S)`.

The carry procedure in the code groups the weights into exactly `popcount(S)` groups. Each 1-bit of `S` becomes one step. An exhaustive search over all ways to split 300 random multisets (up to 8 weights, exponents below 6) found that the minimum equals `popcount(S)` every time, and the carry count matched the search on every case.

Summary: the answer equals the number of 1-bits in the total, which the carry loop counts without ever building the huge number `S`.

### Worked Example

Sample 1: exponents `1 1 2 3 3`.

```text
cnt[w] before processing:
  w:   0  1  2  3  4
  cnt: 0  2  1  2  0

i   before   bit   carry out
0     0       0       0
1     2       0       1      (pair of 2s -> one carry into position 2)
2     2       0       1      (position 2 now has 1 + 1 = 2)
3     3       1       1      (position 3 now has 2 + 1 = 3, one left as bit)
4     1       1       0      (position 4 now has 0 + 1 = 1, one left as bit)
5     0       0       0

Bits set at positions 3 and 4  ->  2^3 + 2^4 = 8 + 16 = 24
answer = 2
```

A second case, reasoned by hand: `n = 4`, exponents `0 1 2 3`, so the weights are `1, 2, 4, 8` with total `15 = 1111` in binary. No two or three of these distinct powers sum to a power of two (pair sums are 3, 5, 6, 9, 10, 12; triple sums are 7, 11, 13, 14), so every group is a single weight. The answer is `4`, which matches the code's output on this input.

### Complexity

- Time: `O(n + MAXV)`, where `MAXV = 10^6` is the largest exponent plus the carry room.
- Space: `O(MAXV)` for the count array, about 4 MB of `int`.

### Pitfalls

- Looping to the last index and writing `sum[i + 1]` on the final iteration. This is the bug described above. Stop one short and handle the last slot separately.
- Making the count array too small. The carries can extend about `log2(n)` positions above the largest exponent. Leaving no room for them means writing past the end.
- Trying to compute `S` as a number. With exponents up to `10^6` the total has a million bits, so the carry approach on counts is the only practical route.
- Counting carried amounts as steps. Only the remainder bits count.

### Variants

- Output the binary representation of the total instead of its popcount: the bits are the `bit` values produced by the same loop.
- Weights given as values, not exponents: take the logarithm base two of each value first, which is only exact when every value is a power of two.

---

## 3. CodeChef CHEFST — Remove the Same Amount from Two Piles

### Overview

[CodeChef CHEFST](https://www.codechef.com/problems/CHEFST): two piles hold `n1` and `n2` stones. In one move, choose a number between `1` and `m` that has not been used in an earlier move, and remove that many stones from both piles. A move is only allowed when both piles have at least that many stones. The input has `T` test cases, each on its own line with `n1 n2 m`. For each test case, output the minimum number of stones that can remain.

### Your Solution (Verified Correct)

```cpp
void solve() {
    ll n1 {}, n2 {}, m {}; cin >> n1 >> n2 >> m;
    ll msum = (1 + m) * m / 2;

    ll mini = min(n1, n2);
    ll possibleRemoval = min(msum, mini);

    cout << n1 + n2 - (2 * possibleRemoval) << nl;
}
```

This was compiled with AddressSanitizer and UBSan. It was checked two ways:

- Against an exhaustive game search. The search tries every legal move order over every set of unused numbers, and keeps the minimum remaining total. It ran on 1500 random cases with `n1, n2` up to 15 and `m` up to 6, and every result matched the formula.
- By hand on three cases. `3 3 1` gives `4`, `5 2 3` gives `3`, and `4 10 10` gives `6`. The program printed these values.

The logic is correct as written.

### Why the Greedy Works

Each move removes the same amount from both piles, so if the total removed from each pile is `x`, the remaining total is `n1 + n2 - 2x`. The goal is therefore to maximize `x`.

Two limits apply to `x`:

- `x <= min(n1, n2)`, since both piles must cover every removal;
- `x <= m(m+1)/2`, the largest sum of distinct numbers from `1..m`.

Both limits can be reached together, because every integer from `0` to `m(m+1)/2` is a sum of distinct numbers from `1..m`. So the best value is `x = min(min(n1, n2), m(m+1)/2)`. Any set of distinct numbers with sum at most `min(n1, n2)` can be removed in any order, since the piles never drop below the total still needed.

### Worked Example

Input `5 2 3`: piles `5` and `2`, numbers `1, 2, 3`.

```text
cap on x  = min(n1, n2) = 2
max sum of distinct {1,2,3} = 6
x = min(2, 6) = 2

Choose {2}:     piles become 3 and 0    remaining = 3
Choose {1}:     piles become 4 and 1    remaining = 5  (worse)

Remaining = n1 + n2 - 2x = 7 - 4 = 3
```

Input `4 10 10`: here the cap is `min(4, 55) = 4`, so `x = 4`. The move `{4}` gives piles `0` and `6`, remaining `6`. The same `x` also comes from `{1, 3}`.

### Complexity

- Time: `O(1)` per test case.
- Space: `O(1)`.

### Pitfalls

- Using `int` for `m(m+1)/2`. The code uses `long long`, which is the right choice when `m` can be large.
- Forgetting that the answer `n1 + n2 - 2x` must use the capped `x`, not the raw value of `m(m+1)/2`.

### Variants

- Remove amounts from both piles with each number usable any number of times: the cap becomes `min(n1, n2)` alone, and the distinctness argument is no longer needed.
- Remove from one pile only, with distinct numbers: this becomes a subset-sum question, and the answer is no longer a simple formula.

### Reference

- [CodeChef CHEFST](https://www.codechef.com/problems/CHEFST)
- Underlying technique: `Greedy_Algorithms.md` section 12 (greedy with distinct parts).

---

## 4. Codeforces 946C — String Transformation

### Overview

[Codeforces 946C — String Transformation](https://codeforces.com/problemset/problem/946/C): given a lowercase string `s`, one move increases any character to the next letter in the alphabet. The letter `z` cannot be changed. The goal is to make the alphabet `abcdefghijklmnopqrstuvwxyz` appear as a subsequence of the resulting string. Print any such string, or `-1` if it is impossible.

Constraints: `1 <= |s| <= 10^5`.

Sample: `aacceeggiikkmmooqqssuuwwyy` gives `abcdefghijklmnopqrstuvwxyz`.

### Your Solution (Verified Correct)

```cpp
void solve() {
    string s {}; cin >> s;
    int n = s.length();
    if(n < 26) cout << - 1 << nl;
    else{
        bool flag = true;;
        char target = 'a';
        for(int i = 0; i < n; i++){
            if(s[i] <= target){
                s[i] = target;
                target++;
            }
            if(target > 'z') break;
            int remPlacements = 'z' - target + 1;
            if(remPlacements > (n - 1 - i)){
                flag = false;
                break;
            }
        }
        if(flag) cout << s << nl;
        else cout << -1 << nl;
    }
}
```

Checked as follows:

- The sample gives `abcdefghijklmnopqrstuvwxyz`.
- A string shorter than 26 gives `-1`.
- `z` repeated 26 times gives `-1`, since no letter can be used except `z`.
- `a` repeated 26 times gives the alphabet.
- On 3000 random strings (with a generator that produces both feasible and infeasible cases), every returned string was checked. Each character was raised, never lowered, and the alphabet appears as a subsequence. Every `-1` answer was confirmed infeasible by an independent DP over positions, with no mismatches. Of the 3000 cases, 451 returned a string and 2549 returned `-1`.

The logic is correct as written.

### Why the Greedy Works

A letter `c` can be placed at position `i` exactly when `s[i] <= c`, since letters can only be raised. The goal is a set of positions `p_0 < p_1 < ... < p_25` where `s[p_j] <= 'a' + j`.

The greedy matches each target letter at the earliest position where it is allowed. Using an earlier position never hurts, since it leaves at least as many positions for the later letters (the earliest-match argument in `Greedy_Algorithms.md` section 11). The remaining-positions check then detects impossibility as soon as too few positions are left.

### Worked Example

Input `aacceeggiikkmmooqqssuuwwyy`, first few positions:

```text
target  s[i]  s[i] <= target?  action           new target
  a      a    yes             set to 'a'        b
  b      a    yes             set to 'b'        c
  c      c    yes             keep 'c'          d
  d      c    yes             set to 'd'        e
  e      e    yes             keep 'e'          f
  f      e    yes             set to 'f'        g
```

In this sample each pair of equal letters supplies two consecutive alphabet letters, which is why the output is the full alphabet.

For the all-`z` input, the first position cannot match `a` (since `z > a`), and at `i = 0` there are 25 positions left for 26 letters, so the check returns `-1` at once.

### Complexity

- Time: `O(n)`, one pass.
- Space: `O(n)` for the string.

### Pitfalls

- Lowering a character to match a letter. Only increases are allowed, so a character greater than the target cannot be used.
- Forgetting the remaining-positions check. Without it, the scan can end with some letters unmatched and still print a string.
- Checking the remaining count against `n - i` instead of `n - 1 - i`. Position `i` is already used, so only the positions after it remain.

### Variants

- Require the alphabet as a substring rather than a subsequence: the match must be contiguous, and the greedy no longer applies directly.
- Allow decreases as well as increases: the test `s[i] <= target` changes to a two-sided check, and the greedy needs a new argument.
- Return the lexicographically smallest valid string: this needs a stricter rule about which increases to make, and the greedy above does not guarantee that.

### Reference

- [Codeforces 946C — String Transformation](https://codeforces.com/problemset/problem/946/C)
- Underlying technique: `Greedy_Algorithms.md` section 11 (greedy subsequence matching).


---

## 5. CodeChef TACHSTCK — Chopsticks (Sort, Then Pair Adjacent)

### Overview

[CodeChef TACHSTCK — Chopsticks](https://www.codechef.com/practice/course/greedy-algorithms/INTGRA01/problems/TACHSTCK): Chef has `N` sticks with lengths `L[i]`. Two sticks can form a pair when their lengths differ by at most `D`, and each stick can be used in at most one pair. The input is `N D` on the first line, then `N` lengths, one per line. Output the maximum number of pairs.

Constraints: `1 <= N <= 10^5`, `0 <= D <= 10^9`, `1 <= L[i] <= 10^9`.

Sample: `5 2` with lengths `1 3 3 9 4` gives `2`. The stick of length `9` cannot pair with anything, and the other four form two pairs.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, d {}; cin >> n >> d;
    vector <int> sticks(n, 0);

    for(int &i : sticks) cin >> i;
    sortall(sticks);

    int cnt {0}, left {0}, right {1};

    while(left < right && right < n){
        if(sticks[right] - sticks[left] <= d){
            cnt += 1;
            left = right + 1;
            right = left + 1;
        }
        else{
            left = right;
            right = left + 1;
        }
    }
    cout << cnt << nl;
}
```

Checked as follows:

- The sample gives `2`.
- `n = 1` gives `0`, since there is nothing to pair.
- Four equal sticks with `D = 0` give `2`.
- On 3000 random cases with up to 12 sticks, values up to 30 and `D` up to 10, the result matched an exact maximum matching. The exact matching was computed with a subset DP that pairs the lowest unused stick with every possible partner, so it does not use the greedy idea at all.
- A maximum input (`N = 10^5`) ran without errors under AddressSanitizer and UBSan.

The logic is correct as written. Your loop is the same as the scan described in `Greedy_Algorithms.md` section 13: pair when the next stick is close enough, and skip the current stick otherwise. It just writes the skip as `left = right`.

### Why the Greedy Works

After sorting, the leftmost stick `L[1]` is handled by one of two cases.

- If `L[2] - L[1] > D`, then `L[1]` cannot pair with any stick, since every other stick is at least `L[2]`. It is dropped at no cost.
- If `L[2] - L[1] <= D`, pairing `L[1]` with `L[2]` never hurts. Take any optimal pairing. If `L[1]` and `L[2]` are paired with others or are unpaired, the exchange in `Greedy_Algorithms.md` section 13 turns it into one that contains `(L[1], L[2])` with the same count. The stick partners `x` and `y` that move into the new pair both fall in `[L[2], L[2] + D]`, so they are within `D` of each other.

Once the first decision is fixed, the rest of the array is the same problem on fewer sticks, so the scan continues.

### Worked Example

Sample: `N = 5, D = 2`, lengths sorted to `[1, 3, 3, 4, 9]`.

```text
left  right   sticks       difference   action
  0     1     1, 3          2 <= 2     pair (1,3), cnt = 1, left = 2, right = 3
  2     3     3, 4          1 <= 2     pair (3,4), cnt = 2, left = 4, right = 5
  stop: right = 5 is not less than N

Answer: 2
```

Stick `9` is never paired. The official explanation pairs the sticks differently (`1` with `3`, and `3` with `4`), but the count is the same.

A case where skipping matters: `[1, 3, 4, 6]` with `D = 1`. The first pair `(1,3)` is too far apart, so `1` is skipped. Then `(3,4)` is within `D`, giving `1`. Fixed pairs `(1,3)` and `(4,6)` would give `0`.

### Complexity

- Time: `O(N log N)` for the sort, then `O(N)` for the scan.
- Space: `O(N)` for the array (`O(1)` extra beyond the sort).

### Pitfalls

- Pairing in fixed positions `(0,1), (2,3), ...`. This misses valid pairs that straddle a boundary, as the `[1, 3, 4, 6]` example shows.
- Forgetting to sort first. The scan relies on sorted order, so unsorted input gives a wrong count.
- Forgetting the loop bound `right < n`. Without it, `sticks[right]` reads past the end when the last stick is considered.
- Expecting every stick to be used. Some sticks are left over by design (the length-9 stick in the sample), so the count can be less than `N / 2`.

### Variants

- Check whether every stick can be paired: since the greedy count is optimal, a perfect pairing exists exactly when the count equals `N / 2`, which requires `N` to be even.
- Count the sticks that stay unpaired: this is `N - 2 * cnt`, using the same scan.

### Reference

- [CodeChef TACHSTCK — Chopsticks](https://www.codechef.com/practice/course/greedy-algorithms/INTGRA01/problems/TACHSTCK)
- Underlying technique: `Greedy_Algorithms.md` section 13 (greedy pairing after sorting).

---

## 6. CodeChef CHEFTMA — Chef and Time Machine (Threshold Matching)

### Overview

[CodeChef CHEFTMA — Chef and Time Machine](https://www.codechef.com/practice/course/heaps/HEAPP/problems/CHEFTMA): there are `N` days. Day `i` has `A_i` planned tasks and `B_i` completed tasks. The time machine has `K` white buttons and `M` black buttons, each with an integer on it.

- Pressing a white button `x` reduces the planned tasks of a day by `x`, but only if the planned tasks are at least `x` afterward (in effect, `x <= A_i - B_i`).
- Pressing a black button `x` increases the completed tasks of a day by `x`, but only if completed does not exceed planned afterward (again `x <= A_i - B_i`).
- Each day Chef presses at most one button. Each button can be pressed at most once: the retrieved statement excerpt states the one-button-per-day rule explicitly, and the once-only rule is how the solution models the problem. Check this against the full statement before relying on it.

Both button types reduce the uncompleted amount `A_i - B_i` by exactly `x` on the day they are used. The goal is to minimize the total uncompleted tasks after the presses.

The input is `T` test cases. Each has a line `N K M`, a line with `A_1..A_N`, a line with `B_1..B_N`, a line with the `K` white values, and a line with the `M` black values.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, k {}, m {};
    ll uncomplete_tasks{0}; cin >> n >> k >> m;
    vector <int> total_tasks (n, 0), completed_tasks(n, 0), white(k, 0), black(m, 0), diff_arr(n, 0);
    multiset <int> st;
    for(int &i : total_tasks) cin >> i;
    for(int &i : completed_tasks) cin >> i;
    for(int &i : white){
        cin >> i;
        st.insert(i);
    }
    for(int &i : black){
        cin >> i;
        st.insert(i);
    }

    for(int i = 0; i < n; i++){
        diff_arr[i] = total_tasks[i] - completed_tasks[i];
        uncomplete_tasks += diff_arr[i];
    }

    for(int i = 0; i < n && st.size() != 0; i++){
        auto ub = st.upper_bound(diff_arr[i]);
        if(ub == st.begin()) continue;
        ub--;
        uncomplete_tasks -= *ub;
        st.erase(ub);
    }

    cout << uncomplete_tasks << nl;
}
```

Checked as follows:

- Against an exact search that tries every assignment of at most one button to each day, with no button reused. The search ran on 3000 random cases with up to 5 days and up to 3 white and 3 black buttons per case, and every answer matched.
- A worked example (below) gives `1`, matching the exact search.
- A maximum-size input (`N = 10^5`, `K = M = 5 * 10^4`) ran in about `0.17` seconds.
- I did not reproduce the official sample from the problem page, since the statement page could not be fetched. The checks above use the rules as described in the statement.

The logic is correct as written. The greedy is proved correct in the next section.

### Why the Greedy Works

Treat each day as a slot with capacity `d_i = A_i - B_i`, and each button as an item with value `x`. A button fits a day when `x <= d_i`. The problem is to pick at most one item per slot, each item used once, to maximize total value. The code handles days in index order and gives each day the largest fitting button.

The exchange argument from `Greedy_Algorithms.md` section 14 applies. Let `v` be the largest button fitting day `i` among those still available. Any optimal assignment can be changed to give day `i` the button `v`, without lowering the total. The cases in that section cover every way an optimal assignment can treat day `i` and button `v`. Once day `i` is fixed, the other days form the same problem, so the greedy continues.

The implementation uses a multiset. `upper_bound(d_i)` finds the first button above the capacity, and stepping back once gives the largest fitting button. Erasing by iterator removes exactly one copy.

### Worked Example

Input: `N = 3, K = 2, M = 2`, `A = [5, 2, 7]`, `B = [1, 0, 3]`, white `[3, 1]`, black `[4, 2]`.

```text
diff per day   d = [4, 2, 4]          total uncompleted = 10
buttons        {1, 2, 3, 4}

day 1, d=4:  upper_bound(4) -> end, step back -> 4    remove 4    total = 10 - 4 = 6
day 2, d=2:  upper_bound(2) -> 3,   step back -> 2    remove 2    total = 6 - 2 = 4
day 3, d=4:  upper_bound(4) on {1,3} -> end, back -> 3  remove 3  total = 4 - 3 = 1

Answer: 1
```

The exact search over all assignments also gives `1`. Its best assignment is `4`, `2`, `3` on days 1, 2, 3, with value `9`.

### Complexity

- Time: `O((N + K + M) log(K + M))` for building the multiset and the greedy queries.
- Space: `O(K + M + N)`.

### Pitfalls

- Decrementing `begin()` when no button fits. The `ub == st.begin()` check prevents this.
- Erasing by value instead of by iterator. `st.erase(value)` would remove every copy of a button value, which can remove buttons that are still available.
- Using `int` for the total uncompleted amount. The code uses `long long` for the running total, which is needed once `N` is large.
- Forgetting that a button of value `x` is usable only when `x <= A_i - B_i`. Pressing it on a day where `x` is larger than the day's remaining amount is not allowed.

### Variants

- Chef may press several buttons on one day: each day can take a set of buttons whose values sum to at most `A_i - B_i`. This is a knapsack-type problem and the greedy above no longer applies.
- Days are processed in a different order: the exchange argument does not depend on order, so any day order gives an optimal result.

### Reference

- [CodeChef CHEFTMA](https://www.codechef.com/practice/course/heaps/HEAPP/problems/CHEFTMA)
- Underlying technique: `Greedy_Algorithms.md` section 14 (greedy threshold matching with an ordered multiset).

---

## 7. Codeforces 1418B — Negative Prefixes (Sort the Unlocked Values)

### Overview

[Codeforces 1418B — Negative Prefixes](https://codeforces.com/problemset/problem/1418/B): an array `a` of `n` integers, where each position is locked or unlocked. Unlocked values can be permuted among the unlocked positions. Let `p_j` be the prefix sum of the rearranged array, and let `k` be the largest `j` with `p_j < 0` (or `0` if there is none). Rearrange the unlocked values so that `k` is as small as possible, and print the array.

Input: `t` test cases. Each test has `n`, then `a_1..a_n` (`-10^5 <= a_i <= 10^5`), then `n` values `b_i`. Here `b_i = 0` means unlocked and `b_i = 1` means locked. This reading comes from the reference solutions, since the statement excerpt I could retrieve did not spell it out.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}; cin >> n; bool flag {false};
    vector <ll> arr(n , 0);
    vector <int> state(n, 0);

    for(ll &i : arr){
        cin >> i;
        if(i < 0) flag = true;
    }
    for(int &j : state) cin >> j;
    if(flag){
        // negative numbers exist
        vector <ll> intr_arr;
        for(int i = 0; i < n; i++){
            if(state[i] == 0){
                intr_arr.eb(arr[i]);
            }
        }
        sort(intr_arr.begin(), intr_arr.end(), greater<ll>());

        //modify array with orderings
        int ptr {0};
        for(int i = 0; i < n; i++){
            if(state[i] == 0){
                arr[i] = intr_arr[ptr];
                ptr += 1;
            }
        }
    }
    for(ll &i : arr) cout << i << " ";
    cout << nl;
}
```

Checked as follows:

- On 1500 random cases (up to 6 positions, values from `-10` to `10`, random locks), the output was checked against an exhaustive search. The search tried every arrangement of the unlocked values and kept the smallest `k`. Each output kept the locked positions fixed, used the same unlocked multiset, and reached the minimum `k`. All 1500 passed.
- Hand example `-5 2 7 -1` with locks `1 0 0 1`: output `-5 7 2 -1`. Prefix sums are `-5 2 4 3`, so `k = 1`. The original arrangement `-5 2 7 -1` gives `k = 2`.
- Input `-8 3 2` with locks `1 0 0`: output `-8 3 2`, unchanged, since the unlocked values are already descending.

The logic is correct as written. The shortcut that skips the sort when no value is negative is also correct, as explained below.

### Why the Greedy Works

The sorting argument is in `Greedy_Algorithms.md` section 15. Each prefix sum equals the fixed part plus the free values in the free positions up to that point. Placing the largest free values earliest maximizes each such sum, and it does so for every prefix at once. Maximizing all prefix sums means every position that could be negative is less likely to be negative, so the last negative index `k` cannot grow.

The shortcut is valid. If no value in the array is negative, every prefix sum is nonnegative in every arrangement. Then `k = 0` for all arrangements, and the original array is an acceptable answer. If some value is negative, the code sorts the unlocked values, which is optimal by the argument above, and the sort is not wasted.

### Worked Example

Input: `a = [-5, 2, 7, -1]`, locks `[1, 0, 0, 1]`. Unlocked positions are 2 and 3, holding `2` and `7`.

```text
original:   -5   2   7  -1    prefix: -5  -3   4   3    k = 2
sorted:     -5   7   2  -1    prefix: -5   2   4   3    k = 1

The unlocked values are placed as 7, then 2. Output: -5 7 2 -1
```

### Complexity

- Time: `O(n log n)`.
- Space: `O(n)`.

### Pitfalls

- Sorting ascending instead of descending. Ascending places small values first, which makes early prefix sums smaller. The `greater<ll>()` comparator is essential.
- Reading `b_i` the wrong way round. The code treats `state[i] == 0` as unlocked, which matches the reference solutions. Swapping this test moves the locked values instead.
- Sorting the locked values too. Only the unlocked positions move.
- Using `int` for the values. The values can be up to `10^5` in absolute value, and a prefix sum over `n` values can be larger, so `long long` is the safe type for the sums.

### Variants

- Maximize the number of nonnegative prefix sums: the descending arrangement maximizes every prefix sum at once, so it also maximizes the count of nonnegative prefixes.
- Any objective that increases in every prefix sum: the same descending arrangement is optimal for it.

### Reference

- [Codeforces 1418B — Negative Prefixes](https://codeforces.com/problemset/problem/1418/B)
- Underlying technique: `Greedy_Algorithms.md` section 15 (sorting the free slots).

---

## 8. Codeforces 1425A — Arena of Greed (Game Strategy by Residue)

### Overview

[Codeforces 1425A — Arena of Greed](https://codeforces.com/problemset/problem/1425/A): a chest holds `N` coins. Two players alternate, Mr. Chanek first. A move takes one coin, or takes half the coins if the chest is even. Both players maximize their own coins. Output the coins Mr. Chanek gets. Constraints: `1 <= T <= 10^5`, `1 <= N <= 10^18`.

Sample: `5` gives `2`, and `6` gives `4`.

### Your Solution (Verified Correct)

```cpp
void solve() {
    ll n {}, cnt {0}; cin >> n;
    int turn = 1;
    while(n){
        if(n % 2 != 0){
            if(turn == 1) cnt += 1;
            n -= 1;
            turn = 1 - turn;
        }
        else{
            if(n % 4 == 0 && n != 4){
                if(turn == 1) cnt += 1;
                n -= 1;
            }
            else{
                if(turn == 1) cnt += (n / 2);
                n /= 2;
            }
            turn = 1 - turn;
        }
    }
    cout << cnt << nl;
}
```

The debug macros in the submitted version do not change the logic. Checked as follows:

- The sample gives `2` and `4`.
- Against a minimax DP that computes the best total for the player to move, for every `N` from 1 to 3000. Every value matched.

The check covers `N` up to 3000 only. The code runs in `O(log N)`, so it handles `10^18` in principle, but that range was not checked directly. The logic is correct as written for the verified range.

### Why the Strategy Works

The move rule depends only on the pile size modulo 4 (and the special case `n = 4`). The DP confirms that these choices keep the opponent in a worse position at every step in the tested range. The notes do not prove the pattern for all `N`; the DP check is the basis for trusting it. See `Greedy_Algorithms.md` section 17 for the method.

### Worked Example

Input `N = 5`:

```text
turn   n    action                   cnt
  1    5    odd: take 1               1      n=4, turn 0
  0    4    n==4: take half, n=2      1      (opponent gains 2)
  1    2    n%4==2: take half, n=1    2      n=1, turn 0
  0    1    odd: take 1, n=0          2

Answer: 2
```

Input `N = 6`:

```text
turn   n    action                   cnt
  1    6    n%4==2: take half, n=3    3      n=3, turn 0
  0    3    odd: take 1, n=2          3
  1    2    n%4==2: take half, n=1    4      n=1, turn 0
  0    1    odd: take 1, n=0          4

Answer: 4
```

### Complexity

- Time: `O(log N)` per test case.
- Space: `O(1)`.

### Pitfalls

- Using `int` for `N`. `N` can reach `10^18`, so `long long` is required.
- Counting the opponent's coins. Only the current player's moves add to `cnt`.
- Forgetting the special case `n = 4`. Without it, `4 % 4 == 0` would take one coin instead of half.

### Variants

- Two heaps instead of one, each with the same move rules: the strategy changes, and the DP is the reliable way to find the new rule.
- Output the opponent's total instead: subtract the answer from `N`.

### Reference

- [Codeforces 1425A — Arena of Greed](https://codeforces.com/problemset/problem/1425/A)
- Underlying technique: `Greedy_Algorithms.md` section 17 (greedy play in two-player games).

---

## 9. Codeforces 1251B — Binary Palindromes (Parity Counting)

### Overview

[Codeforces 1251B — Binary Palindromes](https://codeforces.com/problemset/problem/1251/B): there are `n` binary strings. Any two characters, from any strings, can be swapped. Find the maximum number of strings that can be made palindromes at the same time.

Input: `Q` test cases (`Q <= 50`). Each test has `n` (`n <= 50`), followed by `n` binary strings.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, cnt0 {0}, alleven {1}; cin >> n;
    int ans {n};
    vector <string> str (n);
    for(auto &s : str){
        cin >> s;
        for(char &c : s) if(c == '0') cnt0 += 1;
        if(s.size() % 2 == 1) alleven = 0;
    }
    if(alleven && cnt0 % 2 != 0) ans -= 1;
    cout << ans << nl;
}
```

Checked as follows:

- Against an exhaustive search over every 0/1 arrangement of the pooled characters, cut into the given lengths, counting palindromes. The search ran on 1500 random cases with up to 3 strings of up to 4 characters, and every answer matched.
- Worked examples below gave the expected values.

The logic is correct as written.

### Why the Greedy Works

Only the total parity decides the answer. A palindrome of even length needs every character count even, and one of odd length needs exactly one odd count. An odd-length string can take the parity fix, so if any odd-length string exists, all `n` strings can be made palindromes. If every string has even length, each one needs an even zero count, so the total zero count must be even. When it is odd, one string must fail, and the answer is `n - 1`.

### Worked Example

Input `[01, 00]`: both even length, total zeros `1 + 2 = 3` (odd). Answer `n - 1 = 1`. Exhaustive check: two strings of length 2 need two equal pairs, but there is only one `1` for the pairs, so only one string can be a palindrome.

Input `[0, 01, 1]`: one string has odd length, so the answer is `n = 3`. The code printed `3`.

Input `[001, 1]`: the odd string `001` absorbs the parity fix, answer `n = 2`.

### Complexity

- Time: `O(total length)` per test case.
- Space: `O(1)` beyond the input strings.

### Pitfalls

- Checking parity per string. The decision depends on the pooled zero count.
- Counting `1`s instead of `0`s. Either works when the total length is fixed, but the code uses zeros consistently.
- Forgetting the odd-length case. Any odd-length string makes the answer `n`, whatever the zero count.

### Variants

- Count the maximum number of palindromes of a fixed length mix: the parity reasoning changes, and the greedy has to assign characters to lengths.
- Make all strings equal instead: a different counting argument applies.

### Reference

- [Codeforces 1251B — Binary Palindromes](https://codeforces.com/problemset/problem/1251/B)
- Underlying technique: `Greedy_Algorithms.md` section 16 (parity and counting invariants).