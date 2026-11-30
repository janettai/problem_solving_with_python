# 9. Prefix Sums

## 1. Why This Exists

Summing a range of a list, `A[i] + A[i+1] + … + A[j]`, takes O(j − i) steps. Do it once and nobody cares. Do it for every subarray, or for ten thousand queries, and it becomes the bottleneck: the same elements get added up again and again, in overlapping ranges.

**Prefix sums** remove that repetition with one pass of preprocessing. Compute the running total at every position once, and the sum of *any* range becomes a single subtraction. It's chapter 1's trade again, memory for time, in its simplest form.

The idea goes further than range queries. Combined with a hash map, prefix sums count the subarrays with a given sum in O(n), including when numbers are negative, which is exactly where the sliding window of chapter 8 failed. Turned around, they become **difference arrays**, which make range *updates* O(1). And they extend to grids.

## 2. Mental Model

### Running totals, shifted by one

Define `P[i]` as the sum of the first `i` elements: `P[0] = 0` (the sum of nothing), `P[1] = A[0]`, `P[2] = A[0] + A[1]`, and so on. `P` has `n + 1` entries.

![The prefix array P of [3, 1, 4, 1, 5, 9] is [0, 3, 4, 8, 9, 14, 23]; the sum of A[2..4] is P[5] minus P[2], 14 minus 4, which is 10](../diagrams/ch09-prefix.svg)

The sum of `A[i..j]` is everything up to `j` minus everything before `i`:

```text
sum of A[i..j] = P[j + 1] − P[i]
```

The shift by one is the part people get wrong. It's there so that `P[0] = 0` can stand for "the sum before position 0", which makes the formula work for ranges that start at the very beginning without a special case. With the shift, "the sum of the first i elements" is always `P[i]`, and a range always uses `P[end + 1]` and `P[start]`.

### Subarrays are differences of prefixes

The more powerful view: every subarray sum is a **difference of two prefix sums**. A subarray ending at position `j` with sum `k` exists exactly when some earlier prefix sum equals `P[j + 1] − k`. That turns "find subarrays with sum k" into "find earlier prefix sums with a particular value", which is a hash-map lookup (chapter 6). It doesn't matter whether the numbers are positive or negative; the subtraction works either way.

## 3. The Pattern

**Range sums:**

```text
P ← a list of n + 1 zeros
for i from 0 to n − 1:
    P[i + 1] ← P[i] + A[i]
then: sum of A[i..j] = P[j + 1] − P[i]
```

**Subarrays with a property of their sum** (prefix sum + map, one pass):

```text
seen ← map containing {0: 1}          or {0: position −1}: the empty prefix
p ← 0
for each (j, x) in A:
    p ← p + x                          p is the sum of A[0..j]
    look up the earlier prefix value(s) that would complete the property
    record p in seen
```

**Signals:**

- Many range-sum queries on a list that doesn't change.
- "Subarray sum equals k", "sum divisible by m", "equal numbers of 0s and 1s": anything that's a condition on a subarray's sum, especially with negative numbers allowed.
- Many range *updates* followed by reading the final values: a difference array.

## 4. Worked Problem

**Subarray sum equals k.** Given a list of integers (possibly negative) and an integer `k`, count the contiguous subarrays whose sum is exactly `k`. For `[1, 2, −1, 2, 1, −3, 3]` with `k = 3`, the answer is 5. `n` is up to 2 × 10⁴, and an O(n) solution is expected.

### Brute force

```text
function count_sum_k_brute(A, k):
    count ← 0
    for i from 0 to n − 1:
        s ← 0
        for j from i to n − 1:
            s ← s + A[j]
            if s = k: count ← count + 1
    return count
```

This is already the improved brute force from chapter 5 (a running sum per start), O(n²). The naive version that re-adds each subarray would be O(n³).

### Why not a window?

It's a contiguous-subarray problem, so chapter 8 comes to mind. But the numbers can be negative, so the condition isn't monotone: extending a window can lower its sum, and the window can't know when to move `left`. We need a different idea.

### Bottleneck and improvement

Fix the end of the subarray at `j`. The brute force tries every start `i ≤ j`. In prefix-sum terms, the subarray `A[i..j]` has sum `P[j + 1] − P[i]`, and we want that to equal `k`, so we're looking for starts with `P[i] = P[j + 1] − k`. The number of good starts is the number of earlier prefix sums equal to `P[j + 1] − k`.

So scan once, keeping a map from each prefix-sum value to **how many times it has appeared so far**. At each position, look up how many earlier prefixes complete a subarray, then record the current prefix:

```text
function count_sum_k(A, k):
    seen ← map with seen[0] = 1         the empty prefix, before position 0
    p ← 0
    count ← 0
    for each x in A:
        p ← p + x
        count ← count + (seen[p − k], or 0 if absent)
        seen[p] ← (seen[p], or 0 if absent) + 1
    return count
```

