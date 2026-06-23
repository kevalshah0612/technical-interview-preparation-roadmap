# Trees and BSTs

Tree problems test recursion, state passing, traversal order, and the ability to convert a visual structure into clean code.

## Core Patterns

| Pattern | When to Use | Practice Examples |
|---|---|---|
| DFS recursion | Compute subtree values | Maximum Depth, Diameter, Path Sum |
| BFS level order | Process level by level | Level Order Traversal, Right Side View |
| BST invariant | Use ordered property | Validate BST, Kth Smallest, LCA of BST |
| Tree construction | Rebuild from traversal arrays | Construct Tree from Preorder and Inorder |
| Serialization | Store and restore structure | Serialize and Deserialize Binary Tree |
| Tree DP | Return local value, update global answer | Binary Tree Maximum Path Sum |

## Study Progression

### Level 1: Traversal Foundations

- Binary Tree Inorder Traversal
- Binary Tree Preorder Traversal
- Binary Tree Level Order Traversal
- Maximum Depth of Binary Tree
- Same Tree
- Symmetric Tree
- Invert Binary Tree

### Level 2: Recursion With Return Values

- Diameter of Binary Tree
- Balanced Binary Tree
- Path Sum
- Path Sum III
- Count Good Nodes in Binary Tree

### Level 3: BST Problems

- Validate Binary Search Tree
- Lowest Common Ancestor of BST
- Kth Smallest Element in BST
- Convert Sorted Array to Binary Search Tree

### Level 4: Construction and Views

- Binary Tree Right Side View
- Binary Tree Zigzag Level Order Traversal
- Construct Binary Tree from Preorder and Inorder
- Flatten Binary Tree to Linked List

### Level 5: Advanced Trees

- Lowest Common Ancestor of Binary Tree
- Binary Tree Maximum Path Sum
- Serialize and Deserialize Binary Tree

## Interview Notes

- State what each recursive call returns.
- For BST questions, carry lower and upper bounds when validating.
- For path questions, clarify whether paths must start at root, end at leaf, or can start anywhere.
- For serialization, use null markers so the structure can be reconstructed exactly.

## Mastery Checklist

- [ ] Can write recursive and iterative DFS.
- [ ] Can write BFS level order with a queue.
- [ ] Can validate a BST using value bounds.
- [ ] Can explain global vs returned state in tree DP.
- [ ] Can serialize and deserialize a tree.

