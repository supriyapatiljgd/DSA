---
tags: [problem]
pattern: Trees
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# Kth Smallest Element in a BST

## Problem
> Given a BST, find the kth smallest element in it.

## Examples
```
Input: root=[3,1,4,null,2], k=1
Output: 1
```

## Approach
An inorder traversal of a BST visits nodes in ascending order, so the kth value encountered during inorder traversal is the answer.

## Code
```python
def kthSmallest(root, k):
    stack = []
    node = root
    while stack or node:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        k -= 1
        if k == 0:
            return node.val
        node = node.right
```

## Complexity
- **Time:** O(h+k) — traverses down to the smallest node (height h) then advances k times through the inorder sequence
- **Space:** O(h) — the explicit stack holds at most h nodes at a time

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

