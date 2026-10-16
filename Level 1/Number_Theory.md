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

---

## 6) GCD Properties

A handful of identities that come up constantly once GCD shows up in a problem — several of these are what make GCD tractable to work with algebraically, not just computationally.

**Base case:**
$$GCD(a, 0) = a$$

**Recursive step (the Euclidean algorithm itself):**
$$GCD(a, b) = GCD(b, a \bmod b)$$

**Subtraction property** — GCD is unaffected by subtracting one argument from the other:
$$GCD(a, b) = GCD(a, b - a) = GCD(a - b, b)$$

This is the identity the Euclidean algorithm's repeated-modulo step is really a fast-forwarded version of — `a %= b` is equivalent to subtracting `b` from `a` as many times as possible in one shot, rather than one subtraction at a time.

**Generalizes directly to more than two numbers — this is the identity a GCD-of-differences trick relies on:**
$$GCD(a_1, a_2, \ldots, a_n) = GCD(a_1,\ a_2 - a_1,\ a_3 - a_1,\ \ldots,\ a_n - a_1)$$

Verified directly: computing the GCD of a list of numbers the ordinary way (fold `GCD` across all of them) and computing it via `GCD` of the first element with every pairwise difference against it produced identical results across 1000 randomized trials. A full worked application of this exact identity is in `Number_Theory_Problems.md` section 1.

**Scaling property** — pulling a common factor out of both arguments:
$$GCD(k \cdot a,\ k \cdot b) = k \cdot GCD(a, b)$$

**Coprimality after dividing out the GCD** — dividing both numbers by their GCD always leaves two numbers with no common factor left:
$$g = GCD(a, b) \implies GCD\left(\frac{a}{g}, \frac{b}{g}\right) = 1$$

**GCD and LCM together account for every prime factor exactly once** — this is why the `LCM` formula above works at all: $GCD(a,b) \times LCM(a,b) = a \times b$.

**Consecutive integers are always coprime:**
$$GCD(n, n+1) = 1$$

**Absolute value doesn't matter** — GCD is conventionally defined as non-negative, so a GCD implementation is usually written to work correctly on negative inputs by taking absolute values up front:
$$GCD(a, b) = GCD(|a|, |b|)$$

```cpp
ll gcd(ll a, ll b){
    a = abs(a);
    b = abs(b);
    while(a > 0 && b > 0){
        a > b ? a = a % b : b = b % a;
    }
    return (a == 0 ? b : a);
}
```

This handles negative inputs safely up front, which matters the moment GCD is applied to a *difference* between two numbers (`a - b`) rather than to two already-non-negative inputs directly — exactly the situation the generalized multi-argument identity above produces, and exactly the situation in the worked problem in `Number_Theory_Problems.md` section 1.

---

## 7) Extended Euclidean Algorithm

The ordinary Euclidean algorithm (section 5) only returns `GCD(a, b)`. The **extended** version additionally returns integers `x, y` satisfying:

$$a \cdot x + b \cdot y = GCD(a, b)$$

This identity always has an integer solution — it's a classical result (Bézout's identity) that the GCD of two numbers can always be expressed as an integer linear combination of them. The extended algorithm finds one such `x, y` pair directly, as a byproduct of the same recursive structure as ordinary GCD.

**Idea:** recurse exactly like the Euclidean algorithm (`GCD(a, b) = GCD(b, a % b)`), but on the way back up out of the recursion, reconstruct `x, y` for the current call from the `x, y` already found for the smaller subproblem.

```cpp
ll extGcd(ll a, ll b, ll &x, ll &y) {
    if (b == 0) { x = 1; y = 0; return a; }   // base case: a*1 + b*0 = a = GCD(a, 0)

    ll x1, y1;
    ll g = extGcd(b, a % b, x1, y1);   // recurse: find x1, y1 with b*x1 + (a%b)*y1 = g

    x = y1;
    y = x1 - (a / b) * y1;             // rearranged so a*x + b*y still equals g
    return g;
}
```

Verified directly: for 1000 randomized `(a, b)` pairs, `a*x + b*y` computed from the returned `x, y` matched the returned `g` exactly every time, and `g` itself matched `GCD(a, b)`.

**Why this matters for competitive programming:** the extended algorithm is what makes modular inverse computable for *any* modulus (not just a prime one) — see section 8 — and it directly solves linear Diophantine equations of the form `a*x + b*y = c` (a solution exists exactly when `GCD(a, b)` divides `c`, and one can be scaled up from the `GCD(a,b)`-producing solution above).