O(n) time, O(n) extra space. It's chapter 1's pair sum in disguise: there, each number looked for an earlier partner that added up to the target; here, each prefix looks for an earlier prefix that's exactly `k` smaller.

> **Say it out loud.** "A subarray's sum is a difference of two prefix sums. So for each position, the number of subarrays ending there with sum k is the number of earlier prefix sums equal to the current prefix minus k. I keep counts of prefix sums in a hash map, starting with zero seen once for the empty prefix. One pass, O(n)."

## 5. Test It

The oracle is the O(n²) brute force. The generator makes lists of 0 to 8 values from −3 to 3, with `k` from −3 to 3: small values, so that many subarrays hit `k`, and negatives, because negatives are the reason for this approach. `count_sum_k` passes 50,000 tries.

Two bugs, both in the details of the map:

- **Starting with an empty map** instead of `{0: 1}`. It fails on the 4th try and shrinks to `[−3]` with `k = −3`. The answer is 1; the buggy version says 0. Section 9 explains why.
- **Recording `p` before looking up `p − k`.** It fails on the 11th try and shrinks to `[0]` with `k = 0`. The answer is 1; the buggy version says 2. With `k = 0`, the lookup finds the prefix it just recorded, which corresponds to the *empty* subarray from `j + 1` to `j`. Look up first, then record: the same rule as chapter 1.

## 6. What the Computer Did

The scan on the example, one row per element. The map shows the prefix sums seen *before* the current step:

![Step by step, the running prefix sum p, the needed earlier prefix p - 3, how many times it was seen, and the running total; the map starts with 0 seen once, and the final count is 5](../diagrams/ch09-count.svg)

Each "found" entry is a set of subarrays ending at the current element. At the second element, `p = 3` needs an earlier prefix of 0, and the empty prefix provides one: that's the subarray `[1, 2]`, starting at position 0. At the last element, `p = 5` needs 2, which has been seen twice (after `[1, 2, −1]` and after `[1, 2, −1, 2, 1, −3]`), so two subarrays end there: `[2, 1, −3, 3]` and `[3]`. The total, 5, matches the brute force.

## 7. Why It Works

**Invariant:** at the start of the step for position `j`, `seen[v]` is the number of indices `i` in `0..j` with `P[i] = v`. (Those are the prefixes of lengths 0 to j, the possible starts of a subarray ending at `j`.)

- Initially (`j = 0`), the only prefix is the empty one, `P[0] = 0`. So `seen = {0: 1}`. That's why the map can't start empty.
- During the step, `p` becomes `P[j + 1]`. The subarrays ending at `j` are `A[i..j]` for `i` in `0..j`, with sums `P[j + 1] − P[i]`. The number with sum `k` is the number of `i` in `0..j` with `P[i] = p − k`, which is `seen[p − k]` by the invariant.
- Recording `p` afterwards adds `P[j + 1]` to the map, making the invariant true for `j + 1`.

Summing over all `j` counts every subarray with sum `k` exactly once, by its end position.

The order matters for the same reason as in every "look back" scan in this book: the lookup must see only *earlier* prefixes, not the current one. Recording first lets the current prefix pair with itself, which counts an empty subarray.

**Cost:** n steps of O(1) average map work: O(n) time, O(n) space for the map.

## 8. Measure

**Counting subarrays with sum k**, with values from −10 to 10:

| n | brute force, O(n²) | prefix sums + map, O(n) |
|---|---|---|
| 1,000 | 0.012 s | 0.00008 s |
| 2,000 | 0.048 s | 0.00012 s |
| 4,000 | 0.198 s | 0.00024 s |
| 100,000 | | 0.0057 s |
| 1,000,000 | | 0.059 s |

**Range-sum queries.** 10,000 random range queries on a list of 100,000 numbers: summing each range directly took 1.39 s; building `P` once and answering each query with one subtraction took 0.0026 s, including the time to build `P`. That's O(n × q) against O(n + q).

## 9. Break It

**The missing empty prefix.** Here's the shrunk failure for the version that starts with an empty map:

![With an empty starting map, the subarray [-3] with k = -3 is missed, because it needs the empty prefix sum 0 to be counted; starting the map with 0 seen once fixes it](../diagrams/ch09-empty-prefix.svg)

The subarray `[−3]` starts at position 0. Its sum is `P[1] − P[0]`, and `P[0] = 0` is the empty prefix. If the map doesn't contain 0 before the scan begins, every subarray that starts at position 0 is missed. On most random inputs some *other* prefix happens to equal 0 (any subarray of sum 0 at the start creates one), so the bug hides; the shrinker strips that away and leaves a one-element list.

