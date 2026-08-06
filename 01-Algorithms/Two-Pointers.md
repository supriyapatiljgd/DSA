---
tags: [algorithm, pattern]
---

# Two Pointers

## Definition
A technique using two index variables that move through a data structure (usually an array or string) in coordination — either toward each other, in the same direction at different speeds, or from different starting points — to avoid nested loops (O(n²) → O(n)).

## When to recognize it
- Array or string is **sorted** (or can be sorted)
- Looking for a **pair or triplet** that satisfies a condition (sum, difference)
- Need to compare elements from **both ends** of a structure
- Palindrome checks
- Removing duplicates in-place

## Template code
```python
def two_pointer_pattern(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        current_sum = arr[left] + arr[right]
        if current_sum == target:
            return [left, right]
        elif current_sum < target:
            left += 1
        else:
            right -= 1
    return [-1, -1]
```

## Variations
- **Opposite ends** (converging): two sum on sorted array, palindrome check
- **Same direction** (fast/slow): remove duplicates, cycle detection (Floyd's)
- **Fixed distance apart**: nth node from end in linked list

## Example problems
- [[Two-Sum-II-Sorted]]
- [[Valid-Palindrome]]
- [[Container-With-Most-Water]]

## Claude Explain
*If stuck, ask Claude: "Explain Two Pointers like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
