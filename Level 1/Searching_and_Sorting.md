# Searching and Sorting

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
