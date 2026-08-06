---
tags: [problem]
pattern: Two-Pointers
difficulty: Medium
company: Microsoft, Facebook
status: not-started
date: 
---

# Sort Colors

## Problem
> Given an array with values 0, 1, 2 (representing colors), sort it in-place in one pass (Dutch National Flag problem).

## Examples
```
Input: nums=[2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
```

## Approach
Use three pointers: low (boundary for 0s), mid (current element), high (boundary for 2s). Swap elements into place as you scan.

## Code
```python
def sortColors(nums):
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
```

## Complexity
- **Time:** O(n) — single pass, mid pointer moves forward through the whole array
- **Space:** O(1) — sorted in-place with only three index variables

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

