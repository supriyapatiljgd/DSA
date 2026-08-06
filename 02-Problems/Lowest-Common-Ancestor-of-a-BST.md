---
tags: [problem]
pattern: Trees
difficulty: Medium
company: Amazon, Facebook
status: not-started
date: 
---

# Lowest Common Ancestor of a BST

## Problem
> Given a BST and two nodes p and q, find their lowest common ancestor.

## Examples
```
Input: root=[6,2,8,0,4,7,9], p=2, q=8
Output: 6
```

## Approach
Use the BST property: if both p and q are smaller than the current node, go left; if both larger, go right; otherwise the current node is the split point (the LCA).

## Code
```python
def lowestCommonAncestor(root, p, q):
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
```

## Complexity
- **Time:** O(h) — follows a single path down the tree, bounded by height h
- **Space:** O(1) — done iteratively with no recursion stack or extra structures

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

