---
tags: [problem]
pattern: Graphs
difficulty: Medium
company: Google, Facebook
status: not-started
date: 
---

# Course Schedule

## Problem
> Given numCourses and prerequisite pairs, determine if it's possible to finish all courses (i.e., no cycle exists).

## Examples
```
Input: numCourses=2, prerequisites=[[1,0]]
Output: true
```

## Approach
Model courses as a directed graph and detect a cycle using DFS with three states per node (unvisited, visiting, visited) — or use Kahn's algorithm (topological sort via in-degrees).

## Code
```python
from collections import defaultdict
def canFinish(numCourses, prerequisites):
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[course].append(prereq)
    state = [0] * numCourses  # 0=unvisited, 1=visiting, 2=done
    def dfs(node):
        if state[node] == 1:
            return False
        if state[node] == 2:
            return True
        state[node] = 1
        for neighbor in graph[node]:
            if not dfs(neighbor):
                return False
        state[node] = 2
        return True
    return all(dfs(c) for c in range(numCourses))
```

## Complexity
- **Time:** O(V+E) — each course and prerequisite edge is processed once
- **Space:** O(V+E) — adjacency list and state array both scale with the number of courses and edges

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

