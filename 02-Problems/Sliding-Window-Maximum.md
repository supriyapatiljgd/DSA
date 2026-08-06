---
tags: [problem]
pattern: Sliding-Window
difficulty: Hard
company: Amazon, Google
status: not-started
date: 
---

# Sliding Window Maximum

## Problem
> Given an array and window size k, return the maximum value in each sliding window as it moves across the array.

## Examples
```
Input: nums=[1,3,-1,-3,5,3,6,7], k=3
Output: [3,3,5,5,6,7]
```

## Approach
Use a monotonic decreasing deque of indices — front always holds the index of the current window's max. Pop smaller elements from the back before adding new ones, and remove indices that fall out of the window from the front.

## Code
```python
from collections import deque
def maxSlidingWindow(nums, k):
    dq = deque()
    result = []
    for i, num in enumerate(nums):
        while dq and nums[dq[-1]] < num:
            dq.pop()
        dq.append(i)
        if dq[0] == i - k:
            dq.popleft()
        if i >= k - 1:
            result.append(nums[dq[0]])
    return result
```

## Complexity
- **Time:** O(n) — each index is added and removed from the deque at most once, so total work is linear
- **Space:** O(k) — the deque holds at most k indices at a time

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