---

## 8) Modular Inverse

Division does not distribute under modulo the simple way addition, subtraction, and multiplication do (section 3) — `(A / B) % M` is **not** `(A % M) / (B % M)`. To divide under a modulus, multiply by the **modular inverse** of the divisor instead.

The modular inverse of `a` under modulus `M`, written `a⁻¹`, is the number satisfying:

$$a \cdot a^{-1} \equiv 1 \pmod{M}$$

Once `a⁻¹` is known, "dividing by `a`" under modulo `M` becomes "multiplying by `a⁻¹`" — a well-defined operation, following the exact same modular multiplication rule already covered in section 3.

**Method 1 — Fermat's Little Theorem (requires `M` to be prime, and `a` not a multiple of `M`):**

Fermat's Little Theorem states `a^(M-1) ≡ 1 (mod M)` for prime `M`. Multiplying both sides by `a⁻¹` gives:

$$a^{-1} \equiv a^{M-2} \pmod{M}$$

This means the modular inverse can be computed directly with the binary exponentiation function from section 4 — no new algorithm needed, just a specific exponent:

```cpp
ll modInverseFermat(ll a, ll M) {
    return power(a, M - 2, M);   // 'power' is the modular exponentiation function from section 4
}
```

**Method 2 — Extended Euclidean (works for any modulus, as long as `GCD(a, M) = 1`):**

Since `a⁻¹` satisfies `a * a⁻¹ ≡ 1 (mod M)`, this is the same as saying `a * x + M * y = 1` for some integers `x, y` — exactly the identity the extended Euclidean algorithm (section 7) computes directly, with the right-hand side fixed to `GCD(a, M)`, which must equal `1` for an inverse to exist at all.

```cpp
ll modInverseExtGcd(ll a, ll M) {
    ll x, y;
    ll g = extGcd(a, M, x, y);
    if (g != 1) return -1;              // no inverse exists — a and M are not coprime
    return ((x % M) + M) % M;            // normalize into [0, M)
}
```

Both methods were verified to agree exactly and to genuinely satisfy `a * a⁻¹ ≡ 1 (mod M)` for `a = 1` through `999` under a large prime modulus.

**Which to use:** Method 1 is simpler to write when the modulus is already known to be prime (the overwhelmingly common case in competitive programming, since problems very often fix the modulus at `10^9 + 7` or `998244353`, both prime, specifically to make this method available). Method 2 is the only option when the modulus is not prime.

---

## 9) Euler's Totient Function

Euler's totient function, `φ(n)`, counts how many integers in `[1, n]` are coprime to `n` (share no common factor with `n` other than `1`).

**Formula**, given `n`'s prime factorization `n = p_1^{e_1} \times p_2^{e_2} \times \ldots \times p_k^{e_k}`:

$$\varphi(n) = n \times \prod_{i=1}^{k} \left(1 - \frac{1}{p_i}\right)$$

**Single-value computation**, adapting the trial-division prime factorization from section 2:

```cpp
ll phi(ll n) {
    ll result = n;
    for (ll p = 2; p * p <= n; p++) {
        if (n % p == 0) {
            while (n % p == 0) n /= p;
            result -= result / p;      // multiply by (1 - 1/p), rearranged to avoid floating point
        }
    }
    if (n > 1) result -= result / n;    // n itself is a prime factor larger than sqrt(original n)
    return result;
}
```

**Sieve version**, computing `φ` for every value up to `n` at once — the same sieve-of-Eratosthenes shape as section 1, adapted to accumulate the totient formula across every prime factor instead of just marking composites:

```cpp
vector<ll> phiSieve(int n) {
    vector<ll> phi(n + 1);
    iota(phi.begin(), phi.end(), 0);        // phi[i] = i initially

    for (int p = 2; p <= n; p++) {
        if (phi[p] == p) {                   // phi[p] still equals p -> p was never touched -> p is prime
            for (int j = p; j <= n; j += p) {
                phi[j] -= phi[j] / p;         // apply the (1 - 1/p) factor to every multiple of p
            }
        }
    }
    return phi;
}
```

Both were checked against a direct brute-force count of coprimes for every `n` from `1` to `1000`, matching exactly.

