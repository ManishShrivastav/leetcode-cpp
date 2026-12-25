# Two Sum

- **LeetCode:** [Problem 1 - Two Sum](https://leetcode.com/problems/two-sum/)
- **Difficulty:** Easy
- **Topics:** Array, Hash Table
- **Approach:** Brute Force
- **Languages:** C++, Python

## Problem Description

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to the target.

Each input has exactly one solution, and you may not use the same element twice.

---

## Approach 1: Brute Force

### Intuition

Check every possible pair of elements using two nested loops.

1. The outer loop selects the first element.
2. The inner loop selects the second element, starting from the next index.
3. If their sum equals the target, immediately return their indices.

### C++ Implementation

File: `cpp/solution.cpp`

- Uses two nested loops to check every possible pair.
- Returns `{i, j}` immediately when a matching pair is found.
- Uses an initializer list to construct the returned vector directly.

**Complexity Analysis:**
- Time Complexity: O(n²)
- Auxiliary Space Complexity: O(1)

### Python Implementation

File: `python/solution.py`

- Uses two nested loops to check every possible pair.
- Returns `[i, j]` immediately when a matching pair is found.
- Uses a list literal to construct the returned result directly.

**Complexity Analysis:**
- Time Complexity: O(n²)
- Auxiliary Space Complexity: O(1)

---

## Lessons Learned

### C++

- Nested loops can be used to explore all possible pairs.
- Start the inner loop at `i + 1` to avoid comparing an element with itself.
- Use curly braces `{}` when an `if` statement needs to execute multiple statements.
- `return {i, j}` constructs and returns a vector directly without declaring an intermediate vector.

### Python

- `range()` can be used to iterate through array indices.
- `range(i + 1, len(nums))` avoids checking previously visited elements and the same element.
- `return [i, j]` directly constructs and returns a list.
- Python indentation determines which statements belong to an `if` block.

---

## Future Improvements

- Explore a Hash Map approach to achieve O(n) time complexity.
- Understand how fast lookups eliminate the need for nested loops.
- Compare `unordered_map` in C++ with `dict` in Python.
- Compare the performance and syntax of both implementations.