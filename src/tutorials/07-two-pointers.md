# 7. Two Pointers

## 1. Why This Exists

Hashing makes searches fast by spending memory. Sometimes there's a better deal available: if the input is **sorted**, or can be sorted, two indices moving through it can do the same search with no extra memory, and often more simply. That's the **two pointers** pattern.

It comes in two shapes. In the first, the pointers start at opposite ends and walk toward each other, each step ruling out one element for good. That solves pair problems on sorted data: pair sum, three sum, the container that holds the most water. In the second, both pointers move in the same direction, one reading and one writing, which lets you filter or rearrange a list in place: remove duplicates, move zeros to the end, merge two sorted lists.

What makes two pointers worth a chapter is the *argument*. Moving a pointer throws away part of the search space without looking at it. That's only safe if you can say why nothing you threw away could have been the answer, and the argument is what turns "it seems to work" into "it works".

## 2. Mental Model

### Opposite ends: a shrinking window of candidates

Take chapter 1's pair sum, but on a **sorted** list. Put `lo` at the start and `hi` at the end. Look at `A[lo] + A[hi]`:

- If it's the target, done.
- If it's **too big**, the largest element `A[hi]` can't be in any answer: even paired with the smallest remaining element it's too big, and every other partner is larger. Move `hi` left.
- If it's **too small**, the smallest element `A[lo]` can't be in any answer, by the mirror argument. Move `lo` right.

![Two pointers on the sorted list [1, 2, 4, 6, 8, 11] with target 10: 1 + 11 is too big so hi moves left, 1 + 8 is too small so lo moves right, 2 + 8 is 10](../diagrams/ch07-sorted-pair.svg)

Each step rules out one element permanently, so after at most `n − 1` steps the pointers meet: O(n) time and O(1) extra memory.

### The picture behind the argument

Chapter 1 drew the brute force as a grid of all pair sums. On a sorted list, that grid has structure: values increase along every row (to the right) and down every column. The two-pointer search starts at the top-right corner of the triangle, and each comparison deletes a whole row or a whole column:

![In the grid of pair sums for a sorted list, each comparison at the current corner rules out an entire column (when the sum is too big) or an entire row (when it is too small), so the search takes at most n steps](../diagrams/ch07-elimination.svg)

At `(0, 5)`, the sum 12 is too big. Every other cell in column 5 is further down, with a bigger row value, so it's even bigger: the whole column goes. At `(0, 4)`, 9 is too small, and every other cell in row 0 is further left, so it's even smaller: the whole row goes. The brute force checks every cell; two pointers walk a path along the boundary between "too small" and "too big", deleting a line of cells at each step.

### Same direction: read and write

The second shape uses two indices that both move left to right. The **read** pointer `r` visits every element. The **write** pointer `w` marks the end of the part of the list you've decided to keep. When `A[r]` should be kept, copy it to `A[w]` and advance `w`. Everything before `w` is the finished output, built in place over the input.

## 3. The Pattern

**Opposite ends:**

```text
lo ← 0
hi ← n − 1
while lo < hi:
    look at A[lo] and A[hi]
    if they're the answer: record it (and stop, or keep going)
    else if A[lo] can't be in any answer: lo ← lo + 1
    else: hi ← hi − 1                        A[hi] can't be in any answer
```

**Same direction:**

```text
w ← 0
for r from 0 to n − 1:
    if A[r] should be kept:
        A[w] ← A[r]
        w ← w + 1
the result is A[0..w − 1]
```

**Signals:**

- The input is sorted, or sorting it doesn't lose anything the problem needs (positions, for example).
- Pairs or triples combine to a target, or "closest to a target".
- The problem says "in place" or "O(1) extra space".
- Two sorted sequences must be merged or compared.

**The obligation:** for opposite ends, write down why the element you discard can't be part of any answer. If you can't, the pattern doesn't apply, or you've got the move backwards.

## 4. Worked Problem

**Three sum.** Given a list of integers, find all *distinct* triples of values `(a, b, c)` from three different positions with `a + b + c = 0`. "Distinct" means the same triple of values shouldn't be listed twice, even if it can be formed from different positions. For `[−1, 0, 1, 2, −1, −4]`, the answer is `(−1, −1, 2)` and `(−1, 0, 1)`. `n` is up to 3,000.

