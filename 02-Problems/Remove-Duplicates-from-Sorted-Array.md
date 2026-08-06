---
tags: [problem]
pattern: Two-Pointers
difficulty: Easy
company: Facebook
status: not-started
date: 
---

# Remove Duplicates from Sorted Array

## Problem
> Given a sorted array, remove duplicates in-place so each element appears once, and return the new length.

## Examples
```
Input: nums=[1,1,2]
Output: 2, nums=[1,2,...]
```

## Approach
Use a slow pointer for the position of the last unique element, and a fast pointer to scan forward; when a new value is found, copy it to the slow pointer's next slot.

## Code
```python
def removeDuplicates(nums):
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

## Complexity
- **Time:** O(n) — single pass with the fast pointer
- **Space:** O(1) — modified in-place, no extra array

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