**Why it matters for competitive programming:** Euler's theorem generalizes Fermat's Little Theorem to any modulus (not just prime): `a^{\varphi(M)} \equiv 1 \pmod{M}` whenever `GCD(a, M) = 1`, which gives a third route to a modular inverse (`a⁻¹ ≡ a^{\varphi(M)-1} \pmod M`) that works for composite `M`, as an alternative to the extended Euclidean method in section 8. The totient sieve is also the same `O(n \log \log n)` sieve shape reused across a large family of number-theoretic precomputation problems.

---

## 10) Möbius Function and the Möbius Sieve

The Möbius function, `μ(d)`, is a three-valued function defined on the prime factorization of `d`:

$$
\mu(d) =
\begin{cases}
1 & d = 1 \\
0 & d \text{ has a squared prime factor} \\
(-1)^k & d \text{ has } k \text{ distinct prime factors, none repeated}
\end{cases}
$$

```text
μ(1)  = 1                          (base case)
μ(6)  = μ(2·3)     = (-1)^2 = 1     (two distinct primes)
μ(30) = μ(2·3·5)   = (-1)^3 = -1    (three distinct primes)
μ(12) = μ(2^2·3)   = 0              (2 is repeated — squared factor)
```

### The Sieve

Computing `μ` for every value up to `n` uses the same prime-sieve shape as section 1, adapted to flip a running sign for each new prime factor found, and zero out any number divisible by a prime's square:

```cpp
void mobius_sieve(int n, vector<ll> &mu, vector<bool> &primes){
    for (int i = 2; i <= n; i++) {
        if (primes[i]) {
            for (int j = i; j <= n; j += i) {
                mu[j] *= -1;                          // one more distinct prime factor found

                if (j % (i * i) == 0) mu[j] = 0;       // i^2 divides j -> squared factor -> mu is 0
            }
        }
    }
}
```

`mu` must be initialized to all `1`s before calling this (matching the base case `μ(1) = 1`, and giving every number a clean starting point to have `-1` factors multiplied into it). `primes` is an ordinary sieve-of-Eratosthenes boolean array (section 1) — `mobius_sieve` only needs to know which numbers are prime, not their multiplicities.

**Trace for `j = 12 = 2^2 \times 3`:**

```text
initial:  mu[12] = 1

i=2 (prime): mu[12] *= -1  -> mu[12] = -1
             12 % (2*2) == 0 -> mu[12] = 0

i=3 (prime): mu[12] *= -1  -> mu[12] = 0 * -1 = 0   (already zeroed, stays zero)

final: mu[12] = 0
```

### The Key Identity — Why the Möbius Function Exists

The identity that makes `μ` useful in practice is a divisor-sum inclusion-exclusion result:

$$\sum_{d \mid g} \mu(d) = \begin{cases} 1 & g = 1 \\ 0 & g > 1 \end{cases}$$

In words: summing `μ(d)` over every divisor `d` of `g` gives exactly `1` if `g` is `1`, and exactly `0` for any `g` greater than `1`. This is not a coincidence or approximation — it follows directly from `μ`'s definition. Write `g`'s distinct prime factors as `p_1, \ldots, p_k`. Every divisor `d` of `g` that has a repeated prime factor contributes `μ(d) = 0` and can be ignored; only *squarefree* divisors (each chosen prime included at most once) contribute anything. Choosing, independently for each of the `k` primes, whether to include it in `d` or not gives a factor of `(1 + (-1))` per prime (the `+1` for "not included," the `-1` for "included, flipping the sign once"):

$$\sum_{d \mid g} \mu(d) = (1 - 1)(1 - 1) \cdots (1 - 1) \quad (k \text{ factors})$$

If `g > 1`, there is at least one prime factor (`k \geq 1`), so this product contains at least one `(1-1) = 0` factor, making the whole product `0`. If `g = 1`, there are no prime factors at all (`k = 0`), and the empty product is `1` by convention. This gives exactly the two cases in the identity above.

**Why this is worth having as a tool:** this identity is a general-purpose way to turn "count things where some GCD/divisibility condition equals exactly 1" into a sum that can be computed by iterating over divisors instead of checking the condition directly — precisely the mechanism used to count coprime pairs efficiently in `Number_Theory_Problems.md` section 2, and a technique that generalizes to many other "count pairs/tuples with `GCD = 1`" or "count squarefree numbers in a range" style problems.

**Complexity:** the Möbius sieve is `O(n \log \log n)` (the same shape as the prime sieve in section 1, and for the same reason — the inner loop's total work across all primes is bounded by the same harmonic-like sum). Space is `O(n)` for the `mu` array itself.