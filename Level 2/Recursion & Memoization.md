# Recursion & Memoization — Notes

## 1. What is Recursion?

A function that calls itself is a **recursive function**. Every recursive function must have two parts:

1. **Base Case** — the condition that stops the recursion. Without it, the function calls itself forever and the call stack overflows (Stack Overflow / Segmentation Fault).
2. **Main Body (Recursive Case)** — where the function does some work and then calls itself with a "smaller" version of the problem, moving it closer to the base case.

### Example

```cpp
void print(int i, int n){
    if(i > n){          // base case: stop when i crosses n
        return;
    }
    cout << i << " ";   // do work
    print(i + 1, n);    // recurse with a smaller/closer-to-base problem
}
```

**Non-recursive (linear) version for comparison:**

```cpp
for(int i = 1; i <= n; i++){
    cout << i << " ";
}
```

Both print `1 2 3 ... n`. The recursive version replaces the loop's implicit "state" (the loop counter `i`) with an explicit function parameter, and the call stack does the job of "remembering where you are."

---

## 2. Print Factorial of a Number

**Idea:** `n! = n * (n-1)!`, with base case `0! = 1! = 1`.

```cpp
long long factorial(int n){
    if(n == 0 || n == 1) return 1;      // base case
    return n * factorial(n - 1);        // recursive case
}
```

### Stack Call Visualization — `factorial(4)`

Each call waits (pending multiplication) until the call below it returns:

```
factorial(4)
 └─ 4 * factorial(3)
        └─ 3 * factorial(2)
               └─ 2 * factorial(1)
                      └─ return 1        ← base case hit, stack stops growing
               ← returns 2 * 1  = 2
        ← returns 3 * 2  = 6
 ← returns 4 * 6  = 24
```

The stack grows downward (going deeper) until the base case, then unwinds upward, resolving each pending multiplication.

### Complexity

| | Complexity | Reason |
|---|---|---|
| Time | **O(n)** | Exactly `n` recursive calls are made, and each call does O(1) work (one multiplication). |
| Space | **O(n)** | Each unresolved call sits on the call stack waiting for the one below it to return. Max stack depth = `n`. |

---

## 3. Check if a Given String is a Palindrome

**Idea:** Compare the first and last characters. If they match, recurse inward on the substring between them. If the two pointers meet or cross, it's a palindrome.

```cpp
bool isPalindrome(string &s, int start, int end){
    if(start >= end) return true;         // base case: pointers met/crossed
    if(s[start] != s[end]) return false;  // mismatch found -> not a palindrome
    return isPalindrome(s, start + 1, end - 1); // recurse inward
}

// call as: isPalindrome(s, 0, s.size() - 1);
```

### Visual (`s = "abcba"`)

```
isPalindrome(0, 4): s[0]='a', s[4]='a' → match → recurse(1, 3)
isPalindrome(1, 3): s[1]='b', s[3]='b' → match → recurse(2, 2)
isPalindrome(2, 2): start >= end → base case → return true
                    ← true ← true ← true
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| Time | **O(n)** | Each character is visited at most once as `start` and `end` move toward each other. |
| Space | **O(n)** | Recursion depth is roughly `n/2` → O(n) call stack frames. (An iterative two-pointer loop does this in O(1) space — worth remembering when space matters.) |

---

## 4. Linear Search (Recursive)

**Idea:** Check the current index. If it matches, return it. Otherwise move to the next index. Base case: index reaches the end of the array.

```cpp
int linearSearch(int arr[], int idx, int n, int key){
    if(idx == n) return -1;               // base case: not found, end reached
    if(arr[idx] == key) return idx;       // found at idx
    return linearSearch(arr, idx + 1, n, key); // move forward
}

