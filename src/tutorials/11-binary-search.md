# 11. Binary Search

## 1. Why This Exists

Looking for a value in a sorted list by scanning from the start is O(n). Binary search does it in O(log n): about 20 steps for a million elements, 30 for a billion. On this book's machine, 1,000 lookups in a sorted list of a million numbers took 18 seconds by scanning and 0.002 seconds by binary search.

Binary search is famous for two other things. It's notoriously easy to get subtly wrong: off-by-one errors, loops that never end, searches that miss the first or last element. And it's far more general than "find a value in a sorted list". It works on any **yes/no question whose answer switches once**, from no to yes, as the input grows. That includes questions about *possible answers* rather than list positions: "can these packages be shipped in 5 days with a truck of capacity c?" is no for small c and yes from some point on. Searching for that point is called **binary search on the answer**, and it solves a whole class of optimization problems that look nothing like searching.

This chapter gives you one template, with an invariant that makes it correct by construction, and shows both uses.

## 2. Mental Model

### Halve what's left

Searching a sorted list for the first value that's at least 7: look at the middle element. If it's at least 7, the answer is there or to its left, so discard the right half. If it's less than 7, the answer is to its right, so discard the left half and the middle. Each step halves the range that can contain the answer.

![Binary search for the first position holding a value of at least 7 in [1, 3, 3, 5, 7, 7, 7, 9, 12]: the range [lo, hi] halves from 9 positions to 4, 1, then a single position, 4](../diagrams/ch11-halving.svg)

After about log₂ n halvings the range has one position left: the answer.

### It's always a boundary

Rewrite the question as a yes/no test on each position: `ok(i)` = "is `A[i]` at least 7?". On a sorted list, the answers look like this:

![A row of false values followed by true values; binary search finds the first true, and it works for any monotone yes-or-no question, whether about list positions or candidate answers](../diagrams/ch11-boundary.svg)

All the "no"s come before all the "yes"s. Binary search finds the **first yes**. Every binary search problem can be put in this form, and putting it in this form is what makes the code easy to get right. "Find x" becomes "first position with `A[i] ≥ x`" (then check whether it holds x). "Last position with `A[i] ≤ x`" becomes "first position with `A[i] > x`, minus one". "Smallest capacity that works" is "first capacity where `works(c)` is yes".

The only requirement is that the test is **monotone**: once it says yes, it says yes for every larger input. Sortedness is one way to get that; a feasibility question like "does capacity c suffice?" is another.

## 3. The Pattern

One template, used for every binary search in this book:

```text
function first_true(lo, hi, ok):
    # Finds the smallest x in lo..hi with ok(x) true.
    # Requires: ok is monotone (false ... false true ... true),
    #           and ok(hi) is true, or hi means "none".
    while lo < hi:
        mid ← (lo + hi) div 2
        if ok(mid):
            hi ← mid                    mid might be the answer; keep it
        else:
            lo ← mid + 1                mid is not the answer; drop it
    return lo
```

**The invariant:** the answer is always in `lo..hi`. Everything below `lo` is known to be false; `hi` is known to be true (or is the "none" position). The loop ends when the range has one element, which must be the answer.

Three details make it correct, and each is a classic bug when changed:

- **`while lo < hi`**, not `≤`: the loop stops when one candidate is left.
- **`hi ← mid`** keeps `mid` as a candidate (it passed the test); **`lo ← mid + 1`** discards it (it failed).
- **`mid` rounds down**, so `mid < hi` always, and both updates make the range strictly smaller. That's what guarantees the loop ends.

For a sorted list, "first position with `A[i] ≥ x`" is `first_true(0, n, i ↦ A[i] ≥ x)`. Note `hi = n`, one past the last position: it stands for "every element is smaller than x", and `ok` is never called on it, because `mid < hi` always. This search is exactly Python's `bisect.bisect_left`.

**Signals:**

- The input is sorted, or has a monotone property.
- "Find the first/last…", "the smallest/largest value such that…".
- "Minimize the maximum" or "maximize the minimum": the answer can be checked more easily than it can be computed.
- Constraints with huge values (up to 10⁹ or 10¹⁸) but a check that's fast for any given value.

