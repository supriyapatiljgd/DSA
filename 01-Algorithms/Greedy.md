---
tags: [algorithm, pattern]
---

# Greedy

## Definition
Make the locally optimal choice at each step, hoping (and, for the right problems, proving) it leads to a globally optimal solution. Faster than DP when it works, but only works when the problem has the **greedy choice property** (a local optimum leads to a global optimum) — otherwise it gives a wrong answer, unlike DP which always explores all options.

## When to recognize it
- Problem asks to **minimize/maximize** something with a straightforward "always pick the best option now" strategy
- Sorting the input first often reveals the greedy strategy
- Keywords: "minimum number of," "maximum number of," "intervals," "scheduling"
- **Warning sign it's NOT greedy:** if picking locally-best sometimes leads to a worse overall answer, it's actually a DP problem instead.

## Template code
```python
# Activity selection - classic greedy pattern
def max_non_overlapping_intervals(intervals):
    intervals.sort(key=lambda x: x[1])  # sort by end time
    count = 0
    last_end = float('-inf')
    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end
    return count
```

## Variations
- Interval scheduling (sort by end time)
- Huffman coding / merging (use a heap)
- Jump game style reachability problems

## Example problems
- [[Merge-Intervals]]
- [[Jump-Game]]

## Claude Explain
*If stuck, ask Claude: "Explain Greedy algorithms as a DSA pattern like I'm preparing for a FAANG interview — include how to tell greedy from DP, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
