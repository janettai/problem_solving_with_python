# 6. Hashing: Remember What You've Seen

## 1. Why This Exists

Chapters 1 and 2 both fixed a slow solution the same way: the brute force kept searching the same data, and a map or set answered "have I seen this?" in one step instead. That move is so common that it deserves a chapter of its own. Whenever a solution asks "is this value somewhere in the data?", "how many times has this appeared?", or "which earlier element goes with this one?", a hash-based structure can usually answer in O(1), turning an O(n) inner loop into a single step.

The two skills here are knowing *why* lookups are O(1), so you know when that holds and when it doesn't, and choosing the **key**: what to store, so that the question you want to ask becomes a lookup. Most hashing problems are solved once the key is right.

## 2. Mental Model

### Turning a value into a position

A list answers "what's at position 5?" instantly, because positions are just offsets in memory. It answers "is 'owl' in here?" slowly, because it has to look everywhere. A **hash table** bridges the two: it turns the *value* into a position.

It does that with a **hash function**, which turns any key into a large integer. The table takes that integer modulo its number of slots, and that's where the key goes:

![Keys are hashed to a slot number: cat goes to slot 3, dog to slot 6, and owl also hashes to 3, finds it taken, and is placed in another slot; lookups repeat the same steps, so with few collisions they take constant time on average](../diagrams/ch06-hash-table.svg)

To look a key up, do the same thing: hash it, go to its slot, and compare. Sometimes two keys want the same slot, a **collision**, as "owl" and "cat" do here. Python's `dict` and `set` then try other slots in a fixed sequence until they find the key or an empty slot. As long as the table has plenty of empty slots, collisions are rare and short, so a lookup touches only a couple of slots on average, however many keys there are. When the table gets too full, it's rebuilt bigger, the same amortized trick as list growth in chapter 2.

That's where "O(1) **on average**" comes from: average over keys, assuming the hash function spreads them evenly. With a pathological set of keys that all collide, every lookup would scan, and hashing degrades to O(n). For the integers and strings in these problems, Python's hash functions spread keys well, and you can treat lookups as O(1).

### Keys must not change

A key is placed by its hash at insertion time. If the key could change afterwards, its hash would change, and it would sit in the wrong slot forever. So Python only allows **immutable** values as keys: numbers, strings, tuples of immutable things, and `frozenset`. A list isn't allowed; using one raises `TypeError: unhashable type: 'list'`. When you need a list-like key, convert it to a tuple.

### Three things hashing remembers

Almost every hashing solution remembers one of three things:

- **Presence** (a set): "have I seen x?" Duplicates, membership, pair existence.
- **Count** (a map from value to count): "how many times have I seen x?" Frequencies, majority, anagrams.
- **Position or partner** (a map from value to index or other data): "where did I see x?" Pair sum, nearby duplicates, first occurrence.

## 3. The Pattern

```text
function solve(A):
    memory ← empty map (or set)
    for each (i, x) in A:
        ask memory a question about x          O(1)
        update memory with x                   O(1)
    return the answer
```

Or, in two passes, when the question needs to see everything first:

```text
    first pass: build memory from all of A
    second pass: answer a question for each x using memory
```

**Signals:**

- The brute force has an inner loop that *searches* for a value.
- The problem talks about duplicates, counts, frequencies, "appears more than", "first unique", "pairs that combine to".
- Things should be grouped by some property ("anagrams", "same pattern").

**The key question:** *what would I need to look up, at each step, to answer immediately?* That determines the key and the value.

## 4. Worked Problem

**Longest consecutive run.** Given an unsorted list of integers, find the length of the longest run of consecutive integers that all appear in the list (in any order). For `[100, 4, 200, 1, 3, 2, 6, 7]`, the values 1, 2, 3 and 4 are all present, so the answer is 4. `n` is up to 10⁵, and the expected cost is O(n).

### Understand and examples

