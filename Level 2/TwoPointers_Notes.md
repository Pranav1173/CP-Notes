# Two-Pointer Notes

> **Personal Level 2 notes — Two Pointers**
>
> The important idea is not merely "use two indices." Two pointers work when monotonicity, sorted order, or some other structure lets us permanently eliminate part of the search space.

The two-pointer technique is a **pruning strategy**. We maintain two indices and move them in a controlled way so that each movement permanently eliminates part of the search space.

The key question is:

> **What becomes permanently impossible when I move this pointer?**

Typical reasons the technique works:
- the array is sorted,
- values are positive so sums are monotonic,
- the window is contiguous and its validity is monotonic,
- queries are ordered,
- segments/intervals form connected regions.

## Table of Contents

1. [Core Intuition — Why Two Pointers Works](#core-intuition--why-two-pointers-works)
2. [Variant 1: Opposite Direction (Meeting in the Middle)](#variant-1-opposite-direction-meeting-in-the-middle)
3. [Variant 2: Same Direction — Sliding Window](#variant-2-same-direction--sliding-window)
4. [Variant 3: One Fast, One Slow (Linked List Cycle Detection)](#variant-3-one-fast-one-slow-linked-list-cycle-detection)
5. [Variant 4: Three Pointers (2-Sum Extension)](#variant-4-three-pointers-2-sum-extension)
6. [Variant 5: Two Pointers on Two Arrays](#variant-5-two-pointers-on-two-arrays)
7. [Variant 6: Range Decomposition (Two Queries on Thresholds)](#variant-6-range-decomposition-two-queries-on-thresholds)
8. [Variant 7: Segment Identification and Validation](#variant-7-segment-identification-and-validation)
9. [Variant 8: Prefix Sum Traversal (Monotonic Pointer on Cumulative)](#variant-8-prefix-sum-traversal-monotonic-pointer-on-cumulative)
10. [Variant 9: Sliding Window with Constraint Tracking](#variant-9-sliding-window-with-constraint-tracking)
11. [Variant 10: Interval Merging (Greedy Union)](#variant-10-interval-merging-greedy-union)
12. [Problem-Solving Framework](#problem-solving-framework)
13. [Common Pitfalls](#common-pitfalls)

---

## Core Intuition — Why Two Pointers Works

The two-pointer technique is a pruning strategy for problems where:

1. **Monotonicity is present**: Moving one pointer in a direction makes certain other moves suboptimal or impossible.
2. **Sorted or structured input**: The array or structure allows us to reason about relationships between elements without examining all pairs.
3. **Linear search is insufficient**: A brute-force nested loop would be O(n²) when we can afford O(n).

### The Key Insight

When you move a pointer in one direction and the invariant implies something about the result, you can skip entire ranges without explicitly checking them.

Example: In a sorted array `[1, 2, 3, 5, 8]`, if we're looking for pairs that sum to a target and the sum is too small, incrementing the left pointer can only increase the sum. No pair involving the current right pointer and any position *to the left* of the new left pointer will work—we can skip all of them.

---

## Variant 1: Opposite Direction (Meeting in the Middle)

### When to Use

- Array is **sorted** (or can be sorted as a preprocessing step).
- Looking for a **pair, triplet, or tuple** with a specific property (sum, product, condition).
- Elements to the left and right have an **inverse relationship** with the property being checked.

### Pseudocode

```
l = 0, r = n - 1
while l < r:
    compute result using arr[l] and arr[r]
    if result is what we want:
        record and potentially move (or break)
    else if result is too small:
        l++
    else if result is too large:
        r--
```

### Why It Works

After sorting, the array has a consistent direction: left side has smaller values, right side has larger values. If the sum is too small, the left pointer moves right (toward larger numbers). If the sum is too large, the right pointer moves left (toward smaller numbers). Every move eliminates one pointer permanently because the invariant guarantees that any remaining pairing with the eliminated pointer is dominated by the move we just made.

### C++ Snippet — Two Sum II (Sorted Array)

```cpp
vector<int> twoSum(vector<int> &numbers, int target) {
    int l = 0, r = numbers.size() - 1;

    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target) {
            return {l + 1, r + 1};  // 1-indexed
        } else if (sum < target) {
            l++;
        } else {
            r--;
        }
    }
    return {};
}
```

### Complexity

- Time: O(n) for the two-pointer pass (after sorting, if needed, adds O(n log n)).
- Space: O(1) if in-place; O(n) if sorting is required on a copy.

### Variants

- **Three Sum**: Fix one element, then use two pointers on the remaining array. Time becomes O(n²).
- **Container With Most Water**: Similar structure but the computed value is `min(height[l], height[r]) * (r - l)` and the update rule is different (move the pointer with the smaller height).
- **Trappping Rain Water** (advanced): Can also be solved with two pointers tracking the maximum heights seen so far from left and right.

---

## Variant 2: Same Direction — Sliding Window

### When to Use

- Looking for a **contiguous subarray** satisfying a condition (max length, min sum, at most k distinct, etc.).
- The condition is **monotonic**: expanding the window adds elements; shrinking removes them.
- Both pointers move only forward (never backward).

### Pseudocode

```
l = 0, result = 0
for r = 0 to n - 1:
    add arr[r] to window
    while window violates constraint:
        remove arr[l] from window
        l++
    update result based on current window [l, r]
```

### Why It Works

As the right pointer expands the window, we check if the window is still valid. If not, we shrink from the left until it becomes valid again. Crucially, once a position for `l` is found to be invalid (violates the constraint when paired with a certain `r`), we never need to pair that position with a larger `r` because the window only grows larger and will remain invalid.

### C++ Snippet — Longest Substring Without Repeating Characters

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> lastSeen;
    int l = 0, maxLen = 0;

    for (int r = 0; r < s.size(); r++) {
        if (lastSeen.count(s[r]) && lastSeen[s[r]] >= l) {
            l = lastSeen[s[r]] + 1;  // move left past the duplicate
        }
        lastSeen[s[r]] = r;
        maxLen = max(maxLen, r - l + 1);
    }
    return maxLen;
}
```

### C++ Snippet — Minimum Window Substring

```cpp
string minWindow(string s, string t) {
    if (t.empty() || s.empty()) return "";

    unordered_map<char, int> dictT, window;
    for (char c : t) dictT[c]++;

    int l = 0, formed = 0, required = dictT.size();
    int minLen = INT_MAX, minLeft = 0;

    for (int r = 0; r < s.size(); r++) {
        window[s[r]]++;
        if (dictT.count(s[r]) && window[s[r]] == dictT[s[r]]) {
            formed++;
        }

        while (l <= r && formed == required) {
            // update result
            if (r - l + 1 < minLen) {
                minLen = r - l + 1;
                minLeft = l;
            }

            // shrink window
            window[s[l]]--;
            if (dictT.count(s[l]) && window[s[l]] < dictT[s[l]]) {
                formed--;
            }
            l++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minLeft, minLen);
}
```

### Complexity

- Time: O(n), because each element is added to the window once (by `r`) and removed once (by `l`).
- Space: Depends on auxiliary structures (e.g., hash map for character counts), typically O(min(n, alphabet size)).

### Variants

- **Exact subarray sum with negative numbers:** ordinary sliding-window shrinking is not valid; prefix sums/hash maps are a common alternative.
- **At Most K Distinct Characters**: Track distinct count and shrink when it exceeds k.
- **Longest Repeating Character Replacement**: Track character frequency and shrink when `windowSize - maxFreq > k`.

---

## Variant 3: One Fast, One Slow (Linked List Cycle Detection)

### When to Use

- **Linked list problem** where you need to detect a cycle or find a node.
- You cannot use extra space (O(1) constraint) or extra hash structures.
- The structure is a **sequence** (linked list, array treated as a linked list via indices).

### Pseudocode

```
slow = head, fast = head
while fast != null and fast.next != null:
    slow = slow.next         # move 1 step
    fast = fast.next.next    # move 2 steps

    if slow == fast:
        cycle detected
        return true

return false
```

### Why It Works (Floyd's Cycle Detection)

If there is a cycle, the fast pointer will eventually lap the slow pointer (be at the same node). The key insight is that if the slow pointer is at distance `k` from the cycle entrance and the fast pointer is `2k`, the gap closes by 1 at each step, guaranteeing they meet inside the cycle within a finite number of steps.

### C++ Snippet — Linked List Cycle

```cpp
bool hasCycle(ListNode *head) {
    if (!head || !head->next) return false;

    ListNode *slow = head, *fast = head->next;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast) return true;
    }
    return false;
}
```

### C++ Snippet — Find Cycle Start

```cpp
ListNode* detectCycle(ListNode *head) {
    if (!head || !head->next) return nullptr;

    ListNode *slow = head, *fast = head;

    // Phase 1: Detect if cycle exists
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            // Phase 2: Find cycle entrance
            ListNode *ptr1 = head, *ptr2 = slow;
            while (ptr1 != ptr2) {
                ptr1 = ptr1->next;
                ptr2 = ptr2->next;
            }
            return ptr1;
        }
    }
    return nullptr;
}
```

### Complexity

- Time: O(n), where n is the length of the list (or the distance to the cycle if one exists).
- Space: O(1), no extra structures required.

### Why Phase 2 Works

When slow and fast meet inside the cycle, the distance from the head to the cycle entrance equals the distance from the meeting point to the cycle entrance (within the cycle). By moving one pointer from head and one from the meeting point at the same speed, they converge at the entrance.

### Variants

- **Find the Cycle Length**: Record the meeting point, advance one pointer, and count steps until they meet again.
- **Circular Array** (Loop Linked List as Array): Use indices modulo array size instead of node pointers.

---

## Variant 4: Three Pointers (2-Sum Extension)

### When to Use

- Looking for a **triplet (or more)** with a specific property.
- Sorted array is available (or can be sorted).
- The property is **composed**: e.g., "three elements summing to target" = "two elements summing to target - arr[i]".

### Pseudocode

```
sort array
for i = 0 to n - 1:
    fix arr[i] as the first element
    use two-pointer (opposite direction) on the remainder [i+1, n-1]
    to find pairs matching the reduced target
```

### C++ Snippet — Three Sum

```cpp
vector<vector<int>> threeSum(vector<int> &nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;

    for (int i = 0; i < nums.size(); i++) {
        if (nums[i] > 0) break;  // optimization: if current > 0, no negative sum possible

        if (i > 0 && nums[i] == nums[i - 1]) continue;  // skip duplicate

        int l = i + 1, r = nums.size() - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (sum == 0) {
                result.push_back({nums[i], nums[l], nums[r]});

                // skip duplicates
                while (l < r && nums[l] == nums[l + 1]) l++;
                while (l < r && nums[r] == nums[r - 1]) r--;

                l++;
                r--;
            } else if (sum < 0) {
                l++;
            } else {
                r--;
            }
        }
    }
    return result;
}
```

### Complexity

- Time: O(n²) (the outer loop is O(n), and two-pointer for each iteration is O(n)).
- Space: O(1) if sorting in-place; O(n) if a copy is made.

### Variants

- **Four Sum**: Nested loop version—fix two elements, then two-pointer on the remainder.
- **Count Triplets**: Instead of storing triplets, count how many match a condition.
- **Triplet Product**: Same structure, but the condition checks `nums[i] * nums[l] * nums[r] == target`.

---

## Variant 5: Two Pointers on Two Arrays

### When to Use

- **Two sorted arrays** or two sequences that need to be compared or merged.
- Looking for elements with a specific relationship across the two arrays.
- Merge-like operations (e.g., merge two sorted lists into one).

### Pseudocode

```
i = 0, j = 0
while i < n and j < m:
    if arr1[i] < arr2[j]:
        process arr1[i]
        i++
    else:
        process arr2[j]
        j++

// drain remaining elements
while i < n:
    process arr1[i]
    i++
while j < m:
    process arr2[j]
    j++
```

### C++ Snippet — Merge Two Sorted Arrays

```cpp
void merge(vector<int> &nums1, int m, vector<int> &nums2, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;

    // merge from the back to avoid overwriting nums1's elements
    while (i >= 0 && j >= 0) {
        if (nums1[i] > nums2[j]) {
            nums1[k--] = nums1[i--];
        } else {
            nums1[k--] = nums2[j--];
        }
    }

    // only nums2 has remaining elements; copy them
    while (j >= 0) {
        nums1[k--] = nums2[j--];
    }
}
```

### Complexity

- Time: O(n + m), linear in the total size of both arrays.
- Space: O(1) if merging in-place (as shown), or O(n + m) for a separate result array.

### Variants

- **Intersection of Two Sorted Arrays**: Return common elements.
- **Union of Two Sorted Arrays**: Return all unique elements from both.
- **Symmetric Difference**: Return elements that appear in one array but not both.

---

## Variant 6: Range Decomposition (Two Queries on Thresholds)

### When to Use

- Query asks for elements/pairs satisfying a **range condition** like `l ≤ property ≤ r`.
- The property is **monotonic** in one direction: as you move a pointer, the property increases or decreases.
- You can efficiently count pairs satisfying a single threshold (e.g., `property ≤ target`).

### Core Idea

Instead of solving "count pairs where `l ≤ sum ≤ r`" directly, decompose it as:
```
answer = count(sum ≤ r) - count(sum ≤ l - 1)
```

This transforms a range query into two simpler threshold queries, each solvable via two-pointer.

### Pseudocode

```
function count_pairs_le(arr, target):
    sort arr
    l = 0, r = n - 1, result = 0
    while l < r:
        if arr[l] + arr[r] <= target:
            result += (r - l)
            l++
        else:
            r--
    return result

answer = count_pairs_le(arr, r) - count_pairs_le(arr, l - 1)
```

### C++ Snippet

```cpp
ll count_pairs(vector<ll> &arr, ll threshold) {
    int l = 0, r = arr.size() - 1;
    ll cnt = 0;
    while (l < r) {
        if (arr[l] + arr[r] <= threshold) {
            cnt += (r - l);  // all pairs (l, r), (l, r-1), ..., (l, l+1)
            l++;
        } else {
            r--;
        }
    }
    return cnt;
}

ll pairs_in_range(vector<ll> &arr, ll l, ll r) {
    sort(arr.begin(), arr.end());
    return count_pairs(arr, r) - count_pairs(arr, l - 1);
}
```

### Why It Works

The two-pointer mechanism ensures that once a valid pair `(l, r)` is found (sum ≤ threshold), all pairs `(l, r), (l, r-1), ..., (l, l+1)` are valid (because sum only decreases as we move `r` left while `l` is fixed). Incrementing `l` then avoids recounting.

By applying this twice (once for upper bound, once for lower bound) and subtracting, we isolate pairs in the range.

### Complexity

- Time: O(n log n) for sorting, then O(n) per threshold query (two calls total).
- Space: O(n) for the sorted array.

### Related Problems

- Count pairs with sum in range [l, r] (Codeforces 1538/C)
- Count subarrays with sum in range [l, r] (requires modification for subarrays)

---

## Variant 7: Segment Identification and Validation

### When to Use

- Input contains **contiguous segments** (e.g., runs of `1`s in a binary string, consecutive equal elements).
- You need to **identify boundaries** of each segment.
- Each segment has a **property or constraint** to validate independently.

### Core Idea

Use two-pointer to find segment boundaries (where the property changes), then validate or process each segment in isolation.

### Pseudocode

```
l = 0
while l < n:
    r = l
    // find the end of the current segment
    while r + 1 < n and segment_continues(r, r + 1):
        r++

    // process segment [l, r]
    validate_or_count(l, r)

    l = r + 1
```

### C++ Snippet

```cpp
int l = 0;
while (l < n) {
    int r = l;
    // find segment boundary
    while (r + 1 < n && s[r] == '1') {
        r++;
    }

    // validate segment [l, r]
    bool valid = true;
    for (int i = l; i <= r; i++) {
        if (!is_in_valid_range(perm[i], l, r)) {
            valid = false;
            break;
        }
    }

    if (!valid) return "NO";

    l = r + 1;
}
return "YES";
```

### Why It Works

By advancing `r` until the segment property changes, we ensure that `[l, r]` is a maximal segment. This avoids processing the same segment multiple times or missing boundaries.

### Complexity

- Time: O(n), because each position is visited once in the boundary-finding loop and once in the validation loop.
- Space: O(n) for input storage.

### Related Problems

- Permutation validation over binary string segments (Codeforces 920/C)
- Array partitioning and range validation problems

---

## Variant 8: Prefix Sum Traversal (Monotonic Pointer on Cumulative)

### When to Use

- Input is structured as **cumulative values** or **ranges** (e.g., dorm blocks, intervals with sizes).
- Queries are **monotonically ordered** in the property being searched (e.g., room numbers in increasing order).
- You need to map queries to segments or ranges using cumulative sums.

### Core Idea

Maintain a pointer `l` that advances through segments as queries proceed. Avoid resetting the pointer for each query because queries are ordered and the pointer never needs to backtrack.

### Pseudocode

```
cumulative = arr[0]
l = 0

for each query q:
    // advance l until q is within segment l
    while q > cumulative:
        l++
        cumulative += arr[l]

    // process query q for segment l
    result = query_at_segment(q, l)
    output result
```

### C++ Snippet

```cpp
ll cumulative = arr[0];
int l = 0;

for (ll q : queries) {
    // advance until q is covered by cumulative up to arr[l]
    while (q > cumulative) {
        l++;
        cumulative += arr[l];
    }

    // position within segment l
    ll segment_start = cumulative - arr[l];
    ll position_in_segment = q - segment_start;

    cout << l + 1 << " " << position_in_segment << '\n';
}
```

### Why It Works

Because queries are ordered and segments are contiguous, the pointer `l` marches forward through segments exactly once. Each query is processed in O(1) time (amortized), giving O(n + m) total complexity instead of O(n * m) if the pointer reset for each query.

### Complexity

- Time: O(n + m), where n is the number of segments and m is the number of queries. The pointer advances at most n times across all queries.
- Space: O(n + m) for storing segments and queries.

### Related Problems

- Room/position lookup in dorm blocks (Codeforces 978/C)
- Segment prefix sum queries with monotonic input
- Task completion tracking across workers with different capacities

---

## Variant 9: Sliding Window with Constraint Tracking

### When to Use

- Sliding-window problems where validity depends on an internal relationship between positions.
- The constraint is not obvious from adjacent elements alone.
- A small amount of state can summarize the important previous positions.
- Constraints are **pairwise** or **relative** between positions.
- A new element can **invalidate** previous substrings, forcing a window adjustment.

### Core Idea

Instead of a simple "expand/shrink" based on a single property, track critical positions (e.g., the most recent fixed character) and validate against them. When a new position conflicts with a tracked position, adjust the window to exclude the conflict.

### Pseudocode

```
l = 0, lastFixed = -1

for r = 0 to n - 1:
    if arr[r] is "fixed" (not wildcard):
        if lastFixed != -1:
            if conflict(arr[lastFixed], arr[r], r - lastFixed):
                l = lastFixed + 1  // skip the conflicting pair
        lastFixed = r

    // count valid substrings ending at r
    cnt += (r - l + 1)
```

### C++ Snippet

```cpp
int l = 0, lastFixed = -1;
ll cnt = 0;

for (int r = 0; r < n; r++) {
    if (s[r] != '?') {
        if (lastFixed != -1) {
            int dist = r - lastFixed;
            bool conflict = (dist % 2 == 0 && s[lastFixed] != s[r]) ||
                            (dist % 2 != 0 && s[lastFixed] == s[r]);
            if (conflict) {
                l = lastFixed + 1;
            }
        }
        lastFixed = r;
    }
    cnt += (r - l + 1);
}
```

### Why It Works

By tracking only critical positions (non-wildcard characters), we avoid redundant checks. When a new fixed character conflicts with the most recent fixed character, all substrings that would span both are invalid. By setting `l = lastFixed + 1`, we ensure no future substring in the window includes both conflicting characters.

### Complexity

- Time: O(n), single pass through the string.
- Space: O(1) for tracking variables.

### Related Problems

- Unstable String (Codeforces 1535/C)
- Valid parentheses sequences with wildcards
- Character parity constraints over substrings

---

## Variant 10: Interval Merging (Greedy Union)

### When to Use

- You have a **set of intervals** and need to **merge** or **union** them.
- Merging is **greedy**: if two intervals overlap, always merge them.
- The order of processing doesn't affect the final result (order independence).

### Core Idea

Maintain the current **active interval** `[left, right]`. For each incoming interval `[l, r]`:
- If it **overlaps** with the active interval, merge by expanding bounds: `left = min(left, l)`, `right = max(right, r)`.
- If it **doesn't overlap**, skip it (or track separately if multiple disjoint components are needed).

### Pseudocode

```
left = right = starting_position
for each interval [l, r]:
    if overlaps(l, r, left, right):
        left = min(left, l)
        right = max(right, r)
    else:
        // skip or handle separately
return right - left + 1
```

### C++ Snippet

```cpp
int left = x, right = x;  // starting interval

for (auto& interval : intervals) {
    int l = interval.first, r = interval.second;
    
    if (l <= right && r >= left) {  // overlap condition
        left = min(left, l);
        right = max(right, r);
    }
}

cout << right - left + 1 << '\n';
```

### Why It Works

**Overlap Check**: Two intervals `[a, b]` and `[c, d]` overlap if and only if `c ≤ b && d ≥ a`. This captures all cases: complete overlap, partial overlap, and containment.

**Greedy Correctness**: Merging overlapping intervals is always beneficial (or neutral) for expanding the reachable region. There's no advantage to skipping a mergeable interval, so greedy merging is optimal.

**Order Independence**: Since any reachable interval will eventually be merged regardless of order, processing intervals sequentially is sufficient.

### Complexity

- Time: O(m), where m is the number of intervals.
- Space: O(1) for tracking bounds.

### Variants

- **Multiple Components**: If you need to track all connected components, use union-find or sort intervals and merge contiguous ones.
- **Maximize Coverage**: Similar technique but track the total covered length instead of just the bounds.
- **Interval Scheduling**: If merging has a cost, use DP instead of greedy.

### Related Problems

- Interval union and reachability (Codeforces 1366/B)
- Job scheduling with overlapping time windows
- Network connectivity via interval merging

---

## Personal Lessons From This Section

These are the implementation/modeling mistakes worth checking before submitting:

### CF 1538C — Number of Pairs
- Sort before applying the two-pointer proof.
- Pair counts can be `O(n²)`, so use `long long`.
- `while (l < r)` is needed; stopping at `r-l > 1` can skip the final adjacent pair.
- Useful transformation: `L <= sum <= R` → `count(sum <= R) - count(sum <= L-1)`.

### CF 920C — Swap Adjacent Elements
Runs of `1`s form independently sortable/connected regions. The important step is recognizing the segment abstraction.

### CF 1366B — Shuffle
Do not mark every reachable position. The reachable set remains one continuous interval `[left,right]`.

### CF 1535C — Unstable String
Checking only adjacent characters is insufficient. The hidden invariant is the parity relationship between fixed characters.

### General implementation checklist
- Did I sort when the proof requires sorted order?
- Is the answer type large enough?
- Is every variable initialized?
- Is the vector/array large enough?
- Am I mixing `n`, `m`, and a value-domain maximum?
- Are indices consistently 0-based or 1-based?
- Is the loop condition correct at the final pair/window?
- Did I handle the smallest input and maximum answer?

## Problem-Solving Framework

### Step 1: Identify the Variant

Ask yourself:
- Is the input sorted or can it be sorted?
- Am I looking for a pair, triplet, or subarray?
- Should pointers meet, or move in the same direction?
- Can I describe the relationship between left and right in terms of moving them?

### Step 2: Choose the Pointer Movement

- **Opposite direction (sorted array, pairs/tuples)**: Start with `l = 0, r = n-1`.
- **Same direction (sliding window, contiguous subarray)**: `l = 0` stays put until shrinking is needed, `r` expands.
- **Fast and slow (cycle detection, linked lists)**: Start both at head; slow moves 1 step, fast moves 2.
- **Nested + two-pointer (triplets, beyond)**: Outer loop fixes one element, inner two-pointer finds the rest.

### Step 3: Define the Invariant

Write down: "At every step, the window [l, r] satisfies property X." This is what keeps your solution from checking all pairs.

### Step 4: Implement the Transition

For opposite direction: decide when to move left or right based on whether the result is too small or too large.

For sliding window: expand with `r`, then shrink with `l` as long as the constraint is violated.

### Step 5: Handle Edge Cases

- Empty input, single element.
- Duplicates (especially important for opposite-direction variant to avoid repeating answers).
- Off-by-one boundaries (when to stop, `l < r` vs `l <= r`).

---

## Common Pitfalls

### 1. Incorrect Pointer Movement Direction

If you move the wrong pointer, you may skip valid pairs.

Example: In opposite-direction two-pointer, if the sum is too small, move `l` forward (to increase sum). If you move `r` backward instead, you skip potential matches.

### 2. Forgetting Duplicate Handling

In problems like three-sum, after finding a valid triplet, you need to skip over duplicate values to avoid duplicate results.

```cpp
while (l < r && nums[l] == nums[l + 1]) l++;
while (l < r && nums[r] == nums[r - 1]) r--;
```

### 3. Off-by-One in Sliding Window

Confusing the window size. The window is `[l, r]` inclusive, so its size is `r - l + 1`, not `r - l`.

### 4. Not Reconsidering After Sort

If you sort the array for two-pointer, remember:
- Indices change, so if the problem asks for original indices, store pairs before sorting.
- Some problems require the answer in a specific order (e.g., ascending by first element).

### 5. Mixing Two-Pointer with Hash Table When Unnecessary

Two-pointer on a sorted array is O(n) after O(n log n) sort. Using a hash table is also O(n) but with higher constants. Choose based on space constraints and whether the input is already sorted.

### 6. Sliding Window Boundary Errors

In sliding window, be careful about:
- When to update the result (before or after shrinking?).
- Ensuring the window shrinks far enough (use `while`, not `if`).
- Not moving `l` past `r`.

```cpp
while (l <= r && constraint_violated) {
    update_window();
    l++;
}
```

### 7. Floyd's Cycle — Mixing up the Phases

Phase 1 detects the cycle; Phase 2 finds the entrance. Confusing them or skipping Phase 2 leads to incomplete solutions.

---

## Quick Reference: Which Variant When?

| Scenario | Variant | Pointers | Time | Space |
|----------|---------|----------|------|-------|
| Two sum in sorted array | Opposite | l, r | O(n) | O(1) |
| Pairs in range [l, r] | Range decomposition | l, r (× 2 calls) | O(n log n) | O(n) |
| Three sum | Opposite (nested) | i, l, r | O(n²) | O(1) |
| Subarray sum ≤ k | Sliding window | l, r | O(n) | O(1) |
| Longest substring without duplicates | Sliding window | l, r | O(n) | O(min(n, alphabet)) |
| Detect cycle in linked list | Fast/slow | slow, fast | O(n) | O(1) |
| Merge two sorted arrays | Two arrays | i, j | O(n + m) | O(1) or O(n + m) |
| Segment boundary + validation | Segment merging | l, r | O(n) | O(n) |
| Monotonic query on cumulative | Prefix sum traversal | l | O(n + m) | O(n + m) |
| Unstable String | Window + constraints | l, lastFixed | O(n) | O(1) |
| Interval union and reachability | Greedy merging | none | O(m) | O(1) |