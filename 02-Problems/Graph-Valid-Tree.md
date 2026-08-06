---
tags: [problem]
pattern: Graphs
difficulty: Medium
company: Google, Facebook
status: not-started
date: 
---

# Graph Valid Tree

## Problem
> Given n nodes and a list of edges, determine if these edges form a valid tree (connected, no cycles).

## Examples
```
Input: n=5, edges=[[0,1],[0,2],[0,3],[1,4]]
Output: true
```

## Approach
A valid tree with n nodes must have exactly n-1 edges and be fully connected. Use Union-Find: if any edge connects two already-connected nodes, there's a cycle.

## Code
```python
def validTree(n, edges):
    if len(edges) != n - 1:
        return False
    parent = list(range(n))
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    for u, v in edges:
        root_u, root_v = find(u), find(v)
        if root_u == root_v:
            return False
        parent[root_u] = root_v
    return True
```

## Complexity
- **Time:** O(n·α(n)) — union-find operations are nearly O(1) each with path compression, α is the inverse Ackermann function
- **Space:** O(n) — the parent array stores one entry per node

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

