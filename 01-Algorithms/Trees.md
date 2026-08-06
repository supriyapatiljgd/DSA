---
tags: [algorithm, pattern]
---

# Trees

## Definition
A hierarchical structure of nodes, each with a value and pointers to child nodes. Binary trees (max 2 children per node) are the most common in interviews, especially Binary Search Trees (BST).

## When to recognize it
- Problem explicitly mentions a tree or BST
- Hierarchical/nested data
- Keywords: "root," "leaf," "subtree," "ancestor," "depth," "height"

## Template code
```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

# Recursive DFS traversal
def inorder(root):
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)
```

## Variations
- Traversals: inorder, preorder, postorder (DFS-based)
- Level-order traversal (BFS-based)
- BST-specific: leverage sorted property for O(log n) search

## Example problems
- [[Maximum-Depth-of-Binary-Tree]]
- [[Validate-Binary-Search-Tree]]

## Claude Explain
*If stuck, ask Claude: "Explain Trees as a DSA pattern like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
