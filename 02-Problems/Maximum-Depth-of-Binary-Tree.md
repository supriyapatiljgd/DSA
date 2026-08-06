---
tags: [problem]
pattern: Trees
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Maximum Depth of Binary Tree

## Problem
> Given a binary tree, find its maximum depth (longest path from root to a leaf).

## Examples
```
Input: root=[3,9,20,null,null,15,7]
Output: 3
```

## Approach
Recursively compute the depth of the left and right subtrees, and return 1 plus the max of the two.

## Code
```python
def maxDepth(root):
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```

## Complexity
- **Time:** O(n) — every node is visited exactly once
- **Space:** O(h) — recursion stack depth equals the tree's height h (worst case O(n) if unbalanced)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

