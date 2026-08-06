---
tags: [algorithm, pattern]
---

# Hashing

## Definition
Using a hash map/set to store and look up values in O(1) average time. Trades space for speed — turns O(n²) "check every pair" problems into O(n) single-pass problems.

## When to recognize it
- Need to check "have I seen this before?" quickly
- Need to count frequency of elements
- Need O(1) lookups instead of scanning
- Keywords: "duplicate," "frequency," "pairs that sum to," "first unique"

## Template code
```python
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

## Variations
- HashSet for existence checks (duplicates, cycles)
- HashMap for frequency counting
- HashMap for index tracking (two sum style)

## Example problems
- [[Two-Sum]]
- [[Group-Anagrams]]

## Claude Explain
*If stuck, ask Claude: "Explain Hashing as a DSA pattern like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