### Understand and examples

The output is a set of value triples, not positions. `[0, 0, 0]` → `(0, 0, 0)`. `[0, 0]` → nothing (needs three positions). `[−1, −1, 2, 2]` → just `(−1, −1, 2)`, listed once even though two different 2s could complete it. Constraint: 3,000, so O(n²) is affordable (9 million steps) and O(n³) isn't (27 billion).

### Brute force

Try every triple of positions, and collect the sorted value triples that sum to zero in a set, so duplicates collapse:

```text
function three_sum_brute(A):
    found ← empty set
    for each i < j < k:
        if A[i] + A[j] + A[k] = 0:
            add (A[i], A[j], A[k]) sorted to found
    return found
```

O(n³), and obviously correct, so it's the oracle.

### Bottleneck and improvement

Fix the first element `A[i]`. Then the problem is: find pairs among the remaining elements that sum to `−A[i]`. That's pair sum, which we can do in O(n). Running an O(n) pair search for each of n values of `i` gives O(n²).

Which pair search? Chapter 1's hash version would work. But if we **sort the list first**, two things improve. The pair search becomes two pointers, with no extra memory. And duplicates become easy to handle, because equal values sit next to each other.

```text
function three_sum(A):
    sort A
    result ← empty list
    for i from 0 to n − 3:
        if i > 0 and A[i] = A[i − 1]:
            continue                            same first value as last time
        lo ← i + 1
        hi ← n − 1
        while lo < hi:
            s ← A[i] + A[lo] + A[hi]
            if s < 0:
                lo ← lo + 1
            else if s > 0:
                hi ← hi − 1
            else:
                append (A[i], A[lo], A[hi]) to result
                lo ← lo + 1
                hi ← hi − 1
                while lo < hi and A[lo] = A[lo − 1]:
                    lo ← lo + 1                 skip repeats of the middle value
    return result
```

![Three sum on the sorted list [-4, -1, -1, 0, 1, 2]: fix each value in turn and search the rest with two pointers for the remaining sum, skipping a fixed value equal to the previous one; the answers are (-1, -1, 2) and (-1, 0, 1)](../diagrams/ch07-three-sum.svg)

Two skips prevent duplicate triples. The first skips a fixed value equal to the previous fixed value: any triple it could find, the previous one already found. The second, after recording a triple, moves `lo` past copies of the middle value: the same middle value would need the same third value, giving the same triple again.

Notice that the search keeps going after finding a triple. For a fixed `i`, there can be several pairs (here, `(−1, 2)` and `(0, 1)` for `i = 1`). Moving both pointers inward after a match is safe: with `A[lo]` fixed, only one value of `A[hi]` completes it, and we've used it.

> **Say it out loud.** "I'll sort, then fix each element as the first of the triple and find pairs in the rest summing to its negative, with two pointers. That's O(n²) overall, which fits n = 3,000. To avoid duplicate triples, I skip a fixed value equal to the previous one, and after each match I skip repeats of the middle value."

## 5. Test It

The oracle is the brute force; the generator makes lists of 0 to 8 values between −4 and 4 (narrow, so repeated values and zero sums are common). The agreement check compares the *sorted lists of triples*, so order doesn't matter. `three_sum` passes 50,000 tries.

The duplicate handling is where people go wrong, and the stress tester catches each version quickly:

- **Comparing with the next element instead of the previous one** ("skip if `A[i] = A[i + 1]`"). It fails on try 8 and shrinks to `[−1, 2, −1]`. Sorted, that's `[−1, −1, 2]`. At `i = 0`, it sees that `A[1]` is also −1 and skips, so it never fixes the *first* −1 as the start of a triple, and `(−1, −1, 2)` needs both −1s. The answer is missed.
- **Forgetting to skip repeats of the middle value.** It fails on try 32 and shrinks to `[0, 0, 3, 3, −3]`, reporting `(−3, 0, 3)` twice.
- **Stopping after the first match for each `i`** (a `stop` where there should be "keep going"). It fails on try 49 and shrinks to `[0, 4, 3, −4, 1]`, finding `(−4, 0, 4)` but missing `(−4, 1, 3)`.

Each shrunk input is a two-line explanation of its bug. The first one also shows why "previous, not next" isn't a style choice: skipping on the previous value means the *first* copy of each value always gets its turn.

