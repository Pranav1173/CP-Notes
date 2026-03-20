# Sliding Window

Used for problems like: "Given an array of integers, find the maximum sum of any subarray of size k."

## Example

Consider `n = 5` and the array: `[1, 3, 5, 2, 7]`. Let `k = 2`.

Compute the first window's sum:

- Window `[1, 3]` → current_sum = 1 + 3 = 4. Set `max_sum = 4`.

Slide the window one step at a time and update the sum in `O(1)`:

current_sum = current_sum - element_leaving + element_entering

Step-by-step:

- `[3, 5]`: current_sum = 4 - 1 + 5 = 8 → `max_sum = 8`
- `[5, 2]`: current_sum = 8 - 3 + 2 = 7 → `max_sum stays 8`
- `[2, 7]`: current_sum = 7 - 5 + 7 = 9 → `max_sum = 9`

So the `maximum sum for k = 2 is 9, from the window [2, 7]`.

Complexity:

- Time: `O(n)` — each element is visited at most once.
- Space: `O(1)` — only a constant amount of extra memory is used.

C++ implementation (0-based indices):

```cpp
#include <vector>
#include <algorithm>
#include <cstddef>

long long maxSubarraySumSizeK(const std::vector<int>& arr, int k) {
    int n = static_cast<int>(arr.size());
    if (k <= 0 || k > n) return 0; // handle invalid k

    long long current_sum = 0;
    for (int i = 0; i < k; ++i) current_sum += arr[i];

    long long max_sum = current_sum;
    for (int i = k; i < n; ++i) {
        current_sum += arr[i] - arr[i - k];
        if (current_sum > max_sum) max_sum = current_sum;
    }
    return max_sum;
}

// Example usage:
// std::vector<int> arr = {1, 3, 5, 2, 7};
// long long result = maxSubarraySumSizeK(arr, 2); // result == 9
```

## Sliding Window Problems Categories:
1. Fixed Size Window
- Subarray, Substring is given along with the size of window and you have to calculate someething like sum, avg, mean or could be anything.

2. Dynamic / Variable Size Window


>**Note :** The Dynamic or Variable sized Window problems are also know famously known as **Two Pointer Problems**. 


# Practice Example
You are given an array `[-3, 2, 7, -1, 2, -3, 5, 8, 9]`. Find the first negative integer in every subarray of size `3`.

In this approach, the deque stores **indices** of negative numbers in the current window.
We store indices instead of values so we can quickly remove elements that move out of the window.

Process windows step-by-step:

1. Window `[-3, 2, 7]`
   - Negative indices in deque: `[0]`
   - First negative = `-3`

2. Window `[2, 7, -1]`
   - Remove index `0` because it is outside the window
   - Add index `3` because `arr[3] = -1`
   - Deque: `[3]`
   - First negative = `-1`

3. Window `[7, -1, 2]`
   - Index `3` is still inside the window
   - Deque: `[3]`
   - First negative = `-1`

4. Window `[-1, 2, -3]`
   - Index `3` is still inside the window
   - Add index `5` because `arr[5] = -3`
   - Deque: `[3, 5]`
   - First negative = `-1`

5. Window `[2, -3, 5]`
   - Remove index `3` because it leaves the window
   - Deque: `[5]`
   - First negative = `-3`

6. Window `[-3, 5, 8]`
   - Index `5` is still inside the window
   - Deque: `[5]`
   - First negative = `-3`

7. Window `[5, 8, 9]`
   - Remove index `5` because it leaves the window
   - Deque becomes empty
   - First negative = `0`

Final answer: `[-3, -1, -1, -1, -3, -3, 0]`

Algorithm (deque-based):
- Iterate `i` from `0` to `n - 1`.
- If `arr[i] < 0`, push `i` to the back of the deque.
- Remove indices from the front if they are outside the current window.
- When `i >= k - 1`, the front of the deque is the first negative in the current window; if the deque is empty, answer `0`.

Complexity:
- Time: `O(n)` — each element is pushed and popped at most once.
- Space: `O(k)` worst-case for the deque.

C++ solution:

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<long long> firstNegativeInWindow(const vector<int>& arr, int k) {
    int n = (int)arr.size();
    vector<long long> ans;
    deque<int> dq; // stores indices of negative numbers

    for (int i = 0; i < n; ++i) {
        if (arr[i] < 0) dq.push_back(i);

        // remove indices that are out of current window
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();

        if (i >= k - 1) {
            if (!dq.empty()) ans.push_back(arr[dq.front()]);
            else ans.push_back(0); // no negative in window
        }
    }
    return ans;
}

// Example usage:
// int main() {
//     vector<int> arr = {-3, 2, 7, -1, 2, -3, 5, 8, 9};
//     int k = 3;
//     vector<long long> res = firstNegativeInWindow(arr, k);
//     for (long long x : res) cout << x << " "; // prints: -3 -1 -1 -1 -3 -3 0
//     cout << '\n';
// }
```
