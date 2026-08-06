---
tags: [problem]
pattern: Backtracking
difficulty: Hard
company: Airbnb, Uber
status: not-started
date: 
---

# Sudoku Solver

## Problem
> Given a partially filled 9x9 Sudoku board, fill in the empty cells so the board satisfies all Sudoku rules.

## Examples
```
Input: a valid partially-filled 9x9 board
Output: the board filled in completely, satisfying Sudoku rules
```

## Approach
Find an empty cell, try digits 1-9, checking row/column/3x3-box validity, recurse into the next empty cell, and backtrack if no digit leads to a solution.

## Code
```python
def solveSudoku(board):
    def is_valid(r, c, val):
        for i in range(9):
            if board[r][i] == val or board[i][c] == val:
                return False
            if board[3*(r//3)+i//3][3*(c//3)+i%3] == val:
                return False
        return True
    def backtrack():
        for r in range(9):
            for c in range(9):
                if board[r][c] == '.':
                    for val in '123456789':
                        if is_valid(r, c, val):
                            board[r][c] = val
                            if backtrack():
                                return True
                            board[r][c] = '.'
                    return False
        return True
    backtrack()
```

## Complexity
- **Time:** O(9^m) — m is the number of empty cells; in the worst case up to 9 digits are tried per empty cell
- **Space:** O(m) — recursion depth is bounded by the number of empty cells m

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

