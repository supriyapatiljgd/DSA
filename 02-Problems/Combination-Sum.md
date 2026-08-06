---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Amazon, Snapchat
status: not-started
date: 
---

# Combination Sum

## Problem
> Given distinct candidate numbers and a target, find all unique combinations that sum to the target (numbers can be reused).

## Examples
```
Input: candidates=[2,3,6,7], target=7
Output: [[2,2,3],[7]]
```

## Approach
At each step, try including the current candidate (allowing reuse by not advancing the index) or moving to the next candidate; backtrack when the running sum exceeds the target.

## Code
```python
def combinationSum(candidates, target):
    result = []
    def backtrack(start, path, remaining):
        if remaining == 0:
            result.append(path[:])
            return
        if remaining < 0:
            return
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, path, remaining - candidates[i])
            path.pop()
    backtrack(0, [], target)
    return result
```

## Complexity
- **Time:** O(2^target) — in the worst case, exponential branching occurs from repeatedly choosing the smallest candidate
- **Space:** O(target) — recursion depth is bounded by target divided by the smallest candidate value

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

