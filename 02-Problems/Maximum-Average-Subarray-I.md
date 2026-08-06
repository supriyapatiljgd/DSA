---
tags: [problem]
pattern: Sliding-Window
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Maximum Average Subarray I

## Problem
> Given an array and integer k, find the maximum average of any contiguous subarray of length k.

## Examples
```
Input: nums=[1,12,-5,-6,50,3], k=4
Output: 12.75
```

## Approach
Compute the sum of the first window of size k, then slide the window one step at a time, adjusting the sum by removing the leftmost and adding the new rightmost element.

## Code
```python
def findMaxAverage(nums, k):
    window_sum = sum(nums[:k])
    max_sum = window_sum
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i-k]
        max_sum = max(max_sum, window_sum)
    return max_sum / k
```

## Complexity
- **Time:** O(n) — single pass after the initial window sum is computed
- **Space:** O(1) — only a running sum and max tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

