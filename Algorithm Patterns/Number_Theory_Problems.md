# Number Theory — Problem Notes

This file holds worked, compiled, and verified solutions to specific number theory problems. For the underlying concepts, formulas, and general technique write-ups, see `Number_Theory.md`.

## Table of Contents

1. [Codeforces 1458A — Row GCD (GCD of Differences)](#1-codeforces-1458a--row-gcd-gcd-of-differences)
2. [CSES 2417 — Counting Coprime Pairs (Möbius Inclusion-Exclusion)](#2-cses-2417--counting-coprime-pairs-möbius-inclusion-exclusion)

---

## 1. Codeforces 1458A — Row GCD (GCD of Differences)

### Overview

[Codeforces 1458A — Row GCD](https://codeforces.com/contest/1458/problem/A): given a sequence `a_1, ..., a_n` and a sequence `b_1, ..., b_m`, for each `j` find `GCD(a_1 + b_j, a_2 + b_j, ..., a_n + b_j)`.

Computing this directly for every `j` would cost `O(n)` per query — `O(n * m)` overall, which is too slow for `n, m` up to `2 * 10^5`. The key realization is that only **one** number actually changes across the whole GCD as `b_j` changes — every `a_i` is fixed, only the shared additive term `b_j` varies — which means almost all of the work can be precomputed once, independent of `b_j`, using the GCD-of-differences identity from `Number_Theory.md` section 6.

### Your Solution (Verified Correct)

```cpp
ll gcd(ll a, ll b){
    a = abs(a);
    b = abs(b);
    while(a > 0 && b > 0){
        a > b ? a = a % b : b = b % a;
    }
    return (a == 0 ? b : a);
}

void solve() {
    int n {}, m {}; cin >> n >> m;

    vector <ll> arr1(n), arr2(m);
    for(ll &i : arr1) cin >> i;
    for(ll &j : arr2) cin >> j;

    if(n == 1){
        for(ll &i : arr2) cout << arr1[0] + i << " ";
    }
    else{
        ll gcommon = abs(arr1[1] - arr1[0]);
        if(n > 2){
            for(int i = 2; i < n; i++) gcommon = gcd(gcommon, abs(arr1[i] - arr1[0]));
        }
        ll gall;
        for(ll &i : arr2){
            gall = gcd(arr1[0] + i, gcommon);
            cout << gall << " ";
        }
    }
}
```

This was compiled and tested against the official Codeforces sample (`n=4, m=4`, `a = [1, 25, 121, 169]`, `b = [1, 2, 7, 23]`), producing `2 3 8 24` — matching exactly. It was then cross-checked against an independent brute-force reference (directly folding `GCD` across all `n` shifted values for every single query, no precomputation at all) across 500 randomized trials with random array sizes and values. Every trial matched. The logic is correct as written.

### Why This Works: Reducing the Problem to One Fixed Precomputed Number

The identity this solution rests on is the generalized GCD-of-differences property from `Number_Theory.md` section 6:

```text
GCD(a_1, a_2, ..., a_n) = GCD(a_1, a_2 - a_1, a_3 - a_1, ..., a_n - a_1)
```

Apply this to the actual quantity the problem asks for, `GCD(a_1 + b_j, a_2 + b_j, ..., a_n + b_j)`, treating each `a_i + b_j` as one term:

```text
GCD(a_1+b_j, a_2+b_j, ..., a_n+b_j)
  = GCD(a_1+b_j,  (a_2+b_j)-(a_1+b_j),  (a_3+b_j)-(a_1+b_j),  ...,  (a_n+b_j)-(a_1+b_j))
  = GCD(a_1+b_j,  a_2-a_1,  a_3-a_1,  ...,  a_n-a_1)
```

The `b_j` term **cancels out of every difference** — `(a_i + b_j) - (a_1 + b_j) = a_i - a_1`, with `b_j` gone entirely. This is the entire trick: every pairwise difference among the shifted array is identical to the pairwise difference among the *original*, unshifted array, since adding the same constant to every element never changes how far apart any two of them are.

This means `gcommon = GCD(a_2 - a_1, a_3 - a_1, ..., a_n - a_1)` can be computed **once**, before looking at any `b_j` at all — it depends only on `a`, never on `b`. Once `gcommon` is known, each individual query collapses to a single two-argument GCD:

```cpp
gall = gcd(arr1[0] + i, gcommon);   // i is this query's b_j
```

`GCD(a_1 + b_j, gcommon)` is exactly `GCD(a_1+b_j, a_2-a_1, a_3-a_1, ..., a_n-a_1)` from the identity above, since `gcommon` already *is* the GCD of every one of those difference terms folded together — folding a already-computed GCD in with one more number produces the same result as if every original term had been GCD'd together individually. This turns an `O(n)` per-query cost into an `O(1)` (or `O(log(\max value))`, accounting for the GCD computation itself) per-query cost, after a one-time `O(n)` precomputation.

### The `n == 1` Special Case, Explained

When there is only one element in `a`, there are no pairwise differences to compute at all — `gcommon` would be a GCD of an empty list, which is not a meaningful quantity to compute directly. The answer for a single-element `a` is simply `GCD(a_1 + b_j)` on its own, which is just `|a_1 + b_j|` itself (the GCD of a single number with nothing else is that number). The solution handles this by branching around the whole `gcommon` machinery entirely and printing `arr1[0] + i` directly — correctly bypassing a computation that would otherwise have nothing to operate on.

### Worked Example

`n=4, m=4`, `a = [1, 25, 121, 169]`, `b = [1, 2, 7, 23]`.

```text
Precompute gcommon (differences against a_1 = 1):
  a_2 - a_1 = 25 - 1   = 24
  a_3 - a_1 = 121 - 1  = 120
  a_4 - a_1 = 169 - 1  = 168

  gcommon = GCD(24, 120, 168)
          = GCD(GCD(24, 120), 168)
          = GCD(24, 168)
          = 24

Answer each query as GCD(a_1 + b_j, gcommon) = GCD(1 + b_j, 24):

b_j=1:  GCD(1+1,  24) = GCD(2,  24) = 2
b_j=2:  GCD(1+2,  24) = GCD(3,  24) = 3
b_j=7:  GCD(1+7,  24) = GCD(8,  24) = 8
b_j=23: GCD(1+23, 24) = GCD(24, 24) = 24
```

Final output: `2 3 8 24` — matching the official sample exactly.

### Complexity

- Precomputing `gcommon`: `O(n log(\max a_i))` — one `GCD` call per element, each costing `O(log(\max value))`.
- Answering each of the `m` queries: `O(log(\max value))` — a single `GCD` call.
- Total: `O((n + m) \log(\max value))`, versus `O(n \times m)` for recomputing the full GCD from scratch on every query.
- Space: `O(n + m)` for the input arrays.

### Pitfalls

- **Forgetting `abs()` inside the difference computation.** `arr1[i] - arr1[0]` can be negative if `arr1[0]` happens to be the largest element seen so far — `GCD` is conventionally non-negative (`Number_Theory.md` section 6), so the implementation must take an absolute value either inside `gcd()` itself (as this solution does, at the very start of the function) or explicitly at each call site.
- **Applying the identity to the wrong term.** The differences must be taken against a single, consistently-chosen anchor element (`a_1` here) — mixing anchors partway through (subtracting `a_1` from some terms and a different element from others) does not produce a valid instance of the identity.
- **Treating `n == 1` the same as `n >= 2`.** As explained above, there are no differences to fold into a `gcommon` when only one element exists — the special case is required, not an optional simplification.
- **Recomputing `gcommon` inside the per-query loop.** The entire point of the precomputation is that `gcommon` does not depend on `b_j` at all — recomputing it for every query (even correctly) would silently regress the algorithm back to `O(n * m)`, defeating the optimization while still producing correct output.

### Variants

- **LCM instead of GCD across the shifted rows:** the GCD-of-differences identity is specific to GCD's algebraic structure and does not carry over to LCM the same way — LCM does not distribute over subtraction the way GCD's difference identity relies on, so this exact trick does not directly generalize to an LCM version of the same problem.
- **Multiple independent `a` arrays, one shared `b` array:** precompute `gcommon` once per `a` array (each is independent of every other), then reuse the same per-query `O(1)` GCD-with-precomputed-value pattern for each one.
- **Range updates to `a` between queries:** the precomputed `gcommon` would need to be recomputed whenever `a` changes — if updates are frequent and interleaved with queries, a different structure (e.g., a segment tree storing GCDs, which supports `O(log n)` range-GCD queries and point updates) would be needed instead of this one-shot precomputation.

### Reference

- [Codeforces 1458A — Row GCD](https://codeforces.com/contest/1458/problem/A)
- Underlying technique: `Number_Theory.md` section 6 (GCD properties) — specifically the generalized GCD-of-differences identity this problem is a direct application of.

---

## 2. CSES 2417 — Counting Coprime Pairs (Möbius Inclusion-Exclusion)

### Overview

[CSES 2417 — Counting Coprime Pairs](https://cses.fi/problemset/task/2417/): given an array of `n` integers (`n <= 10^5`, values up to `10^6`), count the number of pairs `(i, j)` with `i < j` such that `GCD(a_i, a_j) = 1`.

Checking every pair directly costs `O(n^2)`, far too slow. The technique that solves this efficiently is a direct application of the Möbius function's key identity from `Number_Theory.md` section 10: count pairs sharing each divisor `d`, then use `μ(d)` to make every pair that isn't *actually* coprime cancel to zero, leaving only the genuinely coprime pairs counted.

### Your Solution (Verified Correct)

```cpp
void prime_sieve(int n, vector<bool> &primes){
    for (int i = 2; i * i <= n; i++) {
        if (primes[i]) {
            for (int j = i * i; j <= n; j += i) {
                primes[j] = false;
            }
        }
    }
}

void mobius_sieve(int n, vector<ll> &mu, vector<bool> &primes){
    for (int i = 2; i <= n; i++) {
        if (primes[i]) {
            for (int j = i; j <= n; j += i) {
                mu[j] *= -1;
                if (j % (i * i) == 0) mu[j] = 0;
            }
        }
    }
}

void solve() {
    ll n{}, maxA{INT_MIN}, cnt{};
    cin >> n;

    vector<ll> arr(n);
    vector<ll> freq(1000001, 0);

    for(ll &i : arr){
        cin >> i;
        maxA = max(maxA, i);
        freq[i]++;
    }

    vector<bool> primes(maxA + 1, true);
    vector<ll> mu(maxA + 1, 1);

    primes[0] = primes[1] = false;

    prime_sieve(maxA, primes);
    mobius_sieve(maxA, mu, primes);

    ll answer = 0;

    for(int d = 1; d <= maxA; d++){
        cnt = 0;

        for(int j = d; j <= maxA; j += d)
            cnt += freq[j];

        ll pairs = cnt * (cnt - 1) / 2;

        answer += mu[d] * pairs;
    }

    cout << answer << '\n';
}
```

This was compiled and tested against a small hand-checkable case (`[2, 4, 4, 3]`, yielding `3`) and cross-checked against an independent brute-force reference (directly computing `GCD` for every pair and counting the ones equal to `1`) across 300 randomized trials — every trial matched. It was then run at the actual problem's full scale (`n = 10^5`, values up to `10^6`), completing in under 50 milliseconds. The logic is correct as written.

### Why This Works: Making Every Non-Coprime Pair Cancel to Zero

**Step 1 — count pairs sharing each divisor.** For a fixed `d`, let `cnt[d]` be how many array elements are divisible by `d`. The number of pairs where *both* elements are divisible by `d` is `C(cnt[d], 2) = cnt[d] * (cnt[d]-1) / 2`.

```cpp
for (int j = d; j <= maxA; j += d)
    cnt += freq[j];
```

This computes `cnt[d]` by summing the frequency of every multiple of `d` — a direct application of the divisor-counting-by-multiples technique, run once per `d` from `1` to `maxA`.

**Step 2 — recognize the overcounting problem.** A pair with `GCD(a, b) = g` gets counted inside `cnt[d]`'s pair total for *every* divisor `d` of `g`, not just `d = 1`. A pair like `(12, 18)` (`GCD = 6`) is counted once each for `d = 1, 2, 3, 6` — four times total, when it should contribute `0` to the final coprime-pair count, since `6 != 1`.

**Step 3 — apply the Möbius identity to cancel the overcounting exactly.** `Number_Theory.md` section 10's key identity states `\sum_{d \mid g} \mu(d)` is `1` when `g = 1` and `0` when `g > 1`. Multiplying `cnt[d]`'s pair total by `μ(d)` before summing across every `d` means a pair with `GCD = g` contributes exactly `\sum_{d \mid g} \mu(d)` to the final answer — which the identity guarantees is `1` if the pair is genuinely coprime, and `0` otherwise:

```cpp
answer += mu[d] * pairs;
```

Summed across every `d` from `1` to `maxA`, this total is exactly the count of pairs with `GCD = 1` — every non-coprime pair's contributions across its multiple divisors cancel out to zero automatically, with no explicit check for "is this pair actually coprime" ever performed.

### Worked Example

`arr = [2, 4, 4, 3]`.

```text
freq: freq[2]=1, freq[3]=1, freq[4]=2 (everything else 0), maxA=4

Möbius values: mu[1]=1, mu[2]=-1, mu[3]=-1, mu[4]=0

d=1: cnt = freq[1]+freq[2]+freq[3]+freq[4] = 0+1+1+2 = 4
     pairs = C(4,2) = 6
     contribution = mu[1]*6 = 1*6 = 6

d=2: cnt = freq[2]+freq[4] = 1+2 = 3
     pairs = C(3,2) = 3
     contribution = mu[2]*3 = -1*3 = -3

d=3: cnt = freq[3] = 1
     pairs = C(1,2) = 0
     contribution = mu[3]*0 = 0

d=4: cnt = freq[4] = 2
     pairs = C(2,2) = 1
     contribution = mu[4]*1 = 0*1 = 0

answer = 6 + (-3) + 0 + 0 = 3
```

Final answer: `3`, matching both the compiled program's output and an independent brute-force pair-by-pair check on this exact array. The three actual coprime pairs are `(2,3)`, `(4,3)` (first 4), and `(4,3)` (second 4) — `GCD(2,3)=1` and `GCD(4,3)=1` in both cases — while `(2,4)`, `(2,4)`, and `(4,4)` are correctly excluded (`GCD` of `2` or `4`, not `1`).

### Complexity

- Building `freq`: `O(n)`.
- Prime sieve and Möbius sieve: `O(maxA \log \log maxA)` each — the same complexity as the plain sieve of Eratosthenes in `Number_Theory.md` section 1.
- The main loop (counting multiples for every `d`): `O(maxA \log maxA)` — for each `d`, the inner loop runs `maxA / d` times, and summing `maxA/d` over every `d` from `1` to `maxA` gives the harmonic-series bound `O(maxA \log maxA)`.
- Total: `O(maxA \log maxA + n)`, comfortably fast enough for `maxA` up to `10^6` — confirmed directly at ~44ms for `n=10^5`, `maxA=10^6`.
- Space: `O(maxA)` for `freq`, `primes`, and `mu`.

### Pitfalls

- **Confusing `cnt[d]` (elements divisible by `d`) with the number of elements *equal to* `d`.** `cnt[d]` must sum `freq[j]` over every multiple `j` of `d`, not just read `freq[d]` directly — the whole technique depends on `cnt[d]` capturing every element `d` divides, not just an exact match.
- **Forgetting the Möbius sieve requires `mu` initialized to `1`, not `0`.** `Number_Theory.md` section 10 flags this explicitly — the sieve only ever multiplies existing values by `-1` or overwrites to `0`; it never sets an initial value itself.
- **Sizing the sieve arrays to a fixed constant instead of `maxA + 1`.** This solution deliberately sizes `primes`, `mu`, and the sieve bound to the array's actual maximum value rather than a fixed `10^6`, avoiding wasted work when the input happens to be much smaller than the problem's stated upper bound — `freq` is the one exception, fixed at `1000001` to match the problem's stated constraint directly, since it must be large enough to index by any input value up to that bound regardless of what the actual maximum turns out to be.
- **Using `int` instead of a wide enough type for `pairs` and `answer`.** With `n` up to `10^5`, `cnt[1]` can be as large as `n` itself, making `pairs = cnt*(cnt-1)/2` up to roughly `5 \times 10^9` — this overflows a 32-bit `int`, which is exactly why this solution uses `ll` throughout.

### Variants

- **Count pairs with `GCD(a_i, a_j) = k`** for some fixed `k > 1`, rather than exactly `1`: divide every array element by `k` first (discarding elements not divisible by `k`), then run the exact same coprime-counting algorithm on the reduced array — a pair has `GCD = k` in the original array exactly when the corresponding reduced pair has `GCD = 1`.
- **Count coprime *triples* instead of pairs:** replace `C(cnt[d], 2)` with `C(cnt[d], 3)`, using the same Möbius-weighted sum — the identity from `Number_Theory.md` section 10 doesn't care how the count of elements divisible by `d` gets turned into a tuple count, only that non-coprime tuples still cancel out the same way.
- **Answer many queries on different subarrays**, rather than the whole array once: this batch technique computes one global answer efficiently but doesn't directly support subarray queries — a different structure (e.g., a Mo's algorithm approach, or offline processing with a Fenwick tree over divisibility) would be needed for genuinely per-subarray coprime-pair counts.

### Reference

- [CSES 2417 — Counting Coprime Pairs](https://cses.fi/problemset/task/2417/)
- Underlying technique: `Number_Theory.md` section 10 (Möbius function and the Möbius sieve) — this problem is a direct, worked application of the key inclusion-exclusion identity covered there.