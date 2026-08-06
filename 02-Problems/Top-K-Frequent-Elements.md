---
tags: [problem]
pattern: Hashing
difficulty: Medium
company: Amazon, Facebook
status: not-started
date: 
---

# Top K Frequent Elements

## Problem
> Given an array, return the k most frequent elements.

## Examples
```
Input: nums=[1,1,1,2,2,3], k=2
Output: [1,2]
```

## Approach
Count frequencies with a hashmap, then use a heap (or bucket sort) to extract the top k frequent values.

## Code
```python
from collections import Counter
import heapq
def topKFrequent(nums, k):
    counts = Counter(nums)
    return heapq.nlargest(k, counts.keys(), key=counts.get)
```

## Complexity
- **Time:** O(n log k) — counting is O(n), heap operations for top-k are O(n log k)
- **Space:** O(n) — the counter can hold up to n distinct elements

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

