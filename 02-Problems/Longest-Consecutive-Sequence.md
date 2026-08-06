---
tags: [problem]
pattern: Hashing
difficulty: Hard
company: Google, Amazon
status: not-started
date: 
---

# Longest Consecutive Sequence

## Problem
> Given an unsorted array, find the length of the longest consecutive elements sequence, in O(n) time.

## Examples
```
Input: nums=[100,4,200,1,3,2]
Output: 4 (1,2,3,4)
```

## Approach
Put all numbers in a set. For each number that is the start of a sequence (no num-1 in the set), count forward how long the consecutive run is.

## Code
```python
def longestConsecutive(nums):
    num_set = set(nums)
    longest = 0
    for num in num_set:
        if num - 1 not in num_set:
            length = 1
            while num + length in num_set:
                length += 1
            longest = max(longest, length)
    return longest
```

## Complexity
- **Time:** O(n) — each number is only ever extended from as the start of a sequence once across the whole run of the algorithm, so total work is linear despite the nested-looking loop
- **Space:** O(n) — the set holds all n numbers

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Hashing]]

