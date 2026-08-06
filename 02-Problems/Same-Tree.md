---
tags: [problem]
pattern: Trees
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Same Tree

## Problem
> Given the roots of two binary trees, determine if they are structurally identical with the same node values.

## Examples
```
Input: p=[1,2,3], q=[1,2,3]
Output: true
```

## Approach
Recursively compare the current nodes' values, then recurse on both left subtrees and both right subtrees.

## Code
```python
def isSameTree(p, q):
    if not p and not q:
        return True
    if not p or not q or p.val != q.val:
        return False
    return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```

## Complexity
- **Time:** O(n) — visits each node in both trees once
- **Space:** O(h) — recursion stack depth equals tree height h

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