The run is about *values*, not positions: 1, 2, 3, 4 can appear anywhere in the list. Duplicates don't extend a run (`[1, 2, 2, 3]` → 3). An empty list gives 0, and any single value is a run of 1. The constraint explicitly asks for O(n), which rules out sorting.

### Brute force

For each value `x`, count upward: is `x + 1` present? `x + 2`? Stop at the first missing value.

```text
function longest_run_brute(A):
    best ← 0
    for each x in A:
        length ← 1
        while x + length is in A:          scans the list
            length ← length + 1
        best ← max(best, length)
    return best
```

There's a hidden loop (chapter 2): "is in A" on a list scans it. Worse, the `while` loop can run up to n times for each x. For the list `0, 1, …, n − 1` in shuffled order, that's O(n) values × O(n) steps of counting × O(n) per scan = **O(n³)**. At n = 1,000 it took 1.16 s; at 2,000, 9.6 s.

### First bottleneck: searching the list

The repeated work is the membership test. Put the values in a set first:

```text
function longest_run_set(A):
    S ← the set of values in A
    best ← 0
    for each x in S:
        length ← 1
        while x + length is in S:          O(1)
            length ← length + 1
        best ← max(best, length)
    return best
```

Now each test is O(1), but the counting loop is still there. **O(n²)** in the worst case: 0.15 s at n = 4,000, and quadrupling with each doubling.

### Second bottleneck: counting the same run again and again

Watch what happens on the set {1, 2, 3, 4, 5, 6}. Starting from 1, we count up to 6. Starting from 2, we count up to 6 again. From 3, again. Every element inside a run re-walks the rest of the run:

![For the set 1 to 6, counting up from every element costs 21 lookups, a triangle that grows as n squared; counting only from run starts costs 6, one per element](../diagrams/ch06-starts.svg)

It's the triangle of chapter 2. But counting from 2 can never beat counting from 1: any run containing 2 and 1 is longer than the part starting at 2. So only count from the **start** of a run, which is a value whose predecessor `x − 1` is *not* in the set. That's one more O(1) lookup:

```text
function longest_run(A):
    S ← the set of values in A
    best ← 0
    for each x in S:
        if x − 1 is not in S:              x starts a run
            length ← 1
            while x + length is in S:
                length ← length + 1
            best ← max(best, length)
    return best
```

![On a number line, the values 1 to 4 form a run of length 4 and 6 to 7 a run of length 2; only the green run starts (1, 6, 100, 200), whose predecessor is missing, begin a count](../diagrams/ch06-consecutive.svg)

The `while` loop is still inside the `for` loop, so it *looks* quadratic. It isn't, and section 7 explains why.

> **Say it out loud.** "I'll put everything in a set so membership is O(1). Then, for each value that has no predecessor in the set, I count upward. Each value is counted exactly once, by the run it belongs to, so the total is O(n) even though there's a nested loop."

## 5. Test It

The cubic brute force is the oracle, on lists of 0 to 8 values between −5 and 5. That range is narrow on purpose: values close together form runs, and repeats are common (chapter 3, section 8). All three of `longest_run_set`, a sort-based version (sort the distinct values, then scan for consecutive steps, O(n log n)), and `longest_run` pass 50,000 tries.

A tempting variation, "for each x in A whose predecessor is missing, count how many *more* values follow", with the count starting at 0 instead of 1, fails on the first try. It shrinks to `[0]`: the answer is 1, and the variation says 0. It's an off-by-one in the meaning of `length`: does it count the values in the run, or the steps after the first? Write the sentence ("`length` is the number of values in the run so far") and the initial value follows.

Edge cases: empty list (0), one value (1), all equal (`[5, 5, 5]` → 1), negatives (`[−1, 0, 1]` → 3), and one run broken by a single gap.

## 6. What the Computer Did

On `[100, 4, 200, 1, 3, 2, 6, 7]`, the set holds eight values. Here's every value and what the loop does with it (sets don't have a meaningful order, so the loop might visit them in any order; the result is the same):

