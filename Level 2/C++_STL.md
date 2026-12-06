# C++ STL — Competitive Programming Revision Notes

```cpp
#include <bits/stdc++.h>
using namespace std;
```

> **Why STL matters in CP:** STL gives you battle-tested, optimally implemented data structures and algorithms out of the box. Knowing which container to reach for — and what its costs are — is often the difference between AC and TLE.

---

## Table of Contents
1. [Iterators](#iterators)
2. [Vector](#vector)
3. [Stack](#stack)
4. [Queue](#queue)
5. [Deque](#deque)
6. [Priority Queue](#priority-queue)
7. [Set / Multiset](#set--multiset)
8. [Map / Multimap](#map--multimap)
9. [Unordered Set & Map](#unordered-set--map)
10. [Pair & Tuple](#pair--tuple)
11. [STL Algorithms](#stl-algorithms)
12. [Complexity Cheatsheet](#complexity-cheatsheet)

---

## Iterators

An **iterator** is a pointer-like object that lets you traverse elements of any STL container using a uniform interface — without knowing the underlying implementation.

### Types of Iterators

| Type | Direction | Containers |
|---|---|---|
| `begin() / end()` | Forward | All |
| `rbegin() / rend()` | Reverse | Most |
| `cbegin() / cend()` | Const forward (read-only) | All |

### Basic Usage

```cpp
vector<int> v = {10, 20, 30, 40, 50};

// Using iterator explicitly
vector<int>::iterator it;
for (it = v.begin(); it != v.end(); it++) {
    cout << *it << " ";       // dereference with *
}
// Output: 10 20 30 40 50

// auto — cleaner, preferred in modern C++
for (auto it = v.begin(); it != v.end(); it++) {
    cout << *it << " ";
}

// Range-based for loop — cleanest for read/write
for (auto x : v) cout << x << " ";
for (auto& x : v) x *= 2;    // & gives reference → can modify elements
```

### Iterator Arithmetic (only for Random Access Iterators — vector, deque)

```cpp
vector<int> v = {10, 20, 30, 40, 50};
auto it = v.begin();

it++;           // move to next → points to 20
it--;           // move back   → points to 10
it += 3;        // jump 3 forward → points to 40
it -= 1;        // jump 1 back   → points to 30
cout << *(it);  // 30

// Distance between two iterators
auto it1 = v.begin();
auto it2 = v.end();
cout << distance(it1, it2);  // 5

// advance — works for ALL iterator types (not just random access)
auto it3 = v.begin();
advance(it3, 3);              // moves it3 forward 3 steps → points to 40
```

### Reverse Iterators

```cpp
vector<int> v = {1, 2, 3, 4, 5};

for (auto it = v.rbegin(); it != v.rend(); it++) {
    cout << *it << " ";
}
// Output: 5 4 3 2 1
```

### Key Points

> - `end()` points **past the last element** — never dereference it
> - For bidirectional iterators (set, map), you **cannot** do `it += 2` — use `advance(it, 2)` instead
> - `auto` with iterators is your best friend — avoids verbose type declarations

---

## Vector

The go-to dynamic array. Use it as your default container unless you have a specific reason not to.

**Internal:** Contiguous memory. When capacity is exceeded, reallocates to ~2x size.

### Declaration & Initialisation

```cpp
vector<int> v;                        // empty
vector<int> v(5);                     // size 5, all zeros
vector<int> v(5, 10);                 // size 5, all 10s
vector<int> v = {1, 2, 3, 4, 5};     // initializer list
vector<int> v(arr, arr + n);          // from array

// 2D vector
vector<vector<int>> mat(3, vector<int>(4, 0));  // 3x4 matrix of zeros
```

### Common Operations

```cpp
vector<int> v = {10, 20, 30, 40, 50};

// Access
v[2];           // 30 — no bounds check (fast)
v.at(2);        // 30 — with bounds check (throws if out of range)
v.front();      // 10 — first element
v.back();       // 50 — last element

// Size & Capacity
v.size();       // 5 — number of elements
v.empty();      // false
v.capacity();   // >= 5 — allocated memory (may be more than size)
v.reserve(100); // pre-allocate for 100 elements — avoids re-allocations

// Modifying
v.push_back(60);     // add to end → {10,20,30,40,50,60}
v.pop_back();        // remove from end
v.insert(v.begin() + 2, 99);    // insert 99 at index 2
v.erase(v.begin() + 1);         // erase element at index 1
v.erase(v.begin()+1, v.begin()+3);  // erase range [1, 3)
v.clear();           // remove all elements
v.resize(8, 0);      // resize to 8, pad with 0s if growing

// Sorting
sort(v.begin(), v.end());                    // ascending
sort(v.begin(), v.end(), greater<int>());    // descending
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `push_back` | O(1) amortised |
| `pop_back` | O(1) |
| `insert` at middle | O(n) |
| `erase` at middle | O(n) |
| Random access `v[i]` | O(1) |
| `find` (linear search) | O(n) |

---

## Stack

**LIFO** (Last In First Out). Built on top of `deque` by default.

**CP Use Cases:** Bracket matching, next greater element, monotonic stack problems, DFS simulation.

### Declaration & Operations

```cpp
stack<int> st;

// Push & Pop
st.push(10);    // push to top
st.push(20);
st.push(30);    // stack: bottom [10, 20, 30] top

st.top();       // 30 — peek top WITHOUT removing
st.pop();       // removes top — stack is now [10, 20]
st.size();      // 2
st.empty();     // false

// Typical pattern — process until empty
while (!st.empty()) {
    cout << st.top() << " ";
    st.pop();
}
// Output: 20 10
```

### Classic CP Pattern — Balanced Parentheses

```cpp
bool isBalanced(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else {
            if (st.empty()) return false;
            char top = st.top(); st.pop();
            if (c == ')' && top != '(') return false;
            if (c == ']' && top != '[') return false;
            if (c == '}' && top != '{') return false;
        }
    }
    return st.empty();
}
```

### Classic CP Pattern — Next Greater Element

```cpp
// For each element, find the next element greater than it
// Monotonic stack — O(n) solution
vector<int> nextGreater(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n, -1);
    stack<int> st;   // stores indices

    for (int i = 0; i < n; i++) {
        // while stack not empty AND current element > element at stack top
        while (!st.empty() && arr[i] > arr[st.top()]) {
            result[st.top()] = arr[i];
            st.pop();
        }
        st.push(i);
    }
    return result;
}
// arr =    [4, 5, 2, 10, 8]
// result = [5, 10, 10, -1, -1]
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `push` | O(1) |
| `pop` | O(1) |
| `top` | O(1) |

---

## Queue

**FIFO** (First In First Out). Elements enter at back, leave at front.

**CP Use Cases:** BFS, level-order traversal, sliding window (use deque for that).

### Declaration & Operations

```cpp
queue<int> q;

q.push(10);     // enqueue at back
q.push(20);
q.push(30);     // queue: front [10, 20, 30] back

q.front();      // 10 — peek front
q.back();       // 30 — peek back
q.pop();        // dequeue from front — queue is now [20, 30]
q.size();       // 2
q.empty();      // false
```

### Classic CP Pattern — BFS

```cpp
// BFS on a graph
void bfs(int start, vector<vector<int>>& adj, int n) {
    vector<bool> visited(n, false);
    queue<int> q;

    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cout << node << " ";

        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `push` | O(1) |
| `pop` | O(1) |
| `front` / `back` | O(1) |

---

## Deque

**Double-Ended Queue** — supports O(1) push/pop at **both** front and back. Think of it as a vector that can grow in both directions.

**CP Use Cases:** Sliding window maximum/minimum, palindrome checks, implementing both stack and queue behaviour simultaneously.

### Declaration & Operations

```cpp
deque<int> dq;

// Push to both ends
dq.push_back(10);     // [10]
dq.push_back(20);     // [10, 20]
dq.push_front(5);     // [5, 10, 20]
dq.push_front(1);     // [1, 5, 10, 20]

// Access
dq.front();           // 1
dq.back();            // 20
dq[2];                // 10 — random access like vector

// Remove from both ends
dq.pop_front();       // removes 1 → [5, 10, 20]
dq.pop_back();        // removes 20 → [5, 10]

dq.size();            // 2
dq.empty();           // false
```

### Classic CP Pattern — Sliding Window Maximum

```cpp
// Find max in every window of size k — O(n)
// Deque stores INDICES, maintained in decreasing order of values
vector<int> slidingWindowMax(vector<int>& arr, int k) {
    deque<int> dq;    // stores indices
    vector<int> result;

    for (int i = 0; i < arr.size(); i++) {
        // Remove indices outside current window
        while (!dq.empty() && dq.front() < i - k + 1)
            dq.pop_front();

        // Remove indices whose values are smaller than arr[i]
        // (they can never be the max while arr[i] is in the window)
        while (!dq.empty() && arr[dq.back()] < arr[i])
            dq.pop_back();

        dq.push_back(i);

        // Window fully formed — record result
        if (i >= k - 1)
            result.push_back(arr[dq.front()]);  // front is always the max
    }
    return result;
}
// arr = [1, 3, -1, -3, 5, 3, 6, 7], k = 3
// result = [3, 3, 5, 5, 6, 7]
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `push_front` / `push_back` | O(1) |
| `pop_front` / `pop_back` | O(1) |
| Random access `dq[i]` | O(1) |
| `insert` / `erase` at middle | O(n) |

---

## Priority Queue

A **heap-based** container. Always gives you the **highest priority element** in O(1). By default, max element = highest priority (max-heap).

**CP Use Cases:** Dijkstra's algorithm, greedy problems (always pick the best next choice), k-th largest/smallest, merging k sorted lists.

### Default — Max Heap

```cpp
priority_queue<int> pq;   // max-heap by default

pq.push(30);
pq.push(10);
pq.push(50);
pq.push(20);

pq.top();     // 50  — always the maximum
pq.pop();     // removes 50
pq.top();     // 30

pq.size();    // 3
pq.empty();   // false

// Process in descending order
while (!pq.empty()) {
    cout << pq.top() << " ";
    pq.pop();
}
// Output: 30 20 10
```

### Min Heap — 3 Ways

```cpp
// Method 1: greater<int> comparator
priority_queue<int, vector<int>, greater<int>> minPQ;
minPQ.push(30);
minPQ.push(10);
minPQ.push(50);
minPQ.top();    // 10 — always the minimum

// Method 2: Push negated values into max-heap
priority_queue<int> pq;
pq.push(-30); pq.push(-10); pq.push(-50);
int min_val = -pq.top();   // 10 — negate back when reading

// Method 3: Build from vector
vector<int> v = {30, 10, 50, 20};
priority_queue<int, vector<int>, greater<int>> minPQ2(v.begin(), v.end());
```

### Priority Queue with `pair<int, int>`

This is extremely common in CP — especially in Dijkstra's where you store `{distance, node}`.

```cpp
// Max Heap of pairs — compares first element, then second (lexicographic)
priority_queue<pair<int,int>> maxPQ;

maxPQ.push({3, 100});
maxPQ.push({1, 200});
maxPQ.push({5, 50});
maxPQ.push({5, 30});    // same first element — 50 vs 30, picks {5,50} as max

maxPQ.top();            // {5, 50} — largest first, then largest second
auto [dist, node] = maxPQ.top();   // structured binding (C++17)
```

```cpp
// Min Heap of pairs — Dijkstra's standard pattern
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> minPQ;

minPQ.push({7, 3});    // {distance, node}
minPQ.push({2, 1});
minPQ.push({4, 5});
minPQ.push({2, 0});    // same distance — picks {2,0} first (smaller node index)

minPQ.top();           // {2, 0} — smallest distance first

// Dijkstra pattern
while (!minPQ.empty()) {
    auto [d, u] = minPQ.top();
    minPQ.pop();
    // process node u with distance d
}
```

### Custom Comparator for Complex Types

```cpp
// Store {score, name} — max score first, alphabetical name on tie
using T = pair<int, string>;

auto cmp = [](T& a, T& b) {
    if (a.first != b.first) return a.first < b.first;  // max score first
    return a.second > b.second;                          // alphabetical name
};

priority_queue<T, vector<T>, decltype(cmp)> pq(cmp);

pq.push({90, "charlie"});
pq.push({95, "alice"});
pq.push({95, "bob"});

auto [score, name] = pq.top();  // {95, "alice"} — highest score, then alpha
```

### Useful Patterns

```cpp
// K Largest Elements — use min-heap of size k
// When heap size exceeds k, pop the smallest
// Whatever remains in heap = k largest

priority_queue<int, vector<int>, greater<int>> minPQ;  // min-heap
vector<int> arr = {3, 1, 4, 1, 5, 9, 2, 6, 5, 3};
int k = 3;

for (int x : arr) {
    minPQ.push(x);
    if (minPQ.size() > k)
        minPQ.pop();    // remove smallest — keep only k largest
}

// minPQ now contains the 3 largest: {5, 6, 9}
while (!minPQ.empty()) {
    cout << minPQ.top() << " ";
    minPQ.pop();
}
// Output: 5 6 9
```

```cpp
// Merge K Sorted Arrays
// Push {value, array_index, element_index} into min-heap
vector<vector<int>> arrays = {{1,4,7}, {2,5,8}, {3,6,9}};
using T3 = tuple<int,int,int>;  // {value, arr_idx, elem_idx}

priority_queue<T3, vector<T3>, greater<T3>> minPQ;
for (int i = 0; i < arrays.size(); i++)
    minPQ.push({arrays[i][0], i, 0});

vector<int> merged;
while (!minPQ.empty()) {
    auto [val, ai, ei] = minPQ.top();
    minPQ.pop();
    merged.push_back(val);
    if (ei + 1 < arrays[ai].size())
        minPQ.push({arrays[ai][ei+1], ai, ei+1});
}
// merged = {1, 2, 3, 4, 5, 6, 7, 8, 9}
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `push` | O(log n) |
| `pop` | O(log n) |
| `top` | O(1) |
| Build from n elements | O(n) |

---

## Set / Multiset

A **sorted, balanced BST** (Red-Black Tree internally). All elements are kept in sorted order automatically. No duplicates in `set`; duplicates allowed in `multiset`.

**CP Use Cases:** Maintaining a sorted dynamic collection, finding floor/ceil of a value, counting distinct elements, ordered frequency tracking.

### Set — No Duplicates

```cpp
set<int> s;

s.insert(30);
s.insert(10);
s.insert(50);
s.insert(20);
s.insert(10);   // duplicate — silently ignored

// Iterating — always in sorted order
for (int x : s) cout << x << " ";
// Output: 10 20 30 50

s.count(10);    // 1 — either 0 or 1 for set
s.count(99);    // 0

s.erase(20);    // remove element 20

// Find — returns iterator to element, or s.end() if not found
auto it = s.find(30);
if (it != s.end()) cout << "found: " << *it;

s.size();       // 3
s.empty();      // false
```

### Floor and Ceil — Most Important Set Operations for CP

```cpp
set<int> s = {10, 20, 30, 40, 50};

// lower_bound(x) → iterator to first element >= x
auto lb = s.lower_bound(25);
cout << *lb;    // 30  (first element >= 25)

// upper_bound(x) → iterator to first element > x
auto ub = s.upper_bound(30);
cout << *ub;    // 40  (first element > 30)

// FLOOR of x (largest element <= x)
auto it = s.upper_bound(x);  // first element > x
if (it != s.begin()) {
    --it;
    cout << "floor: " << *it;  // one step back = largest element <= x
}

// CEIL of x (smallest element >= x)
auto it2 = s.lower_bound(x);  // first element >= x
if (it2 != s.end())
    cout << "ceil: " << *it2;
```

### Multiset — Allows Duplicates

```cpp
multiset<int> ms;
ms.insert(10);
ms.insert(10);
ms.insert(20);
ms.insert(10);

for (int x : ms) cout << x << " ";
// Output: 10 10 10 20

ms.count(10);   // 3

// IMPORTANT: erase(val) removes ALL copies of val in multiset
ms.erase(10);           // removes all 10s → only {20} remains

// To remove just ONE copy, use iterator
auto it = ms.find(10);  // find one occurrence
if (it != ms.end())
    ms.erase(it);       // removes exactly one 10
```

> **Common CP bug:** `ms.erase(val)` wipes ALL occurrences. Always use `ms.erase(ms.find(val))` when you only want to remove one copy.

### Set of Pairs

```cpp
set<pair<int,int>> s;
s.insert({3, 5});
s.insert({1, 8});
s.insert({3, 2});
s.insert({1, 8});   // duplicate pair — ignored

for (auto [a, b] : s) cout << a << " " << b << "\n";
// Output (sorted by first, then second):
// 1 8
// 3 2
// 3 5
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `insert` | O(log n) |
| `erase` | O(log n) |
| `find` | O(log n) |
| `lower_bound` / `upper_bound` | O(log n) |
| Iteration | O(n) |

---

## Map / Multimap

A **sorted key-value store** backed by a balanced BST. Keys are always in sorted order. `map` has unique keys; `multimap` allows duplicate keys.

**CP Use Cases:** Frequency counting with ordering, coordinate compression, memoization, grouping by key.

### Map Basics

```cpp
map<string, int> freq;

// Insert / Update — operator[] creates entry with default value if key absent
freq["apple"]++;    // freq["apple"] = 1
freq["banana"]++;
freq["apple"]++;    // freq["apple"] = 2
freq["cherry"] = 5;

// Access
freq["apple"];      // 2
freq.at("banana");  // 1 — throws if key doesn't exist (safer)

// Check key existence — important! [] creates entry with 0 if missing
if (freq.count("apple"))         cout << "exists";
if (freq.find("mango") != freq.end()) cout << "exists";

freq.erase("banana");

freq.size();    // 2
```

### Iterating a Map

```cpp
map<string, int> m = {{"alice", 90}, {"bob", 85}, {"charlie", 92}};

// Key-value pairs — iterated in sorted key order
for (auto& [key, val] : m) {
    cout << key << " -> " << val << "\n";
}
// alice -> 90
// bob -> 85
// charlie -> 92

// Traditional iterator
for (auto it = m.begin(); it != m.end(); it++) {
    cout << it->first << " -> " << it->second << "\n";
}
```

### Map with Pair/Complex Keys

```cpp
// Coordinate compression example — map 2D coords to IDs
map<pair<int,int>, int> coord_id;
coord_id[{3, 5}] = 0;
coord_id[{1, 2}] = 1;
coord_id[{7, 8}] = 2;

cout << coord_id[{3, 5}];   // 0

// Count frequency of each pair
vector<pair<int,int>> events = {{1,2},{3,4},{1,2},{5,6},{3,4},{1,2}};
map<pair<int,int>, int> cnt;
for (auto& p : events) cnt[p]++;

for (auto& [k, v] : cnt)
    cout << "{" << k.first << "," << k.second << "} -> " << v << "\n";
// {1,2} -> 3
// {3,4} -> 2
// {5,6} -> 1
```

### Ordered Map Operations — Floor/Ceil on Keys

```cpp
map<int, string> m;
m[10] = "ten";
m[20] = "twenty";
m[30] = "thirty";
m[40] = "forty";

// lower_bound(x) → first key >= x
auto lb = m.lower_bound(25);
cout << lb->first << " " << lb->second;   // 30 thirty

// upper_bound(x) → first key > x
auto ub = m.upper_bound(30);
cout << ub->first;   // 40

// Largest key <= x (floor)
auto it = m.upper_bound(x);
if (it != m.begin()) { --it; cout << it->first; }
```

### Multimap

```cpp
multimap<int, string> mm;
mm.insert({1, "one"});
mm.insert({2, "two"});
mm.insert({1, "uno"});   // duplicate key allowed
mm.insert({1, "eins"});

mm.count(1);   // 3

// Get all values for a key using equal_range
auto range = mm.equal_range(1);
for (auto it = range.first; it != range.second; it++)
    cout << it->second << " ";
// Output: one uno eins
```

### Time Complexity

| Operation | Complexity |
|---|---|
| `insert` | O(log n) |
| `erase` | O(log n) |
| `find` / `count` | O(log n) |
| `operator[]` | O(log n) |
| `lower_bound` / `upper_bound` | O(log n) |
| Iteration | O(n) |

---

## Unordered Set & Map

Hash-table based versions of set and map. **No ordering** — but average O(1) operations instead of O(log n).

**When to use:** When you need fast lookups/inserts and don't care about order. Most frequency counting in CP.

```cpp
unordered_set<int> us;
us.insert(30);
us.insert(10);
us.insert(50);
us.count(10);    // 1 — O(1) average
us.erase(10);

unordered_map<string, int> um;
um["hello"] = 5;
um["world"] = 3;
um.count("hello");   // 1 — O(1) average

// Iterating — order NOT guaranteed
for (auto& [k, v] : um) cout << k << " " << v << "\n";
```

### Custom Hash for Pairs (needed when using pair as key)

```cpp
// unordered_map with pair key requires custom hash
struct PairHash {
    size_t operator()(const pair<int,int>& p) const {
        return hash<long long>()(((long long)p.first << 32) | p.second);
    }
};

unordered_map<pair<int,int>, int, PairHash> um;
um[{1, 2}] = 5;
um[{3, 4}] = 10;
```

### Ordered vs Unordered — When to Use Which

| Feature | `set` / `map` | `unordered_set` / `unordered_map` |
|---|---|---|
| Order | Sorted | None |
| Average time | O(log n) | O(1) |
| Worst case | O(log n) | O(n) — hash collisions |
| `lower_bound` / `upper_bound` | Yes | No |
| Safe in CP contests | Yes | Mostly (beware anti-hash tests) |

> **Warning in CP:** Some contest problems have data specifically crafted to cause hash collisions in `unordered_map`, making it O(n) per operation. If you hit TLE with `unordered_map`, switch to `map`. You can also use a custom hash to mitigate this.

---

## Pair & Tuple

### Pair

```cpp
pair<int, int> p = {3, 7};
pair<int, string> q = make_pair(5, "hello");

p.first;    // 3
p.second;   // 7

// Comparison — lexicographic (first element, then second)
pair<int,int> a = {1, 5};
pair<int,int> b = {1, 3};
pair<int,int> c = {2, 1};
// a > b because a.second(5) > b.second(3) when first elements equal
// c > a because c.first(2) > a.first(1)

// Sorting vector of pairs — by default sorts by first, then second
vector<pair<int,int>> vp = {{3,1},{1,4},{1,2},{2,5}};
sort(vp.begin(), vp.end());
// Result: {1,2}, {1,4}, {2,5}, {3,1}

// Sort by second element
sort(vp.begin(), vp.end(), [](auto& a, auto& b){
    return a.second < b.second;
});
```

### Tuple

For when you need more than 2 values together.

```cpp
tuple<int, string, double> t = {1, "hello", 3.14};

// Access with get<index>
get<0>(t);   // 1
get<1>(t);   // "hello"
get<2>(t);   // 3.14

// C++17 structured bindings — much cleaner
auto [id, name, score] = t;
cout << id << " " << name << " " << score;

// make_tuple
auto t2 = make_tuple(42, "world", 9.8);

// Vector of tuples
vector<tuple<int,int,int>> edges;  // {weight, u, v} for Kruskal's
edges.push_back({4, 1, 2});
edges.push_back({1, 0, 1});
edges.push_back({3, 2, 3});

sort(edges.begin(), edges.end());  // sorts by weight (first element)
for (auto& [w, u, v] : edges)
    cout << w << " " << u << " " << v << "\n";
// 1 0 1
// 3 2 3
// 4 1 2
```

---

## STL Algorithms

All in `<algorithm>`. Work on iterators — compatible with all containers.

### Sorting

```cpp
vector<int> v = {5, 3, 8, 1, 9, 2};

sort(v.begin(), v.end());                          // ascending
sort(v.begin(), v.end(), greater<int>());          // descending
sort(v.begin(), v.end(), [](int a, int b){         // custom
    return a % 3 < b % 3;
});

// Partial sort — only sort first k elements
partial_sort(v.begin(), v.begin() + 3, v.end());  // 3 smallest in front
```

### Searching

```cpp
vector<int> v = {1, 2, 3, 4, 5, 6, 7};   // must be sorted for binary search

// binary_search — returns bool only
binary_search(v.begin(), v.end(), 4);     // true

// lower_bound / upper_bound on sorted vector
auto lb = lower_bound(v.begin(), v.end(), 4);   // iterator to first >= 4
auto ub = upper_bound(v.begin(), v.end(), 4);   // iterator to first > 4

int idx = lb - v.begin();   // index of lower_bound result

// Count occurrences of value in sorted vector
int cnt = upper_bound(v.begin(), v.end(), 4)
        - lower_bound(v.begin(), v.end(), 4);   // O(log n)
```

### Min / Max

```cpp
max(3, 7);                   // 7
min(3, 7);                   // 3
max({1, 5, 3, 9, 2});        // 9 — initializer list version

*max_element(v.begin(), v.end());  // max in container
*min_element(v.begin(), v.end());  // min in container

// Index of max element
int idx = max_element(v.begin(), v.end()) - v.begin();
```

### Useful Utilities

```cpp
vector<int> v = {1, 2, 3, 4, 5};

// Accumulate — sum (or custom fold)
#include <numeric>
int sum = accumulate(v.begin(), v.end(), 0);          // 15
int prod = accumulate(v.begin(), v.end(), 1, multiplies<int>());

// Reverse
reverse(v.begin(), v.end());    // {5, 4, 3, 2, 1}

// Fill
fill(v.begin(), v.end(), 0);    // all zeros

// Count
count(v.begin(), v.end(), 3);   // number of 3s

// Count if
count_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; });  // even count

// Find
auto it = find(v.begin(), v.end(), 3);     // iterator to first 3
if (it != v.end()) cout << "found at index " << it - v.begin();

// Next / Prev permutation
vector<int> p = {1, 2, 3};
next_permutation(p.begin(), p.end());   // {1, 3, 2}
prev_permutation(p.begin(), p.end());   // {1, 2, 3}

// Generate all permutations
sort(p.begin(), p.end());   // start from smallest
do {
    for (int x : p) cout << x << " ";
    cout << "\n";
} while (next_permutation(p.begin(), p.end()));

// Unique — removes consecutive duplicates (sort first!)
vector<int> dup = {1, 1, 2, 3, 3, 3, 4};
auto newEnd = unique(dup.begin(), dup.end());
dup.erase(newEnd, dup.end());
// dup = {1, 2, 3, 4}

// GCD / LCM (C++17)
#include <numeric>
__gcd(12, 8);           // 4 — works in all standards
gcd(12, 8);             // 4 — C++17
lcm(4, 6);              // 12 — C++17
```

---

## Complexity Cheatsheet

| Container | Insert | Delete | Search | Access | Notes |
|---|---|---|---|---|---|
| `vector` | O(1)* / O(n) | O(1) back / O(n) | O(n) | O(1) | *amortised at back |
| `stack` | O(1) | O(1) | — | O(1) top only | LIFO |
| `queue` | O(1) | O(1) | — | O(1) front/back | FIFO |
| `deque` | O(1) both ends | O(1) both ends | O(n) | O(1) | flexible ends |
| `priority_queue` | O(log n) | O(log n) | — | O(1) top | heap-based |
| `set` / `multiset` | O(log n) | O(log n) | O(log n) | — | sorted BST |
| `map` / `multimap` | O(log n) | O(log n) | O(log n) | O(log n) | sorted BST |
| `unordered_set` | O(1) avg | O(1) avg | O(1) avg | — | hash table |
| `unordered_map` | O(1) avg | O(1) avg | O(1) avg | O(1) avg | hash table |

### Quick Decision Guide

```
Need sorted elements?          → set / map
Need fastest lookup?           → unordered_set / unordered_map
Need best element always?      → priority_queue
Need LIFO?                     → stack
Need FIFO?                     → queue
Need fast push/pop both ends?  → deque
Need floor / ceil queries?     → set / map (lower_bound / upper_bound)
Need dynamic sorted array?     → set (or sorted vector with binary search)
```

### Container Header Reference

```cpp
#include <vector>
#include <stack>
#include <queue>          // queue AND priority_queue
#include <deque>
#include <set>            // set AND multiset
#include <map>            // map AND multimap
#include <unordered_set>
#include <unordered_map>
#include <algorithm>      // sort, binary_search, lower_bound, etc.
#include <numeric>        // accumulate, gcd, lcm, iota
#include <utility>        // pair, make_pair

// In CP, just use:
#include <bits/stdc++.h>  // includes everything above
```