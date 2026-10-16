# Searching and Sorting

## Table of Contents

1. [Prefix Sums](#1-prefix-sums)
2. [Frequency Array / Map](#2-frequency-array--map)
3. [Binary Search Algorithm](#3-binary-search-algorithm)
   - [Alternative Way for Binary Search (Predicate-based)](#alternative-way-for-binary-search-predicate-based)
4. [Merge Sort and Quick Sort](#4-merge-sort-and-quick-sort)
   - [Merge Sort](#merge-sort)
   - [Quick Sort](#quick-sort)
   - [Merge Sort vs Quick Sort — Quick Comparison](#merge-sort-vs-quick-sort--quick-comparison)
5. [Interactive Problems](#interactive-problems)
   - [Example: Codeforces Round 700 Div. 2 - C. Searching Local Minimum](#example-codeforces-round-700-div-2---c-searching-local-minimum)

---

## Searching Algorithms Used In:
1. Prefix Sums
2. Frequency Arrays
3. Binary Search

---

## 1) Prefix Sums

Stores the **sum of prefix** of an array at each index.
**Time complexity: O(N)**

Technique notably used in problems: *"Sum of elements of array from [L, R]"* in O(1) time complexity.

### Naive approach - O(n^2):

```cpp
for (int i = 0; i < n; i++) {
    prefix_sum[i] = 0;
    for (int j = 0; j <= i; j++)
        prefix_sum[i] += a[j];
}
```

### Efficient approach - O(n):

```cpp
prefix_sum[0] = a[0];
for (int i = 1; i < n; i++) {
    prefix_sum[i] = prefix_sum[i-1] + a[i];
}
```

To get sum between a range [L, R]:

```cpp
ans = prefix_sum[R] - prefix_sum[L-1];
```

---

## 2) Frequency Array / Map

- Map stores the **count for each value**
- In C++, we have `unordered_map` and `ordered_map` data structures

---

## Sorting

- Used to **arrange elements** of a container
- A **comparator function** takes two values and decides which one should come first based on condition

---

## 3) Binary Search Algorithm

- A searching algorithm for a **sorted** collection of data
- Divides the range to search by **half** every iteration
- **Time complexity: O(log n)**

```cpp
low = 0, high = n-1;
while (low <= high) {
    mid = (low + high) / 2;
    if (arr[mid] == target)
        return mid;
    else if (arr[mid] > target)
        high = mid - 1;
    else
        low = mid + 1;
}
```

### To find last index of target:

```cpp
left = 0, right = n-1;
while (left < right) {
    mid = (left + right + 1) / 2;
    if (a[mid] <= target) left = mid;
    if (a[mid] > target) high = mid - 1;
}
if (a[left] == target) return left;
else return -1;
```

### Points to Note:
1. When stopping (L = R), check if (L+R)/2 should be **floored or ceiled** - can cause **infinite loop**
2. Use `L + (R-L)/2` to avoid errors in some cases where `L+R` can **overflow**

---

### Alternative Way for Binary Search (Predicate-based)

```cpp
int l = min-1, r = max+1;
while (r - l > 1) {
    int m = (l + r) / 2;
    if (predicate(m))
        l = m;
    else r = m;
}
// l is last true
// r is first false
```

> **Predicate of m decides where to go**

**To find last index of target** (multiple occurrences scenario):
- Predicate: `if (a[m] <= target)`
- Answer would be `l` if `a[l] == target`

**For first occurrence:**
- `l` is last false, `r` is first true
- Predicate: `if (a[m] < target)`
- Answer would be `r` / `l+1` if `a[r] == target`

---

## 4) Merge Sort and Quick Sort

Both are **divide and conquer** sorting algorithms — split the problem into smaller pieces, solve each piece, then combine. They differ in *where* the work happens: Merge Sort does the work while **combining** (the merge step); Quick Sort does the work while **dividing** (the partition step).

### Merge Sort

- Splits the array in half recursively until each piece has just one element (a single element is trivially sorted).
- Then **merges** pairs of sorted pieces back together, always picking the smaller front element from the two pieces being merged.
- **Stable** (equal elements keep their original relative order) and has **no worst-case blowup** — always `O(n log n)`, regardless of the input.
- Needs `O(n)` extra space for the temporary arrays used during merging — it is not in-place.

**Visual — splitting down, merging up**, using the example array `[38, 27, 43, 3, 9, 82, 10]`:

```text
                         [38 27 43 3 9 82 10]
                         /                  \
              [38 27 43 3]                [9 82 10]
              /          \                  /      \
        [38 27]        [43 3]           [9 82]    [10]
        /    \          /   \            /   \       |
     [38]   [27]     [43]  [3]        [9]   [82]   [10]

                    ---- now merge back up ----

     [38]+[27] -> [27 38]         [43]+[3] -> [3 43]
     [27 38]+[3 43] -> [3 27 38 43]

     [9]+[82] -> [9 82]           [9 82]+[10] -> [9 10 82]

     [3 27 38 43] + [9 10 82] -> [3 9 10 27 38 43 82]
```

**Code:**

```cpp
// Merge two sorted halves
void merge(int arr[], int left, int mid, int right) {
    int n1 = mid - left + 1;
    int n2 = right - mid;

    int L[n1], R[n2];

    // Copy data to temporary arrays
    for (int i = 0; i < n1; i++)
        L[i] = arr[left + i];

    for (int j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];

    int i = 0, j = 0, k = left;

    // Merge the temporary arrays
    while (i < n1 && j < n2) {
        if (L[i] <= R[j])
            arr[k++] = L[i++];
        else
            arr[k++] = R[j++];
    }

    // Copy remaining elements
    while (i < n1)
        arr[k++] = L[i++];

    while (j < n2)
        arr[k++] = R[j++];
}

// Merge Sort function
void mergeSort(int arr[], int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;

        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);

        merge(arr, left, mid, right);
    }
}
}
```

**Worked example** — actual traced output on `[38, 27, 43, 3, 9, 82, 10]`:

```text
split [0,6] into [0,3] and [4,6]
split [0,3] into [0,1] and [2,3]
split [0,1] into [0,0] and [1,1]
merge -> 27 38
split [2,3] into [2,2] and [3,3]
merge -> 3 43
merge -> 3 27 38 43
split [4,6] into [4,5] and [6,6]
split [4,5] into [4,4] and [5,5]
merge -> 9 82
merge -> 9 10 82
merge -> 3 9 10 27 38 43 82        <- final sorted array
```

**Complexity:** Time `O(n log n)` in every case (best, average, worst — the split pattern never depends on the input's order). Space `O(n)` for the temporary `left`/`right` arrays used during merging.

### Quick Sort

- Picks a **pivot** element, then **partitions** the array so everything smaller than the pivot ends up on its left and everything larger ends up on its right — the pivot itself lands in its final, correct sorted position after this step.
- Recurses on the left and right partitions independently. No separate merge step is needed, since by the time both sides are sorted, the whole array is already sorted around the pivot.
- **In-place** — `O(log n)` extra space for the recursion stack only, no auxiliary arrays.
- **Not stable** (equal elements can be reordered by the swaps during partitioning).
- Average case `O(n log n)`, but **worst case `O(n^2)`** if the pivot choice is consistently bad (e.g. always picking the last element as pivot on an already-sorted array — every partition splits off just one element instead of roughly half).

**Visual — one partition step**, pivot = last element (`10`), on `[38, 27, 43, 3, 9, 82, 10]`:

```text
Before:  38  27  43  3  9  82  10        pivot = 10 (last element)

Scan left to right, swap anything smaller than 10 into the front:
  27 < 10? no       3 < 10? yes -> swap forward     9 < 10? yes -> swap forward

After:    3   9  10  38  27  82  43
              ^^ pivot's final position (index 2) — everything left is < 10, everything right is > 10
```

**Code (Lomuto partition scheme):**

```cpp
int partition(vector<int> &a, int low, int high) {
    int pivot = a[high];      // pivot = last element in this range
    int i = low - 1;          // boundary of "elements smaller than pivot so far"

    for (int j = low; j < high; j++) {
        if (a[j] < pivot) {
            i++;
            swap(a[i], a[j]);
        }
    }
    swap(a[i + 1], a[high]);  // place pivot in its final sorted position
    return i + 1;              // pivot's final index
}

void quickSort(vector<int> &a, int low, int high) {
    if (low < high) {
        int pi = partition(a, low, high);
        quickSort(a, low, pi - 1);       // everything smaller than pivot
        quickSort(a, pi + 1, high);      // everything larger than pivot
    }
}
```

**Worked example** — actual traced output on the same `[38, 27, 43, 3, 9, 82, 10]`:

```text
partition [0,6] pivot=10 -> 3 9 10 38 27 82 43     (pivot 10 lands at index 2)
partition [0,1] pivot=9  -> 3 9                    (pivot 9 lands at index 1)
partition [3,6] pivot=43 -> 38 27 43 82            (pivot 43 lands at index 5)
partition [3,4] pivot=27 -> 27 38                  (pivot 27 lands at index 3)

final sorted array: 3 9 10 27 38 43 82
```

Notice the array ends up sorted through a sequence of in-place partitions alone — there is no separate "combine" step at the end the way merge sort has.

**Complexity:** Average time `O(n log n)`. Worst case `O(n^2)` — happens when the chosen pivot is repeatedly the smallest or largest remaining element, which is exactly what happens picking a fixed pivot (like "always the last element") on data that is already sorted or reverse-sorted. Space `O(log n)` average (recursion depth), degrading to `O(n)` in the worst case.

**Pitfall — the fixed-pivot worst case:** always picking `a[high]` as the pivot is simple to write, but is a real liability on inputs that are already sorted, reverse-sorted, or adversarially constructed against this exact choice. The standard fixes are picking a **random** index as the pivot (swap it to the end first, then partition normally), or **median-of-three** (compare the first, middle, and last elements and use their median as the pivot) — both make the guaranteed-worst-case input much harder to construct against, without changing the algorithm's core logic at all.

### Merge Sort vs Quick Sort — Quick Comparison

| | Merge Sort | Quick Sort |
|---|---|---|
| Time (average) | `O(n log n)` | `O(n log n)` |
| Time (worst case) | `O(n log n)` | `O(n^2)` |
| Space | `O(n)` extra | `O(log n)` extra (in-place) |
| Stable? | Yes | No |
| Where the work happens | Combining (merge step) | Dividing (partition step) |

---

## Interactive Problems

In interactive problems, you get answers for your queries. Output a query and an input will be given as answer.

There will be a limit on the number of queries you can make. Also note the format of queries and use it properly.

> Remove `fastio` and use `endl` when solving interactive problems.

### Example: Codeforces Round 700 Div. 2 - C. Searching Local Minimum

**Problem Summary:** Homer has a hidden permutation a1, a2, ..., an of integers 1 to n. An index k (1 <= k <= n) is a local minimum if a_k < min(a_{k-1}, a_{k+1}), where a_0 = a_{n+1} = +INF. You are only given n and must find any local minimum index after **at most 100 queries**.

For asking a query, you print:

```cpp
cout << "? " << index_value << endl;
cin >> judge_value;  // value at the index in array
```

### Creating a query function (to avoid wasting queries on same index):

```cpp
map<int, int> prev_values;  // stores queried values to avoid repeat queries

int query(int indx) {
    if (prev_values.contains(indx))
        return prev_values[indx];

    if (indx == 0 || indx == n+1) return INF;

    cout << "? " << indx << endl;
    int val; cin >> val;
    return prev_values[indx] = val;
}
```

**Approach:** Find junction where all decreasing values are represented by T (true) and increasing by F (false). A predicate function needs to be designed for this. Answer in this case is **last T in TF slab**, which is l.

### Full Solution:

```cpp
const int INF = LLONG_MAX >> 1;

int n {};
map<int, int> prev_values;

int query(int idx) {
    if (prev_values.contains(idx)) return prev_values[idx];
    if (idx == 0 || idx == n + 1) return INF;

    cout << "? " << idx << endl;
    int val; cin >> val;
    return prev_values[idx] = val;
}

void solve() {
    cin >> n;
    int l = 0, r = n + 1;
    while (r - l > 1) {
        int m = (l + r) / 2;
        (query(m - 1) > query(m)) ? (l = m) : (r = m);
    }
    cout << "! " << l << endl;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    solve();

    return 0;
}
```