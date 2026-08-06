---
tags: [problem]
pattern: Trees
difficulty: Easy
company: Google
status: not-started
date: 
---

# Invert Binary Tree

## Problem
> Given the root of a binary tree, invert it (swap every left and right child) and return the root.

## Examples
```
Input: root=[4,2,7,1,3,6,9]
Output: [4,7,2,9,6,3,1]
```

## Approach
Recursively swap the left and right children of every node.

## Code
```python
def invertTree(root):
    if not root:
        return None
    root.left, root.right = invertTree(root.right), invertTree(root.left)
    return root
```

## Complexity
- **Time:** O(n) — every node is visited once to swap its children
- **Space:** O(h) — recursion stack depth equals tree height h

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

