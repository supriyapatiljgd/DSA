---
tags: [problem]
pattern: Arrays
difficulty: Hard
company: Google, Amazon
status: not-started
date: 
---

# Trapping Rain Water

## Problem
> Given an elevation map, compute how much water it can trap after raining.

## Examples
```
Input: height=[0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

## Approach
Use two pointers from both ends, tracking the max height seen from the left and right. Water above any bar is limited by the smaller of the two maxes.

## Code
```python
def trap(height):
    left, right = 0, len(height) - 1
    left_max = right_max = water = 0
    while left < right:
        if height[left] < height[right]:
            left_max = max(left_max, height[left])
            water += left_max - height[left]
            left += 1
        else:
            right_max = max(right_max, height[right])
            water += right_max - height[right]
            right -= 1
    return water
```

## Complexity
- **Time:** O(n) — two pointers each traverse the array once, meeting in the middle
- **Space:** O(1) — only a few running variables, no extra arrays

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

