---
tags: [problem]
pattern: Trees
difficulty: Medium
company: Amazon, Facebook
status: not-started
date: 
---

# Validate Binary Search Tree

## Problem
> Given a binary tree, determine if it is a valid binary search tree.

## Examples
```
Input: root=[2,1,3]
Output: true
```

## Approach
Recursively track a valid (low, high) range for each node — a node must fall strictly within the range inherited from its ancestors.

## Code
```python
def isValidBST(root, low=float('-inf'), high=float('inf')):
    if not root:
        return True
    if not (low < root.val < high):
        return False
    return isValidBST(root.left, low, root.val) and isValidBST(root.right, root.val, high)
```

## Complexity
- **Time:** O(n) — every node is visited once
- **Space:** O(h) — recursion stack depth equals tree height h

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

