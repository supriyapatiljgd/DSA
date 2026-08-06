---
tags: [problem]
pattern: Two-Pointers
difficulty: Easy
company: Google
status: not-started
date: 
---

# Squares of a Sorted Array

## Problem
> Given a sorted array (may include negatives), return an array of the squares, also sorted.

## Examples
```
Input: nums=[-4,-1,0,3,10]
Output: [0,1,9,16,100]
```

## Approach
The largest squares come from the ends (most negative or most positive). Use two pointers from both ends, filling the result array from the back.

## Code
```python
def sortedSquares(nums):
    n = len(nums)
    result = [0] * n
    left, right = 0, n - 1
    for i in range(n - 1, -1, -1):
        if abs(nums[left]) > abs(nums[right]):
            result[i] = nums[left] ** 2
            left += 1
        else:
            result[i] = nums[right] ** 2
            right -= 1
    return result
```

## Complexity
- **Time:** O(n) — each element is placed into the result exactly once
- **Space:** O(n) — a new result array of size n is created

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

