---
tags: [problem]
pattern: Two-Pointers
difficulty: Medium
company: Amazon, Facebook
status: not-started
date: 
---

# 3Sum

## Problem
> Given an array, find all unique triplets that sum to zero.

## Examples
```
Input: nums=[-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
```

## Approach
Sort the array. Fix one number, then use two pointers on the remaining sorted portion to find pairs that sum to its negation, skipping duplicates.

## Code
```python
def threeSum(nums):
    nums.sort()
    result = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i-1]:
            continue
        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total < 0:
                left += 1
            elif total > 0:
                right -= 1
            else:
                result.append([nums[i], nums[left], nums[right]])
                while left < right and nums[left] == nums[left+1]:
                    left += 1
                left += 1
                right -= 1
    return result
```

## Complexity
- **Time:** O(n²) — sorting is O(n log n), then a loop of n with an inner two-pointer scan of O(n) dominates at O(n²)
- **Space:** O(1) — in-place aside from the output list, not counting sort's internal space

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

