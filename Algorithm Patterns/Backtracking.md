## Table of Contents

1. [Choosing the Right Backtracking Template](#choosing-the-right-backtracking-template)
2. [Permutation vs Combination](#permutation-vs-combination)
3. [Algorithmic Pattern: Backtracking with a Shared Mutable Buffer](#algorithmic-pattern-backtracking-with-a-shared-mutable-buffer)
4. [Algorithmic Pattern: Backtracking as a Variable-Depth Cartesian Product](#algorithmic-pattern-backtracking-as-a-variable-depth-cartesian-product)
5. [Algorithmic Pattern: Backtracking with Start-Index Pruning to Skip Duplicates](#algorithmic-pattern-backtracking-with-start-index-pruning-to-skip-duplicates)
6. [Algorithmic Pattern: Backtracking by Expanding a Prefix (Palindrome Partitioning)](#algorithmic-pattern-backtracking-by-expanding-a-prefix-palindrome-partitioning)

---

# Choosing the Right Backtracking Template

Before writing any recursive solution, first identify **what one recursive call represents**. Most backtracking problems fall into one of two templates. Mixing them (for example, combining a `for` loop with binary take/skip recursion) is one of the most common causes of incorrect solutions.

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