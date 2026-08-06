---
tags: [problem]
pattern: Arrays
difficulty: Medium
company: Microsoft, Amazon
status: not-started
date: 
---

# Rotate Array

## Problem
> Rotate an array to the right by k steps, in-place.

## Examples
```
Input: nums=[1,2,3,4,5,6,7], k=3
Output: [5,6,7,1,2,3,4]
```

## Approach
Reverse the whole array, then reverse the first k elements, then reverse the rest — three reversals produce the rotation in-place.

## Code
```python
def rotate(nums, k):
    n = len(nums)
    k %= n
    def reverse(l, r):
        while l < r:
            nums[l], nums[r] = nums[r], nums[l]
            l += 1
            r -= 1
    reverse(0, n - 1)
    reverse(0, k - 1)
    reverse(k, n - 1)
```

## Complexity
- **Time:** O(n) — three passes, each touching at most n elements, still linear overall
- **Space:** O(1) — reversal done in-place, no extra array

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

