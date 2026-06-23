# Dynamic Programming

Dynamic programming is about turning repeated decisions into reusable state. The hard part is usually not the code; it is defining the state correctly.

## DP Framework

1. Identify the decision.
2. Define the state.
3. Write the recurrence.
4. Choose base cases.
5. Decide top-down memoization or bottom-up tabulation.
6. Optimize space only after the recurrence is clear.

## Core Patterns

| Pattern | State Example | Practice Examples |
|---|---|---|
| Linear DP | `dp[i]` best answer ending at i | Climbing Stairs, House Robber |
| Kadane-style | running best ending here | Maximum Subarray, Maximum Product Subarray |
| Knapsack-like | `dp[amount]` or `dp[i][target]` | Coin Change, Partition Equal Subset Sum |
| String DP | `dp[i][j]` for prefixes | Edit Distance, Longest Common Subsequence |
| Grid DP | `dp[r][c]` paths/cost to cell | Unique Paths, Minimum Path Sum |
| Decision DP | include/exclude choices | Target Sum, Word Break |

## Study Progression

### Level 1: One-Dimensional DP

- Climbing Stairs
- Min Cost Climbing Stairs
- House Robber
- House Robber II
- Decode Ways

### Level 2: Subarray and Sequence DP

- Maximum Subarray
- Maximum Product Subarray
- Longest Increasing Subsequence
- Longest Palindromic Substring
- Palindromic Substrings

### Level 3: Word and Prefix DP

- Word Break
- Longest Common Subsequence
- Edit Distance
- Interleaving String
- Distinct Subsequences

### Level 4: Knapsack and Target DP

- Coin Change
- Coin Change 2
- Partition Equal Subset Sum
- Target Sum

### Level 5: Advanced DP

- Regular Expression Matching
- Burst Balloons
- Decode Ways II
- Word Break II

## Interview Notes

- Say the state out loud before coding.
- Use memoization first if the recurrence is easier recursively.
- Convert to tabulation when asked to optimize or avoid recursion depth.
- For string DP, draw the matrix and define what row 0 and column 0 mean.

## Mastery Checklist

- [ ] Can define DP state without guessing.
- [ ] Can write top-down memoization.
- [ ] Can convert simple top-down DP to bottom-up.
- [ ] Can explain base cases.
- [ ] Can optimize a 2D DP to 1D when only previous row is needed.

