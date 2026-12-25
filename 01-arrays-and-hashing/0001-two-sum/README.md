# Two Sum

- **LeetCode:** [Problem 1 - Two Sum](https://leetcode.com/problems/two-sum/)
- **Difficulty:** Easy
- **Topics:** Array, Hash Table
- **Languages:** C++, Python
- **Status:** Completed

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

File: `cpp/brute-force.cpp`

### Python Implementation

File: `python/brute-force.py`

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time | O(n²) |
| Auxiliary Space | O(1) |

---

## Approach 2: Hash Map (Optimized)

### Intuition

Instead of checking every possible pair, use a Hash Map to store previously visited numbers and their indices.

For each number:

1. Calculate its complement: `target - nums[i]`.
2. Check whether the complement already exists in the Hash Map.
3. If it exists, return the stored index and the current index.
4. Otherwise, store the current number and its index.

This eliminates the need for nested loops.

### C++ Implementation

File: `cpp/solution.cpp`

**Key Operations:**

- `unordered_map<int, int>`: Stores numbers and their indices.
- `find()`: Checks whether a number exists in the map.
- `seen[nums[i]] = i`: Stores the current number and its index.

### Python Implementation

File: `python/solution.py`

**Key Operations:**

- `dict`: Stores numbers and their indices.
- `in`: Checks whether a key exists in the dictionary.
- `seen[num] = i`: Stores the current number and its index.
- `enumerate()`: Iterates through elements while keeping track of their indices.

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time | O(n) average |
| Auxiliary Space | O(n) |

---

## Lessons Learned

### C++

- Nested loops can solve pair-search problems but take O(n²) time.
- `unordered_map` provides average O(1) lookup and insertion.
- `find()` can check whether a key exists.
- A Hash Map can store both a value and its corresponding index.
- Returning `{i, j}` constructs the result directly without an intermediate vector.

### Python

- Dictionaries provide average O(1) lookup and insertion.
- The `in` operator checks whether a key exists.
- `enumerate()` provides both the index and value.
- A dictionary can map a number to its original index.
- Returning `[seen[complement], i]` constructs the result directly.

---

## Comparison of Approaches

| Metric | Brute Force | Hash Map |
|---|---|---|
| Time Complexity | O(n²) | O(n) average |
| Auxiliary Space | O(1) | O(n) |
| Data Structure | None | Hash Map |
| Nested Loops | Yes | No |

## Key Takeaways

- Recognize when nested loops can be replaced with fast lookups.
- Use Hash Maps when you need to associate values with additional information.
- Think about the complement when solving pair-sum problems.
- Understand the trade-off between time and space complexity.
- Learn the equivalent data structures and operations in C++ and Python.

## Future Improvements

- Practice more Hash Map problems.
- Explore variations of the Two Sum problem.
- Understand when to use a Hash Set instead of a Hash Map.
- Revisit the problem and implement both approaches without looking at previous solutions.