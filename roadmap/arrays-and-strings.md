# Arrays and Strings

Arrays and strings are the highest-leverage starting point because they teach pattern recognition, pointer movement, frequency counting, and space-time trade-offs.

## Core Patterns

| Pattern | When to Use | Practice Examples |
|---|---|---|
| Hash map or hash set | Fast lookup, counting, grouping | Two Sum, Group Anagrams, Longest Consecutive Sequence |
| Two pointers | Sorted arrays, pair search, in-place cleanup | Two Sum II, Valid Palindrome, Container With Most Water |
| Sliding window | Longest, shortest, or constrained subarray/string | Longest Substring Without Repeating Characters, Minimum Window Substring |
| Prefix sum | Subarray sum or range query questions | Subarray Sum Equals K, Continuous Subarray Sum |
| Binary search | Sorted input or monotonic answer space | Search in Rotated Sorted Array, Koko Eating Bananas |
| Monotonic stack/deque | Next greater, range maximum, histogram area | Daily Temperatures, Sliding Window Maximum, Largest Rectangle in Histogram |

## Study Progression

### Level 1: Hashing Basics

- Contains Duplicate
- Valid Anagram
- Two Sum
- Group Anagrams
- Top K Frequent Elements

Focus: choose useful keys, avoid nested loops, and explain why lookup is O(1) on average.

### Level 2: Two Pointers

- Valid Palindrome
- Two Sum II
- Remove Duplicates from Sorted Array
- Move Zeroes
- Container With Most Water
- 3Sum

Focus: know when moving one pointer discards impossible answers.

### Level 3: Sliding Window

- Longest Substring Without Repeating Characters
- Longest Repeating Character Replacement
- Permutation in String
- Minimum Window Substring
- Find All Anagrams in a String
- Sliding Window Maximum

Focus: define what makes a window valid, then decide when to expand and shrink.

### Level 4: Prefix Sum and Subarrays

- Subarray Sum Equals K
- Continuous Subarray Sum
- Maximum Subarray
- Product of Array Except Self
- Maximum Product Subarray

Focus: recognize when negative numbers make two pointers invalid and prefix sums safer.

### Level 5: Binary Search

- Binary Search
- Search in Rotated Sorted Array
- Find Minimum in Rotated Sorted Array
- Search a 2D Matrix
- Find Peak Element
- Median of Two Sorted Arrays

Focus: define the invariant before coding.

## Interview Notes

- If the input is sorted, consider two pointers or binary search first.
- If the problem asks for substring or subarray with a condition, try sliding window.
- If it asks for any/count of subarrays with sum K and numbers may be negative, use prefix sum plus hash map.
- For strings, ask whether input is ASCII, lowercase English, Unicode, or case-sensitive.

## Mastery Checklist

- [ ] Can explain fixed vs variable sliding window.
- [ ] Can solve 3Sum without duplicate output.
- [ ] Can solve Minimum Window Substring from memory.
- [ ] Can explain why Subarray Sum Equals K needs a prefix-sum map.
- [ ] Can binary search on index and on answer space.

