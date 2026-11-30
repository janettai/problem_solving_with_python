# 12. Strings

## 1. Why This Exists

A string is a list of characters, and most string problems are array problems in disguise: hashing (chapter 6) for anagrams, two pointers (chapter 7) for palindromes, sliding windows (chapter 8) for substrings. What makes strings worth a chapter of their own is three properties that change which technique fits best:

- **The alphabet is small.** Lowercase English has 26 letters. A count of each letter fits in a fixed array of 26, which is faster and simpler than a hash map, and comparing two such arrays is O(26), effectively O(1).
- **Strings are compared and copied a lot**, and both cost time proportional to the length. Slicing a substring makes a copy; comparing two substrings reads them. Code that slices inside a loop is often secretly quadratic (chapter 2).
- **Structure lives in the characters' positions.** Palindromes mirror around a centre; repeated substrings overlap; patterns slide along the text. Exploiting that structure is what turns O(n³) brute forces into O(n²) or O(n) solutions.

This chapter's worked problem, the longest palindromic substring, shows the last point; the variations cover the rest.

## 2. Mental Model

### Strings are arrays you can't change

In Python, `s[i]` reads a character in O(1), `len(s)` is O(1), and `s[i:j]` makes a **new** string of length `j − i`. Strings are immutable: there's no way to change one character in place. So:

- To build a string piece by piece, collect the pieces in a list and join them once (chapter 2 measured `+=` being 280 times slower in one case).
- To modify characters (reverse in place, swap), convert to a list of characters first.
- To compare substrings without copying, compare character by character with indices, or compare their hashes (section 10).

### Small alphabets: count into an array

When characters come from a small known set, map each character to an index (`ord(c) − ord('a')` for lowercase letters) and count into a fixed-size list:

![Letter counts for listen and silent in two arrays of 26 entries; the arrays are equal, so the words are anagrams, found in linear time without sorting](../diagrams/ch12-freq.svg)

Two strings are anagrams exactly when their count arrays are equal. That's O(n) to fill and O(26) to compare, with no sorting and no hashing. The count array is also the right summary for most sliding windows over strings.

### Palindromes have centres

A palindrome reads the same forwards and backwards, so it's symmetric around its middle. For odd lengths ("racecar") the middle is a character; for even lengths ("abba") it's the gap between two characters:

![The string xabbay with a marker on each character (odd centres) and between each pair of characters (even centres); every palindrome has exactly one centre, and there are 2n - 1 of them](../diagrams/ch12-centres.svg)

A string of length n has n character centres and n − 1 gap centres: 2n − 1 in total. Every palindromic substring has exactly one of them. That turns "find palindromes" from "check every substring" into "grow outward from every centre".

## 3. The Pattern

Strings borrow their patterns from earlier chapters, with string-specific details:

| Problem shape | Pattern | String detail |
|---|---|---|
| anagrams, permutations, letter counts | counting (ch 6) | a 26-entry count array instead of a map |
| palindromes | two pointers (ch 7) or expand from centres | odd *and* even centres |
| longest/shortest substring with a property | sliding window (ch 8) | count array as the window summary |
| find a pattern in a text | compare windows | rolling hash for O(1) window comparison |
| parse or transform | one pass, building a list | join once at the end |

**Signals that a problem is "really" an array problem:** the answer is about counts, positions or contiguous pieces, and characters are just values. **Signals that string structure matters:** palindromes, repeated or overlapping substrings, pattern matching.

## 4. Worked Problem

**Longest palindromic substring.** Given a string, return the length of its longest substring that's a palindrome. For `"babad"`, the answer is 3 (`"bab"` or `"aba"`). For `"cbbd"`, it's 2 (`"bb"`). `n` is up to 1,000.

### Brute force

Check every substring:

```text
function longest_palindrome_brute(s):
    best ← 0
    for i from 0 to n − 1:
        for j from i to n − 1:
            if s[i..j] reads the same reversed:
                best ← max(best, j − i + 1)
    return best
```

O(n²) substrings, O(n) to check each: O(n³). With n = 1,000, that's up to a billion character comparisons in the worst case.

### Bottleneck

The checks repeat each other. To know that `s[i..j]` is a palindrome, the brute force compares all its characters, but if we already knew `s[i+1..j−1]` was a palindrome, we'd only need to compare `s[i]` with `s[j]`. Palindromes are built from smaller palindromes by adding a matching pair of characters on the outside. So instead of checking substrings independently, start from the smallest possible palindromes (the centres) and grow them outward one pair at a time.

### Expand around every centre

