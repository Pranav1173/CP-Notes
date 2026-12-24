# Bit Manipulation and Bitmasking

Some problems mention bits or bitwise operators directly. Others do not, but the numbers involved are powers of two, or the question is about subsets, parity, or uniqueness, and binary is the natural base for those. The working rule: when solving a bitwise problem, think in bits; when solving an addition or multiplication problem, decimal is the right base.

## Table of Contents

1. [Where Bit Manipulation Is Used](#1-where-bit-manipulation-is-used)
2. [Binary Representation and Two's Complement](#2-binary-representation-and-twos-complement)
   - [2.1 Types of Problems: Bit-Independent vs Bit-Dependent](#21-types-of-problems-bit-independent-vs-bit-dependent)
3. [Bitwise Operators: NOT, AND, OR, XOR](#3-bitwise-operators-not-and-or-xor)
   - [3.1 Real Complement: Flipping Only the Significant Bits](#31-real-complement-flipping-only-the-significant-bits)
   - [3.2 Three Kinds of Complement](#32-three-kinds-of-complement)
4. [Shift Operators](#4-shift-operators)
   - [4.1 Integer Types and Shift Safety](#41-integer-types-and-shift-safety)
5. [Core Bit Tricks](#5-core-bit-tricks)
   - [5.1 Testing the i-th Bit](#51-testing-the-i-th-bit)
6. [Properties of Bitwise Operators](#6-properties-of-bitwise-operators)
   - [6.1 XOR Properties](#61-xor-properties)
   - [6.2 AND and OR Properties](#62-and-and-or-properties)
   - [6.3 Complement and De Morgan](#63-complement-and-de-morgan)
   - [6.4 Sum and Carry Identities](#64-sum-and-carry-identities)
   - [6.5 Lowest Set Bit and Powers of Two](#65-lowest-set-bit-and-powers-of-two)
   - [6.6 Popcount Identities](#66-popcount-identities)
   - [6.7 Shift Identities](#67-shift-identities)
   - [6.8 Range XOR and Gray Code](#68-range-xor-and-gray-code)
   - [6.9 Geometric Sums of Powers of Two](#69-geometric-sums-of-powers-of-two)
   - [6.10 Counting Bits Per Position](#610-counting-bits-per-position)
   - [6.11 Carry Chains in Addition](#611-carry-chains-in-addition)
   - [6.12 Budgeted Greedy from the Top Bit](#612-budgeted-greedy-from-the-top-bit)
   - [6.13 Greedy Prefix OR](#613-greedy-prefix-or)
7. [Bitmasking: Representing and Enumerating Subsets](#7-bitmasking-representing-and-enumerating-subsets)
   - [7.1 Subset Creation Step by Step](#71-subset-creation-step-by-step)
   - [7.2 Reading the Test `(mask >> j) & 1`](#72-reading-the-test-mask--j--1)
8. [Submask Enumeration](#8-submask-enumeration)
9. [Bitmasking vs Backtracking](#9-bitmasking-vs-backtracking)
10. [Constructive Bitwise Equations](#10-constructive-bitwise-equations)
11. [Advanced Topics to Study Next (Not Yet Covered)](#11-advanced-topics-to-study-next-not-yet-covered)
12. [Common Pitfalls](#12-common-pitfalls)
13. [Complexity Summary](#13-complexity-summary)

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

### 2.1 Types of Problems: Bit-Independent vs Bit-Dependent

Before choosing a method, ask whether the bits of the answer can be decided one at a time.

- Bit-independent problems: each bit can be solved separately, and the answer for bit `x` does not depend on the answer for bit `y`. The total is then built by adding each bit's contribution, weighted by `2^b`.
- Bit-dependent problems: the bits are interconnected, so they cannot be treated as independent. A choice made for a high bit can change what is best for every lower bit.

Bit-independent example: the sum of `a_i XOR a_j` over all pairs `i < j`. Bit `b` of `a_i XOR a_j` is `1` exactly when the two numbers differ at bit `b`. If `c` of the `n` numbers have bit `b` set, there are `c * (n - c)` such pairs. So the total is

```text
sum over pairs of (a_i XOR a_j)  =  sum over bits b of  c_b * (n - c_b) * 2^b
```

Each bit is counted on its own, and no bit's count depends on another bit.

For `{1, 2, 4, 6}`:

```text
bit 0: only 1 has it       c = 1  -> 1 * 3 * 1 = 3
bit 1: 2 and 6 have it     c = 2  -> 2 * 2 * 2 = 8
bit 2: 4 and 6 have it     c = 2  -> 2 * 2 * 4 = 16
total = 27
```

Checked by brute force over all pairs, on 2000 random arrays. The per-bit formula matched every time.

Bit-dependent examples:

- Addition. Each bit of the sum depends on the carry from the bit below, so bits cannot be added separately. For `3 + 1 = 4`, the per-bit XOR gives `2` and the per-bit AND gives `1`, and neither matches `4`. The carry is what connects the bits.
- Maximum XOR of a pair. Choosing the pair fixes all bits at once. For `{5, 6, 1}`, the pair `(6, 1)` gives `7`. The pair `(5, 6)` gives `3` and `(5, 1)` gives `4`. The best pair for the high bits is not decided bit by bit; the whole pair has to be compared.

How to tell which type you have: if the answer is a sum or count over bit positions and each position is affected only by its own bit, the problem is bit-independent. If a choice affects several bits together, or carries link positions, it is bit-dependent, and a bit-by-bit greedy will usually fail.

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
- XOR sets a bit when exactly one is set. Use it to detect differences, or to pair things off (section 6, subsection 6.1).

```cpp
int a = 12, b = 10;          // 1100 and 1010
cout << (a & b) << " "        // 1000 = 8
     << (a | b) << " "        // 1110 = 14
     << (a ^ b);              // 0110 = 6
```

---

### 3.1 Real Complement: Flipping Only the Significant Bits

`~n` flips all 32 bits of an `int`, including the leading zeros. For `n = 5` (binary `101`), `~5` is `-6`, a negative number. Often the real complement is wanted instead: flip only the bits that belong to `n`, meaning the bits from the highest set bit down to bit 0.

```text
n      = 0000 0101    (5)
~n     = 1111 1010    (-6, flips every bit)
mask   = 0000 0111    (the 3 bits that n uses)
~n&mask= 0000 0010    (2, the real complement)
```

The code from the screenshot builds that mask and applies it:

```cpp
long long n; cin >> n;               // precondition: 0 <= n < 2^62

int l = 0;
while ((n >> l) != 0)                // count the bits of n: stop at the first l with n >> l == 0
    l++;

cout << ((~n) & ((1LL << l) - 1));   // (1LL << l) - 1 is l ones; AND keeps only those bits
```

Line by line:

- `while (n >> l) l++`: `n >> l` is zero once `l` is past the highest set bit, so `l` ends up as the bit length of `n`.
- `(1LL << l) - 1`: `l` ones in binary, for example `111` when `l = 3`. This is the mask.
- `(~n) & mask`: flip every bit, then keep only the bits inside the mask.

Checked against a bit-flip reference (write `n` in binary, flip each digit, read back): the results matched for every `n` from 0 to 100000. Also, `n` plus its real complement always equals `2^l - 1`, the all-ones value of `n`'s bit length. For example, `5 + 2 = 7` (`111`).

Two cases to know:

- `n = 0` has bit length 0, so the mask is `0` and the result is `0`.
- The loop never ends for a negative `n`, because `n >> l` stays `-1`. Keep `n >= 0`.
- `1 << l` needs `l` below 31 for an `int`. The `long long` version handles any `n` below `2^62`.

### 3.2 Three Kinds of Complement

The word "complement" can mean three different things. Pick the one the problem asks for:

| Kind | Expression for `n = 5` | Result | Use when |
|---|---|---|---|
| Flip all bits of the `int` | `~n` | `-6` | Working with the raw two's complement value |
| Flip only the significant bits | `(~n) & ((1LL << l) - 1)` (section 3.1) | `2` | The number is positive and you want the bits it does not have, within its length |
| Flip within a fixed width | `~n & 0xF` (4 bits), `(uint8_t)~n` (8 bits) | `10`, `250` | A fixed-size field, byte, or flag register |

Why `~5` is `-6`: in two's complement, the negative of `x` is `~x + 1`, so `~x = -x - 1`. For `x = 5`, `~5 = -5 - 1 = -6`. In bits, `5` is `...0000 0101`, and flipping every bit gives `...1111 1010`, which is the pattern of `-6` (`6` is `0110`, flipped to `1001`, plus one gives `1010`).

Fixed-width examples, using only the low bits:

```text
5 in 4 bits   = 0101   complement = 1010 = 10
5 in 8 bits   = 00000101   complement = 11111010 = 250
```

Observation: the 4-bit complement of 5 is `10`, which is also `-6` taken modulo 16. A fixed-width result is the same as the full `~n` result reduced to those bits.

Two C++ points: `~n` alone always works on the full type width, so mask it when you want a fixed width, and use an unsigned type (such as `uint8_t`) when the result should not be negative.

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
- Right shift of a negative signed value is implementation-defined before C++20, and arithmetic (sign-filling) from C++20 on. Avoid relying on it: use unsigned types for bit work.
- Left-shifting a 1 into the sign bit of an `int` (`1 << 31`) is undefined before C++20. Use `1u << 31` or `1LL << 31`.
- To shift a 1 into a high position, write `1LL << k` for `k >= 31`. Writing `1 << 40` on an `int` is undefined.

---

### 4.1 Integer Types and Shift Safety

Most bitmask bugs in competitive programming come from using a type that is too narrow, or a shift that is too large.

- Signed overflow is undefined behavior. `int y = INT_MAX; y + 1;` and `1 << 31` (before C++20) are both unsafe. The compiler may then optimize in ways that look wrong.
- Choose the type from the largest bit index you need:
  - bits `0..30`: `int` is fine with `1 << i`, and `unsigned` is safe up to bit 31;
  - bits `0..62`: use `long long` with `1LL << i`;
  - bits `0..63`: use `unsigned long long` with `1ULL << i`.
- Keep the shift count in range, `0 <= k < width`, and check it when `k` comes from input or from arithmetic.

Verified values: `1LL << 40 = 1099511627776`, `1ULL << 63 = 9223372036854775808`, `1u << 31 = 2147483648`.

Safe helpers for the common cases:

```cpp
// Bit i of an unsigned 64-bit value, for 0 <= i < 64
inline unsigned long long bitAt(unsigned long long x, int i) {
    return (x >> i) & 1ULL;
}

// Mask with the low k bits set, for 0 <= k <= 63
inline unsigned long long lowMask(int k) {
    return (1ULL << k) - 1;
}
```

Rule of thumb: whenever a mask may need bit 31 or higher, write the literal `1LL` or `1ULL` in the shift, and use `long long` or `unsigned long long` for the variable that holds the mask.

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

### 5.1 Testing the i-th Bit

Two common ways to check whether bit `i` of `mask` is set:

```cpp
(mask >> i) & 1       // returns 0 or 1
mask & (1 << i)       // returns 0 or 2^i (the bit's own value), or 0
```

Both work for the same reason: each one first isolates bit `i`, then asks whether anything is left. The shift moves bit `i` to position 0 and the `& 1` keeps only that position. The AND with `1 << i` keeps only position `i`, which is zero exactly when bit `i` is clear.

Dry run with `mask = 5` (binary `101`):

```text
i = 2:  (5 >> 2) & 1 = 001 & 1 = 1      5 & (1 << 2) = 101 & 100 = 4
i = 1:  (5 >> 1) & 1 = 010 & 1 = 0      5 & (1 << 1) = 101 & 010 = 0
```

Which to use:

- Use `(mask >> i) & 1` when you need the value `0` or `1` itself, for example when adding counts: `count += (mask >> i) & 1`.
- Use `mask & (1 << i)` in a condition, for example `if (mask & (1 << i))`. Both forms are correct in an `if`, because any nonzero value is true.
- Do not add the second form to a count. `count += mask & (1 << i)` adds `2^i`, not `1`. Convert with `!!(mask & (1 << i))` or `bool` first if you need a 0/1 value.
- For a `long long` mask with a bit index that can reach 31 or higher, write `1LL << i`.

---

## 6. Properties of Bitwise Operators

This section collects the identities used most often in competitive programming. Each one was checked on random values before being listed.

### 6.1 XOR Properties

XOR is the key operator for pairing and cancellation:

```text
a ^ a = 0         a ^ 0 = a
a ^ b = b ^ a     (a ^ b) ^ c = a ^ (b ^ c)
a ^ b ^ b = a     if a ^ b = c, then a ^ c = b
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

### 6.2 AND and OR Properties

AND, OR and XOR are all associative and commutative, so a chain of them can be grouped and reordered freely.

```text
A & 0 = 0      A & A = A      A & (all ones) = A
A | 0 = A      A | A = A      A | (all ones) = all ones
A & B <= min(A, B)            A | B >= max(A, B)
```

These bounds give quick feasibility checks: an AND of several numbers can never exceed the smallest of them, and an OR can never fall below the largest.

Distributive laws hold in both directions:

```text
A & (B | C) = (A & B) | (A & C)
A | (B & C) = (A | B) & (A | C)
```

Subset test: `(A & B) == B` means every set bit of `B` is also set in `A`, so `B` is a subset of `A`.

### 6.3 Complement and De Morgan

```text
~A = A ^ (all ones)    ~A = -A - 1    (two's complement)
~(A & B) = ~A | ~B
~(A | B) = ~A & ~B
~A ^ ~B = A ^ B
```

Use the De Morgan pair to push a NOT inside a condition, and the XOR-with-complement identity when both operands are flipped.

### 6.4 Sum and Carry Identities

These split addition into a no-carry part and a carry part:

```text
A + B = (A ^ B) + 2 * (A & B)     the XOR is the sum without carries; AND marks the carries
A ^ B = (A | B) - (A & B)
(A | B) + (A & B) = A + B
```

The first identity can be applied repeatedly, which computes addition with no `+` at all. Set `a = A ^ B` (the sum without carries) and `b = (A & B) << 1` (the carries moved one position left), then repeat until `b` is zero. Dry run for `3 + 1`:

```text
(a, b) = (3, 1)     a = 3 ^ 1 = 2,  b = (3 & 1) << 1 = 2
(a, b) = (2, 2)     a = 2 ^ 2 = 0,  b = (2 & 2) << 1 = 4
(a, b) = (0, 4)     a = 0 ^ 4 = 4,  b = (0 & 4) << 1 = 0
result a = 4, after 3 rounds
```

```cpp
unsigned add(unsigned a, unsigned b) {
    while (b != 0) {
        unsigned carry = (a & b) << 1;
        a ^= b;
        b = carry;
    }
    return a;                        // equals a + b modulo 2^32
}
```

Checked on 100000 random pairs of 30-bit values: the loop returned the same result as `+`. Addition itself is bit-dependent (see section 2.1), so this loop is how bit-level reasoning reaches it.

### 6.5 Lowest Set Bit and Powers of Two

```text
A & -A        lowest set bit of A, as a value        (12 -> 4)
A & (A - 1)   clears the lowest set bit              (12 -> 8)
A & (A - 1) == 0  with A > 0  means A is a power of two
```

Test: `A & (A - 1)` is zero for `A = 64` and nonzero for `A = 96`, as noted in section 5.

### 6.6 Popcount Identities

Let `pc(x)` denote the number of set bits:

```text
pc(A | B) + pc(A & B) = pc(A) + pc(B)
pc(A ^ B) = pc(A) + pc(B) - 2 * pc(A & B)     Hamming distance of A and B
```

Hamming distance is the number of positions where two bit patterns differ, which is `pc(A ^ B)`.

### 6.7 Shift Identities

```text
A << k = A * 2^k               (no overflow)
A >> k = floor(A / 2^k)        (A >= 0)
(A << k) >> k = A              (when the shift does not overflow)
A mod 2^k = A & (2^k - 1)      (A >= 0)
```

The last identity replaces a modulo by a power of two with a single AND, which is the reason many fast solutions use masks instead of `%`.

### 6.8 Range XOR and Gray Code

Prefix XOR of `1 .. n` repeats every 4 values:

```text
n % 4 == 0  ->  n
n % 4 == 1  ->  1
n % 4 == 2  ->  n + 1
n % 4 == 3  ->  0
```

Gray code `g(n) = n ^ (n >> 1)` has the property that consecutive values `n` and `n + 1` differ in exactly one bit. Checked on random values: `pc(g(n) ^ g(n+1)) = 1` every time.

The range-XOR formula is the standard way to answer `XOR of [L, R]` in `O(1)`: `prefix(R) ^ prefix(L - 1)`.

### 6.9 Geometric Sums of Powers of Two

The sum of the first `k` powers of two is one less than the next power:

```text
1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1

so   2^k > 1 + 2 + 4 + ... + 2^(k-1)     (strictly, by exactly 1)
```

Consequence: a single bit at position `k` outweighs every combination of all lower bits together. This is why greedy bit decisions from the top are safe: once a higher bit can be set, no choice of lower bits can compensate for not setting it. Dry run for `k = 4`: `1 + 2 + 4 + 8 = 15 < 16`. Checked for `k = 0 .. 39`.

### 6.10 Counting Bits Per Position

Many problems ask about the bits of several numbers at once. Count, for each bit position `k`, how many numbers have bit `k` set. Each position can then be analysed separately, which is the bit-independent view from section 2.1.

Example: `count[k] = number of a_i with bit k set`. The total of all `a_i` equals `sum over k of count[k] * 2^k`.

A divisibility condition often appears here. In CodeChef's and Codeforces' Array Elimination (1601A), an operation with parameter `k` clears bit `k` only in groups of `k` chosen elements, so the count of each bit must be divisible by `k`. Checked on random arrays by breadth-first search over the operation.

Dry run with `[3, 5]`: `count[0] = 2` (3 and 5 both have bit 0), `count[1] = 1` (only 3). Divisors valid for both counts: `1` only.

### 6.11 Carry Chains in Addition

A carry is generated at a position where both bits are `1`. It then moves one position up each round, as long as the next position has exactly one `1`. It stops where both bits are `0`, or where both are `1` and a new carry starts.

For the loop `U = A ^ B`, `V = (A & B) << 1` (the bit-by-bit addition of section 6.4), the number of rounds equals the longest carry chain. For each position `i` where both bits are `1`, the chain has length `2 + cnt`, where `cnt` counts the following positions where the bits differ. If there are no `1 1` positions, the loop runs once when `B` is nonzero and not at all when `B` is zero. Checked on 20000 random pairs of 16-bit numbers: the formula matched the loop every time.

Dry run with `A = 1011` and `B = 1101`: position 0 is `1 1`, then positions 1 and 2 differ, so the chain is `2 + 2 = 4`. The loop takes 4 rounds.

### 6.12 Budgeted Greedy from the Top Bit

Many problems ask for the largest value obtainable under a budget, where each bit has a cost. The method has two steps.

1. Make the cost additive. For a target `v`, the total cost is the sum over the set bits of `v` of a per-bit cost, for example the number of elements that lack that bit.
2. Decide bits from the highest down. Take a bit when its cost fits the remaining budget. Section 6.9 justifies this: bit `b` outweighs all lower bits together, so no combination of lower bits can replace it.

Checked on 2000 random arrays: a top-down greedy with per-bit cost matched an exhaustive search over all targets.

Dry run with `a = [9, 13]` and `k = 1`: bit 3 costs `0`, bit 2 costs `1` (9 lacks it), so take it and spend the budget; bit 1 costs `2`, skip; bit 0 costs `0`, take. Result `13`.

Limits of this method: it needs the cost to be additive over bits. If one operation changes several bits at once, or a cost depends on carries, the per-bit argument no longer applies (for example, adding `1` to a number can flip many bits).

### 6.13 Greedy Prefix OR

When a prefix OR must be as large as possible, each step should add as many new bits as it can.

- For a current OR `cur` and an element `x`, the new OR is `cur | x = cur + (x & ~cur)`. Maximising the new OR means maximising `x & ~cur`, the bits that `x` adds.
- Ties do not matter: two elements with the same new bits give the same OR, so the later choices are equivalent.
- Once no remaining element adds a bit, the OR is fixed and the leftovers can go in any order.

Checked on 1500 random arrays: the greedy matched the lexicographic maximum over all permutations.

Dry run with `[1, 2, 4, 8]`: the new bits are `8`, then `4`, then `2`, then `1`, giving the prefix ORs `8, 12, 14, 15`.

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

### 7.1 Subset Creation Step by Step

Think of each element as a switch: in or out. For 3 elements there are 3 switches, so 2 x 2 x 2 = 8 combinations. Writing the in/out choices as bits gives one number per combination, and counting from 0 to 7 visits every one.

The mapping for `{1, 2, 3}`, with bit 0 standing for element `1`, bit 1 for `2`, bit 2 for `3`:

```text
mask  bits (3 2 1)  chosen subset
  0      000        {}
  1      001        {1}
  2      010        {2}
  3      011        {1, 2}
  4      100        {3}
  5      101        {1, 3}
  6      110        {2, 3}
  7      111        {1, 2, 3}
```

The code from the slide, with the loop variables named. The slide uses `int a[n]`, which is a variable-length array, a GCC extension rather than standard C++; the `vector` version below does the same thing portably:

```cpp
vector<int> a = {1, 2, 3};
int n = a.size();

for (int mask = 0; mask < (1 << n); mask++) {          // every combination of switches
    for (int j = 0; j < n; j++) {                         // look at each switch
        if ((mask >> j) & 1)                              // is switch j on?
            cout << a[j] << " ";                          // yes: element j is in this subset
    }
    cout << endl;                                         // one subset finished
}
```

Line by line:

- `mask < (1 << n)`: `1 << n` is `2^n`, the number of combinations. The loop runs over all of them.
- `j` runs over the element positions, one switch at a time.
- `mask >> j` moves bit `j` down to bit 0. The `& 1` keeps only that bit. So the test asks "is bit `j` set?".
- `cout << endl` prints a newline after each subset, so every mask gives one line.

The output for `{1, 2, 3}` is the eight lines in the table above, from the empty line up to `1 2 3`.

Use the same loop to answer questions about subsets. For example, subsets of `{1, 2, 3}` with sum `3` are `{1, 2}` (mask 3) and `{3}` (mask 4), so the answer is `2`. Each mask is built independently, so no undo step is needed.

The cost: `2^n` masks, and up to `n` checks per mask, which is `O(n * 2^n)`. This is practical up to about `n = 20`. For `n = 30` the mask count is over a billion, and the loop is too slow.

### 7.2 Reading the Test `(mask >> j) & 1`

The test is the heart of the subset loop. Take `mask = 5` (binary `101`) and walk through `j = 0, 1, 2`:

```text
j = 0:  101 >> 0 = 101   101 & 1 = 1   -> element 0 is in   (a[0] = 1)
j = 1:  101 >> 1 = 010   010 & 1 = 0   -> element 1 is out
j = 2:  101 >> 2 = 001   001 & 1 = 1   -> element 2 is in   (a[2] = 3)

subset = {1, 3}
```

The shift moves the bit you want to look at into position 0, and `& 1` keeps only position 0. The shift is applied first because `>>` binds tighter than `&` in C++. So `i >> j & 1` and `(i >> j) & 1` mean the same thing. Parentheses make the intent clearer, so prefer them when writing code.

## 8. Submask Enumeration

Given a mask `m`, its submasks are the masks `s` where every set bit of `s` is also set in `m`. Enumerate them with:

```cpp
for (int s = m; ; s = (s - 1) & m) {
    // process submask s
    if (s == 0) break;
}
```

Dry run for `m = 6` (binary `110`):

```text
s = 6  (110)  -> process, then (5 & 6) = 4
s = 4  (100)  -> process, then (3 & 6) = 2
s = 2  (010)  -> process, then (1 & 6) = 0
s = 0  (000)  -> process, then break
submasks: 6, 4, 2, 0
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

## 10. Constructive Bitwise Equations

Some problems give an expression with bitwise operators and ask you to find values that make it equal a target `N`. These are construction problems, and there is no single method that solves every bitwise equation. The reasoning tools below are what make a construction possible.

Tools:

- XOR is invertible. From `A ^ x = B` we get `x = A ^ B`, because `A ^ A = 0` and `A ^ 0 = A`. Dry run: `13 ^ x = 9` gives `x = 13 ^ 9 = 4`, and `13 ^ 4 = 9` checks out.
- AND and OR have absorbing and identity values:
  - `A & 0 = 0` (zero absorbs AND), and `A & all_ones = A`;
  - `A | 0 = A` (zero is the identity for OR), and `A | all_ones = all_ones`.
  Setting one operand to `0` can switch off an AND term or make an OR term transparent.
- Commutativity and associativity let you regroup a chain, so the part you can control is moved to where it matters.
- AND and OR cannot be inverted the way XOR can. From `A | x = B`, the value `x` is not unique: with `A = 1` and `B = 1`, both `x = 0` and `x = 1` work. Isolate an unknown only through XOR, or after making the other operand zero.

Worked reasoning for `((a & b) | c) ^ d = N`. Do not treat this as a general method for all equations; it shows the reasoning pattern.

1. Look at the innermost term `a & b`. If `a & b = 0`, the OR does nothing: `(0 | c) = c`.
2. The equation becomes `c ^ d = N`, which is easy to satisfy: pick `c`, then isolate `d = c ^ N`.
3. Choose `a` and `b` with no common bits. For example `a = 2^33` and `b = 2^34`. Then `a & b = 0` and the values are far from `c` and `d`.
4. Choose `c = 1`, so `d = N ^ 1`. Check the side conditions: `c` and `d` must differ, which fails when `N = 0`, and `d` must be positive, which fails when `N = 1`.
5. Handle the two failing cases with other choices. For `N = 0`: `a = 5, b = 4, c = 2, d = 6` works, since `5 & 4 = 4`, `4 | 2 = 6`, and `6 ^ 6 = 0`. For `N = 1`: `a = 2^33, b = 2^34, c = 3, d = 2` works, since `0 | 3 = 3` and `3 ^ 2 = 1`.

Verified: `N = 5` gives `a = 2^33, b = 2^34, c = 1, d = 4`, and `((a & b) | c) ^ d = 5`. The full solution with its checks is in `Bit_Manipulation_Problems.md`.

Common mistakes with constructive equations:

- Assuming `a & b = 0` without choosing bits that really do not overlap.
- Forgetting the side conditions (distinct, positive, within the allowed range), which often fail only for small `N`.
- Trying to isolate an unknown through `|` or `&`, where the answer is not unique.

---

## 11. Advanced Topics to Study Next (Not Yet Covered)

This section names the topics that belong to the module's remaining part, Advanced Bit Manipulation and Bitmask DP. The notes above cover only the foundations: subset enumeration (sections 7 and 8), bit tricks (sections 5 and 6), and constructive reasoning (section 10). The table below separates what is covered from what still needs problem-based study. Nothing in the "not covered" rows should be treated as known until it has been practised on problems.

| Topic | One-line idea | Status in these notes |
|---|---|---|
| Subset enumeration | Each mask is one subset | Covered (sections 7 and 8) |
| Submask enumeration | Walk all submasks of a mask in `O(2^k)` for a mask with `k` set bits | Covered (section 8), not used inside a DP |
| Bitmask DP states | `dp[mask]` where the mask records which items are used or visited | Not covered: only the representation is known |
| Subset DP transitions | Build `dp[mask]` from smaller masks by adding or removing one item | Not covered |
| Assignment problems | Assign people to jobs, with a mask of jobs already taken | Not covered |
| TSP with bitmask | `dp[mask][last]`: shortest path visiting exactly the set `mask`, ending at `last` | Not covered |
| Counting over subsets | Count subsets that satisfy a property, often with a DP over masks | Not covered |
| SOS DP | Sum over subsets: `F[mask]` = sum of `f` over all submasks, in `O(n * 2^n)` | Not covered |
| Digit DP over bits | Count numbers in a range with a property, processing bits from the top | Not covered |

Expected foundations to carry forward: a state can be a set encoded as an integer; transitions use bit operations on those integers; the state count is `2^n`, so memory and time grow quickly, and the practical limit is usually around `n = 20`.

---

## 12. Common Pitfalls

- Using `1 << k` with `k >= 31` on an `int`. Use `1LL << k` for 64-bit positions.
- Operator precedence. `&` has lower precedence than `==`, so `z & 4 == 4` means `z & (4 == 4)`. With `z = 4` that evaluates to `0`, not `1`. Always parenthesize: `(z & 4) == 4`.
- Shifting by a count that is negative or at least the type's width (undefined behavior).
- Right-shifting a negative signed value and expecting division. Use unsigned types for bit extraction.
- Forgetting that `x & (x - 1)` and `x & -x` need `x > 0` for their meaning. For `x = 0`, `x & (x - 1)` is `0`, which looks like a power of two, so test `x > 0` separately. On unsigned types, `x - 1` also wraps around.
- Adding `mask & (1 << i)` to a count. It adds `2^i`, not `1` (see section 5.1).
- Using OR or AND to undo an operation. Only XOR can be undone by applying it again.
- Overflow in mask arithmetic on `int`, such as `(1 << i) - 1` when `i = 31`. Use a wider type (section 4.1).
- Enumerating `2^n` masks for large `n`. The loop runs out of time long before the answer is wrong.
- Mixing up `^` (XOR) with `**` or with exponentiation. In C++, `^` is always XOR.

---

## 13. Complexity Summary

- Single bit test, set, clear, toggle: `O(1)`.
- `__builtin_popcount`: `O(1)` hardware instruction on common targets.
- Enumerating all subsets of `n` elements: `O(2^n * n)` with the nested loop above, `O(2^n)` if the work per subset is constant.
- Enumerating all (mask, submask) pairs: `O(3^n)`.