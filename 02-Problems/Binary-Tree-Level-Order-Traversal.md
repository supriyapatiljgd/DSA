---
tags: [problem]
pattern: Trees
difficulty: Medium
company: Amazon, Microsoft
status: not-started
date: 
---

# Binary Tree Level Order Traversal

## Problem
> Given a binary tree, return the node values grouped level by level.

## Examples
```
Input: root=[3,9,20,null,null,15,7]
Output: [[3],[9,20],[15,7]]
```

## Approach
Use BFS with a queue, processing one full level at a time by tracking the queue's size at the start of each level.

## Code
```python
from collections import deque
def levelOrder(root):
    if not root:
        return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result
```

## Complexity
- **Time:** O(n) — every node is enqueued and dequeued once
- **Space:** O(n) — the queue can hold up to n/2 nodes at the widest level, and the result stores all n values

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

