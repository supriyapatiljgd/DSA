---
tags: [problem]
pattern: Backtracking
difficulty: Hard
company: Amazon, Microsoft
status: not-started
date: 
---

# N Queens

## Problem
> Place n queens on an n×n chessboard so that no two queens attack each other; return all distinct solutions.

## Examples
```
Input: n=4
Output: 2 distinct board configurations
```

## Approach
Place queens row by row; at each row, try every column, checking against previously placed queens' columns and diagonals, and backtrack if a placement leads to no valid solution.

## Code
```python
def solveNQueens(n):
    result = []
    cols, diag1, diag2 = set(), set(), set()
    board = []
    def backtrack(row):
        if row == n:
            result.append(board[:])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            board.append('.' * col + 'Q' + '.' * (n - col - 1))
            backtrack(row + 1)
            board.pop()
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col)
    backtrack(0)
    return result
```

## Complexity
- **Time:** O(n!) — roughly n choices for the first row, n-2 for the next (after pruning), etc., bounded by n!
- **Space:** O(n) — the sets tracking columns/diagonals and recursion depth are all bounded by n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

