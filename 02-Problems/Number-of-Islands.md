---
tags: [problem]
pattern: Graphs
difficulty: Medium
company: Amazon, Google, Facebook
status: not-started
date: 
---

# Number of Islands

## Problem
> Given a 2D grid of '1's (land) and '0's (water), count the number of islands (connected groups of land).

## Examples
```
Input: grid=[['1','1','0'],['0','1','0'],['0','0','1']]
Output: 2
```

## Approach
Scan the grid; whenever a '1' is found, run DFS/BFS to mark the entire connected island as visited, and increment the island count once per new island found.

## Code
```python
def numIslands(grid):
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])
    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != '1':
            return
        grid[r][c] = '0'
        dfs(r+1, c); dfs(r-1, c); dfs(r, c+1); dfs(r, c-1)
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1
                dfs(r, c)
    return count
```

## Complexity
- **Time:** O(rows·cols) — each cell is visited at most once across all DFS calls combined
- **Space:** O(rows·cols) — worst-case recursion stack depth if the entire grid is one connected island

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

