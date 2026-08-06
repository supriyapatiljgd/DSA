---
tags: [problem]
pattern: Arrays
difficulty: Easy
company: Amazon
status: not-started
date: 
---

# Contains Duplicate

## Problem
> Given an array, return true if any value appears at least twice.

## Examples
```
Input: nums=[1,2,3,1]
Output: true
```

## Approach
Add each number to a set; if a number is already in the set, a duplicate exists.

## Code
```python
def containsDuplicate(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

## Complexity
- **Time:** O(n) — single pass with O(1) set operations
- **Space:** O(n) — set can grow to hold all n elements

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

