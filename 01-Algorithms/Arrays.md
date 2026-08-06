---
tags: [algorithm, pattern]
---

# Arrays

## Definition
The most basic data structure — a contiguous block of memory holding elements of the same type, accessed by index in O(1) time. Most other patterns (two pointers, sliding window, prefix sums) are built on top of array manipulation.

## When to recognize it
- Any problem involving a sequence of numbers/elements with index-based access
- Keywords: "in-place," "subarray," "rotate," "rearrange"

## Template code
```python
# Prefix sum - common array technique
def prefix_sum(arr):
    prefix = [0] * (len(arr) + 1)
    for i, num in enumerate(arr):
        prefix[i + 1] = prefix[i] + num
    return prefix  # prefix[j] - prefix[i] = sum of arr[i:j]
```

## Variations
- In-place modification (reverse, rotate)
- Prefix sums for range queries
- Kadane's algorithm for max subarray sum

## Example problems
- [[Rotate-Array]]
- [[Maximum-Subarray]]

## Claude Explain
*If stuck, ask Claude: "Explain Arrays as a DSA pattern like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
