---
tags: [problem]
pattern: Arrays
difficulty: Medium
company: Amazon, Microsoft
status: not-started
date: 
---

# Product of Array Except Self

## Problem
> Given an array, return an array where each element is the product of all other elements, without using division.

## Examples
```
Input: nums=[1,2,3,4]
Output: [24,12,8,6]
```

## Approach
Compute prefix products (product of everything to the left) in one pass, then multiply by suffix products (everything to the right) in a second pass.

## Code
```python
def productExceptSelf(nums):
    n = len(nums)
    res = [1] * n
    prefix = 1
    for i in range(n):
        res[i] = prefix
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):
        res[i] *= suffix
        suffix *= nums[i]
    return res
```

## Complexity
- **Time:** O(n) — two linear passes over the array
- **Space:** O(1) — output array doesn't count as extra space; only a couple of running variables used

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