| x | is x − 1 in S? | action | lookups |
|---|---|---|---|
| 100 | 99: no | count: 101 missing → length 1 | 2 |
| 4 | 3: yes | skip | 1 |
| 200 | 199: no | count: 201 missing → length 1 | 2 |
| 1 | 0: no | count: 2, 3, 4 present, 5 missing → length 4 | 5 |
| 3 | 2: yes | skip | 1 |
| 2 | 1: yes | skip | 1 |
| 6 | 5: no | count: 7 present, 8 missing → length 2 | 3 |
| 7 | 6: yes | skip | 1 |

Sixteen lookups for eight values. The values inside runs (4, 3, 2, 7) cost one lookup each, to discover that they're not starts. Each start costs one lookup per value in its run, plus one for the missing value that ends it.

## 7. Why It Works

**Correctness.** Every run has exactly one start: its smallest value, whose predecessor is missing (otherwise the predecessor would be in the run, and the run would be longer). The loop counts from every start, and counting up from a run's start reaches its full length. So `best` sees every run's length, and the largest wins.

**Cost: why the nested loop is O(n).** Count the total number of times the `while` condition is checked, across the *whole* run of the algorithm, instead of per outer iteration. The `while` loop only runs from a start, and it walks through that start's run. Runs don't overlap, so each value in the set is walked over by exactly one run: its own. Each run's walk also checks one missing value at the end. So the total is at most (number of values) + (number of runs) ≤ 2n checks, plus one `x − 1` check per value. That's O(n) altogether.

This style of argument, **counting the total work across the whole algorithm instead of multiplying the worst case of each loop**, is called aggregate or amortized analysis, and it's the same reasoning that made list `append` O(1) in chapter 2. Nested loops are only O(n²) when the inner loop can do a lot of work for *many* outer iterations. Here, it does a lot of work for few of them, and none for the rest.

## 8. Measure

On a shuffled list of `0, 1, …, n − 1`, the worst case for the two slower versions:

| n | brute force (list) | set, count from every value | sort | set, count from starts |
|---|---|---|---|---|
| 1,000 | 1.16 s | 0.0094 s | 0.00006 s | 0.00004 s |
| 2,000 | 9.58 s | 0.038 s | 0.00011 s | 0.00008 s |
| 4,000 | 75.5 s | 0.152 s | 0.00022 s | 0.00017 s |
| 16,000 | | 2.63 s | | 0.0007 s |
| 100,000 | | | 0.0052 s | 0.0045 s |
| 1,000,000 | | | 0.075 s | 0.066 s |

The brute force grows 8 times per doubling, as cubic predicts. Counting from every value grows 4 times: quadratic. The two good versions grow 2 times. At a million values, the hash version is only slightly faster than sorting (0.066 s against 0.075 s): sorting is O(n log n), but Python's `sorted` runs in C and is very fast, while the hash version runs a Python loop. Both are fine here; the hash version is the one that meets the O(n) requirement, and its advantage grows with n.

## 9. Break It

**The key is the whole design.** Take another classic: **group anagrams**. Given a list of words, group together the words that are anagrams of each other (same letters, same counts, any order). The hashing solution maps each word to a **key** that all its anagrams share, then groups by key in one pass. The natural key is the word's letters in sorted order:

![Each word maps to its sorted letters: eat, tea and ate share the key aet, tan and nat share ant, bat has abt; a map from key to list of words groups the anagrams in one pass](../diagrams/ch06-anagram-keys.svg)

```text
function group_anagrams(words):
    groups ← empty map                  key → list of words
    for each w in words:
        key ← the letters of w, sorted
        append w to groups[key] (starting a new list if absent)
    return the lists in groups
```

The key must have one property: **two words get equal keys if and only if they're anagrams**. "If" makes anagrams land together; "only if" keeps non-anagrams apart. Two plausible shortcuts break the "only if" half:

![Two bad keys for anagram grouping: the set of letters maps aab and abb to the same key, and the sum of letter codes maps bbb and bac to 294; a key must be equal exactly when the words are anagrams](../diagrams/ch06-bad-keys.svg)

