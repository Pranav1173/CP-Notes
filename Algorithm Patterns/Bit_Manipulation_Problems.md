# Bit Manipulation: Problem Notes

This file holds worked and verified solutions to bit manipulation problems. For the concepts and the full list of identities, see `Bit_Manipulation.md`.

## Table of Contents

1. [CodeChef BITEQU — Bitwise Equation (Construct Four Values)](#1-codechef-bitequ--bitwise-equation-construct-four-values)
2. [CodeChef IRSTXOR — Interesting XOR (Maximise a Product Given Its XOR)](#2-codechef-irstxor--interesting-xor-maximise-a-product-given-its-xor)
3. [CodeChef XORMUL — Xor and Multiply (Maximise a Product Under XOR)](#3-codechef-xormul--xor-and-multiply-maximise-a-product-under-xor)
4. [Codeforces 1601A — Array Elimination (Divisors of Bit Counts)](#4-codeforces-1601a--array-elimination-divisors-of-bit-counts)
5. [CodeChef BINADD — Binary Addition (Counting Loop Iterations)](#5-codechef-binadd--binary-addition-counting-loop-iterations)
6. [Codeforces 1669H — Maximal AND Bitmasks (Budgeted Greedy from the Top Bit)](#6-codeforces-1669h--maximal-and-bitmasks-budgeted-greedy-from-the-top-bit)
7. [Codeforces 1742G — Orray (Lexicographically Maximum Prefix OR)](#7-codeforces-1742g--orray-lexicographically-maximum-prefix-or)

---

## 1. CodeChef BITEQU — Bitwise Equation (Construct Four Values)

### Overview

[CodeChef BITEQU — Bitwise Equation](https://www.codechef.com/problems/BITEQU): given an integer `N`, find four distinct positive integers `a, b, c, d` such that

```text
(((a & b) | c) ^ d) = N
```

The task is a construction problem, not a search. Any valid quadruple is accepted, so the answer is judged by the equation, not by matching a fixed output.

The input has `T` test cases, each giving one `N`. The output for each is a line with `a b c d`.

I could not retrieve the full constraint on `N` from the problem page. The checks below cover `N` from `0` to `2000` exhaustively, plus random values up to `10^9`, plus the boundaries `2^32 - 1`, `2^33 - 1` and `10^9`.

### Your Solution (Verified Correct)

```cpp
void solve() {
    ll n;
    cin >> n;

    if (n == 0)
        cout << "5 4 2 6\n";
    else if (n == 1)
        cout << (1LL << 33) << " " << (1LL << 34) << " 3 2\n";
    else
        cout << (1LL << 33) << " " << (1LL << 34)
             << " 1 " << (n ^ 1LL) << "\n";
}
```

Checked as follows:

- For every `N` from 0 to 2000, plus 3000 random `N` up to `10^9`, and the boundary values above, each output was parsed and tested: all four numbers are positive and distinct, and `(((a & b) | c) ^ d) == N`. All 5004 cases passed.
- The logic is correct as written, within the verified range of `N`.

### Why the Construction Works

Take `a = 2^33` and `b = 2^34`. They have no bits in common, so `a & b = 0`. Then `0 | c = c`, and the equation reduces to `c ^ d = N`.

Choose `c = 1`, so `d = N ^ 1`. Since `1 ^ (N ^ 1) = N`, the equation holds. Now check the conditions:

- Distinctness: `c = 1` must differ from `d`, which means `N ^ 1 != 1`, i.e. `N != 0`. `d = N ^ 1` stays below `2^33` whenever `N` does, so it cannot equal `a = 2^33` or `b = 2^34`. Those two always differ from `c = 1`, and from each other.
- Positivity: `d = N ^ 1` is positive unless `N ^ 1 = 0`, i.e. `N = 1`.

So the general formula fails in exactly two cases, `N = 0` (where `d = c = 1`) and `N = 1` (where `d = 0`). Those get their own explicit answers:

- `N = 0`: `a = 5, b = 4, c = 2, d = 6`. Here `5 & 4 = 4`, `4 | 2 = 6`, `6 ^ 6 = 0`.
- `N = 1`: `a = 2^33, b = 2^34, c = 3, d = 2`. Here `a & b = 0`, `0 | 3 = 3`, `3 ^ 2 = 1`.

### Worked Example

`N = 5`:

```text
a = 2^33, b = 2^34, c = 1, d = 5 ^ 1 = 4

a & b    = 0                   (no common bits)
0 | c    = 1
1 ^ d    = 1 ^ 4 = 5           equals N
```

`N = 0` and `N = 1` use the explicit answers above.

### Complexity

- Time: `O(1)` per test case.
- Space: `O(1)`.

### Pitfalls

- Using `int` for `2^33` and `2^34`. Those values overflow `int`, so the `1LL` shifts are required.
- Forgetting the special cases. For `N = 0` the general formula gives `d = 1 = c`, which breaks distinctness. For `N = 1` it gives `d = 0`, which is not positive.
- Choosing `a` and `b` that share bits. If `a & b` is not zero, the `| c` and `^ d` steps depend on more bits and the simple reduction to `c ^ d = N` no longer holds.
- Assuming a fixed output is expected. Any correct quadruple should be accepted, so compare by the equation, not by text.

### Variants

- Same equation, but `a, b, c, d` must be below a small bound (for example `2^31`): the construction must use smaller powers of two, and the bound on `N` has to be checked against the chosen values.
- Find `a, b, c, d` for a different expression, such as `((a ^ b) & c) | d = N`: the same method applies, by choosing values whose contribution to the expression is easy to isolate, then checking the special cases.
- Count how many quadruples satisfy the equation for a small `N`: a brute force over small values works, but the counting needs a different argument for large values.

### Reference

- [CodeChef BITEQU — Bitwise Equation](https://www.codechef.com/problems/BITEQU)
- Underlying identities: `Bit_Manipulation.md` section 6 (properties of bitwise operators, especially 6.2 and 6.4).

---

## 2. CodeChef IRSTXOR — Interesting XOR (Maximise a Product Given Its XOR)

### Overview

[CodeChef IRSTXOR — Interesting XOR](https://www.codechef.com/problems/IRSTXOR): given `C`, let `d` be the smallest integer with `2^d > C`. Choose `0 <= A, B < 2^d` with `A ^ B = C` so that `A * B` is as large as possible. Output the maximum product. There are up to `10^5` test cases and `C <= 10^9`.

Note: I could not retrieve the full statement text. The description above is the reading that the solution and its verification use.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int c {}, l {}, flag {}; cin >> c;
    while(c >> l) l += 1;
    ll a {}, b {}, mb {0};
    for(int i = 0; i < l; i++){
        int bit = (c >> i) & 1;
        if(bit == 0){
            a += (1LL << i);
            b += (1LL << i);
        }
        else{
            b += (1LL << i);
            mb = max(1LL << i, mb);
        }
    }
    a += mb;
    b -= mb;
    cout << a * b << nl;
}
```

Checked as follows:

- Against brute force over every pair `A, B < 2^d` for every `C` from 1 to 3000: no mismatches.
- Sanitizers on the same code: clean.

The logic is correct as written, for the range checked.

### Why the Construction Works

Let `t` be the highest set bit of `C`, and let `l` be the bit length of `C`, so `d = l`.

- Bits of `C` that are `0`: both `A` and `B` receive the bit. Their XOR gets `0` there, as required, and the two numbers stay equal in those positions.
- Bits of `C` that are `1`: only `B` receives the bit. The XOR gets `1` there, as required.
- The highest set bit `t` is then moved from `B` to `A`. The XOR at that position is still `1`, since now only `A` has it.

The sum `A + B` is fixed by the construction, and the product of two numbers with a fixed sum is largest when they are as close as possible. Keeping the shared zero-bit parts together and moving the highest bit to one side keeps `A` and `B` close, which is why the product comes out maximal. The brute-force check is what confirms this for the tested range.

Dry run with `C = 5` (binary `101`, so `l = 3`):

```text
i = 0: bit 1 -> b += 1, mb = 1
i = 1: bit 0 -> a += 2, b += 2
i = 2: bit 1 -> b += 4, mb = 4
a = 2 + 4 = 6,  b = 1 + 2 + 4 - 4 = 3
A ^ B = 6 ^ 3 = 5,  A * B = 18
```

Brute force over `A, B < 8` with `A ^ B = 5` also gives `18`.

### Complexity

- Time: `O(log C)` per test case.
- Space: `O(1)`.

### Pitfalls

- Using `int` for the product. The products reach about `2^60` for `C` near `10^9`, so `long long` is needed.
- Forgetting that `d` is the bit length of `C`, not `C` itself. Choosing `A` and `B` below a wrong bound gives a wrong maximum.
- Assuming the highest set bit has to stay in `B`. Moving it to `A` is what balances the two numbers.

### Variants

- Maximise `A + B` instead of the product: since `A + B = C + 2 * (A & B)`, the sum grows with `A & B`, which needs a different construction (set both numbers in every position where `C` has a `0`, within the bound `2^d`).
- Minimise the product: the same idea with the roles of the balanced and unbalanced split reversed.

### Reference

- [CodeChef IRSTXOR — Interesting XOR](https://www.codechef.com/problems/IRSTXOR)
- Underlying identities: `Bit_Manipulation.md` section 6.4 (sum and carry identities) and section 6.9 (geometric sums).

---

## 3. CodeChef XORMUL — Xor and Multiply (Maximise a Product Under XOR)

### Overview

[CodeChef XORMUL — Xor and Multiply](https://www.codechef.com/problems/XORMUL): given `N` and `A`, `B` with `0 <= A, B < 2^N`, find `X` with `0 <= X < 2^N` that maximises `(A ^ X) * (B ^ X)`.

Note: I could not retrieve the full statement text. The description above is the reading that the solution and its verification use. The editorial's wording was consistent with maximising the product of the two XOR results.

### Your Solution (Verified Correct)

```cpp
void solve() {
    ll n {}, a {}, b {}, btsz_a {}, btsz_b {}, mx_pos {-1}; cin >> n >> a >> b;

    while(a >> btsz_a) btsz_a += 1;
    while(b >> btsz_b) btsz_b += 1;

    ll max_sz = max(btsz_a, btsz_b);

    vector <int> A (n, 0), B (n , 0), X (n, 0);
    for(int i = 0; i < btsz_a; i++) A[i] = (a >> i) & 1;
    for(int j = 0; j < btsz_b; j++) B[j] = (b >> j) & 1;

    for(int k = 0; k < n; k++){
        // case 1 : both A and B bits same
        if(A[k] == B[k]) X[k] = 1 - A[k];
        else{
            mx_pos = k;
            X[k] = 1 - B[k];
        }
    }
    if(mx_pos != -1) X[mx_pos] = 1 - A[mx_pos];

    ll x {};

    for(int i = 0; i < n; i++){
        if(X[i] == 1) x += (1LL << i);
    }

    cout << x << nl;
}
```

Checked as follows:

- Against brute force over every `X` in `[0, 2^N)` for all `N` from 1 to 7, on 6000 sampled `(N, A, B)` triples: no mismatches. The check compared the product from the code's `X` with the best product over all `X`, not the value of `X` itself, since several `X` can tie.
- Sanitizers on the same code: clean.

The logic is correct as written, for the range checked.

### Why the Construction Works

Write `A_k`, `B_k` for the bits of `A` and `B`.

- Positions where `A_k = B_k`: `A ^ X` and `B ^ X` both get the same bit whatever `X` is. Choosing `X_k = 1 - A_k` sets that bit in both results, so both products gain it. This is the part that does not trade off.
- Positions where `A_k != B_k`: exactly one of the two results gets the bit, and the choice decides which. The sum of the two results is fixed by the shared bits, so the product is largest when the two results are as close as possible.
- The highest differing position dominates the difference between the two results, since it outweighs all lower differing positions together (section 6.9). The code fixes that position to balance the pair, and sets the lower differing positions so the two results stay as close as possible.

Dry run with `N = 3`, `A = 1` (`001`), `B = 6` (`110`):

```text
bit 0: A=1, B=0 differ -> mx_pos = 0, X0 = 1 - B0 = 1
bit 1: A=0, B=1 differ -> mx_pos = 1, X1 = 1 - B1 = 0
bit 2: A=0, B=1 differ -> mx_pos = 2, X2 = 1 - B2 = 0
override at mx_pos = 2: X2 = 1 - A2 = 1
X = 101 (binary) = 5
(1 ^ 5) * (6 ^ 5) = 4 * 3 = 12
```

Brute force over `X` in `[0, 8)` gives maximum `12`, attained at `X = 2` and `X = 5`. The code's `X = 5` is one of the maximisers.

### Complexity

- Time: `O(N + log A + log B)` per test case.
- Space: `O(N)` for the bit arrays.

### Pitfalls

- Missing the tie: several `X` can give the same maximum product, so compare products, not `X`.
- Forgetting that bits above `N` must stay outside the problem. The arrays are sized by `N`, and bits of `A` or `B` at position `N` or higher would break the argument.
- Using `int` for the product. Products can reach about `2^(2N)`, so use `long long` for large `N`.

### Variants

- Maximise `(A ^ X) + (B ^ X)`: positions where `A` and `B` agree contribute twice their bit value whichever `X` is chosen, so the choice is made only to set those bits, and the differing positions contribute the same amount either way.
- Minimise the product instead of maximising it: the balance argument reverses.

### Reference

- [CodeChef XORMUL — Xor and Multiply](https://www.codechef.com/problems/XORMUL)
- Underlying identities: `Bit_Manipulation.md` section 6.4 (sum and carry identities) and section 6.9 (geometric sums).

---

## 4. Codeforces 1601A — Array Elimination (Divisors of Bit Counts)

### Overview

[Codeforces 1601A — Array Elimination](https://codeforces.com/problemset/problem/1601/A): given an array `a_1 .. a_n` of non-negative integers, find every `k` (with `1 <= k <= n`) such that the whole array can be made zero with elimination operations of parameter `k`. An operation chooses `k` distinct indices. The AND `x` of the chosen values is computed, and each chosen value is XORed with `x`. Print all valid `k` in increasing order.

Note: I could not retrieve the full statement text. The operation above is the reading the solution and its check use. It agrees with the community explanation: a bit is cleared only when all `k` chosen elements have it set.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n {}, sz {0}; cin >> n;
    vector <ll> nums(n, 0);
    unordered_map <int, int> mp;
    for(ll &i : nums){
        cin >> i;
        while(i >> sz) sz += 1;
        for(int k = 0; k < sz; k++) if((i >> k) & 1) mp[k] += 1;
    }

    bool flag {true};
    vector <int> ans; ans.eb(1);
    for(int i = 2; i <= n; i++){
        flag = true;
        for(auto &pr : mp){
            if(pr.second % i != 0){
                flag = false;
                break;
            }
        }
        if(flag) ans.eb(i);
    }

    for(int &i : ans) cout << i << " ";
    cout << nl;
}
```

Checked as follows:

- Against a breadth-first search over all reachable arrays of the operation, for 300 random arrays with `n <= 4` and values below 8. Every set of valid `k` matched.
- The code keeps `sz` across elements. That is safe: `sz` is an upper bound on the bit length, and bits above an element's length are zero.

The logic is correct as written, for the range checked.

### Why the Condition Is Divisibility

Look at one bit position. An operation with parameter `k` either clears that bit in all `k` chosen elements (when all `k` have it set), or leaves it alone. So the number of elements with that bit changes only by `0` or `-k`. To reach zero, the count for each bit must be divisible by `k`.

The converse also holds, so `k` works exactly when it divides the count of every bit. Bits with count `0` are divisible by anything, so only the bits that actually occur matter.

Dry run with `[3, 3]` (`n = 2`): bit 0 is set in both, count `2`; bit 1 is set in both, count `2`. Both counts are divisible by `1` and `2`, so the answer is `1 2`. The code printed `1 2`.

Dry run with `[3, 5]` (`n = 2`): bit 0 is set in both (count `2`), bit 1 is set only in `3` (count `1`). `2` does not divide `1`, so the answer is `1`. The code printed `1`.

### Complexity

- Time: `O(n * log(max a) + n * d)`, where `d` is the number of distinct bit positions that occur (at most about 30 for 32-bit values). The divisor loop is `O(n)` per bit.
- Space: `O(log(max a))` for the counts.

### Pitfalls

- Testing divisibility of the total number of set bits instead of the count per bit position.
- Forgetting that `k = 1` is always valid, so `1` must be printed even when the array is all zeros.
- Using `int` for the array values. The code reads them as `long long`; use a 64-bit type whenever the values may exceed 32 bits (the value limit was not verified here).

### Variants

- Count the number of valid `k` only: the same divisibility test, counted instead of printed.
- Each operation must use exactly `k` elements, and the elements are not necessarily distinct: a different counting argument is needed, and the divisibility rule does not transfer directly.

### Reference

- [Codeforces 1601A — Array Elimination](https://codeforces.com/problemset/problem/1601/A)
- Underlying identities: `Bit_Manipulation.md` section 6.2 (AND and OR properties) and section 6.6 (popcount identities).

---

## 5. CodeChef BINADD — Binary Addition (Counting Loop Iterations)

### Overview

[CodeChef BINADD](https://www.codechef.com/problems/BINADD): given two binary strings `A` and `B`, the answer is the number of iterations of the loop below, run on the numbers they represent:

```text
while B != 0:
    U = A ^ B
    V = (A & B) << 1
    A = U
    B = V
```

The editorial presents this loop as a bit-by-bit adder. The answer is the number of iterations, which equals the length of the longest carry chain in the addition.

Note: I could not retrieve the full statement text. The description above is the one the editorial gives and the one the solution and checks use.

### Your Solution (Verified Correct)

```cpp
void solve() {
    string a, b;
    cin >> a >> b;

    bool b_nonzero = (b.find('1') != string::npos);

    reverse(a.begin(), a.end());
    reverse(b.begin(), b.end());

    int n = max(a.size(), b.size());

    a.resize(n, '0');
    b.resize(n, '0');

    int ans = 0;
    bool has_generate = false;

    for (int i = 0; i < n; i++) {
        if (a[i] == '1' && b[i] == '1') {
            has_generate = true;

            int cnt = 0;
            int j = i + 1;

            while (j < n &&
                   a[j] != b[j]) {
                cnt++;
                j++;
            }

            ans = max(ans, 2 + cnt);
        }
    }

    if (!has_generate) {
        cout << (b_nonzero ? 1 : 0) << '\n';
    }
    else {
        cout << ans << '\n';
    }
}
```

Checked as follows:

- Against a literal simulation of the loop above, on every pair of binary strings with lengths 1 to 4, plus 3000 random pairs with lengths up to 14. All 3900 cases matched.
- Sanitizers on the same code: clean.

The logic is correct as written, for the range checked.

### Why the Chain Length Gives the Iteration Count

A carry is generated at a position where both bits are `1`. In the next round, that carry moves one position up. It keeps moving while the position above has exactly one `1` (so the XOR is `1` and the AND is `0`), and it stops at a position where both bits are `0` (no carry in) or both are `1` (a new carry is generated there, which starts its own chain).

So a chain starting at a `1 1` pair at position `i` lasts for the two rounds that generate and absorb it, plus one round for each following position where the bits differ. The loop runs until no carry is left, so the total number of rounds is the longest such chain. The code computes `2 + cnt` for each generate position and takes the maximum. When there is no generate position, the loop runs once if `B` is nonzero (the XOR moves `B`'s bits into `A`), and not at all if `B` is zero. The `b_nonzero ? 1 : 0` branch covers that case.

Dry run with `A = 1011` (11) and `B = 1101` (13):

```text
round 1:  U = 1011 ^ 1101 = 0110,  V = (1011 & 1101) << 1 = 10010    (A = 6,  B = 18)
round 2:  U = 6 ^ 18 = 20,         V = (6 & 18) << 1 = 100            (A = 20, B = 4)
round 3:  U = 20 ^ 4 = 16,         V = (20 & 4) << 1 = 1000           (A = 16, B = 8)
round 4:  U = 16 ^ 8 = 24,         V = (16 & 8) << 1 = 0              (A = 24, B = 0)
answer: 4 rounds

code:  position 0 is 1 1 (generate), then positions 1 and 2 differ (cnt = 2), so 2 + 2 = 4
```

### Complexity

- Time: `O(max(|A|, |B|))` per test case.
- Space: `O(max(|A|, |B|))` for the padded strings.

### Pitfalls

- Reversing only one string, or forgetting to pad the shorter one. The positions must line up from the least significant bit.
- Returning `0` when `B` is nonzero but there is no carry. The loop still runs once, so the answer is `1`.
- Stopping the chain at a `1 1` position instead of counting it as the start of a new generate. The code handles that by taking the maximum over all generate positions.

### Variants

- Count the carries generated, rather than the rounds: the number of positions with both bits set, with the chain logic removed.
- Compute the sum of the two numbers directly: use the carry-loop identity in `Bit_Manipulation.md` section 6.4.

### Reference

- [CodeChef BINADD](https://www.codechef.com/problems/BINADD)
- Underlying identities: `Bit_Manipulation.md` section 6.4 (sum and carry identities).

---

## 6. Codeforces 1669H — Maximal AND Bitmasks (Budgeted Greedy from the Top Bit)

### Overview

[Codeforces 1669H — Maximal AND Bitmasks](https://codeforces.com/problemset/problem/1669/H): given an array `a` of `n` integers and a budget `k`, make the bitwise AND of the array as large as possible. Each unit of budget sets one bit in one element.

Note: I could not retrieve the full statement. The model above is the one the solution and its checks use. It agrees with the public reference solution I found, which charges one unit for each element that lacks a bit.

### Your Solution (Verified Correct, Under the Model)

```cpp
void solve() {
    int n {}, k {}, sz {0}; cin >> n >> k;
    vector <int> nums (n, 0), mp (31, 0);
    for(int &i : nums){
        cin >> i; sz = 0;
        while(i >> sz) sz += 1;
        for(int l = 0; l < sz; l++) if((i >> l) & 1) mp[l] += 1;
    }

    int ans {0};

    for(int i = 30; i >= 0; i--){
        if(mp[i] == n) ans += (1 << i);
        else{
            if(n - mp[i] <= k){
                k -= (n - mp[i]);
                ans += (1 << i);
            }
            else continue;
        }
    }

    cout << ans << nl;
}
```

Checked as follows:

- For 2000 random arrays with values below 64, `n` up to 4 and `k < n`, the code matched an exhaustive search over every target `v < 64`. The search charged `popcount(v & ~x)` to each element `x`, which is the number of bits that element must gain.
- Sanitizers on the same code: clean.
- For `k >= n` the greedy can also set bits above 6. That case was not checked by the exhaustive search, so the notes do not claim it verified.

The logic is correct as written, for the model and range checked.

### Why the Greedy Works

The cost of a target `v` is additive over its bits. Let `c_b` be the number of elements that lack bit `b`. Making every element a superset of `v` costs `sum over bits b in v of c_b`, because each bit of `v` is paid once for each element that lacks it.

So the problem is: choose a set of bits with total cost at most `k`, maximising the value. Bit `b` is worth `2^b`, and by section 6.9 that is more than all lower bits together. The top bit therefore dominates, so decide bits from the top down: take a bit whenever its cost still fits the remaining budget. Taking a high bit is never worse than any combination of lower bits.

The `mp[i] == n` branch takes bits that are already present in every element at cost `0`. That also covers the original AND, so the code does not need to start from it separately.

Dry run with `a = [9, 13]` (`1001`, `1101`), `k = 1`:

```text
bit 3: both have it         mp = 2 = n          -> take, ans = 8
bit 2: 13 has it, 9 lacks   cost 1 <= k = 1     -> take, k = 0, ans = 12
bit 1: neither has it       cost 2 > k = 0      -> skip
bit 0: both have it         mp = 2 = n          -> take, ans = 13

answer 13
```

Check: `9 | 4 = 13` and `13` have AND `13`. The result `13` is `1101`, so the AND is `1101` once the top bits are placed.

### Complexity

- Time: `O(n * log(max a) + log(max a))` per test case.
- Space: `O(log(max a))` for the counts.

### Pitfalls

- Starting from the original AND and then adding bits without checking cost. The `mp[i] == n` case is what makes that work.
- Treating each bit as independent in the budget. The budget is shared, so a lower bit can make a higher one unaffordable only if it was taken first; the top-down order avoids this.
- Skipping a bit and then taking a lower one that costs less. This is allowed and correct, because a skipped high bit cannot be recovered by lower bits.

### Variants

- Maximise the OR instead of the AND: the cost structure is different, and the greedy argument needs redoing.
- Each operation adds `1` to an element instead of setting one bit: the cost of a bit is no longer the count of elements lacking it, and the reduction does not apply directly.

### Reference

- [Codeforces 1669H — Maximal AND Bitmasks](https://codeforces.com/problemset/problem/1669/H)
- Underlying identities: `Bit_Manipulation.md` section 6.9 (geometric sums of powers of two) and section 6.12 (budgeted greedy from the top bit).

---

## 7. Codeforces 1742G — Orray (Lexicographically Maximum Prefix OR)

### Overview

[Codeforces 1742G — Orray](https://codeforces.com/contest/1742/problem/G): given an array `a` of `n` nonnegative integers, rearrange it so that the prefix OR array `b_i = a_1 | ... | a_i` is lexicographically maximum. Any optimal arrangement is accepted.

Constraints from the statement: `1 <= t <= 100`, `1 <= n <= 2 * 10^5`, `0 <= a_i <= 10^9`, and the sum of `n` is at most `2 * 10^5`.

### Your Solution (Verified Correct)

```cpp
void solve() {
    int n;
    cin >> n;

    vector<int> a(n);
    for (int &x : a) cin >> x;

    vector<int> ans;
    vector<bool> used(n, false);

    int currentOR = 0;

    // At most 30 useful selections
    for (int step = 0; step < 30; step++) {
        int bestIdx = -1;
        int bestVal = 0;

        for (int i = 0; i < n; i++) {
            if (used[i]) continue;

            int effective = a[i] & (~currentOR);

            if (effective > bestVal) {
                bestVal = effective;
                bestIdx = i;
            }
        }

        // No remaining element can increase the prefix OR
        if (bestIdx == -1) break;

        ans.push_back(a[bestIdx]);
        used[bestIdx] = true;

        currentOR |= a[bestIdx];
    }

    // Remaining elements can be appended in any order
    for (int i = 0; i < n; i++) {
        if (!used[i]) {
            ans.push_back(a[i]);
        }
    }

    for (int x : ans) cout << x << " ";
    cout << '\n';
}
```

Checked as follows:

- Against brute force over all permutations, on 1500 random arrays with `n` up to 6 and values below 16. The code's prefix-OR array equalled the lexicographic maximum every time, and the output was a permutation of the input.
- The five sample cases from the statement: each output is a valid answer. For example `8 4 2 1` gives prefix ORs `8, 12, 14, 15`, and `7 1 4 2 3 4 5 1` gives all `7`s.
- The loop runs at most 30 times because each useful step adds at least one new bit, and all values are below `2^30`.

The logic is correct as written, for the range checked.

### Why the Greedy Works

The prefix OR can only gain bits, and it is lexicographically larger when its value at the earliest differing position is larger. So at each step, the best choice is the element that makes the current OR as large as possible.

Choosing `x` gives `cur | x = cur + (x & ~cur)`. Maximising `x & ~cur` is therefore the same as maximising the new OR. The code uses this quantity directly as `effective`.

Ties are harmless. Two elements with the same `effective` produce the same OR, so the OR state after the step is identical, and the remaining choices are equivalent.

When no remaining element adds a new bit, every later prefix OR stays the same, so the leftover elements can go in any order.

Dry run with `a = [1, 2, 4, 8]`:

```text
step 1: effective = a[i] (cur = 0); max is 8     -> take 8,  cur = 8
step 2: effective: 1->1, 2->2, 4->4; max is 4    -> take 4,  cur = 12
step 3: effective: 1->1, 2->2; max is 2          -> take 2,  cur = 14
step 4: effective: 1->1; max is 1                -> take 1,  cur = 15
answer: 8 4 2 1, prefix OR 8 12 14 15
```

### Complexity

- Time: `O(30 * n)` per test case.
- Space: `O(n)`.

### Pitfalls

- Choosing by value rather than by new bits. The largest element is not always the best, since a large element may add nothing new.
- Forgetting the leftover elements. They must still be printed, after the useful ones.
- Stopping at a step with `effective = 0` only when the loop ends. The code breaks as soon as no element adds bits, which is correct.

### Variants

- Minimise the lexicographic prefix OR: the choice flips, and the argument is different.
- Maximise the sum of the prefix ORs: the same greedy works, because each step's OR is as large as possible.

### Reference

- [Codeforces 1742G — Orray](https://codeforces.com/contest/1742/problem/G)
- Underlying technique: `Bit_Manipulation.md` section 6.13 (greedy prefix OR).