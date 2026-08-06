---
tags: [problem]
pattern: Two Pointers
difficulty: Medium
company: Amazon, Google
status: solved
date: 2026-08-03
---

# Two Sum II - Input Array Is Sorted

## Problem
> Given a 1-indexed sorted array of integers, find two numbers that add up to a target. Return the indices (1-indexed).

## Examples
```
Input: numbers = [2,7,11,15], target = 9
Output: [1,2]
Explanation: 2 + 7 = 9, so indices 1 and 2
```

## Approach
Since the array is sorted, use two pointers starting at both ends. If the sum is too big, move the right pointer left. If too small, move the left pointer right.

## Code
```python
def twoSum(numbers, target):
    left, right = 0, len(numbers) - 1
    while left < right:
        current = numbers[left] + numbers[right]
        if current == target:
            return [left + 1, right + 1]
        elif current < target:
            left += 1
        else:
            right -= 1
    return [-1, -1]
```

## Complexity
- **Time:** O(n)
- **Space:** O(1)

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Two-Pointers]]
- Similar problems: [[3Sum]], [[Container-With-Most-Water]]
