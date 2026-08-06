---
tags: [problem]
pattern: Sliding-Window
difficulty: Medium
company: Google
status: not-started
date: 
---

# Max Consecutive Ones III

## Problem
> Given a binary array and integer k, find the max length of a contiguous subarray with at most k zeros flipped to 1.

## Examples
```
Input: nums=[1,1,1,0,0,0,1,1,1,1,0], k=2
Output: 6
```

## Approach
Sliding window tracking count of zeros inside it; shrink from the left whenever zero count exceeds k.

## Code
```python
def longestOnes(nums, k):
    left = zeros = result = 0
    for right in range(len(nums)):
        if nums[right] == 0:
            zeros += 1
        while zeros > k:
            if nums[left] == 0:
                zeros -= 1
            left += 1
        result = max(result, right - left + 1)
    return result
```

## Complexity
- **Time:** O(n) — both pointers traverse the array at most once each
- **Space:** O(1) — only a couple of counters tracked

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

