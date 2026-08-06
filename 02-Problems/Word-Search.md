---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Microsoft, Amazon, Facebook
status: not-started
date: 
---

# Word Search

## Problem
> Given a 2D grid of letters and a word, determine if the word can be constructed from adjacent cells (horizontally/vertically), without reusing a cell.

## Examples
```
Input: board=[['A','B','C'],['S','F','C'],['A','D','E']], word='ABCCED'
Output: true
```

## Approach
DFS/backtrack from every cell matching the first letter, marking cells as visited temporarily, and un-marking them (backtrack) if that path doesn't lead to a full match.

## Code
```python
def exist(board, word):
    rows, cols = len(board), len(board[0])
    def backtrack(r, c, i):
        if i == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols or board[r][c] != word[i]:
            return False
        temp, board[r][c] = board[r][c], '#'
        found = (backtrack(r+1, c, i+1) or backtrack(r-1, c, i+1) or
                 backtrack(r, c+1, i+1) or backtrack(r, c-1, i+1))
        board[r][c] = temp
        return found
    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True
    return False
```

## Complexity
- **Time:** O(rows·cols·4^L) — L is the word length; from each of rows·cols starting cells, up to 4 directions are explored at each of L steps
- **Space:** O(L) — recursion depth is bounded by the word length L

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

