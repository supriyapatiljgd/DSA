---
tags: [problem]
pattern: Arrays
difficulty: Medium
company: Amazon, LinkedIn
status: not-started
date: 
---

# Maximum Subarray

## Problem
> Find the contiguous subarray with the largest sum (Kadane's Algorithm).

## Examples
```
Input: nums=[-2,1,-3,4,-1,2,1,-5,4]
Output: 6 (subarray [4,-1,2,1])
```

## Approach
At each index, decide whether to extend the current subarray or start fresh from this element, keeping a running max.

## Code
```python
def maxSubArray(nums):
    max_ending_here = max_so_far = nums[0]
    for num in nums[1:]:
        max_ending_here = max(num, max_ending_here + num)
        max_so_far = max(max_so_far, max_ending_here)
    return max_so_far
```

## Complexity
- **Time:** O(n) — single pass through the array
- **Space:** O(1) — only two running variables tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

