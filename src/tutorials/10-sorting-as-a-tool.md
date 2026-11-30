# 10. Sorting as a Tool

## 1. Why This Exists

Interview problems rarely ask you to *implement* a sorting algorithm. They constantly reward you for *using* one. Sorting costs O(n log n), which is cheap next to the O(n²) brute force most problems start with, and it changes the shape of the data in ways that make the rest of the problem easy: equal things end up together, close things end up next to each other, and the order needed for a greedy choice or a two-pointer scan appears for free.

So "what if I sort it first?" belongs on the short list of questions to ask about every problem, right after "what if I remember what I've seen?". This chapter is about when sorting helps, how to sort by the right key, and the family of problems where it's almost the whole solution: **intervals**.

## 2. Mental Model

### What sorted order gives you

![An unsorted list and the same list sorted: equal values become adjacent, the closest pair is adjacent, the extremes are at the ends, greedy choices can go in order, and binary search becomes possible, all for one O(n log n) sort](../diagrams/ch10-buys.svg)

Each of these turns a search into a local check:

- **Equal values are adjacent.** Duplicates, groups and counts need only a comparison with the neighbour (chapter 2's duplicate check).
- **Close values are adjacent.** The pair with the smallest difference is some pair of neighbours, so n − 1 comparisons replace n² / 2.
- **Order is known.** Everything to the left is smaller. That's what two pointers (chapter 7), binary search (chapter 11) and greedy algorithms (chapter 21) all depend on.

### The price

Sorting costs O(n log n) time. Python's `sorted` returns a new list (O(n) extra memory); `list.sort` sorts in place. Sorting also **destroys the original positions**. If the problem asks for indices, either sort pairs of `(value, original position)`, or use hashing, which doesn't reorder anything.

So sorting fits when the target cost is O(n log n) or worse (n up to about 10⁶), and when the answer doesn't depend on the original order, or you've kept it alongside.

### Sorting by a key

Most real sorts aren't "sort the numbers". They're "sort the intervals by start", "sort the people by height, tallest first, then by name", "sort the words by length". Python sorts by a **key**: a function that turns each element into the value to compare. Two facts make keys powerful:

- **Tuples compare element by element** (chapter 4). A key of `(height, name)` sorts by height and breaks ties by name. Negating a number in the key reverses that part only: `(−height, name)` is tallest first, then alphabetical.
- **Python's sort is stable**: elements with equal keys keep their original relative order. So sorting by a secondary key and then by a primary key gives the same result as one sort by the tuple.

## 3. The Pattern

```text
sort the items by the key that makes the problem local
scan once, comparing each item only with its neighbour or with a running "current" value
```

**Signals:**

- The answer doesn't depend on the input's order (or positions can be carried along).
- Intervals, schedules, meetings, ranges.
- "Closest", "minimum difference", "group", "duplicates", "the k-th smallest".
- A greedy choice that needs to see items in some order (by start, by end, by size).
- A target cost of O(n log n).

**The design question:** *sort by what?* Intervals by start, for merging; by end, for scheduling the most of them (chapter 21). Events by time, with ties broken deliberately. The key is the decision.

## 4. Worked Problem

**Merge intervals.** Given a list of closed intervals `[start, end]`, merge all the ones that overlap and return the result. Intervals that touch (one ends where the next starts) count as overlapping. For `(1,3), (8,10), (2,6), (15,18), (9,12)`, the answer is `(1,6), (8,12), (15,18)`. `n` is up to 10⁵.

### Understand and examples

Overlap is transitive through chains: `(1,3)` and `(5,7)` don't overlap, but `(2,6)` overlaps both, so all three merge into `(1,7)`. An interval inside another (`(2,3)` in `(1,5)`) disappears. A single point `(4,4)` is a valid interval. The output should be sorted, with no two intervals overlapping.

### Brute force

Repeatedly find any two overlapping intervals and replace them with their union, until no pair overlaps:

```text
function merge_brute(I):
    repeat:
        find any i < j where I[i] and I[j] overlap
        if none: stop
        replace them with (min of starts, max of ends)
    return I sorted
```

Each round looks at O(n²) pairs and removes one interval, so it's O(n³) in the worst case. It's correct and simple, which makes it a good oracle, but it's hopeless for n = 10⁵.

### Bottleneck and improvement

The waste is in *finding* overlapping pairs: the brute force compares everything with everything. Draw the intervals on a timeline and sort them by start:

![Five intervals drawn on a timeline as given, then sorted by start, where overlapping intervals become adjacent; merging gives 1–6, 8–12 and 15–18](../diagrams/ch10-intervals.svg)

After sorting by start, an interval can only overlap the merged group just before it. Why? Every earlier group ended before some interval that started no later than this one, so if this interval reached back into an earlier group, it would have reached the group in between too. So one scan suffices: keep the merged intervals in a list, and for each interval in order, either extend the last merged interval or start a new one:

```text
function merge(I):
    sort I by start
    out ← empty list
    for each (s, e) in I:
        if out is not empty and s ≤ end of the last interval in out:
            end of the last interval in out ← max(that end, e)
        else:
            append (s, e) to out
    return out
```

![Scanning the sorted intervals: (2,6) overlaps (1,3) and extends it to (1,6); (8,10) starts a new interval; (9,12) extends it to (8,12); (15,18) starts another](../diagrams/ch10-merge-scan.svg)

O(n log n) for the sort, O(n) for the scan.

> **Say it out loud.** "If I sort by start time, each interval can only overlap the last merged interval. So I scan once: if the next interval starts before the current one ends, I extend the end to the larger of the two; otherwise I start a new interval. Sorting dominates: O(n log n)."

## 5. Test It

What's a trustworthy oracle for interval merging? The pairwise brute force is one. An even simpler one, for small integer intervals: mark every point each interval covers on a number line, then read off the maximal covered stretches. (Mark the half-points too, at double resolution, so that `(1,2)` and `(3,4)` stay separate while `(1,3)` and `(3,4)` touch.) It's obviously correct and has nothing in common with the scan, so it can't share its bugs.

The generator makes 0 to 5 intervals with starts and ends between 0 and 9: crowded, so overlaps, containment and touching all happen often. `merge` passes 50,000 tries. Three plausible mistakes fail within five tries each:

- **Taking the new end instead of the larger end.** Shrinks to `[(6,6), (3,7)]`. Section 9.
- **Using `<` instead of `≤`** for the overlap test. Shrinks to `[(7,8), (3,7)]`: the intervals touch at 7, so they must merge to `(3,8)`, but the strict test keeps them apart. Whether touching counts is part of the problem statement, and the oracle encodes the statement's answer. (If touching intervals should stay separate, `<` is right and the oracle changes.)
- **Forgetting to sort.** Shrinks to `[(6,7), (1,8)]`. Unsorted, `(1,8)` arrives after `(6,7)` and its start is smaller than the current interval's start; the scan extends `(6,7)` to `(6,8)` and loses the part from 1 to 6.

## 6. What the Computer Did

The scan above shows the whole run: five intervals, two extensions, two new groups. Two details are worth tracing in your own implementation:

- The comparison is with the end of the **last merged interval**, not the end of the previous input interval. After merging `(1,3)` and `(2,6)`, the next interval is compared with 6, not 3.
- The extension uses `max`. Most of the time the new end is larger, so forgetting `max` passes the hand examples. It fails exactly when an interval sits inside the current group.

## 7. Why It Works

**Invariant:** after processing the first `k` intervals in sorted order, `out` is the correct merge of those `k` intervals, in order, and no interval in `out` overlaps another.

When interval `(s, e)` arrives, every interval in `out` before the last one ended before the last one started (they don't overlap and they're in order), and the last one started at or before `s` (sorted by start). So `(s, e)` can only overlap the last interval in `out`. If it does (`s ≤ last end`), the union of the two is `(last start, max(last end, e))`, which is what the update writes. If it doesn't, it starts a new group after all the others. Either way the invariant holds for `k + 1`.

**Why sorting costs O(n log n), and can't cost less.** A sort that works by comparing elements has to distinguish between all n! possible orderings of the input. Each comparison has two outcomes, so it can at best halve the number of orderings still possible. Getting from n! down to 1 takes at least log₂(n!) comparisons, and log₂(n!) is about n log₂ n. So no comparison sort beats O(n log n) in the worst case. Python's sort (Timsort) achieves that bound, and it's much faster on input that's already partly sorted.

The bound has an escape hatch: it applies only to sorts that *compare*. If the values are small integers, you can **count** them instead (section 10).

## 8. Measure

Merging random short intervals, pairwise brute force against sort-and-scan:

| n | pairwise merging | sort, then scan |
|---|---|---|
| 500 | 0.016 s | 0.00006 s |
| 1,000 | 0.185 s | 0.00013 s |
| 2,000 | 1.33 s | 0.00028 s |
| 100,000 | | 0.025 s |
| 1,000,000 | | 0.59 s |

The pairwise version grows 7 to 12 times per doubling, sort-and-scan about twice. At a million intervals, sort-and-scan takes 0.59 s, most of it creating and comparing tuples; still comfortably within limits.

## 9. Break It

**The shrinking merge.** Here's the version that sets the end to `e` instead of `max(last end, e)`, on its shrunk input:

![When an interval lies entirely inside the previous merged interval, like 6–6 inside 3–7, setting the end to the new interval's end shrinks the merge to 3–6; the end must be the larger of the two](../diagrams/ch10-nomax.svg)

Sorted by start, `(3,7)` comes first, then `(6,6)`. They overlap, and the buggy update sets the end to 6, so the merged interval *shrinks*. The correct union of a range and a range inside it is the outer range. On inputs without containment, the new end is always the larger one, which is why the bug survives hand testing. The edge-case checklist from chapter 3 has a line for this kind of input ("all equal", "nested"), and for intervals, **one interval inside another** belongs on it.

**Ties in a sweep.** The classic companion problem: given meetings, what's the minimum number of rooms needed so no two overlapping meetings share one? Turn each meeting `[start, end)` into two events, `+1` at the start and `−1` at the end. Sort the events by time and sweep, keeping a running count of rooms in use. The answer is the largest count:

![Four meetings on a timeline and the sorted list of start and end events; the running count of rooms in use peaks at 2, provided an end at the same time as a start is processed first](../diagrams/ch10-rooms.svg)

At equal times, which event comes first? If a meeting ends at 10 and another starts at 10, the room is free for reuse, so the end must be processed first. Sorting events as `(time, −1 or +1)` does that, because −1 sorts before +1. Get the tie order backwards and the stress tester fails on the 5th try, shrinking to `[(6,7), (7,9)]`: one room is enough, and the wrong order says 2. When you sort by a key, **decide how ties break**; it's part of the algorithm.

## 10. Variations

**Insert an interval.** The intervals are already sorted and non-overlapping; insert a new one and merge. No sort needed: copy the intervals that end before the new one starts, merge every interval that overlaps it, then copy the rest. O(n).

**Remove the fewest intervals to leave none overlapping.** Sort by **end**, and greedily keep each interval that starts after the last kept one ends. Why by end, not by start, is a greedy argument (chapter 21): finishing early leaves the most room for the rest.

**Minimum difference.** The smallest difference between any two values is between some adjacent pair after sorting. O(n log n) instead of O(n²).

**Counting sort.** When values are integers in a small range `0..m`, count how many times each value appears, then write the values out in order. O(n + m), no comparisons. On a million values between 0 and 100, counting took 0.012 s against 0.050 s for `sorted`. It also explains why some problems that look like they need sorting don't: if the values are bounded, count them.

**Custom orders.** "Arrange numbers to form the largest possible number" (`[3, 30, 34, 5, 9]` → `9534330`) sorts with a comparison of two strings `a` and `b` by which of `a + b` and `b + a` is larger. Python's `functools.cmp_to_key` turns such a comparison into a key. When no simple key exists, a comparison rule is the key.

**The k-th smallest.** Sorting gives it in O(n log n). Chapter 15's quickselect and chapter 18's heaps do better when only one order statistic is needed.

## 11. Exercises

Solutions are in Appendix C.

1. **Can one person attend all meetings?** Sort, then check neighbours. What's the overlap test for half-open `[start, end)` meetings?
2. **Interval intersections.** Two lists of sorted, disjoint intervals; return their intersection. *Hint: two pointers, one per list; advance the one that ends first.*
3. **Sort by two keys.** Sort people by height descending, and by name ascending within a height. Write the key, and also the two-pass version using stability. Check they agree with your stress tester.
4. **Group by sorted signature.** Revisit group anagrams (chapter 6) using sorting only: sort the list of `(signature, word)` pairs, then scan for groups of equal signatures. Compare its cost with the hash version.
5. **Merge with touching kept apart.** Change the problem so that touching intervals (like `(1,3)` and `(3,5)`) stay separate. Change the oracle first, then the algorithm, and confirm the stress tester agrees with both.

## 12. Checkpoint

You should now be able to:

- Ask "what if I sort it first?" and say what sorting would make local.
- Sort by a key, including tuple keys, negated parts, and stability for multi-key sorts.
- Merge intervals in O(n log n) and explain why each interval only needs comparing with the last merged one.
- Use `max` when extending, and put nested intervals on your edge-case list.
- Sweep through sorted events, breaking ties deliberately.
- Explain the O(n log n) lower bound for comparison sorting, and when counting sort escapes it.

Add to `kit/patterns`:

```text
signal: intervals, meetings, schedules, ranges
pattern: sort by start (merge) or by end (greedy scheduling); scan with a "current" interval
example: merge intervals (ch 10)

signal: "how many at the same time", "peak overlap"
pattern: sweep: +1 at start, −1 at end, sort by (time, delta) with ties decided on purpose
example: meeting rooms (ch 10)
```

**Next:** [11. Binary Search](11-binary-search.md): what sorted order is really worth, and how to search not just a list but a range of possible answers.
