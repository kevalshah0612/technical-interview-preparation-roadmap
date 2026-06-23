# Linked Lists, Stacks, Queues, and Heaps

These structures test pointer control, ordering, and the ability to choose the right container for fast operations.

## Linked Lists

### Core Patterns

| Pattern | Use Case | Examples |
|---|---|---|
| Iterative reversal | Reverse pointer direction | Reverse Linked List |
| Fast and slow pointers | Cycle or middle detection | Linked List Cycle, Palindrome Linked List |
| Dummy head | Simplify insert/delete edge cases | Merge Two Sorted Lists, Remove Nth Node |
| Merge with heap | Combine many sorted lists | Merge K Sorted Lists |
| Hash map for copied nodes | Preserve random references | Copy List with Random Pointer |

### Practice

- Reverse Linked List
- Merge Two Sorted Lists
- Linked List Cycle
- Linked List Cycle II
- Remove Nth Node From End
- Add Two Numbers
- Reorder List
- Copy List with Random Pointer
- Merge K Sorted Lists

## Stacks and Queues

### Core Patterns

| Pattern | Use Case | Examples |
|---|---|---|
| Stack matching | Balanced tokens | Valid Parentheses |
| Monotonic stack | Next greater, histogram | Daily Temperatures, Largest Rectangle in Histogram |
| Queue BFS | Level-order processing | Binary Tree Level Order, Rotting Oranges |
| Two-stack conversion | Implement one structure using another | Queue using Stacks |

### Practice

- Valid Parentheses
- Min Stack
- Evaluate Reverse Polish Notation
- Daily Temperatures
- Car Fleet
- Largest Rectangle in Histogram
- Implement Queue using Stacks
- Implement Stack using Queues

## Heaps and Priority Queues

### Core Patterns

| Pattern | Use Case | Examples |
|---|---|---|
| Top K | Keep best K elements | Kth Largest, Top K Frequent Elements |
| Two heaps | Maintain median | Find Median from Data Stream |
| Heap merge | Merge sorted lists or streams | Merge K Sorted Lists |
| Scheduling | Repeatedly choose highest priority | Task Scheduler, Meeting Rooms II |

### Practice

- Kth Largest Element in Array
- Kth Largest Element in Stream
- Top K Frequent Elements
- Top K Frequent Words
- K Closest Points to Origin
- Last Stone Weight
- Task Scheduler
- Find Median from Data Stream

## Interview Notes

- Use a dummy node when deleting or building a linked list.
- For cycle problems, explain why fast and slow pointers meet.
- For monotonic stack, say whether the stack is increasing or decreasing.
- For heap problems, clarify whether Python `heapq` is min-heap only and how you simulate max-heap.

## Mastery Checklist

- [ ] Can reverse a linked list without losing nodes.
- [ ] Can solve cycle detection with fast and slow pointers.
- [ ] Can write a monotonic stack.
- [ ] Can use a heap for top K problems.
- [ ] Can maintain median with two heaps.

