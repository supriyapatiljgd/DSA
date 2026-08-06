---
tags: [problem]
pattern: Two-Pointers
difficulty: Hard
company: Google, Amazon
status: not-started
date: 
---

# Median of Two Sorted Arrays

## Problem
> Given two sorted arrays, find the median of the combined dataset in O(log(m+n)) time.

## Examples
```
Input: nums1=[1,3], nums2=[2]
Output: 2.0
```

## Approach
Binary search on the smaller array to find a partition point such that all elements on the left side are smaller than all elements on the right side across both arrays.

## Code
```python
def findMedianSortedArrays(nums1, nums2):
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    m, n = len(nums1), len(nums2)
    lo, hi = 0, m
    while lo <= hi:
        i = (lo + hi) // 2
        j = (m + n + 1) // 2 - i
        left1 = nums1[i-1] if i > 0 else float('-inf')
        right1 = nums1[i] if i < m else float('inf')
        left2 = nums2[j-1] if j > 0 else float('-inf')
        right2 = nums2[j] if j < n else float('inf')
        if left1 <= right2 and left2 <= right1:
            if (m + n) % 2 == 0:
                return (max(left1, left2) + min(right1, right2)) / 2
            return max(left1, left2)
        elif left1 > right2:
            hi = i - 1
        else:
            lo = i + 1
```

## Complexity
- **Time:** O(log(min(m,n))) — binary search over the smaller array's partition points
- **Space:** O(1) — only a handful of index variables used

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