// call as: linearSearch(arr, 0, n, key);
```

### Complexity

| | Complexity | Reason |
|---|---|---|
| Time | **O(n)** worst case | In the worst case (key absent or at the last index), all `n` elements are checked. |
| Space | **O(n)** | Recursive call stack depth can go up to `n`. The plain iterative `for`-loop version does the same search in **O(1)** space — the recursion trades stack space for elegance here. |

---

## 5. Nth Fibonacci Number (Plain Recursion)

**Idea:** `fib(n) = fib(n-1) + fib(n-2)`, with base cases `fib(0) = 0`, `fib(1) = 1`.

```cpp
int fib(int n){
    if(n == 0 || n == 1) return n;         // base case
    return fib(n - 1) + fib(n - 2);        // recursive case
}
```

### Recursion Tree — `fib(5)`

```
                          fib(5)
                       /          \
                 fib(4)            fib(3)
                /      \           /      \
           fib(3)     fib(2)   fib(2)    fib(1)
          /     \      /  \     /  \
     fib(2)  fib(1) fib(1) fib(0) fib(1) fib(0)
     /   \
  fib(1) fib(0)
```

Notice the **repeated work**: `fib(3)` is computed 2 times, `fib(2)` is computed 3 times, `fib(1)`/`fib(0)` many more times. This overlapping-subproblem waste is exactly what memoization (Section 6) fixes.

### Complexity

| | Complexity | Reason |
|---|---|---|
| Time | **O(2ⁿ)** (more precisely O(φⁿ), φ ≈ 1.618, but O(2ⁿ) is the standard upper-bound approximation) | Every call (except base cases) branches into 2 more calls, forming a binary-tree-shaped call structure of depth `n`. Number of nodes grows exponentially. |
| Space | **O(n)** | Even though the *tree* has exponentially many nodes, only **one root-to-leaf path** is active on the call stack at any instant (it's depth-first). Max stack depth = `n`. |

---

## 6. Nth Fibonacci Number — With Memoization

**Idea:** Same recursion, but before computing `fib(n)`, check if it's already been computed and stored. If yes, reuse it instantly instead of recomputing the whole subtree. This is **top-down Dynamic Programming**.

```cpp
int fibMemo(int n, vector<int> &memo){
    if(n == 0 || n == 1) return n;              // base case
    if(memo[n] != -1) return memo[n];           // already solved -> reuse (cache hit)
    memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo); // solve & store
    return memo[n];
}

// driver
int n = 5;
vector<int> memo(n + 1, -1);   // -1 = "not computed yet"
cout << fibMemo(n, memo);
```

### Visual Explanation — `fib(5)` With Memoization (the important part)

Compare this directly against the exponential tree in Section 5. Watch how entire branches get pruned the moment a value is already cached:

```
fib(5)
│
├── fib(4)
│    │
│    ├── fib(3)
│    │    │
│    │    ├── fib(2)
│    │    │    ├── fib(1) → base case → returns 1
│    │    │    └── fib(0) → base case → returns 0
│    │    │         memo[2] = 1  stored
│    │    │
│    │    └── fib(1) → base case → returns 1
│    │         memo[3] = memo[2] + fib(1) = 1 + 1 = 2   stored
│    │
│    └── fib(2) → memo[2] EXISTS → CACHE HIT
│         returns 1 instantly — NO further recursion, subtree pruned
│         memo[4] = memo[3] + memo[2] = 2 + 1 = 3   stored
│
└── fib(3) → memo[3] EXISTS → CACHE HIT
     returns 2 instantly — NO further recursion, entire subtree pruned
     memo[5] = memo[4] + memo[3] = 3 + 2 = 5   stored

Final answer: fib(5) = 5
```



### Memo Array State — Step by Step

This is the same walkthrough, but tracking exactly what the `memo` array (indices `0` to `5`, initialized to `-1`) looks like after every store operation. Base cases (`fib(0)`, `fib(1)`) return directly without ever touching the memo array — so `memo[0]` and `memo[1]` stay `-1` the whole time; only indices `2` through `5` ever get filled.

```
Initial state (nothing computed yet):

