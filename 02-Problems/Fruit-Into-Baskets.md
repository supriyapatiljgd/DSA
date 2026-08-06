---
tags: [problem]
pattern: Sliding-Window
difficulty: Medium
company: Amazon
status: not-started
date: 
---

# Fruit Into Baskets

## Problem
> Given an array of fruit types, find the longest subarray containing at most 2 distinct fruit types.

## Examples
```
Input: fruits=[1,2,1]
Output: 3
```

## Approach
Sliding window with a frequency map of fruit types in the window; shrink from the left when there are more than 2 distinct types.

## Code
```python
from collections import defaultdict
def totalFruit(fruits):
    counts = defaultdict(int)
    left = result = 0
    for right in range(len(fruits)):
        counts[fruits[right]] += 1
        while len(counts) > 2:
            counts[fruits[left]] -= 1
            if counts[fruits[left]] == 0:
                del counts[fruits[left]]
            left += 1
        result = max(result, right - left + 1)
    return result
```

## Complexity
- **Time:** O(n) — both pointers traverse the array at most once each
- **Space:** O(1) — the map holds at most 3 fruit types at any time before shrinking

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Sliding-Window]]

