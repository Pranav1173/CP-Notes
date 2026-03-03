# Number Theory

## 1) Primality Testing

Algorithm for determining whether a number is **prime** or **composite**.

### Algorithms Used:
- a) **Brute Force** — O(n)
- b) **Square Root Method** — O(√n)
- c) **Using Sieve** (precomputation) — O(n log log n)

---

### Brute Force Method
Go from 2 to n−1, where n is the given number. Check if each number is a factor of n.

```cpp
for (i = 2 → n-1)
    if (n % i == 0):
        isprime = false
```

---

### Square Root Method
Go from 2 to √n, where n is the given number. Check if each number is a factor of n.

```cpp
for (i = 2 → √n)
    if (n % i == 0):
        isprime = false
```

**Reason:**  
Consider number `n` having 2 factors `a` & `b`:
- `a × b = n`
- If `a ≥ √n` then `b` is always `≤ √n`
- So `√n` makes the boundary
- If `a` divides `n` then naturally we get `b` which is also a factor of `n`
- So either go from `2 → √n` **or** `√n → n`

---

### Sieve of Eratosthenes

Any composite number `C` must have a prime factor such that `P < C`.

We will repeatedly find the first number that doesn't have any prime factors — that number must be prime. Then we will mark the multiples of that number as composite.

> Sieve takes **2N iterations** for N = 10⁷

```cpp
void sieve(int n) {
    bool primes[n+1];
    fill(primes, primes+n+1, true);
    prime[0] = prime[1] = false;
    for (int i = 2; i*i <= n; i++) {
        if (primes[i]) {
            for (int j = i*i; j <= n; j += i)
                primes[j] = false;
        }
    }
    return primes[n];
}
```

The **prime harmonic series** is the infinite sum of reciprocals of all primes:
$$\frac{1}{2} + \frac{1}{3} + \frac{1}{5} + \frac{1}{7} + \ldots$$

Sum comes out as **log log n** when primes are less than `n`.

---

## 2) Prime Factorization

Finding all the prime factors of a given number.

### Algorithms Used:
- a) Trial Division
- b) Wheel Factorization
- c) Sieve Method (precomputation)

### Trial Division Method

The smallest divisor of any number N is prime and `< √N`.

N can be represented as:
$$N = p_0^{q_0} \times p_1^{q_1} \times p_2^{q_2} \times \ldots \times p_k^{q_k}$$
where $p_i$ is prime. We'll iterate through range `[2, √N]` to find $p_0, p_1, \ldots$

```cpp
void factorize(int n) {
    for (int i = 2; i*i <= n; i++) {
        while (n % i == 0) {
            cout << i;
            n /= i;
        }
    }
    if (n > 1) cout << n;
}
```

---

## 3) Modular Arithmetic

**Modular addition:**
$$(A + B) \% M = (A \% M + B \% M) \% M$$

**Modular subtraction** (be very careful when using C++):
$$(A - B) \% M = (A \% M - B \% M) \% M$$
$$(A - B) \% M = (((A \% M - B \% M) \% M) + M) \% M \quad \text{(in C++)}$$

**Modular multiplication:**
$$(A \times B) \% M = ((A \% M) \times (B \% M)) \% M$$

---

## 4) Binary Exponentiation — O(log n)

For computing $A^B$:
- When B is **odd**: $A^B = A^{B/2} \times A^{B/2} \times A$
- When B is **even**: $A^B = A^{B/2} \times A^{B/2}$

> **Note:** Division is assumed to be **floor**.  
> Better to use this operation than standard STL `pow` function.

```cpp
int power(int a, int b) {
    if (b == 0) return 1;  // base case

    int value = power(a, b/2);
    if (b % 2 == 0) return value * value;
    else return value * value * a;
}
```

**Recursive call tree for 2¹³:**
```
            2¹³
           /
         2⁶
        /   \
      2³     2³
     / \
   2¹   2¹
  / \
2⁰  2⁰  2¹
```
> The tree shows recursive calls: 2⁶ → 2³ → 2¹ → (2⁰, 2⁰, 2¹) → 2×2¹×2

### Modular Exponentiation:

```cpp
int power(int a, int b) {
    if (b == 0) return 1;  // base case

    int value = power(a, b/2);
    if (b % 2 == 0) return value * value % M;
    else return value * value % M * a % M;
}
```

---

## 5) Greatest Common Divisor (GCD) — O(log₁₀ n)

Uses the **Euclidean algorithm** — fastest method to find GCD.

**Idea:** We go on doing modulo operations on the greater number by the smaller number at the moment of each turn. These turns go on until one of them becomes zero. The GCD of two given numbers is the last remaining non-zero number.

```cpp
int GCD(int a, int b) {
    while (a > 0 && b > 0) {
        if (a > b) a %= b;
        else b %= a;
    }
    return (!a ? b : a);
}
```

### LCM Formula:
$$LCM(a, b) = \frac{a \times b}{GCD(a, b)}$$
