---
tags: [algorithm, pattern]
---

# Backtracking

## Definition
A refined brute-force technique: build a solution incrementally, and as soon as you realize the current path can't lead to a valid solution, "backtrack" (undo the last choice) and try a different path. Used to explore all possible solutions (combinations, permutations, placements) without checking every single one exhaustively.

## When to recognize it
- Problem asks for **all possible** combinations/permutations/subsets/arrangements
- Constraint satisfaction problems (N-Queens, Sudoku)
- Keywords: "all possible," "generate all," "find all combinations/permutations"

## Template code
```python
def backtrack(path, choices, result):
    if is_valid_solution(path):
        result.append(path[:])  # copy the current path
        return
    for choice in choices:
        if not is_valid_choice(path, choice):
            continue
        path.append(choice)          # make choice
        backtrack(path, choices, result)  # explore
        path.pop()                   # undo choice (backtrack)
```

## Variations
- **Subsets/combinations:** include-or-exclude decision at each step
- **Permutations:** track used elements, try all remaining at each position
- **Constraint problems:** N-Queens, Sudoku solver — prune early when a placement is invalid

## Example problems
- [[Subsets]]
- [[N-Queens]]

## Claude Explain
*If stuck, ask Claude: "Explain Backtracking as a DSA pattern like I'm preparing for a FAANG interview — include the general template, when to prune, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