The same mistake appears in every prefix-sum-plus-map problem, with a different value: for "longest subarray with sum k", the map holds the *first position* where each prefix appeared, and it must start with `{0: −1}`, the position just before the list. Whatever the map holds, the empty prefix needs an entry.

**The off-by-one in `P`.** Writing a range sum as `P[j] − P[i]` instead of `P[j + 1] − P[i]` (or building `P` without the leading 0) drops one element from every range. The stress tester catches it immediately; the fix is to decide once that `P[i]` means "the sum of the first i elements" and derive every formula from that sentence.

## 10. Variations

**Subarray sum divisible by m.** Two prefix sums give a sum divisible by `m` exactly when they have the same remainder mod `m`. So the map counts remainders, and each position adds `seen[p mod m]`. Use a remainder that's never negative (Python's `%` already gives one for positive `m`; in some languages you must adjust). Stress-tested on 30,000 random lists with negatives.

**Longest subarray with equal numbers of 0s and 1s.** Replace each 0 with −1; the problem becomes "longest subarray with sum 0". The map holds the *first* position each prefix value appeared (starting with `{0: −1}`), and a repeated prefix value at position `j` gives a candidate length `j − first[p]`. Store only the first position: a later one would give a shorter subarray.

**2-D range sums.** For a grid, let `P[r][c]` be the sum of the rectangle from the top-left corner to just before `(r, c)`. Any rectangle's sum comes from four corners, by inclusion and exclusion:

![A 2-D range sum by inclusion and exclusion: the prefix rectangle to the wanted bottom-right corner, minus the strip above, minus the strip to the left, plus the top-left corner that was subtracted twice](../diagrams/ch09-2d.svg)

Building `P` uses the same picture: `P[r+1][c+1] = G[r][c] + P[r][c+1] + P[r+1][c] − P[r][c]`. Stress-tested against summing the rectangle directly on 30,000 random grids and rectangles.

**Difference arrays: range updates.** The reverse problem: many updates of the form "add v to every element from l to r", then read the final list. Applying each update directly is O(length). Instead, record `+v` at position `l` and `−v` at position `r + 1` in a difference array `D`; the final list is the running sum of `D`:

![Two range updates recorded in a difference array as +5 at 1 and -5 at 4, +2 at 2 and -2 at 6; the running sum of D gives the final array [0, 5, 7, 7, 2, 2]](../diagrams/ch09-diff.svg)

Each update is O(1), and one O(n) pass at the end rebuilds everything. Prefix sums turn many range *queries* into subtractions; difference arrays turn many range *updates* into two writes each. Stress-tested on 30,000 random update lists.

**Product of everything except self.** Prefix products from the left and suffix products from the right; the answer at `i` is the product of the prefix before `i` and the suffix after it. No division needed (chapter 5, exercise 5).

## 11. Exercises

Solutions are in Appendix C.

1. **Pivot index.** Find a position where the sum of everything to its left equals the sum of everything to its right. One pass after computing the total, O(1) extra space.
2. **Longest subarray with sum k.** Return the length of the longest subarray with sum exactly `k` (negatives allowed). What should the map store, and what's its initial entry?
3. **Count subarrays with odd sum.** Use the parity of prefix sums. How many distinct keys does the map need?
4. **Car pooling.** Trips are `(passengers, from, to)`; a car has a capacity. Can it make every trip? Model it as range updates on a difference array over positions.
5. **Matrix block sums.** For each cell of a grid, compute the sum of the square of side `2r + 1` centred on it (clipped at the edges), in O(rows × columns) total, using 2-D prefix sums.

## 12. Checkpoint

You should now be able to:

- Build a prefix-sum array with the leading zero and answer range sums with `P[j + 1] − P[i]`.
- See every subarray sum as a difference of two prefix sums, and turn "subarrays with sum k" into a map lookup.
- Start the map with the empty prefix (`{0: 1}` for counts, `{0: −1}` for first positions), and explain why.
- Look up before recording, so a prefix never pairs with itself.
- Use remainders as keys for divisibility, 2-D prefix sums for rectangles, and difference arrays for range updates.
- Choose prefix sums over a sliding window when negative numbers break monotonicity.

Add to `kit/patterns`:

```text
signal: "count/longest subarray with sum k" (negatives allowed), "divisible by m"
pattern: running prefix sum + map of earlier prefixes; map starts with the empty prefix
example: subarray sum equals k (ch 9)

signal: many range queries / many range updates on a fixed list
pattern: prefix sums (queries) / difference array (updates)
example: range sums, range additions (ch 9)
```

**Next:** [10. Sorting as a Tool](10-sorting-as-a-tool.md): what putting the data in order buys you, from grouping and greedy choices to the interval problems that are almost impossible without it.
