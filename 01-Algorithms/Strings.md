---
tags: [algorithm, pattern]
---

# Strings

## Definition
Sequences of characters. Many string problems reuse array patterns (two pointers, sliding window) plus string-specific tricks like character counting, reversal, and pattern matching.

## When to recognize it
- Problem involves text, words, or characters
- Keywords: "substring," "anagram," "palindrome," "pattern matching"

## Template code
```python
# Character frequency count - common string technique
from collections import Counter

def is_anagram(s1, s2):
    return Counter(s1) == Counter(s2)
```

## Variations
- Two pointers for palindrome checks
- Sliding window for substring problems
- Hashing for anagram/pattern detection

## Example problems
- [[Valid-Anagram]]
- [[Longest-Palindromic-Substring]]

## Claude Explain
*If stuck, ask Claude: "Explain Strings as a DSA pattern like I'm preparing for a FAANG interview — include when to use it, a code template, and 2 example problems." Paste the response here if you want a second explanation alongside your own notes.*
