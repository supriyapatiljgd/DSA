---
tags: [problem]
pattern: Graphs
difficulty: Hard
company: Amazon, Facebook
status: not-started
date: 
---

# Word Ladder

## Problem
> Given a beginWord, endWord, and a word list, find the length of the shortest transformation sequence changing one letter at a time, with each intermediate word in the list.

## Examples
```
Input: beginWord='hit', endWord='cog', wordList=['hot','dot','dog','lot','log','cog']
Output: 5
```

## Approach
Model words as graph nodes; BFS level by level, generating all one-letter-different variations at each step, since BFS guarantees the shortest path in an unweighted graph.

## Code
```python
from collections import deque
def ladderLength(beginWord, endWord, wordList):
    wordSet = set(wordList)
    if endWord not in wordSet:
        return 0
    queue = deque([(beginWord, 1)])
    while queue:
        word, steps = queue.popleft()
        if word == endWord:
            return steps
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word in wordSet:
                    wordSet.remove(next_word)
                    queue.append((next_word, steps + 1))
    return 0
```

## Complexity
- **Time:** O(n·m²) — n words, each generating m possible one-letter variations of length m, m² from string slicing
- **Space:** O(n·m) — the word set and queue scale with the number of words n and their length m

## Claude Review
*Paste your code above into a chat with Claude and ask: "Review this solution for correctness, edge cases, and complexity. Suggest improvements." Paste the response here.*



## Related
- Pattern: [[Graphs]]

