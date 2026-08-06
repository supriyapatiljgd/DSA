---
tags: [problem]
pattern: Backtracking
difficulty: Medium
company: Facebook
status: not-started
date: 
---

# Subsets II

## Problem
> Given an array that may contain duplicates, return all possible unique subsets.

## Examples
```
Input: nums=[1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
```

## Approach
Sort the array first so duplicates are adjacent, then skip over duplicate values at the same recursion depth to avoid generating duplicate subsets.

## Code
```python
def subsetsWithDup(nums):
    nums.sort()
    result = []
    def backtrack(start, path):
        result.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i-1]:
                continue
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    backtrack(0, [])
    return result
```

## Complexity
- **Time:** O(n·2ⁿ) — up to 2ⁿ subsets in the worst case (no duplicates), each taking O(n) to copy
- **Space:** O(n) — recursion depth and the current path are both bounded by n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Backtracking]]

