---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Amazon, Facebook, Bloomberg
status: not-started
date: 
---

# Subsets

## Problem
> Given an array of unique integers, return all possible subsets (the power set).

## Examples
```
Input: nums=[1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

## Approach
At each element, branch into two choices: include it in the current subset, or don't — backtrack after exploring 'include' before trying 'exclude'.

## Code
```python
def subsets(nums):
    result = []
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    backtrack(0, [])
    return result
```

## Complexity
- **Time:** O(n·2ⁿ) — there are 2ⁿ subsets, each taking O(n) to copy into the result
- **Space:** O(n) — recursion depth and the current path are both bounded by n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

