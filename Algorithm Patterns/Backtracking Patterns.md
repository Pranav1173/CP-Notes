## Table of Contents

1. [Choosing the Right Backtracking Template](#choosing-the-right-backtracking-template)
2. [Permutation vs Combination](#permutation-vs-combination)
3. [Algorithmic Pattern: Backtracking with a Shared Mutable Buffer](#algorithmic-pattern-backtracking-with-a-shared-mutable-buffer)
4. [Algorithmic Pattern: Backtracking as a Variable-Depth Cartesian Product](#algorithmic-pattern-backtracking-as-a-variable-depth-cartesian-product)
5. [Algorithmic Pattern: Backtracking with Start-Index Pruning to Skip Duplicates](#algorithmic-pattern-backtracking-with-start-index-pruning-to-skip-duplicates)
6. [Algorithmic Pattern: Backtracking by Expanding a Prefix (Palindrome Partitioning)](#algorithmic-pattern-backtracking-by-expanding-a-prefix-palindrome-partitioning)
7. [Algorithmic Pattern: Enumerate the Initial State, Then Recurse](#algorithmic-pattern-enumerate-the-initial-state-then-recurse)
8. [Algorithmic Pattern: Boolean Feasibility Backtracking (Early-Exit Recursion)](#algorithmic-pattern-boolean-feasibility-backtracking-early-exit-recursion)
9. [Algorithmic Pattern: Positional Recursion — Divide the Index, Not the Structure](#algorithmic-pattern-positional-recursion--divide-the-index-not-the-structure)
10. [Algorithmic Pattern: Backtracking with Structural Dead-End Pruning](#algorithmic-pattern-backtracking-with-structural-dead-end-pruning)


---

# Choosing the Right Backtracking Template

Before writing any recursive solution, first identify **what one recursive call represents**. Most backtracking problems fall into one of two templates. Mixing them (for example, combining a `for` loop with binary take/skip recursion) is one of the most common causes of incorrect solutions.

> **Remember**: 1. Understand recursion mechanically 2. Trace recursive calls 3. Understand choose → recurse → undo 4. Identify state and choices 5. Select recursion structure independently 6. Discover pruning and memoization independently 7. Solve unfamiliar recursive-search problems reliably


## Template 1 — Binary Decision (Take / Don't Take)

### When to use
Use this when **each recursive call is responsible for deciding whether to include the current index**.

Typical problems:
- Subsets
- Combination Sum (reuse allowed)
- House-Robber-style recursion
- Problems where every element naturally has two choices: include or exclude.

### Standard template

```cpp
void dfs(int idx){
    if(idx == n){
        // process answer
        return;
    }

    // Don't take
    dfs(idx + 1);

    // Take
    take(idx);
    dfs(nextIndexAfterTaking);
    undo(idx);
}
```

The recursive state advances **one index at a time**, and every index explicitly makes both decisions.

For **Combination Sum**, reuse is allowed, so after taking an element we stay on the same index:

```cpp
// skip
dfs(idx + 1);

// take
dfs(idx);        // same index because reuse is allowed
```

---

## Template 2 — Choice Enumeration (For-loop Backtracking)

### When to use
Use this when **each recursive call represents "choose the next element from all remaining candidates."**

Typical problems:
- Combinations
- Combination Sum II
- Subsets II
- Permutations (with a used array instead of a start index)
- N-Queens

### Standard template

```cpp
void dfs(int start){

    // current state may already be an answer

    for(int i = start; i < n; i++){

        if(shouldSkip(i))
            continue;

        take(i);

        dfs(nextStart);

        undo(i);
    }
}
```

Unlike binary recursion, there is **no explicit "don't take" branch**. The loop itself naturally skips every element that isn't chosen.

The recursive call depends on the problem:

- Reuse allowed → `dfs(i)`
- Single use only → `dfs(i + 1)`

Examples:

```cpp
// Combination Sum
dfs(i);

// Combination Sum II / Subsets II
dfs(i + 1);
```

---

## How to Decide

Ask yourself this question before writing code:

> **Does this recursive call decide about one specific index, or does it choose the next candidate from many possibilities?**

If the answer is:

- **"I'm deciding whether to take index `idx`."**
  → Use **Binary Decision**.

- **"I'm choosing one candidate among all remaining candidates."**
  → Use **For-loop Backtracking**.



## Mental Model for Recognizing a Backtracking Problem

Before writing any recursion, answer these questions **in order**.

### Step 1 — What does one recursive call represent?

Every recursive call should represent one well-defined state.

| Problem | State |
|---|---|
| Combination Sum | Current index + current sum |
| Combination Sum II | Start index |
| Palindrome Partitioning | Start index of the remaining suffix |
| N-Queens | Current row |
| Sudoku | Current empty cell |
| Generate Parentheses | Number of '(' and ')' used |
| Letter Combinations | Current digit index |

If you cannot clearly describe the state, your recursion is usually not well defined.

### Step 2 — How many legal choices exist from this state?

This question almost always determines the recursion template.

#### Exactly two choices

Use the **Binary Decision** template.

Typical choices:

- Take / Don't Take
- Include / Exclude
- Rob / Skip
- Place / Don't Place

#### Variable number of choices

Use the **For-loop Backtracking** template.

Typical choices:

- Choose one remaining number
- Choose one substring
- Choose one segment
- Choose one dictionary word
- Choose one column for a queen

### Step 3 — What makes one choice legal?

Almost every backtracking problem has a legality check before recursion.

| Problem | Legality Condition |
|---|---|
| Combination Sum | `sum + nums[i] <= target` |
| Combination Sum II | Duplicate check + target bound |
| Palindrome Partitioning | Substring is a palindrome |
| N-Queens | Position is safe |
| Sudoku | Digit placement is valid |
| Generate Parentheses | `close < open` |

---

## The Most Important Question

When using the **for-loop template**, ask yourself:

> **What does ONE iteration of my loop represent?**

The loop variable does **not** necessarily represent an array index.

Each iteration represents **one possible choice**.

Examples:

| Problem | One iteration chooses |
|---|---|
| Combination Sum / Combination Sum II | One remaining element |
| Palindrome Partitioning | One substring (`s[start...end]`) |
| Restore IP Addresses | One segment |
| Word Break II | One dictionary word |
| N-Queens | One column in the current row |

If you can naturally complete the sentence:

> **"From this state, I can choose..."**

then the **for-loop template** is almost always the correct choice.

Examples:

- "...choose one remaining number."
- "...choose one substring."
- "...choose one segment."
- "...choose one word."
- "...choose one column."

---

Never mix the two templates. A common mistake is writing:

```cpp
for(int i = start; i < n; i++){
    dfs(start + 1);     // binary skip
    take(i);
    dfs(start + 1);     // binary take
}
```

Here the loop is ignored because recursion still advances using `start` instead of `i`. If you're using a `for` loop, recursion should almost always continue from `i` (or `i + 1`), not from `start`.

---

# Permutation vs Combination

This distinction appears in many backtracking problems.

## Difference in one sentence

### Combination
> **Order does NOT matter.**

```text
[1,2] == [2,1]
```

### Permutation
> **Order DOES matter.**

```text
[1,2] != [2,1]
```

---

## Example

Given:

```text
nums = [1,2,3]
```

Choose 2 numbers.

### Combinations

```text
[1,2]
[1,3]
[2,3]
```

### Permutations

```text
[1,2]
[2,1]
[1,3]
[3,1]
[2,3]
[3,2]
```

---

## Why is the recursion different?

### Combination

Use a **start index** because once an element is chosen, we never go backwards.

```cpp
void dfs(int start){

    for(int i = start; i < n; i++){

        take(i);

        dfs(i + 1);

        undo(i);
    }
}
```

---

### Permutation

Use a **visited[]** array because any unused element may be chosen next.

```cpp
vector<bool> vis(n,false);

void dfs(){

    if(temp.size() == n){
        ans.push_back(temp);
        return;
    }

    for(int i = 0; i < n; i++){

        if(vis[i]) continue;

        vis[i] = true;
        temp.push_back(nums[i]);

        dfs();

        temp.pop_back();
        vis[i] = false;
    }
}
```

---

## Rule of Thumb

| Combination | Permutation |
|---|---|
| Order doesn't matter | Order matters |
| Uses `start` index | Uses `visited[]` |
| Never revisit previous indices | Any unused element can be chosen |
| `dfs(i+1)` (or `dfs(i)` if reuse allowed) | `dfs()` after marking visited |

Think:
- Choosing teammates → Combination
- Arranging people in a race → Permutation

---

# Algorithmic Pattern: Backtracking with a Shared Mutable Buffer

## Overview
**Name:** Backtracking / Constrained DFS Enumeration (Generate Parentheses)

## What it is
A pattern for enumerating **all** valid sequences that satisfy a set of constraints, by exploring choices one position at a time and undoing each choice after its subtree is fully explored. The distinguishing feature of this variant: the sequence being built (`temp`) is a single mutable object shared across the entire recursion tree, so every `push` must be matched by a `pop` once that branch is done — this undo step is what makes it "backtracking" rather than plain recursion.

## When to use
- You need every valid combination/permutation/sequence, not just a count or one example.
- The problem has a **local, checkable invariant** that lets you prune invalid branches early instead of generating everything and filtering (e.g. "never let closes exceed opens").
- The search space is naturally a tree of choices: at each step, try option A, recurse, undo, try option B, recurse, undo.
- Output size is exponential but structurally bounded (e.g. Catalan numbers), so pruning keeps it tractable for small `n`.

## How it works
For **Generate Parentheses** (`n` pairs), track two counters as you build the string left to right:
- `i` = number of `(` placed so far
- `j` = number of `)` placed so far

**Base case:** `i == n && j == n` → `temp` is a complete, valid combination of length `2n`. Record it.

**Choice 1 — place `(`:** allowed whenever `i < n` (haven't used all opens yet).

**Choice 2 — place `)`:** allowed whenever `j < i` (there's an unmatched `(` to close). This is the actual correctness invariant — it's *not* `j < n`, because that alone would let you close a bracket that was never opened.

At each call:
```text
push '(' → recurse deeper with i+1 → pop '(' back off
push ')' → recurse deeper with j+1 → pop ')' back off
```
The pop is required because `temp` is shared: once a branch's entire subtree has been explored and every completion recorded, the character that led into that branch must be removed before the sibling branch (the other choice) starts building on top of it. Skipping the pop would leave stale characters bleeding into unrelated branches.

## Pseudocode
```pseudo
function backtrack(temp, i, j):
    if i == n and j == n:
        record(temp)
        return
    if i < n:
        temp.push('(')
        backtrack(temp, i + 1, j)
        temp.pop()          // undo — restore state for the next choice
    if j < i:
        temp.push(')')
        backtrack(temp, i, j + 1)
        temp.pop()          // undo
```

## C++ Snippet
```cpp
class Solution {
public:
    void para(int n, vector<string> &ans, string &temp, int i = 0, int j = 0) {
        if (i == n && j == n) {
            ans.emplace_back(temp);
            return;
        }
        if (i < n) {
            temp.push_back('(');
            para(n, ans, temp, i + 1, j);
            temp.pop_back();
        }
        if (j < i) {
            temp.push_back(')');
            para(n, ans, temp, i, j + 1);
            temp.pop_back();
        }
    }

    vector<string> generateParenthesis(int n) {
        vector<string> ans;
        string temp;
        para(n, ans, temp);
        return ans;
    }
};
```

## Worked Example (n = 3)
For `n = 3` there are `Catalan(3) = 5` valid combinations. The full recursion tree below shows every call, which character was pushed to reach it, and where each of the 5 solutions is recorded. Read top to bottom, left branch (`(`) always attempted before the right branch (`)`):

```text
(i=0, j=0, "")
├─ push '(' → (i=1, j=0, "(")
│   ├─ push '(' → (i=2, j=0, "((")
│   │   ├─ push '(' → (i=3, j=0, "(((")
│   │   │   └─ push ')' → (i=3, j=1, "((()")
│   │   │       └─ push ')' → (i=3, j=2, "((())")
│   │   │           └─ push ')' → (i=3, j=3, "((()))")   solution 1
│   │   └─ push ')' → (i=2, j=1, "(()")
│   │       ├─ push '(' → (i=3, j=1, "(()(")
│   │       │   └─ push ')' → (i=3, j=2, "(()()")
│   │       │       └─ push ')' → (i=3, j=3, "(()())")   solution 2
│   │       └─ push ')' → (i=2, j=2, "(())")
│   │           └─ push '(' → (i=3, j=2, "(())(")
│   │               └─ push ')' → (i=3, j=3, "(())()")   solution 3
│   └─ push ')' → (i=1, j=1, "()")
│       └─ push '(' → (i=2, j=1, "()(")
│           ├─ push '(' → (i=3, j=1, "()((")
│           │   └─ push ')' → (i=3, j=2, "()(()")
│           │       └─ push ')' → (i=3, j=3, "()(())")   solution 4
│           └─ push ')' → (i=2, j=2, "()()")
│               └─ push '(' → (i=3, j=2, "()()(")
│                   └─ push ')' → (i=3, j=3, "()()()")   solution 5
```

Every `push` shown above is undone by a matching `pop_back()` once its subtree finishes — that's why, for example, the `"(()"` branch and the `"()"` branch on opposite sides of the tree never interfere with each other despite sharing the same `temp` object. Notice `(i=3, j=1, ...)` and `(i=3, j=2, ...)` each occur **three times** in this tree with different string contents — only possible because each call cleans up fully before returning control to its parent.

**Final `ans` (in this exact order):**
```text
["((()))", "(()())", "(())()", "()(())", "()()()"]
```

![Generate Parentheses Tree Diagram](../Reference%20Images/generate_parentheses_recursion_tree_n2.svg)

## Complexity
- **Number of valid sequences:** the `n`-th Catalan number, `C(n) = C(2n, n) / (n + 1) ≈ 4^n / (n^1.5 · √π)`.
- **Time:** `O(4^n / √n)` — each of the `Catalan(n)` sequences takes `O(n)` to build/copy, and this factor is absorbed into the asymptotic bound.
- **Space:** `O(n)` recursion depth, plus `O(n · Catalan(n))` to store all output strings.

## Common Pitfalls
- **Forgetting `pop_back()`:** since `temp` is shared across the whole recursion, skipping the pop leaves stale characters that corrupt every sibling branch explored afterward.
- **Using `j < n` instead of `j < i`:** allows a `)` to be placed with no matching unmatched `(`, producing invalid strings like `")("`.
- **Passing `temp` by value at each call:** avoids needing to pop (each call gets its own copy), but costs an `O(n)` string copy per call instead of `O(1)` amortized push/pop — much slower for larger `n`.
- **Weak base case:** checking only one of `i == n` / `j == n` instead of both can record incomplete strings.

## Variants & Related Patterns
- **Subsets / permutations / combination sum / N-Queens / Sudoku solver** — all share the same shape: try a choice → recurse → undo the choice. The only thing that changes is the constraint checked before each choice. See [Backtracking with Start-Index Pruning to Skip Duplicates](#algorithmic-pattern-backtracking-with-start-index-pruning-to-skip-duplicates) for the subsets-with-duplicates variant specifically.
- **Letter Combinations of a Phone Number** — same tree-shaped backtracking, but without a pruning invariant (every branch is valid, so it's closer to a Cartesian product than a constrained search).
- If you only need the **count** of valid sequences (not the sequences themselves), this becomes a pure counting DP on state `(i, j)` — no need to materialize strings or backtrack at all.

## Reference Problems
- [22 - Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)
- [17 - Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)
- [51 - N-Queens](https://leetcode.com/problems/n-queens/)

---

*Notes: The shared-buffer + push/pop style shown here is the standard competitive-programming idiom for backtracking — it avoids the string-copy overhead of passing `temp` by value at every call. The tradeoff is that every code path that pushes must be paired with exactly one pop before returning, which is the single most common source of bugs in this pattern.*

---

# Algorithmic Pattern: Backtracking as a Variable-Depth Cartesian Product

## Overview
**Name:** Unpruned Backtracking / Cartesian Product Enumeration (Letter Combinations of a Phone Number)

## What it is
A special case of backtracking where the choice set at every position is **fixed and independent of prior choices** — no candidate is ever invalid. When that's true, the recursion tree is exactly the Cartesian product of each position's choice set. It is the "no pruning" end of the backtracking spectrum, as opposed to constrained backtracking (e.g. Generate Parentheses) where a check like `j < i` actively removes branches.

## When to use
- You need every combination of picking one item from each of several independent sets (digit → letters, category → options, etc.).
- The number of sets (`n`) is only known at runtime, so you can't write `n` literal nested loops in source — recursion stands in for a nested loop of dynamic depth.
- There is **no cross-position constraint** to check — if there were, this degenerates into general pruned backtracking instead (see Generate Parentheses pattern).

## How it works
Track a position index `ind` into the input (e.g. `digits`). At each call:
1. **Base case:** `ind == n` → `temp` is one full combination. Record it.
2. Otherwise, loop over every candidate for the *current* position (`keys[digits[ind]]`), and for each one: push it onto `temp`, recurse to `ind + 1`, then pop it back off before trying the next candidate.

Because the choice set at each position never depends on what was chosen before, there's no `used[]` array and no `start` index to track — this is the simplest member of the backtracking family.

### A subtlety: `temp` is passed **by value** here
Unlike a shared-buffer backtracking solution (where `temp` is one object threaded by reference through the whole tree), passing `temp` by value means every recursive call gets its own independent copy — a child can never corrupt its parent's string. So why still `push_back` / `pop_back`?

Because the **same local `temp` variable is reused across the iterations of the `for` loop within one stack frame.** After trying `'a'` and recursing, popping resets that frame's local copy before trying `'b'`. Skip the pop, and the second iteration's push lands on top of the first iteration's leftover character. The scope being protected is smaller (one loop, not the whole tree), but the pop is still required for correctness — it's just cheaper than reconstructing a new string (`temp + key`) on every iteration.

## Pseudocode
```pseudo
function backtrack(temp, ind):
    if ind == n:
        record(temp)
        return
    for letter in choices(digits[ind]):
        temp.push(letter)
        backtrack(temp, ind + 1)
        temp.pop()          // reset this frame's temp before the next letter
```

## C++ Snippet
```cpp
class Solution {
public:
    vector<string> ans;
    vector<string> keys = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};

    void fun(string &digits, string temp, int ind) {
        int n = digits.size();
        if (ind == n) {
            ans.emplace_back(temp);
            return;
        }
        for (auto key : keys[digits[ind] - '0']) {
            temp.push_back(key);
            fun(digits, temp, ind + 1);
            temp.pop_back();
        }
    }

    vector<string> letterCombinations(string digits) {
        string temp;
        fun(digits, temp, 0);
        return ans;
    }
};
```

## Worked Example (digits = "23")
`keys['2'] = "abc"`, `keys['3'] = "def"` — 3 choices at depth 0, 3 more at depth 1, giving `3 × 3 = 9` leaves, every single one a valid answer (no pruning happens anywhere):

```text
(ind=0, temp="")
├─ push 'a' → (ind=1, temp="a")
│   ├─ push 'd' → (ind=2, temp="ad")  
│   ├─ push 'e' → (ind=2, temp="ae")  
│   └─ push 'f' → (ind=2, temp="af")  
├─ push 'b' → (ind=1, temp="b")
│   ├─ push 'd' → (ind=2, temp="bd")  
│   ├─ push 'e' → (ind=2, temp="be")  
│   └─ push 'f' → (ind=2, temp="bf")  
└─ push 'c' → (ind=1, temp="c")
    ├─ push 'd' → (ind=2, temp="cd")  
    ├─ push 'e' → (ind=2, temp="ce")  
    └─ push 'f' → (ind=2, temp="cf")  
```

This is literally what two nested loops (`for c1 in "abc": for c2 in "def":`) would produce — recursion here is only standing in because the number of digits (and therefore the loop nesting depth) isn't known until runtime.

**Final `ans`:**
```text
["ad","ae","af","bd","be","bf","cd","ce","cf"]
```
![Letter Combinations for n = 2](../Reference%20Images/letter_combinations_tree_23.svg)

![Letter Combinations for n = 3](../Reference%20Images/letter_combinations_tree_n3.svg)

## Complexity
- If digit `d_i` maps to `L(d_i)` letters (3 for most digits, 4 for `'7'` and `'9'`), total combinations = `∏ L(d_i)` over all `n` digits.
- **Time:** `O(n · ∏ L(d_i))` — each of the combinations costs `O(n)` to build/copy.
- **Space:** `O(n)` recursion depth, plus `O(n · ∏ L(d_i))` to store all output strings.

## Common Pitfalls
- **Assuming the pop is "unnecessary" because `temp` is passed by value** — it's still required, just to protect one frame's loop iterations against each other rather than the whole tree.
- **Off-by-one in digit-to-key indexing:** `digits[ind] - '0'` must correctly map `'2'`→index 2, etc. — keys[0] and keys[1] are placeholders (no letters) since digits `0` and `1` map to no letters on a phone keypad.
- **Forgetting digits `'7'` and `'9'` have 4 letters, not 3** — a hardcoded "always 3 branches" assumption breaks the complexity/branching analysis.
- Confusing this with constrained backtracking and adding an unnecessary pruning check — there is none here; every branch is always valid.

## Variants & Related Patterns
- **Generate Parentheses** — the constrained sibling of this pattern: same push/recurse/pop skeleton, but with a real pruning condition (`j < i`), so the tree is a strict subset of the full Cartesian product rather than the whole thing.
- **Permutations** — choice set is "any not-yet-used element" (needs a `used[]` array); unlike this pattern, the choice set *does* depend on prior picks.
- **Combinations** — choice set is "any index ≥ `start`" (needs a `start` index) to avoid counting the same set of elements in multiple orders.
- Equivalent to `itertools.product` in Python, or an explicit `n`-nested loop if `n` were fixed at compile time.

## Reference Problems
- [17 - Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)
- [22 - Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) (contrast: pruned backtracking)
- [46 - Permutations](https://leetcode.com/problems/permutations/)
- [77 - Combinations](https://leetcode.com/problems/combinations/)

---

*Notes: The key diagnostic question for any backtracking problem is "does the choice set at this step depend on earlier choices?" — no dependency means Cartesian product (this pattern); dependency via a used-set means permutations; dependency via a monotonic start index means combinations; dependency via a validity check means constrained/pruned backtracking (Generate Parentheses).*

# Algorithmic Pattern: Backtracking with Start-Index Pruning to Skip Duplicates

## Overview
**Name:** Sorted Start-Index Backtracking with Same-Level Duplicate Skipping (Subsets II)

## What it is
A pattern for enumerating all **distinct** subsets (or combinations) from an input that may contain duplicate values, without ever generating a duplicate subset in the first place. Instead of the include/exclude binary recursion used for Subsets I, this pattern uses a `for`-loop-over-`start`-index recursion (the same shape as Combinations), where **every call is a valid subset the moment it's entered** — not just the calls at maximum depth. Sorting the input first is what makes duplicate detection at each level a simple adjacent-element check.

## When to use
- You need all distinct subsets/combinations from a collection that contains duplicate values, and duplicates in the output are not allowed.
- A naive include/exclude (binary) recursion would generate the full `2^n` tree including duplicate subsets, forcing an expensive post-hoc dedup (sort each subset, sort the whole answer list, insert into a `set`).
- You want to avoid ever entering a subtree that would only reproduce results already covered by an earlier sibling.

## How it works
1. **Sort `nums` first.** This groups every run of equal values together, which is what makes "skip a duplicate" a simple adjacent check rather than a search.
2. Track a `start` index and the current partial subset `temp`. **Every call records `temp` immediately** — there's no fixed depth at which "the subset is complete," since every prefix along the way is already a valid subset in its own right.
3. Loop `i` from `start` to the end of `nums`. For each `i`:
   - **Skip condition:** if `i > start && nums[i] == nums[i-1]`, `continue` — don't even make the recursive call.
   - Otherwise, push `nums[i]` onto `temp`, recurse with `start = i + 1`, then pop it back off.

**Why the skip condition works:** at a given loop, choosing `nums[start]` already explores every subset that begins with that value at this position. If the next candidate `nums[start+1]` is equal to it, choosing it as an *alternative starting pick at the same position* would build an identical subtree to the one just explored — so it's redundant, not just slow. The `i > start` guard (not `i > 0`) is what allows picking the *same value twice in a row deeper in the recursion* (e.g. `[2,2]` from `[1,2,2]`, where the second `2` is chosen one level below the first, as a continuation rather than an alternate start).

## Pseudocode
```pseudo
function backtrack(nums, start, temp):
    record(temp)                              // every call is a valid subset
    for i in start .. len(nums) - 1:
        if i > start and nums[i] == nums[i-1]:
            continue                          // same value, same level → redundant subtree
        temp.push(nums[i])
        backtrack(nums, i + 1, temp)
        temp.pop()                            // undo before trying the next i
```

## C++ Snippet
```cpp
class Solution {
public:
    vector<vector<int>> ans;

    void fun(vector<int> &nums, int start, vector<int> &temp) {
        ans.push_back(temp);
        for (int i = start; i < (int)nums.size(); i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;
            temp.push_back(nums[i]);
            fun(nums, i + 1, temp);
            temp.pop_back();
        }
    }

    vector<vector<int>> subsetsWithDup(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        vector<int> temp;
        fun(nums, 0, temp);
        return ans;
    }
};
```

## Worked Example (nums = [1,2,2], sorted)
Every call records its `temp` on entry. The one duplicate at the top level (the second `2`, at `i=2` when `start=0`) is skipped before any call is made for it — its would-be subtree is identical to the one already explored under `i=1`:

```text
(start=0, temp=[])                                     recorded: []
├─ i=0: push 1 → (start=1, temp=[1])                   recorded: [1]
│   └─ i=1: push 2 → (start=2, temp=[1,2])             recorded: [1,2]
│       └─ i=2: push 2 → (start=3, temp=[1,2,2])       recorded: [1,2,2]
│           └─ loop range empty, return
├─ i=1: push 2 → (start=2, temp=[2])                   recorded: [2]
│   └─ i=2: push 2 → (start=3, temp=[2,2])             recorded: [2,2]
│       └─ loop range empty, return
└─ i=2: nums[2] == nums[1] and i > start → skipped, no call made
```

**Final `ans` (in this exact order):**
```text
[[], [1], [1,2], [1,2,2], [2], [2,2]]
```

![Subsets II Recursion Tree](../Reference%20Images/subsets_ii_recursion_tree_dup.svg)

## Complexity
- **Time:** `O(n · 2^n)` — up to `2^n` subsets, each costing `O(n)` to copy into the answer. Because the skip check prevents ever entering a redundant subtree, no time is spent generating-then-discarding duplicates.
- **Space:** `O(n)` recursion depth, plus `O(n · 2^n)` to store all output subsets.
- Contrast with the naive "generate all `2^n` subsets via include/exclude recursion, then sort each one, sort the whole list, and dedup via a `set`" approach: that costs an extra `O(2^n · n log n)` on top, purely for cleanup that this pattern avoids by construction.

## Common Pitfalls
- **Forgetting to sort `nums` first** — without sorting, equal values aren't adjacent, so the `nums[i] == nums[i-1]` check can't detect them.
- **Using `i > 0` instead of `i > start`** — this over-prunes and would incorrectly block using two copies of the same value together (e.g. it would prevent `[2,2]` from ever being built).
- **Recording only at `start == n` (leaf-only)**, copying the Generate-Parentheses base-case habit — this problem needs the subset recorded at *every* prefix, not just at full length, since `[]`, `[1]`, `[1,2]` are all valid answers on their own.
- **Falling back to generate-then-dedup** (sort each subset + sort the whole list + insert into a `set`) — functionally correct, since it happens after generation, but adds an avoidable `O(2^n · n log n)` cleanup pass that the skip condition eliminates entirely.

## Variants & Related Patterns
- **Combination Sum II** — same sorted-start-index + same-level duplicate skip, with an added running-sum bound check to prune combinations that would exceed a target.
- **Permutations II** — a different mechanism for the same goal (no duplicate outputs): since order matters for permutations, it needs a `used[]` array plus a check on `used[i-1]` rather than a `start` index, because "already picked earlier in this branch" replaces "monotonically increasing index."
- **Subsets I (no duplicates)** — the simpler binary include/exclude recursion works fine here since there's nothing to deduplicate; this pattern's extra machinery (sort + skip) is only needed once duplicate input values are possible.
- Contrast with **Generate Parentheses**: that pattern prunes based on a *validity* invariant (`j < i`); this pattern prunes based on *redundancy* (an already-explored equivalent subtree) — different reasons to cut a branch, same push/recurse/pop skeleton.

## Reference Problems
- [90 - Subsets II](https://leetcode.com/problems/subsets-ii/)
- [40 - Combination Sum II](https://leetcode.com/problems/combination-sum-ii/)
- [47 - Permutations II](https://leetcode.com/problems/permutations-ii/)

---

*Notes: The single most important step in this pattern is the sort — every other piece (the `i > start` guard, the adjacent-equality check) only works because sorting has already brought duplicate values next to each other. Skipping the sort silently breaks the dedup logic without raising any obvious error, since the code still runs and still looks correct.*


# Algorithmic Pattern: Backtracking by Expanding a Prefix (Palindrome Partitioning)

## Overview
**Name:** Prefix Expansion with Validity Pruning

## When to use
- The recursion state is the start index of the remaining suffix.
- From one state there are many possible substring endings.
- A chosen substring must satisfy a validity check before recursion.

## Standard Template

```cpp
void dfs(int start){

    if(start == n){
        record();
        return;
    }

    for(int end = start; end < n; end++){

        if(!isValid(start,end))
            continue;

        take(start,end);

        dfs(end + 1);

        undo();
    }
}
```

Unlike Combination Sum, one iteration represents choosing **a substring**, not an array element.

## Reference Problems
- 131. Palindrome Partitioning
- 93. Restore IP Addresses

---

# Algorithmic Pattern: Enumerate the Initial State, Then Recurse

## Overview
**Name:** Initial-State Enumeration + Recursive State Transition (Additive Sequence / Sum String)

## What it is
A recursion pattern where the transition rule is clear, but the state required for the **first recursive call is not known yet**. First enumerate or construct the missing parts of the initial state; once that complete state exists, recursion handles the transitions from it.

> **Initial-state rule:** Before starting recursion, ask: **“Do I already know everything my recursive state requires?”**

If not, some initial choices may have to be enumerated before recursion begins.

This is separate from whether later recursion is branching or deterministic. A complete state may have one forced transition or many legal choices.

## When to use
- You know what one recursive state should contain, but cannot yet supply meaningful values for the first call.
- The recurrence assumes that earlier choices already exist.
- A small number of initial boundaries/values must be chosen before the recurrence becomes valid.
- Once those choices are fixed, later transitions are naturally defined.

A useful diagnostic question is:

> **“Does my recurrence already assume that some previous choices have been made?”**

If yes, those choices may belong to an initialization/enumeration phase outside the recursive helper.

## How it works
For **Additive Sequence / Sum String**, after two numbers are known, the next number is forced:

```text
next = prev1 + prev2
```

So the recursive state is:

```text
(prev1, prev2, idx)
```

where `idx` is the beginning of the unprocessed suffix.

The transition is:

```text
(prev1, prev2, idx)
        |
        | expected = prev1 + prev2
        |
        | remaining string must start with expected
        v
(prev2, expected, idx + expected.length)
```

But at the beginning:

```text
s = "111223"

prev1 = ?
prev2 = ?
idx   = ?
```

The recurrence cannot yet be applied. We therefore enumerate the two initial boundaries:

```text
1  | 1   | 1223
1  | 11  | 223
1  | 112 | 23
11 | 1   | 223
11 | 12  | 23    ← useful initial state
```

Once `(11, 12, 4)` is established, everything afterward is forced:

```text
11 + 12 = 23
```

## Standard Template

```cpp
bool check(State state){
    if(done(state))
        return true;

    Next next = deriveNext(state);

    if(!matches(next))
        return false;

    return check(transition(state, next));
}

bool solve(Input input){
    for(each possible first initial choice){
        for(each possible second initial choice){
            State initialState = buildState(...);

            if(check(initialState))
                return true;
        }
    }

    return false;
}
```

The two parts have different jobs:

```text
Enumeration → construct a complete initial state
Recursion   → transition between complete states
```

## C++ Shape for Additive Sequence

```cpp
bool check(string prev1, string prev2, int idx, string &s){
    if(idx == s.size())
        return true;

    string expected = addStrings(prev1, prev2);

    if(idx + expected.size() > s.size())
        return false;

    if(s.compare(idx, expected.size(), expected) != 0)
        return false;

    return check(prev2, expected,
                 idx + expected.size(), s);
}

bool isSumString(string &s){
    int n = s.size();
    string prev1, prev2;

    for(int i = 0; i < n; i++){
        prev2.clear();
        prev1 += s[i];

        for(int j = i + 1; j < n; j++){
            prev2 += s[j];

            int remaining = n - (j + 1);
            int minRequired =
                max(prev1.size(), prev2.size());

            if(remaining < minRequired)
                break;

            if(check(prev1, prev2, j + 1, s))
                return true;
        }
    }

    return false;
}
```

`addStrings()` is an implementation detail for arbitrary-precision decimal addition; the pattern here is about establishing the first state and then transitioning it.

## Worked Example (`s = "111223"`)

The initialization phase tries possible boundaries:

```text
prev1="1",  prev2="1",   idx=2
prev1="1",  prev2="11",  idx=3
prev1="11", prev2="1",   idx=3
prev1="11", prev2="12",  idx=4
```

For:

```text
("11", "12", 4)
```

the state is now complete:

```text
expected = 11 + 12 = 23
s[4...] = "23"  → match
```

So recursion transitions:

```text
("11", "12", 4)
        ↓
("12", "23", 6)
```

Now `idx == n`, so `11 | 12 | 23` is valid.

Notice that recursion never chooses whether the third number should be `"2"` or `"23"`. Once the first two numbers are fixed, the next value is mathematically forced.

## Why the Initial Loops Are Not “Bad Recursion”
A common misconception is:

> “If this is a recursion problem, recursion should choose everything.”

Not necessarily. Recursion repeatedly applies a transition to a **valid state**. If the transition requires information that does not yet exist, something must establish that information first.

```text
Before initialization:
(? , ? , ?)        → recurrence cannot be applied

After initialization:
(prev1, prev2, idx) → recurrence is well-defined
```

Therefore:

```text
enumeration ≠ failure to use recursion
enumeration = construction of recursion's starting state
```

## Deterministic vs Branching Transitions
The general lesson is **not** that the transition must become deterministic.

The rule is:

> **The first recursive call must receive a complete, well-defined state.**

After that, there may be one or many transitions.

### One forced transition
Additive Sequence:

```text
next = prev1 + prev2
```

### Multiple legal transitions
Sudoku already has a complete initial state:

```cpp
solve(0, 0, board);
```

but a cell may have several valid digit choices.

So **state completeness** and **number of transitions** are separate questions.

## Optimization: Prune Impossible Initial States
For two decimal numbers, the sum needs at least:

```text
max(length(prev1), length(prev2))
```

digits (ignoring leading-zero representations). If fewer characters remain:

```cpp
int remaining = n - (j + 1);
int minRequired = max(prev1.size(), prev2.size());

if(remaining < minRequired)
    break;
```

the split cannot work.

`break` is valid because as `j` increases, `prev2` only becomes longer while the remaining suffix becomes shorter.

## Common Pitfalls
- **Forcing recursion to create an undefined initial state:** if the helper needs `(prev1, prev2, idx)`, establish those values first.
- **Assuming initial loops are automatically inefficient or incorrect:** enumeration may be required; prune impossible states instead.
- **Confusing initialization choices with recursive choices:** the first two numbers are choices, but subsequent additive numbers are forced.
- **Searching for a value that is already determined:** once `expected` is known, compare exactly `expected.size()` characters.
- **Using `stoi()` / `stoll()` for arbitrary-length values:** fixed-width integer conversion can overflow; string addition avoids this.
- **Missing monotonic pruning:** when moving a boundary only makes an impossible condition worse, `break` can eliminate the whole remaining range.

## Relation to the Main Backtracking Templates
This pattern answers a question that comes **before** choosing Binary Decision vs Choice Enumeration:

```text
1. Define the recursive state.

2. Can I construct the first state directly?
   ├─ Yes → start recursion.
   └─ No  → enumerate/construct missing initial choices.

3. Once a state exists, how many transitions are possible?
   ├─ Two specific decisions → Binary Decision
   ├─ Many candidates        → Choice Enumeration
   └─ Exactly one            → Deterministic recursion/verification
```

## Reference Problems
- [Additive Sequence / Sum String — GeeksforGeeks](https://www.geeksforgeeks.org/problems/additive-sequence/1)
- [306. Additive Number — LeetCode](https://leetcode.com/problems/additive-number/)

---

*Notes: Designing the recurrence and establishing its first valid state are separate tasks. When the transition feels obvious but you are stuck on how to make the first recursive call, stop modifying the recurrence and check whether some initial state variables still need to be chosen first.*

# Algorithmic Pattern: Boolean Feasibility Backtracking (Early-Exit Recursion)

## Overview
**Name:** Boolean Feasibility Search / Early-Exit Backtracking (M-Coloring, Sudoku Solver, Word Break I)

## What it is
A pattern for answering "does at least one valid solution exist?" rather than "generate every valid solution." The recursive function returns `bool`, and the moment any one recursive path succeeds, that success is propagated straight back up through every calling frame without exploring anything else — no sibling branch, no remaining loop iteration, nothing. This is the fundamental structural difference from every "generate all" pattern earlier in this file: those patterns must explore the entire tree no matter what, because every leaf is a distinct valid answer that needs to be recorded. This pattern only needs to find one leaf, so success anywhere immediately collapses the rest of the search.

## When to use
- The question is yes/no ("can this be done at all?"), not "list every way to do it" or "count how many ways."
- You only need one valid solution, or a witness that a valid configuration exists — not the full enumeration.
- Typical problems: M-Coloring (does a valid coloring exist with `m` colors?), Sudoku Solver (does a valid completion exist for this board?), Word Break I (can this string be segmented at all?), N-Queens existence check (is there any valid placement?).

A useful diagnostic: if the problem statement says "determine if," "can you," or "does there exist" — reach for this pattern. If it says "find all," "print every," or "count," reach for one of the print-all/count-all patterns instead (see Reference Problems below for the contrast).

## How it works
Every recursive call tries each candidate choice at the current state, in a loop. For each candidate:
1. Check whether the candidate is valid given the current state.
2. If valid, tentatively commit to it (mutate shared state — a board cell, a color array, whatever the problem tracks).
3. Recurse. If the recursive call returns `true`, **return `true` immediately** — do not undo the tentative choice, do not continue the loop, do not check any other candidate. The choice that led to success stays committed, because it is now part of the answer.
4. If the recursive call returns `false`, undo the tentative choice (the backtrack step) and continue the loop to try the next candidate.
5. If the loop exhausts every candidate without any of them returning `true`, return `false` — this state has no path to a solution.

The critical asymmetry that distinguishes this pattern from every buffer-based print-all pattern earlier in this file: **the undo only happens on the failure path.** In Generate Parentheses, Subsets II, and every other enumeration pattern, `pop()` runs unconditionally after every recursive call, success or not, because the search must continue regardless of what was just found. Here, undoing after a *successful* call would erase the very state that makes up the answer — the board digit, the coloring, the constructed sentence, whatever it is — right as it's being returned to the caller.

## Pseudocode
```pseudo
function solve(state):
    if state is a complete valid solution:
        return true

    for each candidate choice from state:
        if candidate is valid:
            commit(candidate)              // mutate shared state

            if solve(next_state):
                return true                 // success — do NOT undo; propagate up as-is

            undo(candidate)                 // only reached on failure
    return false                            // no candidate worked from this state
```

## C++ Shape (Generalized from Sudoku Solver / M-Coloring)
```cpp
bool solve(State &state) {
    if (isComplete(state)) return true;

    for (auto &candidate : candidatesFor(state)) {
        if (isValid(state, candidate)) {
            apply(state, candidate);

            if (solve(nextState(state))) {
                return true;          // propagate success — no undo here
            }

            undo(state, candidate);   // backtrack only happens here, on failure
        }
    }
    return false;
}
```

This is exactly the shape of `colorGraph` in the M-Coloring problem and `solve` in the Sudoku Solver — both covered in full, with compiled and verified solutions, worked examples, and complexity analysis, in `Backtracking.md` sections 4 and 7.

## Worked Example (Sudoku Solver, One Cell)

Consider a single empty cell during the Sudoku search. The surrounding code has already recursed down to this exact cell:

```
solve(row, col)
  try digit '1': invalid (conflicts with an existing digit in the row)
  try digit '2': valid — place it, recurse to the next cell
      solve(next cell)
          ... eventually returns false: no digit works several cells further down ...
      undo: erase '2' from this cell        <- backtrack, since the recursive call failed
  try digit '3': valid — place it, recurse to the next cell
      solve(next cell)
          ... eventually returns true: this path completes the entire board ...
      return true immediately               <- NO undo here — '3' stays in the board
                                                because it's now part of the solution
```

The digit `'2'` is undone because the path through it led nowhere. The digit `'3'` is never undone, because the moment `solve(next cell)` returns `true`, this call returns `true` too, all the way up the call stack, without touching the board again. If this function undid `board[row][col]` unconditionally after every recursive call — copying the habit from a print-all pattern — the very digit that makes the board a valid solution would be erased on the way back out, and the caller would receive `true` alongside a board that no longer actually reflects a complete solution.

## Complexity
- Time: same worst-case exponential bound as the equivalent print-all version of the same search space (e.g. `O(m^v)` for M-Coloring, loosely `O(9^81)` for Sudoku), but the *actual* runtime is typically far smaller in practice, since a successful path terminates the entire search immediately rather than requiring every branch to be visited.
- Space: `O(depth)` for the recursion stack, same as any other backtracking pattern — this pattern does not change the space profile, only how much of the tree actually gets visited before returning.
- The early exit is a genuine practical speedup, not just an asymptotic one: on a solvable Sudoku board, the search frequently completes after visiting a small fraction of the theoretical worst-case tree, because the first complete valid assignment found ends the search on the spot.

## Common Pitfalls
- **Undoing the committed choice after a successful recursive call.** This is the single most important mistake this pattern can produce, and it is easy to make by copying the unconditional `undo()` habit from a print-all pattern (Generate Parentheses, Subsets II, and similar) without noticing that this pattern's control flow is different. The fix is structural: the undo call must be placed only on the path that runs after a failed recursive call, never on the path after a successful one.
- **Forgetting the early `return true`,** and instead letting the loop continue after a successful recursive call. This does not corrupt the answer the way the previous pitfall does, but it wastes time exploring branches that can no longer change the outcome, and in patterns like Sudoku Solver it can even cause the algorithm to overwrite a valid board with a different, possibly invalid attempt if the loop is allowed to keep going.
- **Conflating this pattern with a counting or enumeration pattern.** If a problem's follow-up asks "now count all valid solutions" or "print every valid solution," the early-exit `return true` must be removed and replaced with an accumulator or an append — see Variants below. Trying to bolt a counter onto this pattern without removing the early return silently undercounts, since the search stops after the very first success.
- **Passing the mutable state by value instead of by reference** in the recursive call, which would make every branch operate on its own private copy — this generally does not corrupt anything (the same trick used deliberately in the maze-with-traps problem, `Backtracking.md` section 3), but it silently defeats the "keep the winning state in place" mechanic that makes this pattern useful in the first place, since the caller's own copy of the state would still show no changes even after the callee returns `true`.

## Variants & Related Patterns
- **Print/count all solutions instead of checking feasibility:** remove the early `return true`; at a complete state, either append to an answer list (print-all) or increment a counter (count-all), and — critically — restore the unconditional `undo()` after every recursive call, since now every branch must be explored regardless of what was found earlier. This is precisely the M-Coloring → "count all valid colorings" variant and the Sudoku → "count all valid completions" variant already noted in `Backtracking.md`.
- **Word Break I vs Word Break II** is the cleanest side-by-side contrast available in these notes: Word Break I (this pattern, boolean, memoizable on `idx` alone) versus Word Break II (print-all, cannot be memoized the same way, since the answer at a given `idx` is a set of distinct sentence continuations rather than a single boolean) — see `Backtracking.md` sections 5 and 8.
- **Memoization compatibility:** this pattern's per-state answer is a single boolean, which makes it a natural fit for memoization on the state alone (`dp[idx]` in Word Break I). Print-all patterns generally cannot be memoized this way, because the *answer itself* varies by path taken, not just by state reached.
- Contrast with **Additive Sequence / Sum String** (previous section): that pattern's `check()` function is also boolean and also returns `true` on success without needing to "undo" anything, but for a different reason — its transitions are deterministic (one legal next state, not several candidates in a loop), so there is no undo step to worry about omitting in the first place. This pattern's undo/no-undo asymmetry only matters when there is a genuine loop of candidates being tried.

## Reference Problems
- [M-Coloring Problem — GeeksforGeeks](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1) (full solution, worked example, and complexity analysis in `Backtracking.md` section 4)
- [37 - Sudoku Solver — LeetCode](https://leetcode.com/problems/sudoku-solver/) (full solution, worked example, and bitmask refinement in `Backtracking.md` section 7)
- [139 - Word Break — LeetCode](https://leetcode.com/problems/word-break/) (full solution and memoization discussion in `Backtracking.md` section 8)
- [51 - N-Queens — LeetCode](https://leetcode.com/problems/n-queens/) (existence-only variant; the print-all-solutions version of N-Queens uses the unconditional-undo pattern instead)

---

*Notes: The one-line summary of this entire pattern is "undo on failure, never on success." Every bug that shows up in this pattern's implementations traces back to blurring that line — either undoing something that should have stayed committed, or failing to undo something that should have been cleared before the next candidate is tried.*

---

# Algorithmic Pattern: Positional Recursion — Divide the Index, Not the Structure

## Overview
**Name:** Positional Recursion / Index-Mapping Recursion (Kth Symbol in Grammar)

## What it is
Every other pattern in this file is genuine backtracking: a loop of candidate choices, a tentative commitment, a recursive call, and an undo. This pattern has none of that. It is included here specifically as a contrast case — a recursive technique that looks similar to backtracking at a glance (a function calling a smaller version of itself) but works through an entirely different mechanism: instead of exploring a branching search tree, it maps the position being asked about back to the corresponding position in a smaller instance of the same structure, and makes exactly **one** recursive call, chosen deterministically, with no other candidate ever considered and nothing ever undone.

The structures this applies to are ones built by a fixed, known expansion or substitution rule applied recursively — a string built by repeatedly transforming every symbol (Kth Symbol in Grammar), a fractal or self-similar structure, or any sequence defined by "level `n` is level `n - 1` transformed in a specific way." The key enabling fact is that the transformation rule is known and invertible: given a position in level `n`, you can always compute exactly which position in level `n - 1` it came from, without needing to know anything else about level `n - 1`.

## When to use
- The structure at "level `n`" is explicitly built from the structure at "level `n - 1`" by some fixed rule (each symbol becomes two symbols, each shape becomes four smaller copies of itself, etc.).
- You need the value at one specific position, and the full structure at level `n` is too large to ever construct directly (`Kth Symbol in Grammar` needs a specific position in a string of length up to `2^29` — far too large to build).
- The position-mapping is computable in closed form: given position `k` at level `n`, you can state exactly which position at level `n - 1` produced it, and what (if anything) needs to change about the value on the way.

If instead the problem requires trying several different candidates at each step and reporting failure/success based on how that exploration goes, this is not the right pattern — reach for one of the backtracking patterns elsewhere in this file instead.

## How it works
1. Base case: level `1` (or whatever the smallest instance is) has a known, fixed answer — no computation needed.
2. Given a target position `k` at level `n`, compute the corresponding position at level `n - 1` using the known structure of the expansion rule.
3. Make exactly one recursive call to level `n - 1` at that computed position.
4. Apply whatever transformation the expansion rule implies (a flip, an offset, a sign change — problem-dependent) to the result of that one call, and return it directly.

There is no loop over multiple options, no `visited` tracking, and no backtrack step, because there was never more than one path being followed in the first place.

## Pseudocode
```pseudo
function solve(level, position):
    if level == 1:
        return base_case_value

    parent_position = map_position_to_previous_level(position)
    parent_value = solve(level - 1, parent_position)

    return apply_transformation(parent_value, position)   // e.g. a flip, based on which
                                                             // "child slot" position occupied
```

## C++ Shape (Kth Symbol in Grammar)
```cpp
int kthGrammar(int n, int k) {
    if (n == 1) return 0;

    if (k % 2 == 0) {
        int parent = kthGrammar(n - 1, k / 2);
        return 1 - parent;          // even position = second child = flipped
    } else {
        return kthGrammar(n - 1, (k / 2) + 1);   // odd position = first child = unflipped
    }
}
```

Full worked example, correctness verification, and pitfall discussion are in `Backtracking.md` section 11.

## Complexity
- Time: `O(n)` (or `O(log(structure size))`, depending on how the problem's size parameter relates to `n`) — every call reduces the level by exactly one step and does a fixed amount of work, with no branching factor at all.
- Space: `O(n)` for the recursion stack; `O(1)` beyond that, since the structure itself is never materialized.
- Contrast this directly against the exponential time bounds that appear throughout every backtracking pattern in this file — the absence of branching is precisely what makes this pattern efficient enough to handle structures that are far too large to ever build explicitly.

## Common Pitfalls
- Reaching for a loop-and-explore backtracking template out of habit, when the problem only ever has one valid next step. If the position-to-parent-position mapping is a closed-form calculation rather than "try a few options and see which ones are legal," writing a backtracking-shaped solution (complete with a `visited` structure and an undo step) is solving a harder problem than the one actually being asked, and usually indicates the position-mapping insight has not yet been found.
- Off-by-one errors in the position-mapping formula, especially around integer division truncation. See `Backtracking.md` section 11's Pitfalls for the concrete example of exactly this mistake (`k / 2` versus `(k / 2) + 1`) and why it matters.
- Assuming a problem needs memoization because it "looks recursive." A single query into this kind of positional recursion is already only `O(n)` — memoization adds bookkeeping overhead without benefit unless the same `(level, position)` pair is genuinely queried more than once across the program's lifetime.

## Variants & Related Patterns
- If a problem in this family asks for an aggregate over a *range* of positions rather than one specific position (e.g. "how many `1`s appear in the first `k` positions of row `n`?"), the clean single-recursive-call structure typically breaks down, since the answer no longer maps to a single parent position — a combinatorial argument about the structure's known symmetry (e.g. exactly half `0`s and half `1`s in every row, for this specific grammar) usually replaces the recursion entirely.
- Contrast with **Enumerate the Initial State, Then Recurse** (Additive Sequence): that pattern also has a single deterministic transition per step and returns a boolean without ever needing to undo anything — but the two patterns solve differently shaped problems. Additive Sequence recurses forward through a growing sequence, checking a validity condition at each step; this pattern recurses *backward*, reducing the position within a structure toward a base case, and every call is guaranteed to succeed structurally (there is no failure condition to check at each level — the only question is what value results).

## Reference Problems
- [779 - K-th Symbol in Grammar — LeetCode](https://leetcode.com/problems/k-th-symbol-in-grammar/) (full solution, worked example, and complexity in `Backtracking.md` section 11)

---

*Notes: The test for whether a "recursive-looking" problem actually belongs in this file's backtracking patterns, or in this one instead, is simple: does the recursive call ever need to be undone? If every call is expected to succeed and contribute directly to the final answer with no possibility of failure requiring a retry, it is positional recursion, not backtracking — regardless of how deep the recursion goes.*

---

# Algorithmic Pattern: Backtracking with Structural Dead-End Pruning

## Overview
**Name:** Dead-End Pruning / Corner-Trap Detection (CSES Grid Paths)

## What it is
This pattern is not a different recursion shape from the grid/maze backtracking already covered in `Backtracking.md` sections 2 and 3 — it is the exact same shape (explore four directions, track visited cells, backtrack) with one addition: before committing to step into a candidate cell, check whether doing so would create a **structural trap** — a cell that, given the current shape of the already-visited region, can no longer possibly be part of a complete valid path — and abandon the branch immediately if so, without waiting to discover the same dead end many moves later.

The distinction from ordinary backtracking pruning matters: the *legality* checks used everywhere else in this file (is this cell in bounds, is it already visited, does it violate some rule) reject moves that are directly invalid right now. Structural dead-end pruning is different — it rejects moves that are directly legal right now, but that would create an unrecoverable situation several moves in the future, detected early by reasoning about the local geometry of the grid rather than by actually searching those future moves.

## When to use
- The search space is a full grid or graph traversal that must visit every reachable cell exactly once (a Hamiltonian-path-style constraint), where the raw branching factor makes an unpruned search computationally infeasible.
- The grid has a fixed, known local structure (a 2D grid with four-directional movement is the common case) where you can reason about a cell's neighbors directly, without needing to simulate deeper into the search to know that a branch is doomed.
- Simple bounds/visited checks alone are not enough to make the search tractable within the required time — this pattern is reached for specifically when a search is provably correct but too slow, not as a first-pass approach.

This is a heuristic optimization layered on top of ordinary backtracking, not a replacement recursion template — everything from `Backtracking_Patterns.md`'s existing grid-search guidance (state, choices, transition, undo) still applies underneath it.

## How it works
Before stepping into a candidate cell `(i, j)`, examine its four immediate neighbors and classify each as blocked (out of bounds, or already visited) or open. If a cell has both members of one axis-pair blocked (both left and right, or both up and down) while at least one member of the other axis-pair remains open, stepping into that cell risks creating a corner with only one viable way in or out — a structural bottleneck that a complete path cannot afford unless it enters and exits through that exact single opening. Detecting this condition and abandoning the branch immediately prunes away an entire doomed subtree in one check, rather than discovering the same dead end only after fully exploring into it.

Crucially, this check happens **before** the current cell is marked visited, since it is evaluating the board state as it exists at the moment of deciding whether to step into this cell at all.

## Pseudocode
```pseudo
function search(i, j, remaining_path):
    if out of bounds or already visited:
        return

    if (i, j) is the destination and remaining_path is empty:
        record one valid path
        return

    if remaining_path is empty:
        return                          // ran out of moves before reaching the destination

    // Structural dead-end check — BEFORE marking this cell visited
    if left AND right neighbors are both blocked, AND at least one of up/down is open:
        return                          // this cell would become a horizontal corner-trap
    if up AND down neighbors are both blocked, AND at least one of left/right is open:
        return                          // this cell would become a vertical corner-trap

    mark (i, j) visited
    for each direction allowed by remaining_path's next required move:
        search(next cell, remaining_path minus one move)
    unmark (i, j) visited              // backtrack — identical to every other grid pattern here
```

## C++ Shape (CSES Grid Paths)
```cpp
bool blocked(int i, int j, vector<vector<bool>> &visited, int n) {
    return i < 0 || i >= n || j < 0 || j >= n || visited[i][j];
}

void search(int i, int j, int idx, string &s, vector<vector<bool>> &visited, int n, int &count) {
    if (i < 0 || i >= n || j < 0 || j >= n || visited[i][j]) return;
    if (i == n - 1 && j == 0) {
        if (idx == (int)s.size()) count++;
        return;
    }
    if (idx == (int)s.size()) return;

    // Dead-end pruning, evaluated BEFORE this cell is marked visited
    if (blocked(i, j-1, visited, n) && blocked(i, j+1, visited, n) &&
        !blocked(i-1, j, visited, n) && !blocked(i+1, j, visited, n)) return;
    if (blocked(i-1, j, visited, n) && blocked(i+1, j, visited, n) &&
        !blocked(i, j-1, visited, n) && !blocked(i, j+1, visited, n)) return;

    visited[i][j] = true;
    if (s[idx] == 'L' || s[idx] == '?') search(i, j-1, idx+1, s, visited, n, count);
    if (s[idx] == 'R' || s[idx] == '?') search(i, j+1, idx+1, s, visited, n, count);
    if (s[idx] == 'D' || s[idx] == '?') search(i+1, j, idx+1, s, visited, n, count);
    if (s[idx] == 'U' || s[idx] == '?') search(i-1, j, idx+1, s, visited, n, count);
    visited[i][j] = false;              // backtrack
}
```

Full worked example, and empirical/cross-checked verification against an independent naive DFS on smaller grids, are in `Backtracking.md` section 12.

## Complexity
- The underlying unpruned search is exponential in the number of cells (up to `O(4^(n^2 - 1))` for an `n x n` grid) and computationally infeasible beyond very small grids.
- With this pruning, the same search becomes tractable for grid sizes that would otherwise be completely out of reach — verified empirically on a `7x7` grid completing in well under a second (see `Backtracking.md` section 12).
- There is no clean closed-form complexity bound for how much a structural pruning heuristic like this helps — its effectiveness depends on how often the specific geometric pattern it detects actually arises during the search, which is grid-shape and problem-specific rather than something provable in general.

## Common Pitfalls
- Placing the pruning check *after* marking the cell visited — the check needs to evaluate the board state as it exists right before this cell is claimed, since it's asking "would stepping in here create a trap," not "has a trap already been created."
- Assuming this specific pair of checks (horizontal-pair-blocked, vertical-pair-blocked) is a general, provably complete pruning strategy for every grid shape and every movement pattern. It is a heuristic discovered to be effective for the specific geometry of small square grids under four-directional movement — the correctness of the *final answer* is unaffected on other grid shapes (a structural pruning check never discards a branch that could have produced a valid path — it only discards branches that were already doomed), but the *speed* benefit is not guaranteed to transfer.
- Confusing dead-end pruning with an ordinary bounds/visited legality check. The two serve different purposes and are usually layered together (as in the C++ shape above): legality checks reject moves that are invalid right now; dead-end pruning rejects moves that are legal right now but structurally doomed later. Removing the pruning checks entirely still produces a correct (just far slower) solution — removing the legality checks produces an outright incorrect one.
- Trusting a pruning heuristic without independently verifying it does not accidentally discard valid paths. The safest verification method, used in `Backtracking.md` section 12, is comparing the pruned search's output against an unpruned, provably-correct naive search on small enough inputs where both are fast — matching counts across several small sizes gives strong confidence the pruning is sound before trusting it on the input size that actually needs it.

## Variants & Related Patterns
- Contrast with **Count Paths in a Maze with Traps** (`Backtracking.md` section 3): that problem uses the exact same explore-four-directions-and-backtrack shape, but relies only on ordinary legality checking (bounds, traps, visited) with no structural look-ahead — it is the version of this search *without* dead-end pruning, useful as a baseline for seeing exactly what this pattern adds on top.
- Generalization to other grid-shaped Hamiltonian-path or Hamiltonian-cycle problems: the specific two checks shown here are tuned for four-directional movement on a square grid, but the underlying idea — detect a bottleneck neighbor configuration before stepping into it — generalizes to other adjacency structures if the equivalent "would this create an unrecoverable single point of entry/exit" condition can be characterized for that structure.
- Early-exit variant: if the problem only needs to know whether *any* valid path exists (not a full count), combine this pruning with the **Boolean Feasibility Backtracking** pattern earlier in this file — the pruning check and the early-exit `return true` are fully compatible, since pruning only ever removes branches that could never have succeeded in the first place.

## Reference Problems
- [1625 - Grid Paths — CSES Problem Set](https://cses.fi/problemset/task/1625) (full solution, correctness verification against a naive DFS, and complexity discussion in `Backtracking.md` section 12)

---

*Notes: A pruning heuristic earns its place in a solution only after being checked against a slower, obviously-correct version of the same search — matching results on small inputs is what separates "this makes the search faster" from "this happens to still produce the right answer on the one input I tried."*