```text
function expand(s, left, right):
    while left ≥ 0 and right ≤ n − 1 and s[left] = s[right]:
        left ← left − 1
        right ← right + 1
    return right − left − 1                    the length of s[left+1..right−1]

function longest_palindrome(s):
    best ← 0
    for c from 0 to n − 1:
        best ← max(best, expand(s, c, c))       odd lengths: centre on s[c]
        best ← max(best, expand(s, c, c + 1))   even lengths: centre between s[c] and s[c+1]
    return best
```

![Expanding from the centre between the two b's of xabbay: b matches b, a matches a, then x and y differ, so the longest palindrome around this centre is abba](../diagrams/ch12-expand.svg)

The expansion stops at the first mismatch (or the end of the string). Everything strictly between the stopping positions is a palindrome, and it's the longest one with this centre. There are 2n − 1 centres and each expansion is at most O(n), so the total is **O(n²)**, with O(1) extra space.

> **Say it out loud.** "Every palindrome is symmetric around a centre, which is either a character or a gap between two characters. So I try all 2n − 1 centres and expand outward while the characters match. Each expansion is O(n), so it's O(n²) overall with constant extra space."

## 5. Test It

The brute force is the oracle. Random strings over the alphabet `"ab"`, length 0 to 8: with two letters, palindromes of every length are common, which is what we need to exercise. `longest_palindrome` passes 50,000 tries.

The version that forgets even centres fails on the 3rd try with `"bbaabab"` and shrinks, one deletion at a time, to `"bb"`. Section 9.

Edge cases: empty string (0), one character (1), all the same character (n), no repeated characters at all (1), and the answer at the very start or end.

## 6. What the Computer Did

On `"xabbay"`, the eleven centres give:

| centre | expansion | length |
|---|---|---|
| on `x`, `a`, `b`, `b`, `a`, `y` | stops immediately (neighbours differ) | 1 each |
| gaps `x|a`, `a|b`, `b|a`, `a|y` | first pair differs | 0 each |
| gap `b|b` | `bb`, then `abba`, then `x` ≠ `y` | **4** |

Most centres stop after one comparison. Only centres inside a long palindrome expand far. That's why the algorithm is fast on typical strings: on random strings of 8,000 characters over `"ab"` it took 0.0017 s. The O(n²) worst case needs a string where *every* centre expands far, like `"aaaa…a"`: on 8,000 `a`s it took 0.92 s, and that time quadruples with every doubling.

## 7. Why It Works

**Correctness.** Take any palindrome `s[i..j]`. Its centre is position `(i + j) / 2`: a character if the length is odd, a gap if it's even. When the loop reaches that centre, `expand` compares `s[c − k]` with `s[c + k]` (or the even version) for k = 0, 1, 2, …. All of these pairs lie within `s[i..j]` until the expansion passes its ends, and they match because `s[i..j]` is a palindrome. So the expansion reaches at least length `j − i + 1`. And whatever `expand` returns is a palindrome, because it only grew while the outer pair matched. So `best` is at least the longest palindrome's length and never more than a real palindrome's length: it's exactly right.

**Why even centres are needed.** An even-length palindrome has no middle character: its two middle characters are a matching pair, and its centre is the gap between them. Expanding from a character centre always produces odd lengths (1, 3, 5, …). So without gap centres, even-length palindromes are invisible.

**Cost.** 2n − 1 centres, each expansion O(n) at worst: O(n²). There are O(n) algorithms (Manacher's algorithm reuses expansions from earlier centres), but O(n²) with O(1) space is the expected interview answer for n up to a few thousand.

## 8. Measure

| n | brute force | expand around centres |
|---|---|---|
| 250 | 0.003 s | 0.00003 s |
| 500 | 0.014 s | 0.0001 s |
| 1,000 | 0.083 s | 0.0002 s |

The brute force here is faster than its O(n³) suggests at these sizes, because reversing and comparing a slice runs in C. Its growth still shows: about 6 times per doubling, heading toward 8. Expanding around centres on random text grows about twice per doubling, because most expansions stop at once; its O(n²) worst case appears on repetitive text:

| n | random text over `"ab"` | all `"a"` |
|---|---|---|
| 2,000 | 0.0004 s | 0.057 s |
| 4,000 | 0.0008 s | 0.232 s |
| 8,000 | 0.0017 s | 0.920 s |

When you time an algorithm, test its worst case on purpose. Random input often isn't it.

## 9. Break It

**Forgetting even centres:**

![Checking only odd centres on bb finds two palindromes of length 1 and misses bb, which has an even centre between the two characters](../diagrams/ch12-even-bug.svg)

The odd-only version passes `"racecar"`, `"aba"`, and even `"babad"`: every common example has an odd-length answer. The stress tester's shrunk input, `"bb"`, says exactly what's missing: the smallest even palindrome. It's the same lesson as chapter 3's second-largest bug: the bug lives in a category of input (here, even lengths) that hand examples tend to skip.

**Valid palindrome with one deletion.** "Can the string become a palindrome by deleting at most one character?" Two pointers move inward; at the first mismatch, try skipping the left character *or* the right character, and check whether the rest is a palindrome. A version that only tries skipping the left one fails on the 9th try, and shrinks to `"bbc"`: the first mismatch is `b` against `c`; skipping the left `b` leaves `"bc"`, not a palindrome, but skipping the `c` leaves `"bb"`, which is. When there's a choice, the algorithm must try both branches, and the shrunk input is a case where only the branch it skipped works.

## 10. Variations

**Valid palindrome, ignoring punctuation and case.** Two pointers from both ends, skipping characters that aren't letters or digits, comparing in lowercase. "A man, a plan, a canal: Panama" is a palindrome; "race a car" isn't. O(n), O(1) space, no cleaned copy needed.

**Pattern search with a rolling hash (Rabin–Karp).** Find the first occurrence of a pattern of length m in a text of length n. The naive search compares the pattern against every window: O(n × m) in the worst case. A **rolling hash** gives each window a number that can be updated in O(1) as the window slides:

![A rolling hash over a window of three characters: the hash of bcd is computed from the hash of abc by removing a's contribution, multiplying by the base, and adding d](../diagrams/ch12-rolling.svg)

Treat the window as a number in base B (say 256), modulo a large prime M. Sliding one step: subtract the leaving character's contribution (`c × B^(m−1)`), multiply by B, add the new character. Compare the window's hash with the pattern's; only when they're equal, compare the characters to rule out a collision. Expected O(n + m). On the adversarial text `"aaa…a"` with pattern `"aa…ab"` of half its length, the naive search took 8.8 s at n = 40,000 and the rolling hash 0.005 s. (Python's own `str.find` took 0.00002 s: it uses a sophisticated algorithm written in C. Use `in` and `find` in real code; know the rolling hash for problems that compare many substrings, like "longest repeated substring".)

**Anagram windows.** "Find every position where a permutation of `p` starts in `t`." A fixed window of length `len(p)` with a count array, updating two counts per step, plus a running number of letters whose counts match, so each step is O(1).

**String building.** "Compress `aaabcc` to `a3b1c2`", "reverse the words in a sentence": one pass, appending pieces to a list, joining at the end. O(n) instead of the O(n²) of repeated concatenation.

**Encode and decode.** "Encode a list of strings into one string and back", where the strings can contain any character. Prefix each string with its length and a separator (`"5#hello"`): the decoder reads the length, then exactly that many characters, so separators inside the strings can't confuse it.

## 11. Exercises

Solutions are in Appendix C.

1. **Count palindromic substrings.** Count every palindromic substring (by position, so `"aaa"` has 6). Adapt `expand` to count instead of measuring.
2. **Longest palindrome you can build.** Given letters (any order, each used at most once), what's the longest palindrome you can make? *Hint: count; pairs go on both sides, and one odd letter can go in the middle.*
3. **Is it a rotation?** Is `t` a rotation of `s` (`"waterbottle"` and `"erbottlewat"`)? Find a one-line test using string concatenation, and say what it costs.
4. **First occurrence, rolling hash.** Implement Rabin–Karp and stress-test it against `str.find` on random texts and patterns over `"ab"`, including empty patterns and patterns longer than the text.
5. **Minimum deletions for a palindrome.** What's the fewest characters you must delete to make a string a palindrome? Write the brute force. (Chapter 22 solves it efficiently; it's the length minus the longest palindromic *subsequence*.)

## 12. Checkpoint

You should now be able to:

- Treat strings as arrays, and account for the O(length) cost of slicing, copying, comparing and concatenating.
- Use a 26-entry count array for anagram and window problems over small alphabets.
- Find the longest palindromic substring by expanding around all 2n − 1 centres, odd and even.
- Recognize an algorithm's worst-case input (repetitive text for palindromes) and time it deliberately.
- Explain a rolling hash and when it beats direct comparison.

Add to `kit/patterns`:

```text
signal: "palindrome" (substring)
pattern: expand around 2n − 1 centres (odd AND even); two pointers for "is it a palindrome"
example: longest palindromic substring (ch 12)

signal: anagrams / permutations / letter counts over a small alphabet
pattern: fixed count array of 26; compare arrays in O(26)
example: anagram check, anagram windows (ch 12)
```

**Next:** [13. Linked Lists](13-linked-lists.md), the first of the pointer-based structures, where the data is scattered and connected by references instead of sitting in one row.
