---
tags: [problem]
pattern: Arrays
difficulty: Easy
company: Amazon, Google
status: not-started
date: 
---

# Two Sum

## Problem
> Given an array of integers and a target, return indices of the two numbers that add up to target.

## Examples
```
Input: nums=[2,7,11,15], target=9
Output: [0,1]
```

## Approach
Use a hashmap to store each number's index as you scan. For each number, check if its complement (target - num) already exists in the map.

## Code
```python
def twoSum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        if target - num in seen:
            return [seen[target - num], i]
        seen[num] = i
```

## Complexity
- **Time:** O(n) — single pass through the array with O(1) hashmap lookups
- **Space:** O(n) — hashmap can store up to n entries

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Arrays]]

