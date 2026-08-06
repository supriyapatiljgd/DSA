---
tags: [problem]
pattern: Two-Pointers
difficulty: Medium
company: Amazon, Bloomberg
status: not-started
date: 
---

# Container With Most Water

## Problem
> Given heights of vertical lines, find two lines that together with the x-axis form the container holding the most water.

## Examples
```
Input: height=[1,8,6,2,5,4,8,3,7]
Output: 49
```

## Approach
Two pointers from both ends; the water held is limited by the shorter line, so always move the pointer at the shorter line inward to look for a taller one.

## Code
```python
def maxArea(height):
    left, right = 0, len(height) - 1
    best = 0
    while left < right:
        best = max(best, (right - left) * min(height[left], height[right]))
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return best
```

## Complexity
- **Time:** O(n) — pointers move inward and meet in the middle, one pass total
- **Space:** O(1) — only a few variables tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]

