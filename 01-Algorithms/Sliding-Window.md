---
tags: [algorithm, pattern]
---

# Sliding Window

## Definition
Maintain a "window" (a contiguous subarray/substring defined by two pointers, start and end) that expands and contracts over the input to track a running condition — avoids recomputing from scratch for every subarray (O(n²) → O(n)).

## When to recognize it
- Problem involves a **contiguous subarray or substring**
- Asks for **max/min/longest/shortest** subarray meeting some condition
- Keywords: "substring," "subarray," "consecutive," "at most K," "window of size K"

## Template code
```python
def sliding_window(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum
```

## Variations
- **Fixed-size window**: max sum subarray of size K
- **Variable-size window**: longest substring without repeating characters
- **Window with a hashmap/counter**: minimum window substring, permutation in string

## Example problems
- [[Longest-Substring-Without-Repeating-Characters]]
- [[Minimum-Window-Substring]]
- [[Max-Sum-Subarray-Size-K]]

## Claude Explain
*If stuck, ask Claude: "Explain Sliding Window like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