index:  [ 0]  [ 1]  [ 2]  [ 3]  [ 4]  [ 5]
value:  [-1]  [-1]  [-1]  [-1]  [-1]  [-1]
```

**Step 1 — `fib(2)` is computed** (needs `fib(1)`=1 and `fib(0)`=0, both base cases → `1+0=1`):

```
index:  [ 0]  [ 1]  [ 2]  [ 3]  [ 4]  [ 5]
value:  [-1]  [-1]  [ 1]  [-1]  [-1]  [-1]
                      ^
               store memo[2] = 1
```

**Step 2 — `fib(3)` is computed** (needs `fib(2)`=1 [just stored above] and `fib(1)`=1 [base case] → `1+1=2`):

```
index:  [ 0]  [ 1]  [ 2]  [ 3]  [ 4]  [ 5]
value:  [-1]  [-1]  [ 1]  [ 2]  [-1]  [-1]
                            ^
                     store memo[3] = 2
```

**Step 3 — `fib(4)` is computed** (needs `fib(3)`=2 [just stored] and `fib(2)` → CACHE HIT, `memo[2]` already `= 1`, no recursion needed → `2+1=3`):

```
index:  [ 0]  [ 1]  [ 2]  [ 3]  [ 4]  [ 5]
value:  [-1]  [-1]  [ 1]  [ 2]  [ 3]  [-1]
                                  ^
                           store memo[4] = 3
```

**Step 4 — `fib(5)` is computed** (needs `fib(4)`=3 [just stored] and `fib(3)` → CACHE HIT, `memo[3]` already `= 2`, no recursion needed → `3+2=5`):

```
index:  [ 0]  [ 1]  [ 2]  [ 3]  [ 4]  [ 5]
value:  [-1]  [-1]  [ 1]  [ 2]  [ 3]  [ 5]
                                        ^
                                 store memo[5] = 5   ← answer

fibMemo(5, memo) returns memo[5] = 5
```

The array fills left to right, exactly once per index — that's the visual proof of why memoized fib is O(n): 4 stores total (for `memo[2..5]`), zero recomputation, versus the naive version's exponential blow-up.

**Side-by-side node count for `fib(5)`:**

```
Naive recursion:     15 total function calls (full exponential tree)
Memoized recursion:   9 function calls, of which only 6 are "real" computations
                      (fib(0)..fib(5)) and the rest are instant cache hits
```

As `n` grows, the naive tree explodes exponentially, while the memoized version only ever computes each of `fib(0)...fib(n)` exactly once — every repeated call becomes an O(1) array lookup instead of a fresh subtree.

### Complexity

| | Complexity | Reason |
|---|---|---|
| Time | **O(n)** | Each distinct subproblem `fib(0)` through `fib(n)` is computed exactly once (thanks to the memo check); every other call is an O(1) cache lookup. Total unique work = n+1 computations. |
| Space | **O(n)** | O(n) for the `memo` array + O(n) for the recursion call stack depth (same depth as the naive version, since the tree is still explored depth-first — memoization saves *branching*, not *depth*). |

---

## 7. Quick Notes — Subarray vs Subsequence vs Subset

For `arr = [1, 2, 3]`:

| Concept | Contiguous? | Order preserved? | Can skip elements? | Example valid picks |
|---|---|---|---|---|
| **Subarray** | Yes — must be a contiguous block | Yes | No | `[1,2]`, `[2,3]`, `[1,2,3]` |
| **Subsequence** | No — elements can be non-contiguous | Yes (relative order from original array kept) | Yes | `[1,3]`, `[2]`, `[1,2,3]` |
| **Subset** | No | No (order doesn't matter, it's a set) | Yes | `{1,3}` same as `{3,1}`, `{}`, `{1,2,3}` |

**Counting cheat sheet** (array of size `n`):
- Number of subarrays = `n * (n+1) / 2`
- Number of subsequences (including empty) = `2ⁿ`
- Number of subsets (including empty set) = `2ⁿ`

**One-line distinction to remember:** *Subarray = slice, Subsequence = pick-in-order, Subset = pick-any-way.*