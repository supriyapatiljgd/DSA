---
tags: [problem]
pattern: Trees
difficulty: Hard
company: Amazon, Google, Facebook
status: not-started
date: 
---

# Serialize and Deserialize Binary Tree

## Problem
> Design an algorithm to serialize a binary tree to a string and deserialize it back to the original tree.

## Examples
```
Input: root=[1,2,3,null,null,4,5]
Output: (serialized string that reconstructs the same tree)
```

## Approach
Serialize using preorder traversal, marking null children explicitly. Deserialize by reading tokens in the same order, recursively rebuilding the tree.

## Code
```python
def serialize(root):
    vals = []
    def dfs(node):
        if not node:
            vals.append('#')
            return
        vals.append(str(node.val))
        dfs(node.left)
        dfs(node.right)
    dfs(root)
    return ','.join(vals)

def deserialize(data):
    vals = iter(data.split(','))
    def dfs():
        val = next(vals)
        if val == '#':
            return None
        node = TreeNode(int(val))
        node.left = dfs()
        node.right = dfs()
        return node
    return dfs()
```

## Complexity
- **Time:** O(n) — both serialize and deserialize visit every node exactly once
- **Space:** O(n) — the serialized string and the recursion stack both scale with n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Trees]]

