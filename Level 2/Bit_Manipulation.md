# Bit Manipulation and Bitmasking

Some problems mention bits or bitwise operators directly. Others do not, but the numbers involved are powers of two, or the question is about subsets, parity, or uniqueness, and binary is the natural base for those. The working rule: when solving a bitwise problem, think in bits; when solving an addition or multiplication problem, decimal is the right base.

## Table of Contents

1. [Where Bit Manipulation Is Used](#1-where-bit-manipulation-is-used)
2. [Binary Representation and Two's Complement](#2-binary-representation-and-twos-complement)
3. [Bitwise Operators: NOT, AND, OR, XOR](#3-bitwise-operators-not-and-or-xor)
4. [Shift Operators](#4-shift-operators)
5. [Core Bit Tricks](#5-core-bit-tricks)
6. [XOR Properties](#6-xor-properties)
7. [Bitmasking: Representing and Enumerating Subsets](#7-bitmasking-representing-and-enumerating-subsets)
8. [Submask Enumeration](#8-submask-enumeration)
9. [Bitmasking vs Backtracking](#9-bitmasking-vs-backtracking)
10. [Common Pitfalls](#10-common-pitfalls)
11. [Complexity Summary](#11-complexity-summary)

---

## 1. Where Bit Manipulation Is Used

Bitwise solutions show up in three ways:

- Problems that say "bitwise" in the statement (AND, OR, XOR of a range, or a required bit pattern).
- Problems about powers of two, parity, or doubling and halving, where binary digits carry the structure.
- Problems about subsets of a small set, where one integer can encode which elements are chosen.

The mental switch matters more than any single operator. If a problem's answer depends on which bits are set, reason about bit positions instead of decimal values.

---

## 2. Binary Representation and Two's Complement

An integer is a sequence of bits. Bit `i` (counting from 0 at the least significant end) contributes `2^i` when it is set.

```text
   bit:  7 6 5 4 3 2 1 0
  value: 0 0 0 0 1 0 1 1      = 8 + 2 + 1 = 11
```

Signed integers use two's complement. The top bit has weight `-2^(w-1)` in a `w`-bit number, so for a 32-bit `int`, `-1` is all 32 bits set.

Use `unsigned` or `long long` when the numbers may exceed `int` range or when the sign bit would get in the way.

---

## 3. Bitwise Operators: NOT, AND, OR, XOR

NOT (`~`) flips every bit. For two's complement, `~x == -x - 1`.

```cpp
cout << ~12;      // -13
```

The binary operators work position by position on two numbers:

| A | B | A & B (AND) | A \| B (OR) | A ^ B (XOR) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

- AND keeps a bit only when both are set. Use it to test or extract bits.
- OR sets a bit when either is set. Use it to combine flags.
- XOR sets a bit when exactly one is set. Use it to detect differences, or to pair things off (section 6).

```cpp
int a = 12, b = 10;          // 1100 and 1010
cout << (a & b) << " "        // 1000 = 8
     << (a | b) << " "        // 1110 = 14
     << (a ^ b);              // 0110 = 6
```

---

## 4. Shift Operators

Left shift `A << B` moves bits left by `B` positions, filling with zeros. This multiplies by `2^B`.

Right shift `A >> B` moves bits right by `B` positions. For non-negative values, this is integer division by `2^B` (floor).

```cpp
cout << (18 << 3);   // 144 = 18 * 8
cout << (18 >> 3);   // 2   = floor(18 / 8)
```

Rules to keep in mind:

- The shift count must be between `0` and the width of the type minus one. Shifting by `32` or more on a 32-bit `int` is undefined behavior.
- Right shift of a negative signed value is implementation-defined in older standards, and in practice arithmetic (sign-preserving). Avoid relying on it unless the type is unsigned.
- To shift a 1 into a high position, write `1LL << k` for `k >= 31`. Writing `1 << 40` on an `int` is undefined.

---

## 5. Core Bit Tricks

These show up in almost every bitwise problem. Each one is worth recognizing on sight.

```cpp
// Test whether bit i is set
bool set = (x >> i) & 1;

// Set bit i
x |= (1 << i);

// Clear bit i
x &= ~(1 << i);

// Toggle bit i
x ^= (1 << i);

// Lowest set bit as a value
int low = x & -x;          // x = 12 (1100) -> 4 (0100)

// Clear the lowest set bit
x &= (x - 1);              // x = 12 (1100) -> 8 (1000)

// Count set bits
int c = __builtin_popcount(x);        // unsigned int
int c64 = __builtin_popcountll(x);    // unsigned long long

// Power of two (and not zero)
bool pow2 = x && !(x & (x - 1));       // 64 -> true, 96 -> false
```

Checked: `12 & -12` gives `4`, `12 & 11` gives `8`, `__builtin_popcount(255)` gives `8`, and `64` is a power of two while `96` is not.

---

## 6. XOR Properties

XOR is the key operator for pairing and cancellation:

```text
a ^ a = 0         a ^ 0 = a
a ^ b = b ^ a     (a ^ b) ^ c = a ^ (b ^ c)
```

Single-number pattern: when every value appears twice except one, XOR of the whole array leaves exactly the unique value, because each pair cancels.

```cpp
vector<int> a = {4, 7, 4, 9, 7};
int single = 0;
for (int v : a) single ^= v;     // 9
```

Swapping two values without a temporary (works, but compilers handle plain swaps well, so use it only as a trick):

```cpp
p ^= q; q ^= p; p ^= q;          // p and q exchange values
```

Caution: this fails if `p` and `q` refer to the same variable, since the result becomes `0`.

---

## 7. Bitmasking: Representing and Enumerating Subsets

A bitmask is an integer whose bits encode a subset of `n` elements: bit `i` set means element `i` is chosen.

```text
mask = 10110 (binary) = 22
bits set at positions 1, 2, 4  ->  elements a[1], a[2], a[4] are chosen
```

Since `n` bits give `2^n` masks, iterating all masks from `0` to `2^n - 1` visits every subset exactly once. This replaces recursion when the subsets are generated by simple iteration.

```cpp
int n = a.size();
for (int mask = 0; mask < (1 << n); mask++) {
    for (int i = 0; i < n; i++) {
        if ((mask >> i) & 1) cout << a[i] << " ";
    }
    cout << "\n";
}
```

For `a = {1, 2, 3}` this prints all 8 subsets, from the empty line to `1 2 3`.

Use `1 << n` only while `n` is small (about 20 or fewer, since `2^n` grows fast). Beyond that, the count itself is too large to enumerate.

---

## 8. Submask Enumeration

Given a mask `m`, its submasks are the masks `s` where every set bit of `s` is also set in `m`. Enumerate them with:

```cpp
for (int s = m; ; s = (s - 1) & m) {
    // process submask s
    if (s == 0) break;
}
```

Checked: over all masks of `n = 4` bits, the total number of (mask, submask) pairs is `81 = 3^4`. Each element is either outside the mask, in the mask but not the submask, or in both, which gives 3 choices per position.

This is the standard tool for subset-DP problems where a state is a set and the transition chooses a subset of it.

---

## 9. Bitmasking vs Backtracking

Both generate subsets. The difference is the mechanism:

| | Backtracking (`Backtracking.md` section 1) | Bitmasking |
|---|---|---|
| How subsets are produced | Recursive include/exclude decisions | Iterating integers `0 .. 2^n - 1` |
| Undo step | Explicit (`pop_back` after recursing) | None: each mask is independent |
| Early pruning | Easy to add: skip a branch as soon as it fails | Harder: all masks are generated, unless the loop is restructured |
| Fits best when | Pruning matters, or the search is not a plain subset enumeration | The whole subset space is small and the work per subset is simple |
| Limit | Exponential in recursion depth | `2^n` with `n` small (about 20) |

A useful rule: if you would pass a `temp` vector around and pop it, a bitmask may be simpler; if you need to stop a branch early, backtracking is usually the better fit.

---

## 10. Common Pitfalls

- Using `1 << k` with `k >= 31` on an `int`. Use `1LL << k` for 64-bit positions.
- Operator precedence. `&` has lower precedence than `==`, so `z & 4 == 4` means `z & (4 == 4)`. With `z = 4` that evaluates to `0`, not `1`. Always parenthesize: `(z & 4) == 4`.
- Shifting by a count that is negative or at least the type's width (undefined behavior).
- Right-shifting a negative signed value and expecting division. Use unsigned types for bit extraction.
- Forgetting that `x & (x - 1)` and `x & -x` need `x > 0`. On zero, `x - 1` underflows for unsigned types.
- Enumerating `2^n` masks for large `n`. The loop runs out of time long before the answer is wrong.
- Mixing up `^` (XOR) with `**` or with exponentiation. In C++, `^` is always XOR.

---

## 11. Complexity Summary

- Single bit test, set, clear, toggle: `O(1)`.
- `__builtin_popcount`: `O(1)` hardware instruction on common targets.
- Enumerating all subsets of `n` elements: `O(2^n * n)` with the nested loop above, `O(2^n)` if the work per subset is constant.
- Enumerating all (mask, submask) pairs: `O(3^n)`.