## 6. What the Computer Did

The read/write shape, on the classic in-place problem: **remove duplicates from a sorted list**, keeping one copy of each value, in place, and return how many remain.

```text
function dedupe_sorted(A):
    if A is empty: return 0
    w ← 1                                   A[0..w − 1] is the kept part
    for r from 1 to n − 1:
        if A[r] ≠ A[w − 1]:
            A[w] ← A[r]
            w ← w + 1
    return w
```

![Removing duplicates from a sorted list in place: a read pointer visits every element and a write pointer marks the end of the kept prefix; new values are copied to the write position, repeats are skipped, leaving [1, 2, 3, 4]](../diagrams/ch07-read-write.svg)

The green prefix grows only when `r` finds a value different from the last kept one. Because the list is sorted, "different from the last kept value" means "not seen before". The cells after `w` still hold leftovers (`3, 3, 4` at the end); they're not part of the result, and the function returns `w` to say where the result ends. Stress-tested on 50,000 sorted random lists against "sorted distinct values".

## 7. Why It Works

**Pair sum on a sorted list.** The invariant: *if a valid pair exists, one exists with both positions in `lo..hi`.*

- Initially, `lo..hi` is the whole list. True.
- If `A[lo] + A[hi] > target`: for any other position `k` in `lo..hi`, `A[k] ≥ A[lo]`, so `A[k] + A[hi] ≥ A[lo] + A[hi] > target`. No pair in range uses position `hi`. Removing it keeps the invariant.
- If `A[lo] + A[hi] < target`: symmetrically, for any `k` in range, `A[lo] + A[k] ≤ A[lo] + A[hi] < target`, so no pair in range uses `lo`. Removing it keeps the invariant.
- The range shrinks by one each step, so the loop ends. If it ends without finding a pair, the range has fewer than two positions, so by the invariant no pair exists.

That's the grid picture in words: each case is a deleted row or column.

**Three sum.** For each fixed `i`, the inner loop is pair sum on `A[i+1..n−1]` with target `−A[i]`, extended to find *all* pairs: after a match at `(lo, hi)`, no other pair in range uses `lo`'s value with a different partner value, and none uses `hi`'s value with a different one, so both pointers can move. The duplicate skips only remove triples that are equal, as values, to ones already listed. And every triple is found when `i` is the position of its smallest value's *first* copy among the candidates, which the "previous, not next" skip guarantees is never skipped.

**Cost.** Sorting is O(n log n). The outer loop runs n times, and each inner two-pointer search is O(n), because every step moves a pointer inward. Total O(n²). Extra space: O(1) beyond the sort and the output.

## 8. Measure

