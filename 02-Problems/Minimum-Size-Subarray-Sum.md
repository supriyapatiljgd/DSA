---
tags: [problem]
pattern: Sliding-Window
difficulty: Medium
company: Amazon
status: not-started
date: 
---

# Minimum Size Subarray Sum

## Problem
> Given an array of positive integers and a target sum, find the minimal length of a contiguous subarray whose sum is >= target.

## Examples
```
Input: target=7, nums=[2,3,1,2,4,3]
Output: 2 ([4,3])
```

## Approach
Sliding window: expand right adding to a running sum, and while the sum meets the target, shrink from the left tracking the minimum window length.

## Code
```python
def minSubArrayLen(target, nums):
    left = total = 0
    result = float('inf')
    for right in range(len(nums)):
        total += nums[right]
        while total >= target:
            result = min(result, right - left + 1)
            total -= nums[left]
            left += 1
    return result if result != float('inf') else 0
```

## Complexity
- **Time:** O(n) — both pointers move forward only, each traversing the array once
- **Space:** O(1) — only a running sum and result tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

