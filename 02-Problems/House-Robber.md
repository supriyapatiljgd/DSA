---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Medium
company: Amazon, Google
status: not-started
date: 
---

# House Robber

## Problem
> Given houses with money amounts, find the max amount you can rob without robbing two adjacent houses.

## Examples
```
Input: nums=[2,7,9,3,1]
Output: 12 (rob houses 2, 9, 1)
```

## Approach
dp[i] = max money robbable up to house i = max(skip house i i.e. dp[i-1], rob house i i.e. dp[i-2] + nums[i]).

## Code
```python
def rob(nums):
    prev, curr = 0, 0
    for num in nums:
        prev, curr = curr, max(curr, prev + num)
    return curr
```

## Complexity
- **Time:** O(n) — single pass through the houses
- **Space:** O(1) — only two running variables tracked instead of a full DP array

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

