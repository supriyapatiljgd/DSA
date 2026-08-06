---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Amazon, Microsoft
status: not-started
date: 
---

# Permutations

## Problem
> Given an array of unique integers, return all possible permutations.

## Examples
```
Input: nums=[1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

## Approach
At each recursion level, try placing each unused number next in the current path, marking it used, then backtrack to try the next option.

## Code
```python
def permute(nums):
    result = []
    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return
        for i, num in enumerate(nums):
            if used[i]:
                continue
            used[i] = True
            path.append(num)
            backtrack(path, used)
            path.pop()
            used[i] = False
    backtrack([], [False] * len(nums))
    return result
```

## Complexity
- **Time:** O(n·n!) — there are n! permutations, each taking O(n) to build and copy
- **Space:** O(n) — recursion depth and the used/path arrays are all bounded by n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