## 4. Worked Problem

**Ship within D days.** Packages with weights `W` must be shipped in the given order, over at most `D` days. Each day, the truck carries a run of consecutive packages whose total weight is at most its capacity. What's the smallest capacity that works? For weights `1, 2, …, 10` and `D = 5`, the answer is 15. `n` is up to 5 × 10⁴, weights up to 500.

### Understand and examples

Order is fixed: no rearranging. A package can't be split, so the capacity is at least the heaviest package. Capacity equal to the total weight always works (everything on day 1). So the answer lies between `max(W)` and `sum(W)`. With `D = n`, each package can go on its own day, so the answer is `max(W)`; with `D = 1`, it's `sum(W)`.

### Checking a capacity is easy

Computing the best capacity directly looks hard. But *checking* whether a given capacity `c` works is easy: load packages onto the current day until the next one won't fit, then start a new day, and count the days:

```text
function days_needed(W, c):
    days ← 1
    load ← 0
    for each w in W:
        if load + w > c:
            days ← days + 1
            load ← 0
        load ← load + w
    return days
```

![With capacity 15 the weights 1 to 10 pack greedily into 5 days; with capacity 14 they need 6 days, so 15 is the smallest capacity that works](../diagrams/ch11-ship-check.svg)

Filling each day as full as possible is the best you can do for a fixed capacity: putting a package off to a later day never reduces the number of days. (That's a greedy argument; chapter 21 makes such arguments precise.)

### Brute force

Try capacities upward from `max(W)` until one works:

```text
function ship_brute(W, D):
    c ← max(W)
    while days_needed(W, c) > D:
        c ← c + 1
    return c
```

Each check is O(n), and the number of capacities tried can be as large as `sum(W) − max(W)`, up to 2.5 × 10⁷ here. Far too slow.

### The insight: the check is monotone

If capacity `c` works, then any larger capacity also works (the same loading fits). So `works(c) = days_needed(W, c) ≤ D` is false for small `c` and true from some point on: exactly the boundary shape. Binary search finds the first true:

```text
function ship_within_days(W, D):
    return first_true(max(W), sum(W), c ↦ days_needed(W, c) ≤ D)
```

![Candidate capacities from 10 to 55: those below 15 need more than 5 days (red), 15 and above work (green); binary search probes 32, 21, 15, 12 and 14 to find the boundary at 15](../diagrams/ch11-answer-space.svg)

The search space is the range of possible *answers*, not a list. The cost is O(n × log(sum(W) − max(W))): about 25 checks of O(n) each, whatever the weights.

> **Say it out loud.** "Computing the minimum capacity directly is hard, but checking a given capacity is a greedy O(n) pass. And the check is monotone: if a capacity works, every larger one does. So I binary search on the capacity between the heaviest package and the total weight, which takes O(n log(sum)) time."

## 5. Test It

**The template itself.** "First position with `A[i] ≥ x`" against `bisect_left` as the oracle, on sorted lists of 0 to 8 values from 0 to 9, with `x` from −1 to 10 (so it's sometimes below everything and sometimes above everything): 50,000 tries pass.

**Ship within D days.** Against the brute force, on 1 to 8 weights from 1 to 9 and `D` from 1 to `n`: 50,000 tries pass. The precondition, `1 ≤ D ≤ n` with positive weights, goes into the shrinker's `valid` check (chapter 5).

**Testing for loops that never end.** A binary search bug often doesn't give a wrong answer; it never returns. A stress tester that waits forever finds nothing. So put a **step limit** in your test version: binary search over a range of size n needs about log₂ n steps, so anything above, say, 200 steps is a bug. Report it as a failure, and the shrinker will find the smallest input that loops. Section 9 uses this.

## 6. What the Computer Did

The search for capacity on `W = 1..10`, `D = 5`, step by step:

| lo | hi | mid | days_needed(mid) | ≤ 5? | update |
|---|---|---|---|---|---|
| 10 | 55 | 32 | 2 | yes | hi ← 32 |
| 10 | 32 | 21 | 3 | yes | hi ← 21 |
| 10 | 21 | 15 | 5 | yes | hi ← 15 |
| 10 | 15 | 12 | 6 | no | lo ← 13 |
| 13 | 15 | 14 | 6 | no | lo ← 15 |
| 15 | 15 | | | | return 15 |

Five checks instead of up to 46. The range of candidates goes 46, 23, 12, 6, 3, 1. Notice that 15 was tested in the third step and passed, but the search didn't stop: it had to rule out 13 and 14 before it could be sure 15 was the *first* capacity that works. The invariant ("the answer is in `lo..hi`") is why it keeps going until the range has one element.

## 7. Why It Works

**Correctness of `first_true`.** The invariant: every `x < lo` has `ok(x)` false, and `hi` is either true or the "none" sentinel. So the first true lies in `lo..hi`.

- Initially it holds: there's nothing below `lo`, and `hi` is true or the sentinel by the precondition.
- If `ok(mid)` is true, the first true is at `mid` or earlier, so setting `hi ← mid` keeps it in range.
- If `ok(mid)` is false, then by monotonicity every `x ≤ mid` is false, so setting `lo ← mid + 1` keeps the invariant.
- **Termination:** `lo ≤ mid < hi` because `mid` rounds down and `lo < hi`. Both updates strictly shrink `hi − lo`. So the loop ends, with `lo = hi`, which must be the first true.

**Cost.** Each step halves `hi − lo` (roughly), so there are about log₂(hi − lo) steps. For positions in a list of a million, 20. For capacities up to 2.5 × 10⁷, 25. Even for a range up to 10¹⁸, only 60: searching for the integer square root of 10¹⁸ (`first_true(0, 10¹⁸, m ↦ m² > 10¹⁸) − 1`) takes 60 steps and returns 10⁹.

**Why the ship check is monotone.** If the greedy loading with capacity `c` uses at most `D` days, the same day-by-day split is valid with any capacity `c' > c`, since every day's load is at most `c < c'`. So `days_needed(W, c') ≤ days_needed(W, c) ≤ D`.

## 8. Measure

**Lookups:** 1,000 searches in a sorted list of a million numbers. Scanning from the start to the first element `≥ x`: 18.2 s. Binary search: 0.0022 s, about 8,000 times faster.

**Ship within D days**, with weights up to 1,000 and `D = 10`:

| n | brute force | binary search on capacity |
|---|---|---|
| 1,000 | 0.78 s | 0.0003 s |
| 2,000 | 3.10 s | 0.0006 s |
| 4,000 | 12.1 s | 0.0013 s |
| 100,000 | | 0.040 s |
| 1,000,000 | | 0.53 s |

The brute force grows 4 times per doubling: doubling n doubles both the cost of a check and (roughly) the number of capacities between `max(W)` and the answer. The binary search grows twice: the number of checks barely changes (it grows with the log of the total weight), and each check is O(n).

## 9. Break It

Three one-character changes to the template, each found by the stress tester with a step limit, each with a one-element shrunk input.

**`lo ← mid` instead of `lo ← mid + 1`.** It fails on the first try and shrinks to `A = [0]`, `x = 3`:

![With lo set to mid instead of mid + 1, searching [0] for 3 computes mid = 0 again and again without changing lo or hi, so the loop never ends](../diagrams/ch11-stuck.svg)

With `lo = 0` and `hi = 1`, `mid` rounds down to 0. The test fails, `lo` is set to `mid`, which is 0 again, and nothing changes. Whenever the range has two candidates, `mid = lo`, and an update that can leave `lo` unchanged loops forever. The update for a failed test must discard `mid`.

**`hi ← n − 1` instead of `hi ← n`.** It fails on the 3rd try and shrinks to `A = [0]`, `x = 8`. The answer should be 1 ("past the end": nothing is at least 8), but the search can never return a value above its initial `hi`, so it returns 0. The sentinel matters: `hi` must be a position that can be the answer, and "none" is a possible answer.

**`while lo ≤ hi`** with `hi ← mid`. When `lo = hi`, `mid = lo`, and if the test passes, `hi ← mid` changes nothing: another infinite loop (or, if the code guards against reading past the end, a wrong answer, which the stress tester shrinks to the empty list). The `≤` version of binary search exists, but it pairs with `hi ← mid − 1` and a separate variable for the answer. Mixing the two styles is the most common binary search bug there is. Pick one template, this one, and use it for everything.

## 10. Variations

**First and last occurrence.** First: `first_true(0, n, i ↦ A[i] ≥ x)`, then check that position holds x. Last: `first_true(0, n, i ↦ A[i] > x) − 1`. The count of x is the difference between the two boundaries.

**Minimum of a rotated sorted list.** A sorted list rotated at an unknown point (`[4, 5, 6, 1, 2, 3]`). Compare `A[mid]` with `A[hi]`: if `A[mid] > A[hi]`, the drop (and the minimum) is to the right of `mid`; otherwise it's at `mid` or to the left. That's a monotone test on positions, so the template applies. Stress-tested on 50,000 rotated lists of distinct values. (With duplicates, `A[mid] = A[hi]` gives no information, and the worst case degrades to O(n).)

**Integer square root.** `first_true(0, n + 1, m ↦ m × m > n) − 1`. No floating point, so no rounding errors for large n.

**Eating speed.** Piles of bananas, `h` hours, one pile per hour at most: find the slowest speed that finishes in time. Check a speed in O(n); the check is monotone in the speed. It's ship-within-D-days with a different check.

**Split a list into k parts minimizing the largest sum.** The same problem as shipping, phrased as "minimize the maximum". That phrase is the strongest signal for binary search on the answer.

**Search in a 2-D sorted matrix.** If each row is sorted and each row starts after the previous ends, treat the matrix as one sorted list of `rows × cols` positions and convert a position `p` to `(p div cols, p mod cols)`.

## 11. Exercises

Solutions are in Appendix C.

1. **Insert position.** Return the index where `x` would be inserted to keep a sorted list sorted (before any equal elements). Which `ok` does it use?
2. **Count in a range.** Count the elements of a sorted list in `[a, b]` using two binary searches. Stress-test it against a scan.
3. **Peak element.** In a list where neighbours differ, find any position larger than both its neighbours, in O(log n). What's the monotone test? *Hint: compare `A[mid]` with `A[mid + 1]`.*
4. **Smallest divisor.** Find the smallest positive divisor `d` such that the sum of `ceil(A[i] / d)` is at most a threshold. Identify the search range, the check and why it's monotone.
5. **Find the bug.** A binary search uses `mid ← (lo + hi + 1) div 2` (rounding up) with `hi ← mid` and `lo ← mid + 1`. Find the smallest input on which it loops forever, by reasoning first and then with the stress tester.

## 12. Checkpoint

You should now be able to:

- Turn a search problem into "find the first true" of a monotone test.
- Write the `first_true` template from memory, with `lo < hi`, `hi ← mid`, `lo ← mid + 1`, and a sentinel `hi` for "none".
- State its invariant and use it to explain why it's correct and why it terminates.
- Recognize binary search on the answer from "minimize the maximum", "smallest value such that", or a check that's easier than the computation.
- Test binary searches with a step limit, and recognize the three classic bugs from their shrunk inputs.

Add to `kit/patterns`:

```text
signal: sorted input + "first/last position", "how many ≤ x"
pattern: first_true(lo, hi, ok) with a monotone ok; hi = n means "none"
example: first occurrence, insert position (ch 11)

signal: "minimize the maximum", "smallest capacity/speed/size such that"
pattern: binary search on the answer; write check(candidate) in O(n), prove it's monotone
example: ship within D days (ch 11)
```

**Next:** [12. Strings](12-strings.md): the problems where the elements are characters, and the techniques (counting, expanding from a centre, rolling hashes) that make them easier than they look.
