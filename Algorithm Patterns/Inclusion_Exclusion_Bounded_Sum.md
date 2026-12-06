# Algorithmic Pattern: Inclusion-Exclusion for Bounded Sum Counting

## Overview
**Name:** Inclusion-Exclusion for bounded integer compositions

## What it is
This pattern counts the number of integer tuples satisfying a sum constraint and individual upper bounds.

Typical form:

```text
x1 + x2 + ... + xn = S
0 <= xi <= K
```

Instead of brute force, count all nonnegative solutions first and then remove invalid tuples with inclusion-exclusion.

## When to use
- You are counting ordered tuples, not sets.
- There is a sum constraint plus a per-variable upper bound.
- The number of variables is small or fixed.
- Brute force would be `O(K^n)` or `O(nK^n)`.

## Core Idea
1. Ignore the upper bound and count all nonnegative solutions.
2. Define a bad set for each variable: `xi > K`.
3. Use inclusion-exclusion to remove overlaps correctly.
4. Convert each bad event into a shifted stars-and-bars count.

## Stars and Bars Formula
The number of nonnegative solutions to:

```text
x1 + x2 + ... + xn = S
```

is:

```text
C(S + n - 1, n - 1)
```

If `S < 0`, the count is `0`.

### Proof for 3 Variables
Suppose we want the number of nonnegative integer solutions to:

```text
a + b + c = x
```

Think of `x` as `x` identical stars:

```text
* * * ... *
```

To split these `x` stars into 3 groups, we need 2 separators.  
So we are choosing positions for 2 bars among a total of `x + 2` slots:

- `x` stars
- `2` bars

Therefore, the number of ways is:

```text
C(x + 2, 2)
```

which is the same as:

```text
(x + 1)(x + 2) / 2
```

And in general:

```text
C(n, r) = n! / (r! (n - r)!)
```

### Example: x = 3
If:

```text
a + b + c = 3
```

then the valid nonnegative triples are:

```text
(3, 0, 0)
(2, 1, 0)
(2, 0, 1)
(1, 2, 0)
(1, 1, 1)
(1, 0, 2)
(0, 3, 0)
(0, 2, 1)
(0, 1, 2)
(0, 0, 3)
```

There are `10` solutions, and:

```text
C(3 + 2, 2) = C(5, 2) = 10
```

So the formula matches the example.

## How the Shift Works
If a chosen variable must satisfy `xi > K`, write:

```text
xi = (K + 1) + yi
```

where `yi >= 0`.

That reduces the sum by `K + 1` for each overflowing variable.

So if exactly `j` variables are forced above `K`, the new sum becomes:

```text
S - j(K + 1)
```

and the remaining count is again a stars-and-bars problem.

## General Formula
For `n` variables:

```text
answer = sum over j = 0..n of
         (-1)^j * C(n, j) * C(S - j(K + 1) + n - 1, n - 1)
```

Treat any term with negative sum as `0`.

## Why the Signs Alternate
This is standard inclusion-exclusion:

- subtract single bad sets
- add pairwise intersections
- subtract triple intersections
- and so on

Without the alternating signs, overlapping bad cases would be counted too many times.

## Example: 3 Variables
For:

```text
X + Y + Z = S
0 <= X, Y, Z <= K
```

the formula becomes:

```text
f(S)
- 3 * f(S - K - 1)
+ 3 * f(S - 2K - 2)
- f(S - 3K - 3)
```

where:

```cpp
f(x) = (x + 1)(x + 2)/2
```

for `x >= 0`.

## Example: 4 Variables
For:

```text
A + B + C + D = S
0 <= A, B, C, D <= K
```

the count is:

```text
g(S)
- 4 * g(S - K - 1)
+ 6 * g(S - 2K - 2)
- 4 * g(S - 3K - 3)
+ g(S - 4K - 4)
```

where:

```cpp
g(x) = C(x + 3, 3)
```

for `x >= 0`.

## Pseudocode

```pseudo
function count_bounded_sum(n, K, S):
    answer = 0
    for j from 0 to n:
        sign = +1 if j is even else -1
        ways_to_choose_bad_variables = C(n, j)
        remaining_sum = S - j * (K + 1)
        ways_to_distribute = C(remaining_sum + n - 1, n - 1)
        if remaining_sum < 0:
            ways_to_distribute = 0
        answer += sign * ways_to_choose_bad_variables * ways_to_distribute
    return answer
```

## Complexity
For fixed `n`:

- **Time:** `O(n)`
- **Space:** `O(1)`

If `n` is small and constant, this is effectively `O(1)`.

## Common Pitfalls
- Forgetting that the tuples are ordered.
- Using `K` instead of `K + 1` in the shift.
- Forgetting the overlap terms in inclusion-exclusion.
- Not handling negative remaining sums.

## Pattern Summary
Use this pattern when you need to count bounded compositions:

1. Count all nonnegative solutions.
2. For every overflowing variable, shift by `K + 1`.
3. Use inclusion-exclusion to fix overlaps.
4. Convert the result into a stars-and-bars formula.
