---
tags: [problem]
pattern: Strings
difficulty: Medium
company: Amazon, Uber
status: not-started
date: 
---

# Group Anagrams

## Problem
> Given an array of strings, group the anagrams together.

## Examples
```
Input: strs=['eat','tea','tan','ate','nat','bat']
Output: [['eat','tea','ate'],['tan','nat'],['bat']]
```

## Approach
Use the sorted version of each string as a hashmap key — anagrams sort to the same key.

## Code
```python
from collections import defaultdict
def groupAnagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)
    return list(groups.values())
```

## Complexity
- **Time:** O(n·k log k) — n strings, each sorted in O(k log k) where k = string length
- **Space:** O(n·k) — storing all n strings grouped in the hashmap

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Strings]]

