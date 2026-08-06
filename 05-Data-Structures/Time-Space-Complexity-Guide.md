# Time & Space Complexity — How to Calculate It

This is the thing interviewers check almost every single time, so it's worth understanding *how* to derive it, not just memorizing answers.

## What Big-O actually means
Big-O describes how the **runtime (or memory) grows as input size (n) grows**, ignoring constants and lower-order terms. It answers: "if I double my input, roughly how much slower does this get?"

| Notation | Name | If n doubles... |
|---|---|---|
| O(1) | Constant | No change |
| O(log n) | Logarithmic | Barely increases |
| O(n) | Linear | Doubles |
| O(n log n) | Linearithmic | Slightly more than doubles |
| O(n²) | Quadratic | Quadruples |
| O(2ⁿ) | Exponential | Explodes |

## How to calculate TIME complexity — step by step
1. **Find the loops.** Each independent loop over the input generally adds a factor of n.
   - One loop over n items → O(n)
   - A loop inside a loop, both over n → O(n²)
   - A loop that cuts the problem in half each time (like binary search) → O(log n)
2. **Multiply nested loops, add sequential loops.**
   ```python
   for i in range(n):        # O(n)
       for j in range(n):     # O(n) nested inside → multiply
           do_something()
   # Total: O(n * n) = O(n²)

   for i in range(n):         # O(n)
       do_something()
   for j in range(n):         # O(n), but sequential not nested → add
       do_something()
   # Total: O(n + n) = O(2n) = O(n)  (drop constants)
   ```
3. **Recursive functions:** use the recurrence relation. A function that calls itself twice on half the input each time (like merge sort) follows T(n) = 2T(n/2) + O(n), which resolves to O(n log n). If unsure, ask Claude to walk through the recurrence for your specific function.
4. **Drop constants and lower-order terms.** O(2n + 100) simplifies to O(n). O(n² + n) simplifies to O(n²) — the n² term dominates as n grows.
5. **Always state the worst case** unless asked otherwise (e.g., hashmap lookup is O(1) average but O(n) worst case with many collisions — mention both if relevant).

## How to calculate SPACE complexity
Space complexity = extra memory your algorithm uses **relative to input size**, not counting the input itself.
- Ask: "what extra data structures am I creating?"
- A few extra variables → O(1) space
- An array/hashmap that grows with input → O(n) space
- A 2D DP table of size n×m → O(n×m) space
- **Recursion counts too:** each recursive call adds a frame to the call stack. A recursive function with depth n uses O(n) space, even if it doesn't create any explicit new arrays.

## Worked example
```python
def two_sum(nums, target):
    seen = {}                      # extra space: grows with input → O(n) space
    for i, num in enumerate(nums): # single loop over n items → O(n) time
        complement = target - num
        if complement in seen:     # hashmap lookup → O(1) average
            return [seen[complement], i]
        seen[num] = i
    return []
```
- **Time:** O(n) — one pass, O(1) work per iteration
- **Space:** O(n) — the `seen` dictionary can grow to hold up to n items

## Common complexities you should recognize instantly
| Pattern | Typical Time |
|---|---|
| Single loop | O(n) |
| Nested loop (both over input) | O(n²) |
| Binary search | O(log n) |
| Sorting | O(n log n) |
| Two pointers / sliding window | O(n) |
| BFS/DFS on a graph | O(V + E) |
| DP with a 2D table | O(n × m) time, O(n × m) space (often reducible) |

## How to answer this in an interview
Don't just state the answer — briefly *derive* it out loud: "I have one loop over n elements, and inside it a hashmap lookup which is O(1) average, so overall this is O(n) time. For space, the hashmap can hold up to n entries, so O(n) space." That derivation is what interviewers are actually listening for.

See [[04-Claude-Workflows/README|Claude Workflows]] → "Complexity Analyzer" prompt to get Claude to check your reasoning on any specific piece of code.
