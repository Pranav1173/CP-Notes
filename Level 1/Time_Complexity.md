# Time Complexity

An **elementary operation** is one that takes constant time.
- Example: arithmetic operations → ~10⁸ operations ≈ 1s (safer: 10⁷)

> **Note:** Lexicographical operations are **not** elementary operations. Only comparisons of primitive type data are (int, …)

**Time complexity** is a function to describe the approximate amount of time an algorithm requires based on program input.

## Big O Notation

- Used for **worst-case** time complexity
- Also known as the **upper bound** of an algorithm

### Rules:
1. Should **not** have constants
2. Should **not** have constant factors
3. Only include the **fastest growing function** for each variable
4. Can **never** be zero — has to be at least O(1)

## What Time Complexity Depends On:
1. **Loops**
2. **Recursion**

> **Note:** Try to use STL counts for time complexity.

For iterations, **multiply** the number of iterations:
```
for (———)   }
  for (←——) } n × n = n²
```

Multiplication & division iterators result in **logarithmic** time complexity:
```
for (i = 0; i < n; i *= 2)   }
          OR                   } log₂(n)
for (i = n; i >= 1; i /= 2)  }
```
> N for ≈ 1s

## Time Complexity based on Constraints

| Feasible Big-O Function | Maximum N | Example Algorithms |
|---|---|---|
| O(N!) | 10 | All permutations of a list |
| O(N³) | 400 | Multiplication of two matrices |
| O(N²) | 5000 | Square grid, bubble sort, insertion sort |
| O(N√N) | 10⁵ | Usually related to factoring |
| O(N log N) | 10⁶ | Merge sort, binary search for N times |
| O(N) | 10⁷ | Linear search, reversing an array, string comparison |
| O(√N) | 10¹² | Factors of a number |
| O(log N), O(1) | 10¹⁸ | Binary search, constant time formulas |
