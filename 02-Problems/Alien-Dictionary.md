---
tags: [problem]
pattern: Graphs
difficulty: Hard
company: Google, Facebook, Airbnb
status: not-started
date: 
---

# Alien Dictionary

## Problem
> Given a list of words sorted according to an unknown alien alphabet, derive the order of letters in that alphabet.

## Examples
```
Input: words=['wrt','wrf','er','ett','rftt']
Output: 'wertf'
```

## Approach
Compare adjacent words to derive ordering constraints between letters (build a directed graph), then perform a topological sort on the letters.

## Code
```python
from collections import defaultdict, deque
def alienOrder(words):
    graph = defaultdict(set)
    in_degree = {c: 0 for word in words for c in word}
    for w1, w2 in zip(words, words[1:]):
        for c1, c2 in zip(w1, w2):
            if c1 != c2:
                if c2 not in graph[c1]:
                    graph[c1].add(c2)
                    in_degree[c2] += 1
                break
    queue = deque([c for c in in_degree if in_degree[c] == 0])
    order = []
    while queue:
        c = queue.popleft()
        order.append(c)
        for neighbor in graph[c]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    return ''.join(order) if len(order) == len(in_degree) else ''
```

## Complexity
- **Time:** O(C) — C is the total length of all words; comparing adjacent words and building the graph is linear in that total
- **Space:** O(1) — the alphabet has a fixed maximum size (26 letters), so graph and in-degree storage is bounded by a constant

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

