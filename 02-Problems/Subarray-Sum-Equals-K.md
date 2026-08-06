---
tags: [problem]
pattern: Hashing
difficulty: Medium
company: Facebook, Google
status: not-started
date: 
---

# Subarray Sum Equals K

## Problem
> Given an array and integer k, find the total number of contiguous subarrays that sum to k.

## Examples
```
Input: nums=[1,1,1], k=2
Output: 2
```

## Approach
Track running prefix sum and a hashmap of how many times each prefix sum has occurred. If (prefix - k) has occurred before, those are valid subarrays.

## Code
```python
from collections import defaultdict
def subarraySum(nums, k):
    counts = defaultdict(int)
    counts[0] = 1
    prefix = total = 0
    for num in nums:
        prefix += num
        total += counts[prefix - k]
        counts[prefix] += 1
    return total
```

## Complexity
- **Time:** O(n) — single pass with O(1) hashmap operations
- **Space:** O(n) — hashmap can store up to n distinct prefix sums

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

