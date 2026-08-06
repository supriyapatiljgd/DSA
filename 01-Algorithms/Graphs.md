---
tags: [algorithm, pattern]
---

# Graphs

## Definition
A set of nodes (vertices) connected by edges. Can be directed or undirected, weighted or unweighted. Traversed using BFS or DFS (see [[BFS-DFS]]) — this note covers representation and graph-specific problem types.

## When to recognize it
- Problem mentions connections, relationships, networks, maps, or dependencies
- Keywords: "connected," "reachable," "shortest path," "cycle," "dependency," "prerequisite"

## Template code
```python
# Build adjacency list from edge list
from collections import defaultdict

def build_graph(edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)  # omit this line if directed
    return graph
```

## Variations
- **Traversal:** BFS (shortest path, unweighted), DFS (explore all paths, connectivity)
- **Cycle detection:** DFS with visited/in-progress tracking (directed), Union-Find (undirected)
- **Topological sort:** ordering with dependencies (Kahn's algorithm or DFS-based)
- **Shortest path (weighted):** Dijkstra's algorithm (non-negative weights), Bellman-Ford (handles negative weights)
- **Union-Find (Disjoint Set):** efficiently track connected components

## Example problems
- [[Number-of-Islands]]
- [[Course-Schedule]]

## Claude Explain
*If stuck, ask Claude: "Explain Graphs as a DSA pattern like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
