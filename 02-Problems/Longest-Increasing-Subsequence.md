---
tags: [problem]
pattern: Dynamic-Programming
difficulty: Medium
company: Microsoft, Google
status: not-started
date: 
---

# Longest Increasing Subsequence

## Problem
> Given an array, find the length of the longest strictly increasing subsequence.

## Examples
```
Input: nums=[10,9,2,5,3,7,101,18]
Output: 4 ([2,3,7,101])
```

## Approach
Maintain a list representing the smallest tail of increasing subsequences of each length; use binary search to find where each new number fits (patience sorting technique).

## Code
```python
import bisect
def lengthOfLIS(nums):
    tails = []
    for num in nums:
        i = bisect.bisect_left(tails, num)
        if i == len(tails):
            tails.append(num)
        else:
            tails[i] = num
    return len(tails)
```

## Complexity
- **Time:** O(n log n) — binary search (log n) performed for each of the n elements
- **Space:** O(n) — the tails array can grow up to size n

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Dynamic-Programming]]

