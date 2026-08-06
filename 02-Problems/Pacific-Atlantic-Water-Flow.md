---
tags: [problem]
pattern: Graphs
difficulty: Medium
company: Google, Facebook
status: not-started
date: 
---

# Pacific Atlantic Water Flow

## Problem
> Given a grid of heights, find all cells from which water can flow to both the Pacific and Atlantic oceans.

## Examples
```
Input: heights=[[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]
Output: list of coordinates reachable by both oceans
```

## Approach
Run DFS/BFS from all Pacific-bordering cells and separately from all Atlantic-bordering cells, flowing 'uphill' (reverse direction), then intersect the two reachable sets.

## Code
```python
def pacificAtlantic(heights):
    if not heights:
        return []
    rows, cols = len(heights), len(heights[0])
    pacific, atlantic = set(), set()
    def dfs(r, c, visited, prev_height):
        if (r, c) in visited or r < 0 or r >= rows or c < 0 or c >= cols or heights[r][c] < prev_height:
            return
        visited.add((r, c))
        for dr, dc in [(1,0),(-1,0),(0,1),(0,-1)]:
            dfs(r+dr, c+dc, visited, heights[r][c])
    for c in range(cols):
        dfs(0, c, pacific, 0)
        dfs(rows-1, c, atlantic, 0)
    for r in range(rows):
        dfs(r, 0, pacific, 0)
        dfs(r, cols-1, atlantic, 0)
    return list(pacific & atlantic)
```

## Complexity
- **Time:** O(rows·cols) — each cell is visited a constant number of times across both DFS runs
- **Space:** O(rows·cols) — the visited sets and recursion stack scale with the grid size

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

