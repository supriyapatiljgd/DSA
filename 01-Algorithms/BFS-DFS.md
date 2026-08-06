---
tags: [algorithm, pattern]
---

# BFS & DFS

## Definition
Two ways to traverse a graph or tree.
- **BFS (Breadth-First Search):** explores level by level, using a queue. Good for shortest path in unweighted graphs.
- **DFS (Depth-First Search):** explores as deep as possible before backtracking, using a stack (or recursion). Good for exploring all paths, connected components, cycle detection.

## When to recognize it
- Problem involves a **graph, tree, or grid**
- Asks for **shortest path** → BFS
- Asks to **explore all paths / connectivity / count islands** → DFS
- Keywords: "shortest," "level," "connected," "reachable"

## Template code
```python
from collections import deque

# BFS
def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# DFS (recursive)
def dfs(graph, node, visited=None):
    if visited is None:
        visited = set()
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
    return visited
```

## Variations
- BFS for shortest path in unweighted graph
- DFS for topological sort, cycle detection
- Multi-source BFS (e.g., rotting oranges)

## Example problems
- [[Number-of-Islands]]
- [[Word-Ladder]]
- [[Course-Schedule]]

## Claude Explain
*If stuck, ask Claude: "Explain BFS and DFS like I'm preparing for a FAANG interview — include when to use each, code templates, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
