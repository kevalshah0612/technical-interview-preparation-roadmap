# Backtracking and Advanced Patterns

Backtracking explores choices, then undoes them. Advanced interview problems often combine backtracking with hash sets, pruning, tries, dynamic programming, or graph search.

## Backtracking Framework

```python
def backtrack(path, choices):
    if is_complete(path):
        result.append(path.copy())
        return

    for choice in choices:
        if not is_valid(choice, path):
            continue
        path.append(choice)
        backtrack(path, next_choices)
        path.pop()
```

## Core Patterns

| Pattern | Key Idea | Examples |
|---|---|---|
| Subsets | Choose or skip each item | Subsets, Subsets II |
| Combinations | Build without order | Combination Sum, Combination Sum II |
| Permutations | Track used items | Permutations |
| Constraint search | Stop invalid partial paths early | N-Queens, Word Search |
| Partitioning | Split string recursively | Palindrome Partitioning |
| Trie plus DFS | Search many words efficiently | Word Search II |
| Intervals | Sort, merge, detect overlap | Insert Interval, Merge Intervals |

## Study Progression

### Level 1: Basic Choice Trees

- Subsets
- Combinations
- Permutations
- Letter Combinations of Phone Number

### Level 2: Duplicate Handling

- Subsets II
- Combination Sum II
- 3Sum
- 4Sum

### Level 3: Constraint Search

- Word Search
- N-Queens
- Generate Parentheses
- Palindrome Partitioning

### Level 4: Intervals and Greedy

- Insert Interval
- Merge Intervals
- Non-overlapping Intervals
- Meeting Rooms
- Meeting Rooms II

### Level 5: Advanced Hybrids

- Word Search II
- Expression Add Operators
- Word Break II
- Reconstruct Itinerary

## Interview Notes

- Explain the recursion tree.
- State what makes a partial candidate invalid.
- Sort input when duplicates must be skipped.
- Use pruning to avoid exploring impossible branches.
- For intervals, sort by start time unless there is a reason not to.

## Mastery Checklist

- [ ] Can write backtracking with append, recurse, pop.
- [ ] Can avoid duplicate subsets/combinations.
- [ ] Can explain pruning.
- [ ] Can combine Trie with DFS.
- [ ] Can solve interval problems after sorting.

