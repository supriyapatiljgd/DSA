---
tags: [problem]
pattern: Hashing
difficulty: Medium
company: Airbnb
status: not-started
date: 
---

# Four Sum II

## Problem
> Given four integer arrays, count tuples (i,j,k,l) such that nums1[i]+nums2[j]+nums3[k]+nums4[l] == 0.

## Examples
```
Input: [1,2],[-2,-1],[-1,2],[0,2]
Output: 2
```

## Approach
Precompute all pairwise sums of the first two arrays in a hashmap, then for each pairwise sum of the last two arrays, look up its negation.

## Code
```python
from collections import defaultdict
def fourSumCount(nums1, nums2, nums3, nums4):
    sums = defaultdict(int)
    for a in nums1:
        for b in nums2:
            sums[a + b] += 1
    count = 0
    for c in nums3:
        for d in nums4:
            count += sums[-(c + d)]
    return count
```

## Complexity
- **Time:** O(n²) — two nested loops over pairs of arrays, each of size n, done twice
- **Space:** O(n²) — hashmap can store up to n² distinct pairwise sums

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