Three sum on random values, three ways: the brute force, a hash-based O(n²) version (fix `i`, then chapter 1's one-pass pair search with a set), and the two-pointer version.

| n | brute force | hash, O(n²) | two pointers, O(n²) |
|---|---|---|---|
| 100 | 0.005 s | 0.0002 s | 0.0001 s |
| 200 | 0.043 s | 0.0009 s | 0.0006 s |
| 400 | 0.343 s | 0.0039 s | 0.0032 s |
| 1,000 | | 0.022 s | 0.015 s |
| 2,000 | | 0.093 s | 0.058 s |
| 4,000 | | 0.361 s | 0.235 s |

The brute force grows 8 times per doubling; both O(n²) versions grow about 4 times. The two-pointer version is about 1.5 times faster than the hash version at every size, because comparing two list elements is cheaper than hashing, and it uses no extra memory. Same big-O, better constant, less memory: when sorting is allowed, two pointers usually win.

## 9. Break It

**Moving the wrong pointer.** The container problem: given wall heights, choose two walls that, with the ground, hold the most water. The water's area is (distance between the walls) × (height of the *shorter* wall).

![Vertical walls of heights 1, 8, 6, 2, 5, 4, 8, 3, 7; the best container uses the walls of height 8 and 7, seven apart, holding 49; the shorter wall limits the area, so the algorithm always moves the shorter wall inward](../diagrams/ch07-container.svg)

```text
function most_water(H):
    lo ← 0
    hi ← n − 1
    best ← 0
    while lo < hi:
        best ← max(best, min(H[lo], H[hi]) × (hi − lo))
        if H[lo] < H[hi]:
            lo ← lo + 1
        else:
            hi ← hi − 1
    return best
```

The list isn't sorted here, but the two-pointer argument still works, because it's about the shorter wall. Suppose `H[lo]` is shorter. Every container that uses `lo` with some other wall inside the range is *narrower* than the current one, and its height is still at most `H[lo]`. So none of them can beat the current area, and `lo` can be discarded. On the example, the scan checks 8 containers instead of 36 and finds 49. Stress-tested against the all-pairs brute force on 50,000 random lists.

Move the **taller** wall instead, which can look reasonable ("keep the tall wall, it's the good one!"), and the argument collapses: discarding the taller wall might discard the best container. The stress tester finds it on the second try and shrinks it to `[0, 1, 1]`: the best container is the two walls of height 1 (area 1), but the wrong version moves away from the right-hand 1 at the first step and reports 0. The lesson generalizes: for opposite-end pointers, the decision of which pointer to move *is* the algorithm, and it must come with a reason.

**Forgetting to sort.** Pair sum with two pointers on an unsorted list returns wrong answers without any error. If the problem needs original positions, sorting loses them: either sort a list of `(value, position)` pairs, or use the hash version, which doesn't need sorting.

## 10. Variations

**Merge two sorted lists.** One pointer in each list; repeatedly take the smaller front element. O(m + n). It's the heart of merge sort (chapter 15).

**Move zeros to the end.** Read/write: copy every non-zero to the write position, then fill the rest with zeros. Keeps the order of the non-zeros, O(n), in place.

**Partition around a value.** Put everything less than `p` before everything else, in place. Same direction (one write pointer for the "less" region), or opposite ends (swap a misplaced pair from each end). It's the core of quicksort, and of quickselect (chapter 15).

**Closest pair sum.** Chapter 1's exercise 5. Sort, then two pointers, tracking the sum with the smallest distance from the target. The same pointer moves are safe, for the same reason.

**Is it a palindrome?** Pointers at both ends of a string, comparing and moving inward. Chapter 12 adds the "ignore punctuation" and "allow one deletion" variants.

**Subsequence check.** Is `s` a subsequence of `t` (its letters appear in `t` in order, not necessarily adjacent)? A pointer in each; advance `s`'s pointer only on a match. O(len(t)).

## 11. Exercises

Solutions are in Appendix C.

1. **Pair count.** On a sorted list, count the pairs `i < j` with `A[i] + A[j] < target`, in O(n). *Hint: when `A[lo] + A[hi] < target`, how many pairs does `lo` form at once?*
2. **Squares of a sorted list.** Given a sorted list that may contain negatives, return the squares in sorted order in O(n). *Hint: where are the largest squares?*
3. **Three sum closest.** Find the triple whose sum is closest to a target. Adapt `three_sum` and stress-test it with a validity check (the returned sum must equal the oracle's best distance, not necessarily the same triple).
4. **Four sum.** Find all distinct quadruples summing to a target. What does the extra loop cost, and where do the duplicate skips go?
5. **Remove duplicates, keep two.** In a sorted list, keep at most two copies of each value, in place. What should the read pointer compare against? Find the smallest input that breaks the obvious wrong answer.

## 12. Checkpoint

You should now be able to:

- Recognize when two pointers apply: sorted (or sortable) input, pair or triple targets, in-place filtering, merging.
- Run opposite-end pointers and state why each move discards nothing useful.
- Draw the pair grid and see each step as deleting a row or column.
- Use read/write pointers to filter a list in place.
- Handle duplicates in three sum by skipping on the *previous* value, and explain why the next value would be wrong.
- Choose between two pointers and hashing: two pointers when sorting is allowed and memory matters, hashing when original positions or order must be kept.

Add to `kit/patterns`:

```text
signal: sorted input + "pair/triple summing to target" or "closest"
pattern: opposite-end pointers; discard the end that can't be in any answer
example: pair sum sorted, three sum, most water (ch 7)

signal: "in place", "remove/move/keep some elements"
pattern: read pointer + write pointer; A[0..w−1] is the result
example: remove duplicates from sorted list (ch 7)
```

**Next:** [8. Sliding Window](08-sliding-window.md): two pointers that move in the same direction and keep everything *between* them, for problems about contiguous subarrays and substrings.
