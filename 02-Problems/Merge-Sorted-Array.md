---
tags: [problem]
pattern: Arrays
difficulty: Easy
company: Facebook
status: not-started
date: 
---

# Merge Sorted Array

## Problem
> Merge two sorted arrays nums1 and nums2 into nums1 in-place, where nums1 has extra trailing space.

## Examples
```
Input: nums1=[1,2,3,0,0,0], m=3, nums2=[2,5,6], n=3
Output: [1,2,2,3,5,6]
```

## Approach
Fill nums1 from the back using three pointers — this avoids overwriting values in nums1 that haven't been compared yet.

## Code
```python
def merge(nums1, m, nums2, n):
    i, j, k = m - 1, n - 1, m + n - 1
    while j >= 0:
        if i >= 0 and nums1[i] > nums2[j]:
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1
        k -= 1
```

## Complexity
- **Time:** O(m+n) — each element from both arrays is placed exactly once
- **Space:** O(1) — merged in-place within nums1's existing storage

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