- **The set of letters** forgets counts. The stress tester (random words over the alphabet `"ab"`, compared against a brute force that compares letter counts directly) fails on the third try and shrinks to `["abb", "aab"]`, which it puts in one group.
- **The sum of the letter codes** is equal for different letters that happen to add up the same. Over the alphabet `"ab"`, it passes 50,000 tries, because two letters with codes 97 and 98 can't collide in words of up to three letters. Over `"abc"`, it fails on try 47 and shrinks to `["bbb", "bac"]`: 98 + 98 + 98 = 98 + 97 + 99.

The second result is a warning about generators, again: an alphabet that's too small can hide a bug, just as values that are too spread out can. The cure is to think about what a bug needs (here, three different letters) and make sure the generator can produce it.

A key that costs O(k) per word, instead of sorting's O(k log k) for a word of k letters: the tuple of 26 letter counts. It's equal exactly when the counts are equal, which is the definition of an anagram.

## 10. Variations

**First unique character.** Find the first character in a string that appears exactly once. Two passes: count every character, then scan for the first with count 1. Counting in the same pass as searching can't work, because a character's count isn't final until the end.

**Subarray sum equals k.** Count the subarrays that sum to exactly `k`. This combines running state (chapter 5) with a map of counts: it's chapter 9's main problem, and it's a hashing problem at heart.

**Isomorphic strings.** Can the letters of `s` be replaced, consistently, to get `t`? ("egg" → "add" yes, "foo" → "bar" no.) Keep *two* maps, s-letter → t-letter and t-letter → s-letter, because the mapping must work in both directions. With one map, "ab" → "cc" wrongly passes.

**Pair sum on a stream.** Numbers arrive one at a time, and after each one you must say whether any two so far sum to the target. It's chapter 1's one-pass solution, unchanged: it never needed to see the future.

**When not to hash.** If the values are small integers (say, 0 to 1,000), a plain list of counts indexed by value does the same job as a map with no hashing at all. If you need the values in order, or the smallest value above some x, a hash table can't help; that needs sorting (chapter 10) or a heap (chapter 18).

## 11. Exercises

Solutions are in Appendix C.

1. **Intersection.** Return the values that appear in both of two lists, each value once. Then return them with multiplicity (a value appearing twice in both appears twice in the result). What does each version remember?
2. **Longest run, with the run.** Modify `longest_run` to return the run's first value as well as its length. What should happen when two runs tie?
3. **Word pattern.** Given a pattern like `"abba"` and a sentence like `"dog cat cat dog"`, decide whether the words follow the pattern. Which bug does a single map allow, and what's the smallest input that shows it?
4. **Equal-count key.** Group words that have the same *multiset of letter counts*, regardless of which letters (so "aab" and "ccd" group together, since both have one letter twice and another once). Design the key and say why it satisfies "if and only if".
5. **Zero-sum pair count.** Count pairs `i < j` with `A[i] + A[j] = 0` in O(n). Then count pairs where the sum is a multiple of `m`. *Hint: what should the key be?*

## 12. Checkpoint

You should now be able to:

- Explain how a hash table turns a key into a slot, why lookups are O(1) on average, and what makes them degrade.
- Say which values can be keys in Python (immutable ones) and convert a list to a tuple when needed.
- Recognize the three things hashing remembers: presence, counts, positions or partners.
- Design a key that's equal exactly when things are equivalent, and spot keys that fail "only if".
- Prove a nested loop is O(n) by counting total work across the whole algorithm.

Add to `kit/patterns`:

```text
signal: "consecutive values", "appears in the list" (values, not positions)
pattern: set of values; act only at the start of each run (x − 1 missing)
example: longest consecutive run (ch 6)

signal: "group things that are equivalent" (anagrams, same pattern)
pattern: map from canonical key → group; key equal IFF equivalent
example: group anagrams (ch 6)
```

**Next:** [7. Two Pointers](07-two-pointers.md): when the input is sorted, two indices walking toward each other can replace the hash table, using no extra memory at all.
