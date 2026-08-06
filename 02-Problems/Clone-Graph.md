---
tags: [problem]
pattern: Graphs
difficulty: Medium
company: Google, Facebook
status: not-started
date: 
---

# Clone Graph

## Problem
> Given a reference to a node in a connected undirected graph, return a deep copy (clone) of the graph.

## Examples
```
Input: adjList=[[2,4],[1,3],[2,4],[1,3]]
Output: (a structurally identical cloned graph)
```

## Approach
DFS from the given node, using a hashmap from original node to cloned node to avoid infinite loops and re-cloning already-visited nodes.

## Code
```python
def cloneGraph(node):
    if not node:
        return None
    visited = {}
    def dfs(n):
        if n in visited:
            return visited[n]
        copy = Node(n.val)
        visited[n] = copy
        for neighbor in n.neighbors:
            copy.neighbors.append(dfs(neighbor))
        return copy
    return dfs(node)
```

## Complexity
- **Time:** O(V+E) — every node and edge is visited exactly once
- **Space:** O(V) — the hashmap stores a clone reference for every original node

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

