---
tags: [problem]
pattern: Graphs
difficulty: Easy
company: Google
status: not-started
date: 
---

# Find if Path Exists in Graph

## Problem
> Given an undirected graph and two nodes, determine if there is a valid path between them.

## Examples
```
Input: n=3, edges=[[0,1],[1,2],[2,0]], source=0, destination=2
Output: true
```

## Approach
Build an adjacency list, then run BFS or DFS from the source, checking if the destination is ever reached.

## Code
```python
from collections import defaultdict, deque
def validPath(n, edges, source, destination):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    visited = {source}
    queue = deque([source])
    while queue:
        node = queue.popleft()
        if node == destination:
            return True
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return False
```

## Complexity
- **Time:** O(V+E) — BFS visits every vertex and edge at most once
- **Space:** O(V+E) — adjacency list stores all edges, and the queue/visited set can hold all vertices

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

