# Backtracking Notes

Backtracking builds a solution incrementally, one choice at a time, and abandons a path as soon as it is known to be invalid or once it has been fully explored. Both problems below follow the same skeleton: make a choice, recurse, and let the recursion tree itself enumerate every possibility.

## Table of Contents

1. [Print All Subsequences of an Array](#1-print-all-subsequences-of-an-array)
2. [Count Paths in a Grid from (0, 0) to (n-1, m-1)](#2-count-paths-in-a-grid-from-0-0-to-n-1-m-1)
3. [Count Paths in a Maze with Traps (No Revisiting a Cell)](#3-count-paths-in-a-maze-with-traps-no-revisiting-a-cell)
4. [M-Coloring Problem](#4-m-coloring-problem)
5. [Word Break II — Print All Valid Sentences](#5-word-break-ii--print-all-valid-sentences)
6. [Permutations](#6-permutations)
7. [Sudoku Solver](#7-sudoku-solver)
8. [Word Break I — Can the String Be Segmented? (Memoization)](#8-word-break-i--can-the-string-be-segmented-memoization)
9. [N-Queens](#9-n-queens)
10. [Permutations II — Handling Duplicates](#10-permutations-ii--handling-duplicates)
11. [Kth Symbol in Grammar](#11-kth-symbol-in-grammar)
12. [CSES Grid Paths — Backtracking with Dead-End Pruning](#12-cses-grid-paths--backtracking-with-dead-end-pruning)

---

## 1. Print All Subsequences of an Array

### Overview

A subsequence is any selection of elements from the array that preserves their relative order, including the empty selection. For an array of size `n`, there are exactly `2^n` subsequences, because each element independently has two states: included or excluded.

The recursion explores this by making a binary decision at every index: skip the current element, or take it. Once the index reaches the end of the array, `temp` holds one complete subsequence, which gets recorded.

### Pseudocode

```
function generate(idx, temp):
    if idx == size:
        record temp as one valid subsequence
        return

    generate(idx + 1, temp)          # exclude arr[idx]
    temp.push(arr[idx])
    generate(idx + 1, temp)          # include arr[idx]
    temp.pop()                        # undo the choice (backtrack)
```

### C++ Snippet

```cpp
vector<vector<int>> ans;

void print_sub_seq(vector<int> &arr, int idx, int size, vector<int> &temp) {
    if (idx == size) {
        ans.push_back(temp);
        return;
    }

    print_sub_seq(arr, idx + 1, size, temp);        // don't choose element

    temp.push_back(arr[idx]);
    print_sub_seq(arr, idx + 1, size, temp);         // choose element
    temp.pop_back();                                  // backtrack
}
```

> Note: the original snippet omits `temp.pop_back()` after the include branch. Without it, `temp` keeps growing across sibling calls and every recorded subsequence downstream becomes corrupted with leftover elements from earlier branches. The pop is not optional here — it is what makes this backtracking rather than plain recursion.

### Worked Example

For `arr = [1, 2]`, the call `print_sub_seq(arr, 0, 2, temp)` unfolds as:

```
                          generate(idx=0, temp=[])
                         /                        \
              exclude 1                          include 1
                /                                      \
    generate(idx=1, temp=[])              generate(idx=1, temp=[1])
       /            \                         /              \
 exclude 2      include 2               exclude 2         include 2
    /                \                     /                   \
gen(2, [])      gen(2, [2])         gen(2, [1])          gen(2, [1,2])
   |                 |                   |                     |
 record []      record [2]         record [1]           record [1,2]
```

Final `ans = [[], [2], [1], [1, 2]]` — all `2^2 = 4` subsequences.

### Complexity

- Time: `O(2^n)` calls, one per node in the recursion tree, plus `O(n)` to copy each `temp` into `ans`, giving `O(n * 2^n)` overall.
- Space: `O(n)` for the recursion stack and the `temp` buffer at any point in time; `O(n * 2^n)` if counting the stored output itself.

### Pitfalls

- Forgetting `pop_back()` after the include branch — this is the single most common bug in this pattern and silently corrupts every subsequence recorded after the first leaf.
- Passing `temp` by value instead of by reference would avoid the pop_back bug but makes every call copy the vector, turning an `O(2^n)` traversal into something far more expensive.
- Off-by-one on the base case — using `idx > size` instead of `idx == size` still works but is imprecise and can mask a real bug elsewhere if `idx` ever overshoots.

### Variants

- Print only subsequences of a fixed length `k`: add a check `if (temp.size() == k)` before recursing further, or prune when `temp.size() + (size - idx) < k`.
- Print only subsequences whose sum equals a target: keep a running sum parameter and prune branches where completion is impossible.
- Subsets II (duplicate pruning): sort the array first and skip over duplicate values at the same recursion depth using a for-loop start-index approach instead of the include/exclude approach shown here.

---

## 2. Count Paths in a Grid from (0, 0) to (n-1, m-1)

### Overview

Given an `n x m` grid where `matrix[i][j] == 1` marks a blocked cell and `matrix[i][j] == 0` marks a safe cell, the task is to count the number of paths from the top-left corner to the bottom-right corner, where movement is restricted to only right and down.

This is a pure counting backtrack: no path is stored, only the count of successful completions. The recursion terminates either by going out of bounds, walking into a blocked cell, or reaching the destination.

### Pseudocode

```
function find_path(i, j):
    if i out of bounds or j out of bounds or matrix[i][j] is blocked:
        return

    if (i, j) is the destination:
        path_count += 1
        return

    find_path(i, j + 1)     # move right
    find_path(i + 1, j)     # move down
```

### C++ Snippet

```cpp
int path_count = 0;

void find_path(int i, int j, int n, int m, vector<vector<int>> &matrix) {
    if (i >= n || j >= m || matrix[i][j] == 1) {
        return;
    }
    if (i == n - 1 && j == m - 1) {
        path_count += 1;
        return;
    }

    find_path(i, j + 1, n, m, matrix);   // right: j -> j + 1
    find_path(i + 1, j, n, m, matrix);   // down: i -> i + 1
}
```

### Worked Example

For a `2 x 2` grid with no blocked cells:

```
matrix = [[0, 0],
          [0, 0]]
```

Starting at `find_path(0, 0, 2, 2, matrix)`:

```
                    find_path(0, 0)
                   /               \
            right (0,1)          down (1,0)
               /                       \
        find_path(0,1)            find_path(1,0)
         /          \                /          \
   right(0,2)   down(1,1)      right(1,1)   down(2,0)
   out of        dest!          dest!         out of
   bounds       count=1        count=1        bounds
   return                                     return
```

Final `path_count = 2` — matches the two valid paths: right-then-down, and down-then-right.

Once a blocked cell is introduced, say `matrix[0][1] = 1`, the "right" branch from `(0,0)` returns immediately without incrementing the count, leaving only the down-then-right path.

### Complexity

- Time: `O(2^(n+m))` in the worst case, since every cell (except along the two edges of the grid) branches into two calls, and a path from corner to corner has `(n - 1) + (m - 1)` steps.
- Space: `O(n + m)` for the recursion stack depth, since the longest possible path has that many steps before hitting a base case.
- This grows very quickly for larger grids. For grids beyond roughly `15 x 15`, prefer the equivalent dynamic programming formulation, which solves the same problem in `O(n * m)` by memoizing the count at each cell.

### Pitfalls

- Checking `matrix[i][j] == 1` before checking `i >= n || j >= m` would read out of bounds memory — the bounds check must come first, relying on short-circuit evaluation of `||`.
- This pure recursive version recomputes the same subproblems repeatedly (many different paths pass through the same intermediate cell), which is why it blows up exponentially. This is the textbook motivating example for memoization: caching `path_count` per `(i, j)` converts it into a linear-time DP.
- Silently assuming the grid is always reachable — if `matrix[0][0] == 1` or `matrix[n-1][m-1] == 1`, `path_count` correctly stays `0`, but it is worth being explicit about that edge case when reasoning through the solution.

### Variants

- Count paths with all four directions allowed (up, down, left, right) — requires a visited set to avoid infinite loops, since the grid is no longer a DAG in the recursion sense.
- Return the actual paths instead of just the count — same skeleton as subsequence generation: push the current cell onto a `temp` path vector before recursing, pop it after.
- Minimum-cost path variant — replace the boolean blocked/safe grid with a cost grid and track the running sum, taking the minimum over both branches instead of summing counts.

---

## 3. Count Paths in a Maze with Traps (No Revisiting a Cell)

### Overview

This is a harder variant of problem 2. The grid now has traps (`maze[i][j] == 1`), and movement is allowed in all four directions — not just right and down. Because backward and upward moves are now legal, the same cell could be revisited endlessly without a guard, so a `visited` grid tracks which cells are already part of the current path.

The key design detail in this solution is that `visited` is passed **by value**, not by reference. That single choice changes how the backtracking actually happens, and is worth understanding deliberately rather than by accident.

### Pseudocode

```
function maze_path(i, j, visited):
    if out of bounds or maze[i][j] is a trap or visited[i][j] is true:
        return

    if (i, j) is the destination:
        maze_path_count += 1
        return

    visited[i][j] = true                  # mark current cell for this path only

    maze_path(i, j + 1, visited)          # right  (visited is copied here)
    maze_path(i, j - 1, visited)          # left   (visited is copied here)
    maze_path(i - 1, j, visited)          # up     (visited is copied here)
    maze_path(i + 1, j, visited)          # down   (visited is copied here)
```

### C++ Snippet

```cpp
int maze_path_count;

void maze_path(int i, int j, int n, int m, vector<vector<int>> &maze, vector<vector<int>> visited) {
    if (i < 0 || i >= n || j < 0 || j >= m || maze[i][j] == 1 || visited[i][j] == 1) return;
    if (i == n - 1 && j == m - 1) {
        maze_path_count += 1;
        return;
    }

    visited[i][j] = 1;

    // right -> j + 1
    maze_path(i, j + 1, n, m, maze, visited);
    // left -> j - 1
    maze_path(i, j - 1, n, m, maze, visited);
    // up -> i - 1
    maze_path(i - 1, j, n, m, maze, visited);
    // down -> i + 1
    maze_path(i + 1, j, n, m, maze, visited);
}

void solve() {
    int n{}, m{}; cin >> n >> m;
    vector<vector<int>> maze(n, vector<int>(m, 0));
    vector<vector<int>> visited(n, vector<int>(m, 0));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) cin >> maze[i][j];
    }
    maze_path_count = 0;
    maze_path(0, 0, n, m, maze, visited);
    cout << maze_path_count << "\n";
}
```

Note that `maze` is passed by reference (`&maze`) since it never changes, but `visited` is deliberately passed by value (no `&`). This is correct as written — not a bug — and is the whole point of the design, explained below.

### Why Passing `visited` by Value Works as Implicit Backtracking

In the array/grid problems earlier in this file, backtracking meant explicitly undoing a choice after recursing — `temp.pop_back()` after the include branch. Here, no such undo line exists anywhere in the function, and yet the algorithm is still correct. The reason is that passing `visited` by value gives every recursive call its own independent copy of the grid, frozen at the moment of the call.

Walk through what happens at `(0, 0)` in a maze with no traps:

```
maze_path(0,0)  visited copy: all 0
  visited[0][0] = 1        (in THIS call's copy)

  -> right: maze_path(0,1)  gets a COPY with visited[0][0]=1
              visited[0][1] = 1 (in THAT call's copy only)
              ... explores further using its own copy ...
              (whatever it marks never affects the caller)

  -> left:  maze_path(0,-1) gets a COPY of THIS call's visited
              (only has visited[0][0]=1 — right's marks are invisible here)
              out of bounds, returns immediately

  -> up:    maze_path(-1,0) same story, out of bounds

  -> down:  maze_path(1,0)  gets a COPY with only visited[0][0]=1
              (right's exploration is completely invisible to this branch too)
```

Each of the four directional calls branches off from the *same* snapshot of `visited` that existed right after `visited[i][j] = 1` was set — not from whatever the previous sibling call did to its own copy. This is exactly what explicit backtracking (`mark`, recurse, `unmark`) would achieve manually, except here it happens automatically as a side effect of copying instead of mutating shared state.

### Worked Example

For a `2 x 2` maze with no traps:

```
maze = [[0, 0],
        [0, 0]]
```

Starting at `maze_path(0, 0, 2, 2, maze, visited=[[0,0],[0,0]])`:

```
maze_path(0,0)                         visited local copy marks (0,0)
   |
   |-- right -> maze_path(0,1)         copy has (0,0) marked
   |               |-- right -> (0,2)  out of bounds, return
   |               |-- left  -> (0,0)  blocked: visited[0][0]==1, return
   |               |-- up    -> (-1,1) out of bounds, return
   |               |-- down  -> (1,1)  DESTINATION -> count = 1
   |
   |-- left  -> (0,-1)                 out of bounds, return
   |-- up    -> (-1,0)                 out of bounds, return
   |-- down  -> maze_path(1,0)         copy has only (0,0) marked
                   |-- right -> (1,1)  DESTINATION -> count = 2
                   |-- left  -> (1,-1) out of bounds, return
                   |-- up    -> (0,0)  blocked: visited[0][0]==1, return
                   |-- down  -> (2,0)  out of bounds, return
```

Final `maze_path_count = 2` — the two self-avoiding paths (right-then-down, and down-then-right), matching the trap-free result from problem 2. The difference only shows up once traps or longer detours are introduced, where paths that double back become possible and this version correctly counts them without ever revisiting a cell within a single path.

### Complexity

- Time: exponential, and asymptotically worse than problems 1 and 2. With four directions available and no fixed direction of travel, the number of self-avoiding paths through a grid grows extremely fast with `n * m` — this is a version of the self-avoiding walk counting problem, which has no closed-form polynomial solution. On top of the branching itself, every single call pays an additional `O(n * m)` cost to copy the `visited` grid by value, so the real cost is branching factor times `O(n * m)` per node.
- Space: `O(n * m)` per call for the copied `visited` grid, multiplied by the recursion depth, which is at most `O(n * m)` — so the stack alone can use `O((n * m)^2)` in the worst case.
- Because this cannot be reduced to a DAG (revisiting is structurally possible without the visited check), it does not reduce cleanly to a DP the way problem 2 does. Memoizing on `(i, j)` alone is not valid here, since the count from a given cell depends on which cells were already visited to get there, not just on the cell itself.

### Pitfalls

- Mistaking the missing `visited[i][j] = 0` backtrack line for a bug. It is not — pass-by-value already gives each call its own copy, so there is nothing to unmark. Adding an explicit unmark here would be redundant, not incorrect, since it would apply to a copy that is about to be discarded anyway.
- Silently reusing this exact pattern for a large grid. The by-value copy of `visited` on every single call is expensive for anything beyond a small grid — reference-passing with explicit mark/unmark (see Variants) is the version to use once performance matters.
- Forgetting to check `visited[i][j] == 1` in the same guard clause as the bounds and trap check. If it is checked separately or after marking, the algorithm can revisit or double-count.
- The four recursive calls do not need `visited[i][j] = 0` between each other precisely because they all read the same untouched copy — but if `visited` were mistakenly changed to pass by reference here without adding explicit unmark calls after each of the four directional calls, the algorithm would break: the second call onward would see cells marked by the first call's entire subtree and undercount paths.

### Variants

- Efficient version using explicit backtracking: pass `visited` by reference and manually unmark after all four calls:

  ```cpp
  void maze_path(int i, int j, int n, int m, vector<vector<int>> &maze, vector<vector<int>> &visited) {
      if (i < 0 || i >= n || j < 0 || j >= m || maze[i][j] == 1 || visited[i][j] == 1) return;
      if (i == n - 1 && j == m - 1) {
          maze_path_count += 1;
          return;
      }
      visited[i][j] = 1;
      maze_path(i, j + 1, n, m, maze, visited);
      maze_path(i, j - 1, n, m, maze, visited);
      maze_path(i - 1, j, n, m, maze, visited);
      maze_path(i + 1, j, n, m, maze, visited);
      visited[i][j] = 0;   // explicit backtrack — required now, since visited is shared
  }
  ```

  This drops the per-call `O(n * m)` copy cost entirely, at the price of needing to remember the unmark line.

- Return the actual path instead of just the count — maintain a `path` vector of coordinates, push `(i, j)` before recursing and pop it in the unmark step, same as the reference-passing variant above.
- Shortest path instead of path count — switch to BFS with a visited grid, since backtracking naturally enumerates all paths rather than finding the shortest one efficiently.
- Count paths without a trap grid but with a maximum number of moves allowed — add a `moves_remaining` parameter and decrement it on each call, treating hitting zero as a failed branch.

---

## 4. M-Coloring Problem

### Overview

Given an undirected graph with `v` vertices and a palette of `m` colors, decide whether the graph can be colored such that no two adjacent vertices share the same color. This is graph coloring feasibility, not counting or optimization — the answer is a single boolean.

The approach colors vertices one at a time in a fixed order (`0, 1, 2, ..., v-1`). For the current vertex, every color from `1` to `m` is attempted; a color is valid only if no already-colored neighbor holds that same color. If a full assignment reaches vertex `v` (all vertices colored), the graph is colorable. If no color works for some vertex, the algorithm backtracks and the previous vertex tries its next color.

Because vertices are colored strictly in order, a neighbor with an index greater than the current vertex is still uncolored (represented as `0`) at the time of the safety check — so the check only ever needs to compare against already-decided neighbors, and the remaining ones get their turn later.

### Your Solution (Verified Correct)

```cpp
class Solution {
  public:

    bool isSafe(int node, const vector<int>&colors, const vector<vector<int>> &edges, int color){
        for(const auto &vec: edges){
            if((vec[0] == node && colors[vec[1]] == color) || (vec[1] == node && colors[vec[0]] == color)) return false;
        }
        return true;
    }

    bool colorGraph(int node, int v, vector<vector<int>> &edges, int m, vector<int>&colors){
        if(node == v) return true;
        for(int i = 1; i <= m; i++){
            if(isSafe(node, colors, edges, i)){
                colors[node] = i;
                if(colorGraph(node + 1, v, edges, m, colors)) return true;
                colors[node] = 0;
            }
        }
        return false;
    }

    bool graphColoring(int v, vector<vector<int>> &edges, int m) {
        vector<int> colors(v);
        if(colorGraph(0, v, edges, m, colors)) return true;
        return false;
    }
};
```

This was compiled and tested against three cases: a 4-cycle with 2 colors (bipartite, should succeed), a triangle with 2 colors (should fail — a triangle needs 3 colors), and a triangle with 3 colors (should succeed). All three passed. The logic is correct as written — no bug to fix here, only a performance refinement worth knowing about (see below).

### Pseudocode

```
function isSafe(node, color):
    for each edge (a, b) in edges:
        if a == node and colors[b] == color: return false
        if b == node and colors[a] == color: return false
    return true

function colorGraph(node):
    if node == v:
        return true                       # every vertex successfully colored

    for color in 1..m:
        if isSafe(node, color):
            colors[node] = color
            if colorGraph(node + 1):
                return true
            colors[node] = 0               # backtrack: undo the color, try the next one
    return false
```

### Worked Example — Success Case

Graph: a 4-cycle, vertices `0-1-2-3-0`, with `m = 2` colors.

```
edges = [[0,1], [1,2], [2,3], [3,0]]
colors = [0, 0, 0, 0]
```

```
colorGraph(0)
  try color 1 for vertex 0 -> safe (no neighbor colored yet) -> colors = [1,0,0,0]
    colorGraph(1)
      try color 1 for vertex 1 -> unsafe (edge 0-1: vertex 0 already has color 1)
      try color 2 for vertex 1 -> safe -> colors = [1,2,0,0]
        colorGraph(2)
          try color 1 for vertex 2 -> safe (edge 1-2: vertex 1 has color 2, not 1) -> colors = [1,2,1,0]
            colorGraph(3)
              try color 1 for vertex 3 -> unsafe (edge 2-3: vertex 2 has color 1)
              try color 2 for vertex 3 -> safe (edge 2-3 ok, edge 3-0: vertex 0 has color 1, not 2)
                colors = [1,2,1,2]
                colorGraph(4) -> node == v -> return true
```

Every level succeeds on the first or second color tried, and the recursion bottoms out at `colorGraph(4)` returning `true` immediately since `node == v`. Final coloring `[1, 2, 1, 2]` correctly alternates around the cycle.

### Worked Example — Failure and Backtracking

Graph: a triangle, vertices `0-1-2-0`, with only `m = 2` colors. A triangle needs 3 mutually distinct colors, so this must fail — and the trace shows the backtracking actually happening.

```
edges = [[0,1], [1,2], [2,0]]
```

```
colorGraph(0)
  try color 1 for vertex 0 -> safe -> colors = [1,0,0]
    colorGraph(1)
      try color 1 -> unsafe (edge 0-1, vertex 0 has color 1)
      try color 2 -> safe -> colors = [1,2,0]
        colorGraph(2)
          try color 1 -> unsafe (edge 2-0: vertex 0 has color 1)
          try color 2 -> unsafe (edge 1-2: vertex 1 has color 2)
          no color works -> return false
      colors[1] = 0 (backtrack)         <- undo vertex 1's color
      no more colors for vertex 1 (m=2 exhausted) -> return false
  colors[0] = 0 (backtrack)             <- undo vertex 0's color
  try color 2 for vertex 0 -> safe -> colors = [2,0,0]
    colorGraph(1)
      try color 1 -> safe (edge 0-1: vertex 0 has color 2, not 1) -> colors = [2,1,0]
        colorGraph(2)
          try color 1 -> unsafe (edge 1-2: vertex 1 has color 1, conflict)
          try color 2 -> unsafe (edge 2-0: vertex 0 has color 2, conflict)
          no color works -> return false
      colors[1] = 0, no more colors -> return false
  colors[0] = 0, no more colors (m=2 exhausted) -> return false

Final result: false
```

This trace is the clearest illustration of what `colors[node] = 0` actually buys you: every dead end unwinds cleanly back to the last decision point that still has unexplored colors, and only gives up entirely once every combination has genuinely been ruled out.

### Complexity

- Time: `O(m^v * E)` in the worst case. There are up to `m` choices at each of `v` vertices, giving an `O(m^v)` search tree, and each `isSafe` call scans the full edge list, costing `O(E)`.
- Space: `O(v)` for the recursion stack and the `colors` array.
- The `O(E)` cost per `isSafe` call is avoidable — see Refinement below. It does not change the exponential nature of the problem (which is inherent; graph coloring is NP-complete), but it removes an unnecessary constant-factor multiplier.

### Pitfalls

- `isSafe` scans every edge in the graph regardless of which vertex is being checked, even though only edges touching `node` are ever relevant. On a dense or large graph this means most of the scan work is wasted on edges that could never have caused a conflict.
- It is easy to assume `colors[node] = 0` after a failed recursive call is only needed because of some special case — it is not. It is required after every attempted color, successful or not, precisely because the loop is about to either try the next color or exit; leaving a stale color assigned would make the next `isSafe` check in the same loop (or in the caller after this function returns false) see a phantom color that was never actually finalized.
- The uncolored sentinel value `0` only works safely because colors are numbered from `1` to `m`. If this code were adapted to a context using `0`-indexed colors, `colors[j] == color` could spuriously match an uncolored vertex, and a different sentinel (such as `-1`) would be required.

### Refinement: Adjacency List for Faster Safety Checks

Since `isSafe` is called up to `m` times per vertex and scans all `E` edges every time, precomputing an adjacency list once at the start turns each check into `O(degree(node))` instead of `O(E)`:

```cpp
class Solution {
  public:
    bool isSafe(int node, const vector<int> &colors, const vector<int> &adj, int color){
        for(int neighbor : adj){
            if(colors[neighbor] == color) return false;
        }
        return true;
    }

    bool colorGraph(int node, int v, const vector<vector<int>> &graph, int m, vector<int> &colors){
        if(node == v) return true;
        for(int i = 1; i <= m; i++){
            if(isSafe(node, colors, graph[node], i)){
                colors[node] = i;
                if(colorGraph(node + 1, v, graph, m, colors)) return true;
                colors[node] = 0;
            }
        }
        return false;
    }

    bool graphColoring(int v, vector<vector<int>> &edges, int m) {
        vector<vector<int>> graph(v);
        for(const auto &e : edges){
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }
        vector<int> colors(v);
        return colorGraph(0, v, graph, m, colors);
    }
};
```

This builds an adjacency list once in `O(E)` total, then each `isSafe` call only visits the current vertex's actual neighbors. Total time becomes `O(m^v * max_degree)` instead of `O(m^v * E)` — identical worst-case behavior on a dense graph, but meaningfully faster on sparse ones, which is the common case.

### Variants

- Count the total number of valid colorings instead of just checking feasibility: remove the early `return true` on success, accumulate a counter at `node == v`, and let the loop continue trying all remaining colors instead of stopping at the first success.
- Return one valid coloring (not just true/false): the `colors` array already holds a valid assignment at the moment `node == v` is reached — return a copy of it instead of just `true`.
- Find the chromatic number of a graph: call `graphColoring` repeatedly with `m = 1, 2, 3, ...` and return the first `m` for which it succeeds. This is exponential in the same way but is the standard way to derive the true minimum from this decision-problem primitive.

---

## 5. Word Break II — Print All Valid Sentences

### Overview

Given a string `s` and a dictionary of words, find every way to insert spaces into `s` so that the resulting sequence of substrings are all valid dictionary words. This is the "print all" version of word break, not the yes/no feasibility version — every valid segmentation must be produced, not just one.

The approach tries every possible prefix starting at the current index. If that prefix is a dictionary word, it is provisionally accepted into the sentence being built, and the search continues from right after it. If the recursion reaches the end of the string, the sentence under construction is one complete, valid answer.

### Your Solution (Verified Correct)

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<string> ans;

bool isWord(string &word, set<string> &dict) {
    return dict.count(word);
}

void generateWords(int idx, int sz, string &s, set<string> &dict, string &temp) {

    if (idx == sz) {
        ans.emplace_back(temp);
        return;
    }

    string sp;

    for (int end = idx; end < sz; end++) {

        sp += s[end];

        if (isWord(sp, dict)) {

            int oldSize = temp.size();

            if (!temp.empty())
                temp += " ";

            temp += sp;

            generateWords(end + 1, sz, s, dict, temp);

            temp.erase(oldSize);   // backtrack
        }
    }
}

vector<string> wordBreak(string &s, vector<string> &dictionary) {

    ans.clear();

    set<string> dict(dictionary.begin(), dictionary.end());

    string temp;

    generateWords(0, s.length(), s, dict, temp);

    return ans;
}
```

This was compiled and run against four cases: the classic `"catsanddog"` with a five-word dictionary (two valid sentences), a string with no valid segmentation, a single exact-match word, and a short string with overlapping prefixes producing two different valid splits. All four matched the expected result. The logic is correct — no bug, only a couple of refinement notes below.

### Pseudocode

```
function generate(idx, temp):
    if idx == length of s:
        record temp as one valid sentence
        return

    running_prefix = ""
    for end in idx .. length of s - 1:
        running_prefix += s[end]

        if running_prefix is in dictionary:
            oldLength = length of temp
            if temp is not empty: temp += " "
            temp += running_prefix

            generate(end + 1, temp)

            temp = temp truncated back to oldLength     # backtrack
```

### The Backtrack Line, Explained

`temp.erase(oldSize)` is doing the same job as `temp.pop_back()` in the subsequence problem, but for a string being built up in variable-sized chunks rather than one element at a time. `oldSize` is recorded before appending the separating space and the current word — so erasing back to it removes exactly what this iteration of the loop added, restoring `temp` to precisely the state it was in before this branch was tried, regardless of how long the appended word was.

This matters because a single string buffer (`temp`) is shared and mutated across every branch of the recursion, the same pattern as the `vector<int> &temp` used for subsequences. Any structure reused this way — appended to before recursing, and un-appended after — needs an exact undo, not an approximate one; recording the exact prior length is what makes `erase(oldSize)` exact.

### Worked Example

`s = "catsanddog"`, dictionary = `{cat, cats, and, sand, dog}`.

```
generate(idx=0, temp="")
  end=0: sp="c"     -> not a word
  end=1: sp="ca"    -> not a word
  end=2: sp="cat"   -> IS a word
      temp becomes "cat"
      generate(idx=3, temp="cat")
        end=3: sp="s"      -> not a word
        end=4: sp="sa"     -> not a word
        end=5: sp="san"    -> not a word
        end=6: sp="sand"   -> IS a word
            temp becomes "cat sand"
            generate(idx=7, temp="cat sand")
              end=7: sp="d"     -> not a word
              end=8: sp="do"    -> not a word
              end=9: sp="dog"   -> IS a word
                  temp becomes "cat sand dog"
                  generate(idx=10, temp="cat sand dog")
                    idx == sz(10) -> record "cat sand dog"
                  temp.erase back to "cat sand"     (backtrack from dog)
            temp.erase back to "cat"                (backtrack from sand)
        no further dictionary words exist starting at idx=3 in "sanddog"
        beyond "sand" already tried above -> this call's loop ends, returns
      temp.erase back to ""                          (backtrack from cat)

  (back at generate(idx=0, temp=""), same loop, next iteration)
  end=3: sp="cats"  -> IS a word
      temp becomes "cats"
      generate(idx=4, temp="cats")
        end=4: sp="a"      -> not a word
        end=5: sp="an"     -> not a word
        end=6: sp="and"    -> IS a word
            temp becomes "cats and"
            generate(idx=7, temp="cats and")
              end=7: sp="d", end=8: sp="do", end=9: sp="dog" -> IS a word
                  temp becomes "cats and dog"
                  generate(idx=10, ...) -> idx == sz -> record "cats and dog"
                  backtrack to "cats and"
            backtrack to "cats"
      end=7..9: no further words found from idx=4 onward beyond "and"
  end=4..9: no further top-level words found starting at idx=0 beyond "cat" and "cats"
```

Final `ans = ["cat sand dog", "cats and dog"]` — matching the compiled test output exactly.

### Complexity

- Time: in the worst case, every substring of `s` could be a dictionary word, giving a recursion tree with branching factor up to `n` at every level and depth up to `n`, so `O(2^n)` calls in the worst case (equivalent to placing or not placing a break at each of the `n - 1` gaps between characters), multiplied by `O(n)` per call to build and hash the substring for the dictionary lookup — `O(n * 2^n)` overall.
- Space: `O(n)` for the recursion stack and the shared `temp` buffer at any point in time, plus the space needed to store all generated sentences in `ans`.
- The dictionary lookup itself, `dict.count(word)`, is `O(log n)` per call since `dict` is a `std::set`; switching to `std::unordered_set` makes each lookup `O(1)` average case without changing anything else about the algorithm (see Refinement).

### Pitfalls

- `sp` is built character by character across loop iterations (`sp += s[end]`), which means by the time the loop reaches a given `end`, `sp` already holds `s[idx..end]` — it is easy to misread this as re-slicing the string each time, when it is actually incrementally extending a single buffer across iterations, same spirit as `temp`.
- `temp.erase(oldSize)` must run after every recursive call inside the loop, not just once after the loop — since the loop tries multiple different words starting at the same `idx`, each one needs its own append-recurse-undo cycle. Placing the erase outside the loop would leave `temp` corrupted for the next candidate word.
- Using `std::set` for the dictionary works correctly but is not the fastest choice — see the refinement below for the `unordered_set` swap.
- If two different words in the dictionary happen to be prefixes of each other (e.g., `"a"` and `"an"`), both get correctly considered as separate branches by this loop, since `sp` grows one character at a time and checks the dictionary at every length — no special handling is needed for this case, which is a common concern when writing this kind of solution from scratch.

### Refinement: unordered_set for O(1) Lookups

```cpp
vector<string> wordBreak(string &s, vector<string> &dictionary) {
    ans.clear();
    unordered_set<string> dict(dictionary.begin(), dictionary.end());
    string temp;
    generateWords(0, s.length(), s, dict, temp);
    return ans;
}
```

Change the `set<string> &dict` parameter type to `unordered_set<string> &dict` throughout (`isWord` and `generateWords` signatures) to match. This turns each `isWord` check from `O(log n)` to `O(1)` average case, which matters here since `isWord` is called once per substring attempted, and there are `O(n^2)` substrings total considered across the whole recursion in the worst case.

### Variants

- Word Break I (feasibility only, not all sentences): stop at the first successful full segmentation instead of continuing to explore other branches — return `true` as soon as one is found, add memoization on `idx` to avoid recomputing whether a segmentation exists from a given index, since that reduces to `O(n^2)` instead of exponential.
- Return the count of valid segmentations rather than the sentences themselves: same recursion shape, increment a counter at the base case instead of appending to `ans`, and this version can be memoized directly on `idx` since the count from a given index does not depend on how you got there.
- Limit maximum number of words in a sentence: add a `word_count` parameter, increment it before recursing, and prune if it exceeds a threshold before reaching `idx == sz`.

---

## 6. Permutations

### Overview

Given an array of `n` distinct integers, generate every possible ordering (permutation) of those elements. There are `n!` permutations in total, since the first position has `n` choices, the second has `n - 1` remaining choices, and so on down to `1`.

The approach builds each permutation one position at a time: at every step, try placing any number that has not already been used earlier in the current permutation. Once the permutation under construction reaches length `n`, it is complete and gets recorded.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:

    vector<vector<int>> ans;

    bool istaken(vector<int>&visited, int num){
        return visited[num + 10];
    }

    void generate(vector<int>& nums, vector<int>&visited, vector<int>&temp, int &n){
        if(temp.size() == n){
            ans.emplace_back(temp);
            return;
        }
        for(auto &num : nums){
            if(!istaken(visited, num)){
                visited[num + 10] = 1;
                temp.emplace_back(num);
                generate(nums, visited, temp, n);
                //backtrack
                visited[num + 10] = 0;
                temp.pop_back();
            }
        }
    }

    vector<vector<int>> permute(vector<int>& nums) {
        ans.clear();
        int n = nums.size();
        vector <int> visited(21, 0);
        vector <int> temp;
        generate(nums, visited, temp, n);
        return ans;
    }
};
```

This was compiled and tested against four cases: `[1,2,3]` (expect all 6 permutations), a single-element array, an array using the extreme values of the constraint range (`-10, 0, 10`), and a 4-element array checked for exactly 24 unique results with no duplicates. All four passed. The logic is correct as written.

### Why `num + 10` Works as the Visited Index

LeetCode's constraint for this problem guarantees `-10 <= nums[i] <= 10`. A `visited` array indexed directly by `num` would need negative indices, which is not possible with `vector<int>`. Shifting every lookup by `+10` maps the range `[-10, 10]` onto `[0, 20]`, which is exactly why `visited` is sized `21`. This is a fixed-offset trick that only works because the problem statement guarantees that specific bound — it is not a generally safe pattern outside this constraint.

### Pseudocode

```
function generate(temp):
    if length of temp == n:
        record temp as one valid permutation
        return

    for num in nums:
        if num is not already used:
            mark num as used
            temp.push(num)

            generate(temp)

            mark num as unused          # backtrack
            temp.pop()
```

### Worked Example

`nums = [1, 2, 3]`.

```
generate(temp=[])
  try 1: not used -> mark 1, temp=[1]
    generate(temp=[1])
      try 1: used, skip
      try 2: not used -> mark 2, temp=[1,2]
        generate(temp=[1,2])
          try 1: used, skip
          try 2: used, skip
          try 3: not used -> mark 3, temp=[1,2,3]
            generate(temp=[1,2,3])
              size == n(3) -> record [1,2,3]
            unmark 3, temp=[1,2]           (backtrack)
        unmark 2, temp=[1]                 (backtrack)
      try 3: not used -> mark 3, temp=[1,3]
        generate(temp=[1,3])
          try 2: not used -> mark 2, temp=[1,3,2]
            record [1,3,2]
          unmark 2, temp=[1,3]
        unmark 3, temp=[1]
    unmark 1, temp=[]                       (backtrack to top level)
  try 2: not used -> mark 2, temp=[2]
    ... (by symmetry, produces [2,1,3] and [2,3,1])
  try 3: not used -> mark 3, temp=[3]
    ... (by symmetry, produces [3,1,2] and [3,2,1])
```

Final `ans` contains all 6 permutations: `[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]` — exactly matching the compiled test output.

### Complexity

- Time: `O(n! * n)`. There are `n!` distinct permutations, and each one costs `O(n)` to build (the recursion depth) plus `O(n)` to copy into `ans` via `emplace_back(temp)`.
- Space: `O(n)` for the recursion stack, `temp`, and `visited` at any point in time, not counting the space needed to store all `n!` output permutations.
- The `for(auto &num : nums)` loop at every recursion level scans all `n` elements regardless of how many are already used, so the branching factor does not shrink even though fewer choices remain valid — this is normal and unavoidable for this approach, since the loop still needs to visit each element once to check its `visited` status.

### Pitfalls

- This exact `num + 10` offset trick only works because of this specific problem's constraint range. Reusing this pattern on a different problem with a wider or unknown value range would either overflow the array or silently give wrong results for values outside `[-10, 10]`.
- If `nums` contained duplicate values (which this problem's constraints rule out), this solution would produce duplicate permutations, since `visited` tracks a specific value rather than a specific index — two equal values would be indistinguishable to `istaken`. The fix for a version with duplicates is to track visited by index instead of by value, plus a sort-and-skip step (the same duplicate-skipping idea mentioned as a variant back in the Subsequences section).
- `visited[num + 10] = 0` and `temp.pop_back()` must both run after the recursive call for every iteration of the loop, not just the last one — since the loop tries every unused number at each level, each attempt needs its own full mark-recurse-unmark cycle.

### Variants

- Permutations II (input array has duplicates): track `visited` by index rather than by value, sort `nums` first, and add a skip condition — when `nums[i] == nums[i-1]` and `nums[i-1]` is not currently used within this same recursion branch, skip `nums[i]` to avoid generating the same permutation twice.
- Next permutation (single next lexicographic permutation, no backtracking): this is a different, non-backtracking technique — find the rightmost ascending pair, swap, then reverse the suffix. Worth knowing as the contrast: generating all permutations is exponential, finding just the next one is `O(n)`.
- k-permutations (choose and arrange only `k` of the `n` elements): change the base case from `temp.size() == n` to `temp.size() == k`, and the total possibilities become `n! / (n-k)!` instead of `n!`.

---

## 7. Sudoku Solver

### Overview

Given a partially filled `9x9` Sudoku board, fill in the empty cells (marked `.`) so that every row, every column, and every `3x3` box contains each digit `1-9` exactly once. Unlike the earlier problems in this file, this does not print or count anything — it mutates the board in place until a valid solution is reached.

The approach visits cells in row-major order. A cell that is already filled is skipped over. An empty cell tries digits `1` through `9` in order; a digit is accepted only if placing it violates no row, column, or box constraint. If a placement leads to a complete, valid solve on the rest of the board, it is kept — otherwise it is undone and the next digit is tried.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:

    bool isRowSafe(int row, int col, vector<vector<char>>&board, char digit){
        for(int i = 0; i < 9; i++){
            if(i != col && board[row][i] == digit) return false;
        }
        return true;
    }

    bool isColSafe(int row, int col, vector<vector<char>>&board, char digit){
        for(int i = 0; i < 9; i++){
            if(i != row && board[i][col] == digit) return false;
        }
        return true;
    }

    bool isGridSafe(int row, int col, vector<vector<char>>&board, char digit){
        int startrow = (row / 3) * 3;
        int startcol = (col / 3) * 3;
        for(int i = startrow; i <= (startrow + 2); i++){
            for(int j = startcol; j <= (startcol + 2); j++){
                if((i != row || j != col) && board[i][j] == digit) return false;
            }
        }
        return true;
    }

    bool isSafe(int row, int col, vector<vector<char>>&board, char digit){
        return (isRowSafe(row, col, board, digit) && isColSafe(row, col, board, digit) && isGridSafe(row, col, board, digit));
    }

    bool solve(int row, int col, vector<vector<char>>& board){
        if(row == 9) return true; // solve the puzzle
        int nxtrow {}, nxtcol {};

        // determine next cell
        if((col + 1) > 8){
            nxtrow = row + 1;
            nxtcol = 0;
        }
        else{
            nxtrow = row;
            nxtcol = col + 1;
        }

        // skip the filled cells
        if(board[row][col] != '.')  return solve(nxtrow, nxtcol, board);

        else{
            for(char d = '1'; d <= '9'; d++){
                if(isSafe(row, col, board, d)){
                    board[row][col] = d;
                    if(solve(nxtrow, nxtcol, board)) return true;
                    //backtrack
                    board[row][col] = '.';
                }
            }
            return false;
        }
    }

    void solveSudoku(vector<vector<char>>& board) {
        solve(0, 0, board);
    }
};
```

This was compiled and tested against a standard published Sudoku puzzle. The solved board was then independently validated by checking that every row, column, and `3x3` box contains all nine digits with no repeats, and that no empty cells remained. It passed. The logic is correct as written — no bug, only a performance refinement worth knowing (see below).

### How the Cell Traversal Works

Rather than using two nested loops directly, `solve` computes the next `(row, col)` pair explicitly and passes it into the recursive call: if the current column is the last one (`col + 1 > 8`), move to the start of the next row; otherwise just advance the column. This has the same effect as a nested loop `for row: for col:` but expressed as tail-recursive steps instead — each call is responsible for exactly one cell, and figures out where the next one is before doing anything else.

### Pseudocode

```
function solve(row, col):
    if row == 9:
        return true                          # entire board filled successfully

    compute (nxtrow, nxtcol) as the next cell after (row, col)

    if board[row][col] is already filled:
        return solve(nxtrow, nxtcol)         # nothing to decide here, move on

    for digit in '1'..'9':
        if placing digit at (row, col) violates no row/column/box rule:
            board[row][col] = digit
            if solve(nxtrow, nxtcol):
                return true
            board[row][col] = '.'            # backtrack: this digit didn't lead anywhere

    return false                              # no digit worked — this whole branch fails
```

### Worked Example

Consider a tiny corner of a real board, focusing on cell `(0, 2)`, which is empty (`.`), given this partial state:

```
row 0:  5 3 . | . 7 . | . . .
row 1:  6 . . | 1 9 5 | . . .
row 2:  . 9 8 | . . . | . 6 .
```

```
solve(0, 2, board)
  board[0][2] is '.', so try digits:

  d='1': isRowSafe? row 0 already has 5,3 — no 1 present — safe so far
         isColSafe? column 2 has 8 (from row 2) — no 1 present — safe so far
         isGridSafe? top-left 3x3 box has 5,3,6,9,8 — no 1 present — SAFE

  board[0][2] = '1'
  solve(0, 3, board)    <- recurse into the next cell
    ... eventually either completes the whole board (return true bubbles all the way back)
    ... or hits a dead end deeper in the grid and returns false

  if it returned false:
    board[0][2] = '.'   (backtrack — undo the '1')
    try d='2': repeat the same three safety checks with '2' instead
    ...continue trying '3' through '9' until one works or all fail
```

In the real puzzle this was tested against, `(0, 2)` is correctly solved as `4`, and the safety checks correctly reject `1, 2, 3, 5, 6, 7, 8, 9` at that position for various row/column/box reasons before `4` is found safe.

### Complexity

- Time: in the worst case, up to `9` digits are tried per empty cell, and there can be up to `81` empty cells, giving a loose upper bound of `O(9^81)`. In practice this is nowhere close to being reached, because the row/column/box constraints prune the vast majority of branches almost immediately — well-formed Sudoku puzzles typically solve in a small fraction of a second with this approach.
- Space: `O(1)` additional space beyond the board itself and the recursion stack, which goes at most `81` levels deep (one per cell).
- Each `isSafe` call costs `O(9 + 9 + 9) = O(27)` — scanning the row, column, and box once each. This is small and constant, so it does not change the asymptotic picture, but see the refinement below for how to avoid even this repeated scanning.

### Pitfalls

- `isRowSafe`, `isColSafe`, and `isGridSafe` all include a check to skip comparing the cell against itself (`i != col`, `i != row`, `(i != row || j != col)`). Since `board[row][col]` is always `'.'` at the moment `isSafe` is called (the calling code has already branched into the `else` for empty cells only), this self-check is not strictly necessary here — but it is a defensive habit worth keeping if `isSafe` were ever reused to validate a cell that might already be filled.
- The `if((col + 1) > 8)` check for row rollover is easy to get backwards. It must trigger when `col` is the last valid column index (`8`), rolling over to `(row + 1, 0)` — an off-by-one here would either skip column 8 entirely or attempt to access `board[row][9]`, which is out of bounds.
- Forgetting `board[row][col] = '.'` after a failed recursive call would leave a stale, incorrect digit sitting in the board — every subsequent attempt at that cell in the same loop, and every ancestor call's backtracking, would then be operating on a board that silently claims a cell is filled when it should still be open.

### Refinement: Constant-Time Safety Checks with Bitmasks

Each `isSafe` call currently rescans 27 cells from scratch. A common optimization is to maintain three arrays of bitmasks — one per row, one per column, one per `3x3` box — updated incrementally as digits are placed and removed:

```cpp
class Solution {
public:
    int rowMask[9] = {0}, colMask[9] = {0}, boxMask[9] = {0};

    int boxIndex(int row, int col){
        return (row / 3) * 3 + (col / 3);
    }

    bool solve(int row, int col, vector<vector<char>>& board){
        if(row == 9) return true;
        int nxtrow, nxtcol;
        if((col + 1) > 8){ nxtrow = row + 1; nxtcol = 0; }
        else { nxtrow = row; nxtcol = col + 1; }

        if(board[row][col] != '.') return solve(nxtrow, nxtcol, board);

        int b = boxIndex(row, col);
        for(int d = 0; d < 9; d++){
            int bit = 1 << d;
            if(!(rowMask[row] & bit) && !(colMask[col] & bit) && !(boxMask[b] & bit)){
                board[row][col] = '1' + d;
                rowMask[row] |= bit; colMask[col] |= bit; boxMask[b] |= bit;

                if(solve(nxtrow, nxtcol, board)) return true;

                board[row][col] = '.';
                rowMask[row] ^= bit; colMask[col] ^= bit; boxMask[b] ^= bit;   // backtrack
            }
        }
        return false;
    }

    void solveSudoku(vector<vector<char>>& board) {
        for(int i = 0; i < 9; i++)
            for(int j = 0; j < 9; j++)
                if(board[i][j] != '.'){
                    int d = board[i][j] - '1';
                    int bit = 1 << d;
                    rowMask[i] |= bit; colMask[j] |= bit; boxMask[boxIndex(i,j)] |= bit;
                }
        solve(0, 0, board);
    }
};
```

Each safety check becomes three integer AND operations instead of three 9-cell scans — `O(1)` instead of `O(27)` per attempt. The three masks also need their own backtrack step (`^= bit`, XOR to clear the bit), exactly mirroring `board[row][col] = '.'` — anything that gets updated on placement must be undone on backtrack, whether it is the board itself or auxiliary bookkeeping alongside it.

### Variants

- Count the number of distinct solutions instead of stopping at the first one: remove the early `return true`, increment a counter at `row == 9`, and let the loop continue exploring remaining digits instead of stopping.
- Generate a new valid Sudoku puzzle from scratch: start from an empty board, use this same `solve` to fill it completely (with randomized digit order to get variety), then remove cells one at a time while checking that the puzzle still has a unique solution.
- Sudoku with a variable box size (e.g., `16x16` with `4x4` boxes): generalize `boxIndex`, the digit range, and the board dimensions into parameters instead of hardcoded `9` and `3`.

---

## 8. Word Break I — Can the String Be Segmented? (Memoization)

### Overview

Unlike Word Break II (section 5), which prints every valid sentence, this problem asks only a yes/no question: can the string be segmented into a sequence of dictionary words at all? The recursive state is `breakWord(idx)`, which answers "can the suffix starting at index `idx` be segmented?" Different recursion paths can reach the same `idx` by different routes, but the answer for that suffix never changes once computed — which is exactly what makes this a natural fit for memoization, unlike Word Break II where the recursion also builds a distinct sentence at every path and therefore cannot be cached the same way.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:

    bool isSafe(vector<string>& wordDict, string &p){
        for(auto &str : wordDict){
            if(str == p) return true;
        }
        return false;
    }

    bool breakWord(string &s, vector<string>& wordDict, int idx, int n, vector <int> &dp){
        // base case
        if(idx == n) return true;

        string local;
        if(dp[idx] != -1) return dp[idx];
        for(int i = idx; i < n; i++){
            local += s[i];

            if(isSafe(wordDict, local)){
                bool result = breakWord(s, wordDict, i + 1, n, dp);

                if(result){
                    dp[idx] = 1;
                    return true;
                }
            }

        }
        dp[idx] = 0;
        return dp[idx];
    }

    bool wordBreak(string s, vector<string>& wordDict) {
        int n = s.size();
        vector<int> dp (n, -1);
        return breakWord(s, wordDict, 0, n, dp);
    }
};
```

This was compiled and tested against four cases: `"leetcode"` with dictionary `{leet, code}` (expect true), `"applepenapple"` with `{apple, pen}` (expect true, reusing dictionary words), `"catsandog"` with a five-word dictionary that has no valid segmentation (expect false), and a single exact-match word (expect true). All four matched the expected result. The logic is correct as written.

### Why `dp[idx]`, Not `dp[i]`

Inside the loop, `i` only marks the end of the current candidate word being tested — it moves through many different values within a single call to `breakWord`. The actual question being answered by this whole function call, however, is always "can the suffix starting at `idx` be segmented?" — a single fixed question per call, regardless of how many candidate endings `i` tries along the way. That is why the cache write is `dp[idx] = 1` and not `dp[i] = 1`: the cache is indexed by the state being solved (the starting suffix), not by an intermediate loop variable that has no meaning once the call returns.

### Pseudocode

```
function breakWord(idx):
    if idx == n:
        return true

    if dp[idx] already computed:
        return dp[idx]

    current = ""
    for end in idx .. n - 1:
        current += s[end]

        if current is in dictionary:
            if breakWord(end + 1):
                dp[idx] = true
                return true

    dp[idx] = false
    return false
```

### Worked Example

`s = "catsanddog"`, dictionary = `{cat, cats, and, sand, dog}`.

```
breakWord(0)
  try "cat" (idx 0-2, IS a word)
      breakWord(3)
        try "sand" (idx 3-6, IS a word)
            breakWord(7)
              try "d", "do", "dog" -> "dog" IS a word
                  breakWord(10) -> idx == n -> return true
              dp[7] = 1, return true
        dp[3] = 1, return true
  dp[0] = 1, return true
```

Because this version stops at the first successful segmentation (unlike Word Break II, which explores every branch), the trace above never needs to backtrack into trying `"cats"` at the top level — `"cat"` already led to a complete success, so the function returns immediately.

The memoization pays off on inputs where multiple different starting choices funnel into the same suffix. For instance, if both `"cat"` and `"cats"` were tried at index `0`, and both led into further exploration that eventually reached `breakWord(7)` from two different paths, the first call to `breakWord(7)` computes and caches the answer; the second call reads `dp[7]` directly instead of repeating the same substring scan.

### Complexity

- Without memoization: `O(2^n)` in the worst case, since every gap between characters could independently be a break point or not.
- With memoization: each of the `n` possible `idx` values is computed once, and each computation scans up to `n` candidate substrings, giving `O(n^2)` calls in total. Each candidate substring check costs `O(n)` to build plus the cost of `isSafe`.
- `isSafe` here does a **linear scan through `wordDict`**, costing `O(k)` per call where `k` is the dictionary size — this is the one place this solution differs from the equivalent set-based lookup used in Word Break II, and it is worth fixing (see Refinement below), since it multiplies the overall time by an avoidable factor of `k`.
- Space: `O(n)` for the recursion stack and the `dp` array.

### Pitfalls

- Writing `dp[i] = 1` instead of `dp[idx] = 1` would be a natural mistake to reach for, since `i` is the variable in scope at the point of success — but `i` only marks where the current candidate word ends, not the state that this call is responsible for answering. The cache must be keyed by `idx`, the suffix start that this entire call represents.
- Marking `dp[idx] = 1` before confirming that `breakWord(i + 1, ...)` actually returned `true` would cache a false success. The check-then-cache order here is correct: `result` is computed first, and only written to `dp[idx]` inside the `if(result)` block.
- Forgetting to thread `dp` through every recursive call would silently disable memoization — each call would then get its own implicit fresh state relative to caching, defeating the entire point of the optimization while still producing a correct (just slow) answer.
- Using `vector<string>` for `wordDict` and scanning it linearly in `isSafe`, as this solution does, is correct but avoidably slow — see the refinement below.

### Refinement: unordered_set for O(1) Dictionary Lookups

```cpp
class Solution {
public:

    bool isSafe(unordered_set<string>& wordDict, string &p){
        return wordDict.count(p) > 0;
    }

    bool breakWord(string &s, unordered_set<string>& wordDict, int idx, int n, vector<int> &dp){
        if(idx == n) return true;
        if(dp[idx] != -1) return dp[idx];

        string local;
        for(int i = idx; i < n; i++){
            local += s[i];
            if(isSafe(wordDict, local)){
                if(breakWord(s, wordDict, i + 1, n, dp)){
                    dp[idx] = 1;
                    return true;
                }
            }
        }
        dp[idx] = 0;
        return dp[idx];
    }

    bool wordBreak(string s, vector<string>& wordDict) {
        int n = s.size();
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        vector<int> dp(n, -1);
        return breakWord(s, dict, 0, n, dp);
    }
};
```

Converting `wordDict` into an `unordered_set` once at the start turns every `isSafe` check from `O(k)` into `O(1)` average case, the same refinement applied to Word Break II in section 5. This does not change the `O(n^2)` shape of the memoized recursion, but it removes the dictionary-size factor `k` that would otherwise multiply every one of those `n^2` checks.

### Variants

- Word Break II (print all valid sentences instead of just checking feasibility): see section 5 — the recursion shape is almost identical, but the base case appends to an answer list instead of returning `true`, and the result cannot be memoized the same way, since the answer at a given `idx` is not a single boolean but a set of distinct sentence continuations.
- Count all valid segmentations: same recursion shape as this feasibility version, but instead of returning as soon as one path succeeds, accumulate a count from every successful `end` in the loop and cache the total count per `idx` rather than a boolean.
- Minimum number of words in a valid segmentation: same `dp[idx]` state, but instead of caching a boolean, cache the minimum word count achievable from `idx` onward, taking the minimum over every valid `end` rather than stopping at the first one found.
- Bottom-up (iterative) DP: define `dp[idx]` the same way but fill it from `idx = n` down to `idx = 0` in a loop instead of recursively, avoiding recursion stack depth entirely — useful once `n` is large enough that stack depth becomes a concern.

---

## 9. N-Queens

### Overview

Given an `n x n` chessboard, place exactly `n` queens so that no two queens attack each other. A queen attacks along its row, column, and both diagonals.

The natural recursive state is the current row, not an individual cell. Each recursive call is responsible for placing exactly one queen somewhere in that row, while a `for` loop enumerates every column in the row as a candidate. If `(row, col)` is safe, the queen is placed, the recursion advances to `row + 1`, and the queen is removed afterward so the loop can try the next column.

Because recursion advances strictly from one row to the next, there is never more than one queen in the row currently being decided, and only previously completed rows can contain queens — which is exactly why the safety checks below only ever need to look upward and never downward.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:
    vector<vector<string>> ans;

    bool isColSafe(int row, int col, int n, vector<string>&board){
        for(int i = 0; i < n; i++){
            if(i != row && board[i][col] == 'Q') return false;
        }
        return true;
    }

    bool isDiagonalSafe(int row, int col, int n, vector<string>&board){
        int rowStartL {row - 1}, colStartL {col - 1}, rowStartR {row - 1}, colStartR {col + 1};

        while(rowStartL >= 0 && colStartL >= 0){
            if(board[rowStartL][colStartL] == 'Q') return false;
            rowStartL -= 1; colStartL -= 1;
        }

        while(rowStartR >= 0 && colStartR < n){
            if(board[rowStartR][colStartR] == 'Q') return false;
            rowStartR -= 1; colStartR += 1;
        }

        return true;
    }

    bool isSafe(int row, int col, int n, vector<string>&board){
        return (isColSafe(row, col, n, board) && isDiagonalSafe(row, col, n, board));
    }

    void solve(int row, int n, vector<string>&board){
        if(row == n){
            ans.push_back(board);
            return;
        }

        for(int col = 0; col < n; col++){
            if(isSafe(row, col, n, board)){
                board[row][col] = 'Q';
                solve(row + 1, n, board);
                // backtrack
                board[row][col] = '.';
            }
        }
    }

    vector<vector<string>> solveNQueens(int n) {
        ans.clear();
        vector<string> board(n, string(n, '.'));
        solve(0, n, board);
        return ans;
    }
};
```

This was compiled and tested against `n = 1` through `n = 8`, checking the result count against the well-known published solution counts for N-Queens (`1, 0, 0, 2, 10, 4, 40, 92`), and independently validating every returned board for exactly one queen per row, no shared columns, and no shared diagonals. All eight cases passed. The logic is correct as written — no bug, only a performance refinement worth knowing (see below).

### State, Choices, Transition, and Backtrack

```
STATE       = current row + current board
CHOICES     = every column in the current row
LEGALITY    = no queen in the same column or either upper diagonal
TRANSITION  = solve(row + 1)
UNDO        = board[row][col] = '.'
BASE CASE   = row == n -> all n queens have been placed successfully
```

The important design decision is that one recursive call represents one row, not one individual cell. The loop variable `col` is not part of the recursive state passed down — it only enumerates the choices available from the current row.

### Pseudocode

```
function solve(row):
    if row == n:
        record board
        return

    for col from 0 to n - 1:
        if position (row, col) is safe:
            place queen at (row, col)
            solve(row + 1)
            remove queen from (row, col)     # backtrack
```

### Why No Row Safety Check Is Needed

The recursion itself guarantees the row constraint without any explicit check for it. `solve(row)` places at most one queen in `row`, and immediately after placing it the recursion moves on to `row + 1` — it never attempts a second queen in the same row while the first one is still there.

The invariant this maintains:

```
Before solve(row): rows [0 ... row-1] each contain exactly one placed queen,
                   rows [row ... n-1] contain no queens at all.
```

This invariant is also why only the upper diagonals need checking in `isDiagonalSafe` — no queen can exist below the current row yet, so there is nothing to find by looking downward.

### Worked Example — n = 4

```
solve(row=0)
  try col=0: safe (empty board) -> place queen -> board:
      Q...
      ....
      ....
      ....
    solve(row=1)
      try col=0: unsafe (same column as row 0's queen)
      try col=1: unsafe (upper-left diagonal from row 0's queen)
      try col=2: safe -> place queen -> board:
          Q...
          ..Q.
          ....
          ....
        solve(row=2)
          try col=0: unsafe (same column as row 0)
          try col=1: unsafe (diagonal from row 1's queen)
          try col=2: unsafe (same column as row 1)
          try col=3: unsafe (diagonal from row 1's queen)
          no column works -> return (this call contributes nothing)
        remove queen from (1,2)              <- backtrack
      try col=3: safe -> place queen -> board:
          Q...
          ...Q
          ....
          ....
        solve(row=2)
          try col=0: unsafe (same column as row 0)
          try col=1: safe -> place queen -> board:
              Q...
              ...Q
              .Q..
              ....
            solve(row=3)
              try col=0..3: every column conflicts with an existing queen
              no column works -> return
            remove queen from (2,1)          <- backtrack
          try col=2, col=3: both unsafe
          no further column works -> return
        remove queen from (1,3)              <- backtrack
      no further column works for row 1 under col=0 -> return
  remove queen from (0,0)                     <- backtrack
  try col=1: safe -> place queen, continue the same search from row 1 onward
    ... eventually reaches a complete valid board:
        .Q..
        ...Q
        Q...
        ..Q.
    solve(4) -> row == n -> record this board as one answer
  ... search continues, backtracking further, until every column at row 0 has
      been fully explored
```

The final result for `n = 4` is exactly two boards — the one shown above and its mirror image — matching the compiled test output of `2` solutions.

### Alternative Formulation — Making `col` Part of the Recursive State

The same search can be expressed without a `for` loop, by making `(row, col)` the recursive state instead of just `row`. Each recursive call then represents a single yes/no decision: place a queen at this exact cell, or move on to the next column without placing one.

```cpp
void solve(int row, int col, ...){
    if(row == n){
        // record solution
        return;
    }

    if(col == n) return;       // no column worked in this row

    // Do not place a queen in this column.
    solve(row, col + 1, ...);

    // Place a queen here if legal.
    if(isSafe(row, col, ...)){
        board[row][col] = 'Q';
        solve(row + 1, 0, ...);
        board[row][col] = '.';
    }
}
```

This changes the recursive model into binary decision recursion (skip this column versus place here) — the same pattern used for the Subsequences problem in section 1, just applied to a grid instead of an array. The original for-loop version is the cleaner fit for N-Queens specifically, because the problem naturally asks "from this row, which column should the queen go in?" rather than "should I place a queen in this specific cell?" Both formulations search the same space and produce the same answers; this is a case where the same problem admits more than one valid recursion template, and the choice comes down to which one expresses the actual decision being made most directly.

### Complexity

- Time: commonly bounded by `O(n!)` — each successive row has strictly fewer safe columns available than the one before it, since column and diagonal constraints accumulate with every placed queen, though the actual pruning in practice is much tighter than this loose bound suggests.
- Every attempted placement in this implementation performs an `O(n)` safety scan (across `isColSafe` and `isDiagonalSafe` combined), so a practical description of the total work is `O(n * n!)` for the search plus its validation cost.
- Space: recursion depth is `O(n)`. The board itself takes `O(n^2)` to store, separate from the recursion stack, and separate again from whatever space is needed to store all of the returned solution boards.

### Pitfalls

- The board is a `vector<string>`, not a `vector<vector<char>>` — `board[row]` is one whole string, and `board[row][col]` is a single `char`. Queen and empty-cell markers must therefore be the char literals `'Q'` and `'.'`, not the string literals `"Q"` and `"."`.
- In the upper-right diagonal scan inside `isDiagonalSafe`, `row` decreases while `col` increases at the same time. The loop condition must check both `rowStartR >= 0` and `colStartR < n` together — checking only one of the two (for instance, only `row >= 0`) would let `col` run past the end of the row and read out of bounds.
- Forgetting `board[row][col] = '.'` after the recursive call returns would leave a queen from an already-explored branch sitting on the shared board, silently corrupting every sibling column the loop tries next at this same row.
- Adding an explicit row-safety scan (checking whether the current row already has a queen before placing another) is unnecessary given this one-row-per-call design — understanding *why* it is unnecessary (see the invariant above) is more valuable than simply knowing to omit it, since the same reasoning is what tells you it is safe to check only the upper diagonals and not the lower ones.

### Refinement: O(1) Safety Checks

Instead of rescanning the board on every attempted placement, three lookup structures — one for occupied columns, one for each diagonal direction — can track occupancy directly:

```
column          -> col
main diagonal   -> row - col        (shift by n - 1 if using a plain array instead of a set)
anti-diagonal   -> row + col
```

```cpp
class Solution {
public:
    vector<vector<string>> ans;

    void solve(int row, int n, vector<string> &board,
               vector<bool> &colUsed, vector<bool> &diag1, vector<bool> &diag2){
        if(row == n){
            ans.push_back(board);
            return;
        }
        for(int col = 0; col < n; col++){
            int d1 = row - col + n - 1;
            int d2 = row + col;
            if(!colUsed[col] && !diag1[d1] && !diag2[d2]){
                board[row][col] = 'Q';
                colUsed[col] = diag1[d1] = diag2[d2] = true;

                solve(row + 1, n, board, colUsed, diag1, diag2);

                board[row][col] = '.';
                colUsed[col] = diag1[d1] = diag2[d2] = false;   // backtrack
            }
        }
    }

    vector<vector<string>> solveNQueens(int n) {
        ans.clear();
        vector<string> board(n, string(n, '.'));
        vector<bool> colUsed(n, false), diag1(2*n, false), diag2(2*n, false);
        solve(0, n, board, colUsed, diag1, diag2);
        return ans;
    }
};
```

Every legality check becomes three array lookups instead of two linear scans — `O(1)` instead of `O(n)` per attempt, turning the total search cost from `O(n * n!)` down to `O(n!)`. Each of the three tracking arrays needs its own backtrack step, mirroring `board[row][col] = '.'` exactly — anything that gets marked on placement must be unmarked on backtrack, whether it is the board itself or auxiliary bookkeeping alongside it. This is the same shape of refinement already applied to the Sudoku Solver's bitmask optimization in section 7.

### Variants

- Count the number of solutions instead of returning every board: remove the board-copying `ans.push_back(board)` and increment a counter at `row == n` instead — avoids the `O(n^2)` cost of copying each board into the answer list.
- N-Queens existence check (does at least one valid placement exist?): change `solve` to return `bool`, and use the early-exit pattern — `if (solve(row + 1)) return true;` without undoing on success — covered in full as its own named pattern in `Backtracking_Patterns.md`.
- Total placements under `n` queens on a board larger than `n x n`: generalize the board dimensions and the queen count into separate parameters instead of assuming a square board sized exactly to the queen count.

### Key Lesson

N-Queens is a clear example of choosing the recursive state deliberately rather than by default: one call handles one row, and the loop is what chooses the column. Once that state is settled, the rest follows in a fixed shape — validate a column, place the queen, advance to the next row, undo on the way back out. The alternative `(row, col)` formulation shows that a recursion template is a way of representing a search tree, not a rigid category the problem is forced into — when a problem admits more than one valid formulation, the better choice is whichever one expresses the actual decision being made most directly.
---

## 10. Permutations II — Handling Duplicates

### Overview

This is the duplicate-aware version of Permutations (section 6). Given an array that may contain repeated values, generate every distinct permutation exactly once — a naive adaptation of the plain-permutations approach would generate the same permutation multiple times whenever two or more equal values swap positions with each other, since the algorithm cannot otherwise tell the two equal values apart.

The fix has two parts: sort the array first, and skip an index `i` in the loop whenever it holds the same value as `i - 1` and `i - 1` has not been used yet in the current branch. This ordering rule forces equal values to always be placed in a fixed left-to-right sequence relative to each other within any single permutation being built, which eliminates the duplicate branches at the source rather than filtering them out afterward.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:

    vector <vector<int>> ans;

    bool isTaken(vector<int>&visited, int idx){
        return visited[idx];
    }

    void solve(vector<int>&nums, vector<int> &visited, vector<int>temp, int n){
        if(temp.size() == n){
            ans.emplace_back(temp);
            return;
        }
        for(int i = 0; i < n; i++){
            if(i > 0 && nums[i] == nums[i - 1] && !visited[i - 1]) continue;
            if(!isTaken(visited, i)){
                visited[i] = 1;
                temp.emplace_back(nums[i]);
                solve(nums, visited, temp, n);
                visited[i] = 0;
                temp.pop_back();
            }
        }
    }

    vector<vector<int>> permuteUnique(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int n = nums.size();
        vector<int>visited(n, 0), temp;
        solve(nums, visited, temp, n);
        return ans;
    }
};
```

This was compiled and tested against four cases: `[1,1,2]` (expect 3 unique permutations), `[1,2,3]` (expect all 6), `[2,2,2]` (expect exactly 1, since every arrangement of three identical values is the same permutation), and `[1,1,2,2]` (expect 6, matching `4! / (2! * 2!)`). All four matched, with no duplicates in any result set. The logic is correct as written.

### Why Sorting First Is Required

The duplicate-skip condition only works if equal values are guaranteed to sit next to each other in `nums`. `sort(nums.begin(), nums.end())` at the start of `permuteUnique` is what makes `nums[i] == nums[i - 1]` a meaningful check for "these two are duplicates of each other" — without sorting, two equal values could be far apart in the array, and the adjacent-index comparison the skip condition relies on would miss most duplicate pairs entirely.

### The Duplicate-Skip Condition, Explained

```cpp
if(i > 0 && nums[i] == nums[i - 1] && !visited[i - 1]) continue;
```

Read this as: "if this index holds the same value as the previous index, and that previous occurrence of the value has not been placed yet in this branch, then skip this index — let the earlier occurrence go first."

The `!visited[i - 1]` half of the condition is the part that is easy to misread. It does not mean "the previous value is available to use" — it means "the previous occurrence of this same value is still sitting unused earlier in the array in this branch," which can only happen if the loop is currently in the middle of trying a *different, later* copy of that same value out of order. Skipping in that exact situation is what enforces a strict left-to-right usage order among identical values, so that (for example) with `nums = [1, 1, 2]`, the two `1`s at index `0` and index `1` are always used in that order relative to each other, never index `1` before index `0` — collapsing what would otherwise be two indistinguishable branches into one.

### Worked Example

`nums = [1, 1, 2]` after sorting (already sorted). Label the two equal values as `1a` (index 0) and `1b` (index 1) purely to make the trace easier to follow — the algorithm itself has no way to and does not need to tell them apart.

```
solve(temp=[])
  i=0 (1a): index 0, no i-1 to compare -> proceed
      mark visited[0], temp=[1a]
      solve(temp=[1a])
        i=0: already visited, skip
        i=1 (1b): nums[1]==nums[0] but visited[0] is TRUE -> condition is false, do NOT skip -> proceed
            mark visited[1], temp=[1a,1b]
            solve(temp=[1a,1b])
              i=0,1: visited; i=2: not visited -> proceed
                  mark visited[2], temp=[1a,1b,2]
                  solve(temp=[1a,1b,2]) -> size==3 -> record [1,1,2]
                  unmark visited[2], temp back to [1a,1b]
            unmark visited[1], temp back to [1a]
        i=2: not visited -> proceed
            mark visited[2], temp=[1a,2]
            solve(temp=[1a,2])
              i=0: visited; i=1 (1b): nums[1]==nums[0], visited[0] is TRUE -> do NOT skip -> proceed
                  mark visited[1], temp=[1a,2,1b]
                  solve(...) -> size==3 -> record [1,2,1]
                  unmark, temp back to [1a,2]
            unmark visited[2], temp back to [1a]
      unmark visited[0], temp back to []
  i=1 (1b): nums[1]==nums[0], visited[0] is FALSE (index 0 not yet used at this point) -> SKIP
      (this is the branch that would have produced duplicates of everything above,
       just with 1a and 1b swapped — skipping it here is exactly what avoids the duplicate work)
  i=2: not visited -> proceed
      mark visited[2], temp=[2]
      solve(temp=[2])
        i=0 (1a): no earlier index issue (i=0 is the first index) -> proceed
            mark visited[0], temp=[2,1a]
            solve(temp=[2,1a])
              i=1 (1b): nums[1]==nums[0], visited[0] is TRUE -> do NOT skip -> proceed
                  record [2,1,1]
            unmark, temp back to [2]
        i=1 (1b): nums[1]==nums[0], visited[0] is FALSE -> SKIP
      unmark visited[2], temp back to []
```

Final `ans = [[1,1,2], [1,2,1], [2,1,1]]` — exactly 3 distinct permutations, matching the compiled test output for `[1,1,2]`.

### Why `temp.pop_back()` Is Still Needed Despite `temp` Being Passed by Value

This solution passes `temp` by value (`vector<int> temp`, no `&`), which is the same trick used in the maze-with-traps problem (section 3), where passing `visited` by value meant no explicit unmark was needed at all. It would be a reasonable guess that the same applies here and `temp.pop_back()` is redundant — but it is not, and the reason why is worth understanding precisely.

In the maze problem, `visited[i][j] = 1` was set exactly once per call, immediately before making several independent recursive calls — each of those calls received its own copy of `visited` at that fixed point, and none of them needed to "hand back" a restored copy, because the parent never touched `visited` again after making its calls.

Here, the situation is different: `temp` is mutated inside a `for` loop that runs many iterations within the *same* call. `temp.emplace_back(nums[i])` and `temp.pop_back()` both operate on the one local `temp` variable that this specific call owns, and that variable is reused across every value of `i` in the loop. Passing `temp` by value only protects the caller's copy from whatever the *callee* does to its own copy during recursion — it says nothing about resetting the *caller's own* local variable between one loop iteration and the next. Without the explicit `pop_back()`, the second iteration of the loop would start from a `temp` that still has the previous iteration's element sitting in it, and every subsequent recorded permutation would be longer and wrong.

The general rule this reveals: pass-by-value only substitutes for an explicit undo when the mutation happens once before branching into independent calls that never need to be revisited by the same local variable again. The moment the same buffer is reused across a loop within one call, pass-by-value changes nothing about the need to undo — it only changes whether a *sibling call's own further mutations* can leak back to the caller.

### Complexity

- Time: `O(n! * n)` in the same shape as plain Permutations, though the duplicate-skip condition prunes a meaningful fraction of the search tree whenever `nums` contains repeated values — the more duplicates present, the fewer distinct branches actually get explored relative to the naive `n!` bound.
- Space: `O(n)` for the recursion stack and `visited` at any point in time. The pass-by-value `temp` adds an extra `O(n)` copy cost on every single recursive call, which plain Permutations (section 6) avoids by passing `temp` by reference instead — see Refinement below.
- Sorting costs `O(n log n)` up front, negligible next to the exponential search that follows.

### Pitfalls

- Misreading `!visited[i - 1]` as "the previous value is free to use right now" rather than its actual meaning: "the earlier occurrence of this same value has not been placed yet in this branch, so this later occurrence must wait its turn." Getting this backwards (for instance, writing `visited[i - 1]` without the negation) breaks the duplicate-skip logic entirely and either reintroduces duplicates or wrongly skips valid branches.
- Forgetting to sort `nums` before starting the recursion. Without sorting, `nums[i] == nums[i - 1]` no longer reliably identifies duplicate values sitting next to each other, since duplicates could be scattered anywhere in the original input order.
- Assuming that because `temp` is passed by value, the explicit `pop_back()` must be unnecessary — see the dedicated explanation above. This is a natural but incorrect inference to draw from the maze-with-traps problem in section 3, where a similar-looking pass-by-value choice genuinely did eliminate the need for an explicit unmark.

### Refinement: Pass `temp` by Reference

Passing `temp` by value costs an `O(n)` copy on every single recursive call — an easily avoidable cost, since the explicit `push_back`/`pop_back` pair already does all the work needed to keep `temp` correct across both the loop and the recursion, exactly as it does in the plain Permutations solution in section 6:

```cpp
void solve(vector<int>&nums, vector<int> &visited, vector<int> &temp, int n){
    if(temp.size() == n){
        ans.emplace_back(temp);
        return;
    }
    for(int i = 0; i < n; i++){
        if(i > 0 && nums[i] == nums[i - 1] && !visited[i - 1]) continue;
        if(!isTaken(visited, i)){
            visited[i] = 1;
            temp.emplace_back(nums[i]);
            solve(nums, visited, temp, n);
            visited[i] = 0;
            temp.pop_back();
        }
    }
}
```

Only the parameter type changes (`vector<int> temp` becomes `vector<int> &temp`); the body is identical, since the `pop_back()` was already doing the necessary backtracking work regardless of how `temp` was passed in. This removes the redundant `O(n)` copy per call without changing the algorithm's behavior at all.

### Variants

- Permutations II but only return the count, not the permutations themselves: same duplicate-skip logic, increment a counter at `temp.size() == n` instead of copying `temp` into `ans` — avoids the `O(n)` copy cost of `emplace_back(temp)` at every successful leaf.
- k-permutations with duplicates (choose and arrange only `k` of the `n` elements, array may contain duplicates): combine the base case change from section 6's k-permutations variant (`temp.size() == k` instead of `== n`) with this section's duplicate-skip condition.
- Next permutation, duplicate-aware: the standard "next permutation" in-place algorithm (find the rightmost ascending pair, swap, reverse the suffix) already naturally handles duplicates correctly without any special-casing, since it operates on values directly rather than tracking visited indices — worth knowing as a contrast to how much extra care the backtracking approach needs to reach the same correctness with duplicates.
---

## 11. Kth Symbol in Grammar

### Overview

Row `1` of this grammar is `"0"`. Every subsequent row is built by taking the previous row and replacing every `0` with `01` and every `1` with `10`. Row `n` has `2^(n-1)` symbols — for `n = 30`, that is over 500 million symbols, far too many to ever actually build and index into directly. The task is to find the symbol at position `k` in row `n` without constructing the row.

This problem is included here alongside the backtracking problems in this file, but it is worth being explicit that it is **not** backtracking. There is no set of candidate choices tried in a loop, no tentative commitment, and no undo step — every call makes exactly one deterministic recursive call based on a single check (`k`'s parity), and that one answer is returned directly. It is a plain recursive divide, included here because it shares the *shape* of thinking used throughout this file — reduce a large instance of a problem to a smaller instance of the same problem — without sharing backtracking's explore-and-undo mechanics. See `Backtracking_Patterns.md` for a dedicated write-up of this technique as its own pattern, distinct from every backtracking pattern in that file.

### Your Solution (Verified Correct)

```cpp
class Solution {
public:
    int kthGrammar(int n, int k) {
        if(n == 1) return 0;
        if(k % 2 == 0){
            int prev = kthGrammar(n - 1, k / 2);
            return 1 - prev;
        }
        else return kthGrammar(n - 1, (k / 2) + 1);
    }
};
```

This was verified by generating every row from `n = 1` to `n = 15` in full (up to `2^14 = 16384` symbols per row) via the actual substitution rule (`0 -> 01`, `1 -> 10`), and then checking this function's answer against every single position in every one of those rows. Every position matched. The logic is correct as written.

### Why This Works: Mapping a Position Back One Row

Row `n` is formed by expanding every symbol of row `n - 1` into a pair of symbols. Symbol at row `n - 1`, position `p`, expands into two symbols at row `n`, positions `2p - 1` and `2p` (1-indexed) — the first of the pair is the *same* as the parent symbol, and the second is its *flip*.

So, given a target position `k` in row `n`:
- If `k` is **odd**, it is the *first* symbol of some pair, which means it is an unflipped copy of its parent. The parent sits at position `(k / 2) + 1` in row `n - 1` (integer division), and the answer is simply whatever that parent's value is — no flip needed.
- If `k` is **even**, it is the *second* symbol of some pair, which means it is the *flipped* value of its parent. The parent sits at position `k / 2` in row `n - 1`, and the answer is `1 - parent`.

This is exactly what the code does. The recursion bottoms out at `n == 1`, where the only symbol in the entire row is `0` by definition.

### Worked Example

Row 3 is `"0110"`. Trace `kthGrammar(3, 3)` — the third symbol, which is `1`:

```
kthGrammar(3, 3)
  k=3 is odd -> parent position = (3/2) + 1 = 1 + 1 = 2
  return kthGrammar(2, 2)

    kthGrammar(2, 2)
      k=2 is even -> parent position = 2/2 = 1
      prev = kthGrammar(1, 1)

        kthGrammar(1, 1)
          n==1 -> return 0

      prev = 0
      return 1 - 0 = 1

  kthGrammar(3, 3) returns 1
```

Row 3, position 3 is `1` — matches `"0110"[2]` (0-indexed) exactly.

### Complexity

- Time: `O(n)`. Each recursive call reduces `n` by exactly `1` and makes exactly one further recursive call — there is no branching factor at all, unlike every backtracking problem elsewhere in this file.
- Space: `O(n)` for the recursion stack. `O(1)` beyond that, since no data structure is ever built — this is the entire point of the technique, since row `n` itself would need `O(2^n)` space to construct directly.

### Pitfalls

- Mixing up which half of the parity check needs the flip. It is the *even* position that is the flipped child — this is easy to get backwards, since "even" and "second half of the pair" don't immediately look connected without walking through the position-mapping argument above.
- Using `k / 2` for the odd case instead of `(k / 2) + 1`. Because integer division truncates, `k / 2` for an odd `k` rounds down to the position *before* the correct parent — the `+ 1` corrects for this truncation. Losing the `+1` silently reads the wrong row-`(n-1)` symbol for every odd `k` greater than `1`.
- Treating this as 0-indexed. The problem (and this solution) is 1-indexed throughout — `k` starts at `1`, not `0`, and mixing up indexing conventions when adapting this pattern elsewhere is a common source of off-by-one bugs.

### Variants

- Count how many `1`s appear in row `n` up to position `k`: this no longer decomposes as cleanly to a single recursive call, since the answer at position `k` now depends on a range rather than a single symbol — a cleaner approach is recognizing that each row has exactly half `0`s and half `1`s (by the structure of the substitution rule) and reasoning combinatorially rather than symbol by symbol.
- Same grammar, but query many different `(n, k)` pairs across many calls: since this recursion depends only on `n` and `k` and always returns the same answer for the same inputs, memoizing on `(n, k)` avoids repeating the `O(n)` walk for repeated or overlapping queries — though for a single query, as this problem asks, memoization adds overhead without benefit.
- Generalizing to a 3-symbol or ternary substitution grammar: the position-mapping argument (child position determines which of the `k` expanded symbols you land on, and which transformation applies) generalizes directly, but the parity check becomes a modulo-`k` check instead of modulo-2.

---

## 12. CSES Grid Paths — Backtracking with Dead-End Pruning

### Overview

[CSES 1625 — Grid Paths](https://cses.fi/problemset/task/1625): on a `7x7` grid, count the number of paths from the top-left corner `(0, 0)` to the bottom-left corner `(6, 0)` that visit every one of the 49 cells exactly once, where the sequence of 48 moves is given as a string of `U`, `D`, `L`, `R`, and `?` (wildcard, meaning any direction is allowed at that step).

This is structurally the same problem as the maze-with-traps backtracking in section 3 — explore all four directions, track visited cells, backtrack — but scaled up to a board where the naive search space is astronomically large (up to `4^48` in the worst case with all wildcards). What makes this problem tractable within a reasonable time limit is not a smarter algorithm, but **aggressive pruning**: detecting that a branch cannot possibly lead anywhere useful, and abandoning it immediately, before wasting time exploring deeper into it.

### Your Solution (Verified Correct)

```cpp
int paths;
bool visited[7][7];

bool blocked(int i, int j) {
    return i < 0 || i >= 7 || j < 0 || j >= 7 || visited[i][j];
}

void countPaths(int i, int j, int idx, string &s){
    if(i < 0 || i > 6 || j < 0 || j > 6 || visited[i][j]) return;

    if(i == 6 && j == 0){
        if(idx == s.size()) paths++;
        return;
    }

    if(idx == s.size()) return;

    if(blocked(i, j - 1) && blocked(i, j + 1) && !blocked(i - 1, j) && !blocked(i + 1, j)) return;

    if(blocked(i - 1, j) && blocked(i + 1, j) && !blocked(i, j - 1) && !blocked(i, j + 1)) return;

    visited[i][j] = true;
    if(s[idx] == 'L' || s[idx] == '?') countPaths(i, j - 1, idx + 1, s);
    if(s[idx] == 'R' || s[idx] == '?') countPaths(i, j + 1, idx + 1, s);
    if(s[idx] == 'D' || s[idx] == '?') countPaths(i + 1, j, idx + 1, s);
    if(s[idx] == 'U' || s[idx] == '?') countPaths(i - 1, j, idx + 1, s);
    visited[i][j] = false;
}

void solve() {
    string path_description; cin >> path_description;
    paths = 0;
    memset(visited, 0, sizeof(visited));

    countPaths(0, 0, 0, path_description);
    cout << paths << "\n";
}
```

This was verified two ways. First, the pruning heuristic itself was isolated and checked for correctness (not just speed) by comparing this exact algorithm against an independent naive DFS with no pruning at all, on smaller `N x N` boards (`N = 2` through `N = 6`, all wildcards) — every single count matched exactly (`1, 2, 8, 86, 1770` for `N = 2..6`), confirming the pruning never discards a branch that could have led to a valid path. Second, the full `7x7` board with all wildcards was run directly, completing in under half a second and returning `88418`. The logic is correct as written, and the pruning is what makes it fast enough to run at all.

### The Two Pruning Checks, Explained

```cpp
if(blocked(i, j - 1) && blocked(i, j + 1) && !blocked(i - 1, j) && !blocked(i + 1, j)) return;

if(blocked(i - 1, j) && blocked(i + 1, j) && !blocked(i, j - 1) && !blocked(i, j + 1)) return;
```

Both checks look at the cell the path is about to try to continue *into* — no wait, both checks look at the *current* cell `(i, j)`, before it has even been marked visited, and ask a structural question about its neighbors.

The first check: if both horizontal neighbors (`left` and `right`) are blocked (either off the grid or already visited), but at least one vertical neighbor (`up` or `down`) is still open, then this cell is a horizontal dead end — any path arriving here can only continue vertically, in exactly one useful direction (whichever one isn't also blocked). This alone is not what triggers the prune; the prune fires because if *both* vertical neighbors were also blocked, this cell would already be a total dead end, caught later by the fact that no move works at all. The actual scenario this check is catching is subtler: it detects when a cell is being approached in a way that would trap it — specifically, when the path is not yet at this cell but is checking whether stepping into it would immediately create an inescapable corner.

To see the real intuition, consider a cell where both left and right are already visited (or off-grid), and both up and down are also either visited or off-grid except for exactly one. That remaining one open direction is the *only* way in or out of this cell. If the path is not currently entering from that one direction and not planning to exit through it, this cell becomes permanently stranded — unreachable or unable to be exited — and no valid Hamiltonian path can ever complete. Detecting this *before* recursing into a dead branch, rather than discovering it many moves later after wasting time exploring deeper, is what turns an intractable search into a fast one.

The second check is the same logic, rotated 90 degrees: both vertical neighbors blocked, at least one horizontal neighbor still open — the vertical analogue of the same corner-trap detection.

### Worked Example (Conceptual, Small Corner Case)

Consider a path that has already visited enough of the grid that a particular empty cell `(2, 2)` now has this local neighborhood:

```
        col1   col2   col3
row1:    X      .      X
row2:    X    (2,2)     ?
row3:    X      .       ?

X = visited, . = still open, ? = not yet relevant to this check
```

If `(2,2)` itself is being evaluated as the *next* cell to step into and its left neighbor `(2,1)` is visited (`X`) while its right neighbor `(2,3)` is still open, and separately both its vertical neighbors `(1,2)` and `(3,2)` are open — no prune fires here, since only one of the two "both sides blocked" conditions is even close to true. The real triggering scenario is when a cell has three of its four neighbors already blocked and the fourth is open: stepping into that cell would only be useful if the path immediately continues out through that one remaining open side — anything else strands it. The two checks in this code specifically catch the horizontal-pair-blocked and vertical-pair-blocked versions of this situation, which experimentally (per the CSES-specific heuristic this problem is known for) accounts for the majority of the wasted branches a naive search would otherwise explore.

### Complexity

- Without pruning: up to `O(4^48)` in the worst case (all wildcards), which is not computationally feasible.
- With pruning: empirically, the full `7x7` board with all wildcards completes in well under a second, as verified above. There is no clean closed-form bound for how much the pruning helps in the worst case — its effectiveness comes from the specific geometry of small grid corners, not from a provable asymptotic improvement, which is why this technique is described as a heuristic rather than a formally analyzed optimization.
- Space: `O(1)` beyond the fixed `7x7` visited array and the `O(48)` recursion depth — the board size and path length are both compile-time-fixed constants for this specific problem.

### Pitfalls

- The two pruning checks must run **before** `visited[i][j] = true` is set — they are evaluating whether stepping into `(i, j)` would create a trap, using the state of the board as it exists right before this cell is claimed. Moving the checks after the `visited[i][j] = true` line would have them evaluate the wrong board state.
- These specific two checks are not a general-purpose, provably complete pruning strategy for all grid sizes and shapes — they are heuristics discovered to work well for this specific problem's `7x7` board and corner-to-corner path structure. Reusing this pattern on a differently shaped or sized grid problem does not automatically guarantee correctness of the *speed* gained, though it will not affect the *correctness* of the answer either way, since these checks only ever prune branches that could never have produced a valid path in the first place — they never accidentally prune a valid one. That is what the `N = 2..6` matching-count verification above actually confirms.
- The `blocked` helper folds together three different reasons a neighbor might be unusable — out of bounds on either axis, or already visited — into one boolean. This is convenient here, but it means the two pruning checks cannot distinguish "this side is blocked because it's off the grid" from "this side is blocked because the path already went there," which is fine for this problem (both cases mean equally "cannot go there") but would need to be split apart for a problem where those two situations needed different handling.

### Variants

- Different grid dimensions or a different fixed start/end pair: the two pruning checks generalize directly, since they only reference immediate neighbors relative to the current cell, not the specific `7x7` size — only the hardcoded bounds inside `blocked` (`i >= 7`, `j >= 7`) would need to become parameters.
- Print one valid path instead of counting all of them: switch to the boolean early-exit pattern (see `Backtracking_Patterns.md`) — return `true`/`false` instead of incrementing a counter, and stop the entire search the moment one valid path completes, rather than continuing to explore every remaining possibility.
- Weighted grid paths (minimize or maximize some cost along the way, still visiting every cell exactly once): the pruning checks stay valid as a feasibility filter (they only ever rule out cells that could never complete a path at all), but the recursion itself would need to track and compare path costs across branches rather than only counting completions.