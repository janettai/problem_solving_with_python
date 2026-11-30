# 2. Counting the Cost

## 1. Why This Exists

In chapter 1, the brute force and the one-pass solution gave the same answers. One took three hours on a million numbers and the other took a twentieth of a second. Nothing about the answers tells you that; you have to know how to look at an algorithm and predict how its running time grows. This chapter teaches that skill.

It matters at two moments. **Before you write anything**, a problem's input size tells you how fast the solution has to be, which rules out whole families of approaches and points you at the right one. "n can be a million" means the n² brute force is a starting point for thinking, not a candidate answer. And **after you write something**, you need to know what it costs, including the costs that hide inside innocent-looking lines. In Python, one line like "if x is in out" can turn a fast loop into a slow one, and nothing on the page warns you.

The tool is called **asymptotic analysis**, and its notation is **big-O**. It sounds mathematical, but in practice it's a way of counting, and the counting is mostly done by looking at the shape of the loops.

## 2. Mental Model

### Count steps, not seconds

Seconds depend on the machine, the language, what else is running, and the input. So instead of predicting seconds, we count **steps**: basic operations like comparing two numbers, adding, reading a list element, or looking up a key in a map. Each one takes roughly the same small, fixed amount of time.

The count depends on the input, so we express it as a function of the input size, usually called `n`. The brute force in chapter 1 does about `n² / 2` checks; the one-pass version does about `n` steps.

### Only the growth matters

Two simplifications make counting practical.

**Drop the constants.** Whether a loop body does 3 steps or 5 doesn't change how the total grows: double `n` and both totals double. So `3n` and `5n` are both written **O(n)**, and `n² / 2` is written **O(n²)**. Constants matter in the end (a solution twice as fast is nice), but they never turn an impossible algorithm into a possible one. Growth does.

**Keep only the biggest term.** A solution that does `n²` steps of searching and then `n` steps of setup does `n² + n` in total. At `n = 1,000`, that's 1,000,000 + 1,000: the second term is a rounding error. So it's O(n²).

What's left is the **growth rate**: how the work changes as the input grows. That's what big-O describes. Formally, "f is O(g)" means that f grows no faster than g, ignoring constant factors, once n is large enough. In practice, it means "count the steps, keep the biggest term, drop the constant".

### The shapes

Most algorithms you'll meet have one of a handful of growth rates, and you can usually tell which by the shape of the loops:

![Four shapes of loop and their costs: one loop is O(n), a loop inside a loop is O(n squared), repeated halving is O(log n), and a loop with a halving inside is O(n log n)](../diagrams/ch02-loop-shapes.svg)

- **O(1), constant.** A fixed amount of work regardless of `n`: reading `A[i]`, looking up a key in a map, adding two numbers.
- **O(log n), logarithmic.** Each step throws away half of what's left. A million halves down to one in about 20 steps, a billion in about 30. Binary search (chapter 11) is the standard example. Logarithmic algorithms are almost as good as constant ones.
- **O(n), linear.** One pass over the input, doing constant work per element. Chapter 1's one-pass solution.
- **O(n log n).** A linear amount of work at each of log n levels, or log n work for each of n elements. Good sorting algorithms cost this, which makes it the cost of "sort first, then do something linear".
- **O(n²), quadratic.** A loop inside a loop, both over the input: every pair of elements. Chapter 1's brute force.
- **O(n³), cubic.** Every triple.
- **O(2ⁿ), exponential.** Every subset. Each extra element doubles the work. Trying every combination of choices (chapter 16) grows like this.
- **O(n!), factorial.** Every ordering. Even worse.

### Worst case, and memory

Running time can depend on the input as well as its size: the brute force stops early if the first pair it checks works. Unless we say otherwise, big-O means the **worst case**: the most work for any input of that size. It's the safe number: the solution is never slower than that.

The same counting applies to **memory**, called **space complexity**. Chapter 1's map holds up to `n` entries, so the one-pass solution uses O(n) extra space; the brute force uses O(1). We usually count only the *extra* memory an algorithm uses, not the input itself.

## 3. The Pattern

### Counting the cost of pseudocode

Three rules cover most algorithms.

1. **Statements in sequence add.** Do an O(n) step, then an O(n log n) step: O(n + n log n), which is O(n log n). The biggest step wins.
2. **Nested loops multiply.** A loop that runs `n` times, with a loop inside that runs `n` times, does `n × n` iterations of the inner body. If the inner loop runs `log n` times, it's `n log n`.
3. **Every operation has a cost, including the ones that look like one step.** "Sort A" is O(n log n). "x is in L", for a list `L`, is a hidden loop over `L`: O(n). "Copy A" is O(n). Count them as what they are.

Rule 3 is the one that catches people, and Python makes it easy to fall for, because a single short line can do a lot of work. Section 6 lists what Python's operations really cost.

### Reading constraints: from n to the algorithm you need

To turn steps into seconds, you need one number: how many simple steps per second the language does. For Python, measured on this book's machine:

- The simplest possible loop (add a number to a running total) ran 10 million iterations in 0.135 s: about **74 million per second**.
- A more typical loop body (chapter 1's `pair_sum`, with a subtraction and a map lookup and store per step) ran a million iterations in 0.055 s: about **18 million per second**.

So a realistic budget is **about 20 million simple steps per second** in Python. (Compiled languages such as C++ or Rust do many times more, which is why judges often allow Python extra time.) Interview and judge problems usually expect an answer in about a second. Put those together:

![Estimated running time for log n, n, n log n, n squared, n cubed and 2 to the n, at input sizes 10 to a million, assuming 20 million simple steps per second; green is under a second, red is hopeless](../diagrams/ch02-feasibility.svg)

Read it backwards, from the size the problem promises to the cost you can afford:

| The problem says n is up to | Affordable cost | What that usually means |
|---|---|---|
| about 10 | O(n!) | try every ordering |
| about 20 | O(2ⁿ) | try every subset |
| a few hundred | O(n³) | three nested loops |
| a few thousand | O(n²) | every pair |
| 100,000 to 1,000,000 | O(n log n) or O(n) | sort, or one pass with a map |
| more than that, or "very large" | O(log n) or O(1) | binary search, or a formula |

This is the first thing to do with a problem after understanding it: **read the constraints and work out the target cost.** If n is up to 10⁵, you know before writing anything that you're looking for O(n log n) or better, and the n² brute force is a stepping stone, not the answer. If n is at most 20, an exponential search is not only acceptable but probably intended. Constraints are a hint the problem setter gives you, and an interviewer who says "the list can be very long" is giving you the same hint.

## 4. Worked Problem

**Any duplicates?** Given a list of integers `A`, decide whether any value appears more than once. `n` is up to 10⁶.

### Steps 1 and 2: understand, examples

The output is just yes or no. Values can be anything. `[3, 1, 4, 1]` → yes. `[3, 1, 4]` → no. `[]` and `[7]` → no. And the constraint: 10⁶ elements. From the table, that means O(n log n) or O(n).

### Step 3: brute force

Compare every pair:

```text
function has_duplicate_brute(A):
    n ← length of A
    for i from 0 to n − 1:
        for j from i + 1 to n − 1:
            if A[i] = A[j]:
                return yes
    return no
```

**Count it.** A loop inside a loop, and the worst case is when there's no duplicate, so nothing stops it early. The inner loop runs `n − 1` times, then `n − 2`, and so on down to 0: `n(n − 1) / 2` comparisons in total. That's O(n²). Extra space: O(1).

At n = 10⁶, that's 5 × 10¹¹ comparisons. Too slow by a factor of tens of thousands.

### Step 4: bottleneck

The inner loop asks, for each `A[i]`, "does this value appear again later?". That's a search, repeated `n` times over the same data. It's chapter 1's bottleneck again.

### Step 5: improve, twice

There are two ways to stop searching, with different costs.

**Sort first.** In a sorted list, equal values end up next to each other. So after sorting, one pass comparing each element with its neighbour finds any duplicate:

```text
function has_duplicate_sorted(A):
    B ← A sorted in increasing order
    for i from 1 to length of B − 1:
        if B[i] = B[i − 1]:
            return yes
    return no
```

**Count it.** Sorting is O(n log n). The loop is O(n). In sequence, they add, and the bigger wins: **O(n log n)**. Extra space: O(n) for the sorted copy (or O(1) extra if you're allowed to sort `A` itself in place).

**Remember what you've seen.** Chapter 1's idea, with a set instead of a map because we don't need positions:

```text
function has_duplicate(A):
    seen ← empty set
    for each x in A:
        if x is in seen:
            return yes
        add x to seen
    return no
```

**Count it.** One loop, and a set lookup and insert are O(1) on average: **O(n)** time, **O(n)** extra space.

So we have three correct algorithms at three different costs:

| | time | extra space |
|---|---|---|
| compare all pairs | O(n²) | O(1) |
| sort, then compare neighbours | O(n log n) | O(n), or O(1) sorting in place |
| set of seen values | O(n) | O(n) |

The set is fastest. The sort is the one to reach for when memory is tight and you can rearrange the input. Neither is "the answer" in general; which is better depends on the constraints, and stating the trade-off is part of a good answer.

## 5. Test It

Correctness first: on 5,000 random short lists of small numbers (so duplicates are common), all three algorithms agree.

Now the cost. Big-O makes a prediction you can check: **double n, and an O(n) algorithm takes twice as long, an O(n²) algorithm four times as long, an O(n log n) algorithm a little more than twice.** This is the **doubling experiment**, and it's the most useful measuring tool in the book. It doesn't need the absolute times to mean anything; it only looks at ratios.

```text
function doubling_experiment(solve, make_input):
    n ← 1000
    previous ← none
    repeat 5 times:
        input ← make_input(n)
        t ← the time solve(input) takes (best of 3 runs)
        print n, t, and t / previous (if there is a previous)
        previous ← t
        n ← 2 × n
```

The input should be the worst case: here, a list with no duplicates. This is the first tool for your `kit`: `kit/timing`. Write it so it takes any solution and any input generator.

## 6. What the Computer Did

Big-O counts steps, and in Python, *what counts as one step* is the part you have to learn. A Python list is not a linked chain of boxes; it's a single row of slots in memory, and that one fact explains most of the costs:

![Appending to a Python list writes one slot; inserting or popping at the front moves every element, which costs n steps](../diagrams/ch02-list-front.svg)

Appending writes into the next free slot. Inserting at the front has to move every existing element one slot to the right first, and removing from the front moves every element one slot to the left. Both are O(n).

Measured, building or draining a list of `n` elements one element at a time:

| n | `append` at end | `insert(0, x)` at front | `pop(0)` from front | `deque.popleft()` |
|---|---|---|---|---|
| 10,000 | 0.0001 s | 0.0044 s | 0.0037 s | 0.0002 s |
| 100,000 | 0.0013 s | 0.60 s | 0.57 s | 0.0015 s |
| 200,000 | 0.0025 s | 2.45 s | 2.32 s | 0.0031 s |

Doubling n doubles the `append` time: n operations at O(1) each. It *quadruples* the front operations: n operations at O(n) each is O(n²). If you need to add or remove at the front, use a `deque` (a double-ended queue, from `collections`), which does both ends in O(1). Chapter 14 uses one for every queue.

### Why append is O(1) when the list is full

If a list is a fixed row of slots, what happens when it fills up? Python reserves a bigger row, moves everything across, and carries on. Moving everything is O(n), so how can `append` be O(1)? Here's what actually happens, measured by watching a list's reserved size as it grows:

![Measured capacity of a Python list as it grows: reserved slots step up by about an eighth whenever the list fills, so resizes are rare: 86 in a million appends](../diagrams/ch02-list-growth.svg)

Each time the list fills, Python reserves about an eighth more room than it needs, plus a little. Because each new row is a fixed *fraction* larger than the last, the resizes get further and further apart: 15 in the first 200 appends, but only 86 in a million. Add up all the elements moved by all 86 resizes and divide by a million appends: at most 8.4 moves per append, on average, however long the list gets. A cost that's occasionally large but constant on average over a long run of operations is called **amortized O(1)**. For counting purposes, treat `append` as one step.

### The cost table

Here are the operations problem solutions use most, with their costs. Chapter 4 and Appendix A expand on this; it's worth learning by heart.

| Operation | Cost | Notes |
|---|---|---|
| `A[i]`, `A[i] = x`, `len(A)` | O(1) | |
| `A.append(x)`, `A.pop()` | O(1) amortized | at the end |
| `A.insert(0, x)`, `A.pop(0)` | O(n) | everything shifts; use a `deque` |
| `x in A` (list) | O(n) | a hidden loop |
| `x in S`, `S.add(x)` (set) | O(1) average | |
| `D[k]`, `D[k] = v`, `k in D` (dict) | O(1) average | |
| `A[i:j]` (slice) | O(j − i) | makes a copy |
| `sorted(A)`, `A.sort()` | O(n log n) | |
| `min(A)`, `max(A)`, `sum(A)` | O(n) | hidden loops |
| `s + t` (strings) | O(len(s) + len(t)) | strings are never changed in place |
| `"".join(parts)` | O(total length) | the way to build a string |

The membership row deserves numbers, because it's the most common hidden cost. Looking up a missing value, measured:

| n | `x in list` | `x in set` |
|---|---|---|
| 10,000 | 39 µs | 0.011 µs |
| 100,000 | 395 µs | 0.011 µs |
| 1,000,000 | 4,392 µs | 0.015 µs |

The list's time grows tenfold with each tenfold growth of n: a linear scan. The set's doesn't grow at all. At a million elements, the set lookup is about 300,000 times faster.

## 7. Why It Works

Why does the sort-based solution find every duplicate? **Claim:** if a value appears twice in `A`, then after sorting, some two *adjacent* elements are equal. Suppose a value `v` appears at least twice. Sorting puts all copies of `v` in one contiguous block, because anything between two copies of `v` must be at least `v` and at most `v`, so it is `v`. A block of two or more equal values contains an adjacent equal pair. And if there's no duplicate, no two elements are equal at all, so certainly no adjacent ones are. So comparing neighbours is enough.

Why does the doubling experiment work? If the time is roughly `c × n^k` for some constant `c`, then doubling n gives `c × (2n)^k = 2^k × c × n^k`. The ratio is `2^k`, whatever `c` is: 2 for linear, 4 for quadratic, 8 for cubic. The constant, which depends on the machine and the language, cancels out. That's why the experiment can confirm the growth rate even though the absolute times mean little. (For O(n log n), the ratio is slightly above 2 and drifts down toward 2 as n grows.)

Why is the sum `0 + 1 + 2 + … + (n − 1)` equal to `n(n − 1) / 2`? Write the sum forwards and backwards and add them term by term: every pair adds up to `n − 1`, and there are `n` pairs, so twice the sum is `n(n − 1)`. This sum appears every time an inner loop runs over "everything before" or "everything after" the current position, so it's worth recognizing on sight: **a triangle of work is still O(n²)**.

## 8. Measure

The doubling experiment on the three duplicate detectors, with no duplicates present:

| n | all pairs | sort, then neighbours | set |
|---|---|---|---|
| 1,000 | 0.0077 s | 0.00004 s | 0.00002 s |
| 2,000 | 0.0289 s | 0.00009 s | 0.00005 s |
| 4,000 | 0.1223 s | 0.00021 s | 0.00009 s |
| 8,000 | 0.4422 s | 0.00052 s | 0.00021 s |
| 100,000 | | 0.010 s | 0.0037 s |
| 1,000,000 | | 0.154 s | 0.053 s |
| 2,000,000 | | 0.351 s | 0.125 s |

The ratios tell the story. All pairs: 3.8, 4.2, 3.6, about 4 each time, so quadratic. The set: about 2 each time at the small sizes, linear. The sort: a little over 2, as n log n predicts. At a million elements, the sort and the set both finish in well under a second, comfortably inside the constraint; the set is about three times faster. Both are fine answers. The all-pairs version at a million would take, by the doubling pattern, about 0.44 × 125² ≈ 6,900 s: almost two hours.

(The ratio at the largest sizes drifts above 2 even for the set, because a set with millions of entries no longer fits in the processor's fast caches. Real machines aren't perfectly step-counting machines. Big-O predicts the shape, not every decimal.)

## 9. Break It

Here's a task that looks simple: **remove duplicates from a list, keeping the first copy of each value, in order.** A natural first version:

```text
function dedupe_slow(A):
    out ← empty list
    for each x in A:
        if x is not in out:
            append x to out
    return out
```

It's correct. It's also O(n²), and nothing about it looks quadratic: there's one loop. The second loop is hidden inside "x is not in out", which scans `out` from the start every time. And `out` keeps growing:

![Removing duplicates with a list membership test scans the growing output list for every element, a triangle of checks of about n squared over two; a set makes each check one step](../diagrams/ch02-hidden-quadratic.svg)

It's the triangle from section 7, hiding in one line. Measured on lists with no duplicates (the worst case: `out` grows to full length):

| n | list membership | set beside the list |
|---|---|---|
| 5,000 | 0.049 s | 0.0001 s |
| 10,000 | 0.195 s | 0.0002 s |
| 20,000 | 0.793 s | 0.0004 s |
| 40,000 | 3.234 s | 0.0008 s |

Times four for every doubling. At 40,000 elements, small by the standards of the constraints table, it already takes three seconds. The fix keeps a set of seen values beside the output list, so each check is O(1), and the list still keeps the order:

```text
function dedupe(A):
    out ← empty list
    seen ← empty set
    for each x in A:
        if x is not in seen:
            add x to seen
            append x to out
    return out
```

Two other hidden costs to watch for, both measured on this machine:

- **Slicing in a loop.** Shrinking a list with "A ← A without its first element" (in Python, `A = A[1:]`) copies the rest of the list every time: O(n²) to consume a list of n. At 8,000 elements it took 0.050 s, against 0.0002 s for just moving an index forward. Track positions with indices instead of slicing.
- **Building a string one piece at a time.** Strings can't be changed in place, so `s = s + piece` builds a new string each time, which is O(n²) in total. Python has an optimization that often makes this fast anyway, but it applies only when nothing else refers to `s`. Building a million-character string took 0.024 s with plain `+=`, and **6.8 s** when one other variable referred to the same string, a 280-fold slowdown from a change that doesn't look like a change. Collect the pieces in a list and join them once: 0.009 s.

The rule behind all three: **when you count a loop, count what each line costs, not how many lines there are.**

## 10. Variations

**Cost of the chapter 1 variations.** Three numbers summing to a target, done as "for each first number, run pair sum on the rest": n iterations of an O(n) algorithm, so O(n²). Counting pairs with a map of counts: O(n). The two-list pair sum (exercise 1 of chapter 1) with the smaller list in the map: O(len(A) + len(B)) time, O(smaller list) space.

**Two inputs, two sizes.** When a problem has two inputs, keep both sizes. Checking each of `m` words against a dictionary of `n` words is O(m × n) by scanning and O(n + m) with a set (O(n) to build it, then O(1) per word). Don't merge the sizes into one `n`; they often differ by a lot.

**Output size.** Listing all pairs that sum to a target can't be faster than the number of pairs you print, which can be about n² / 4. When the answer itself is large, the output size is a lower bound on the time, and an O(n²) algorithm can be optimal.

**Recursion.** A function that calls itself on half the input, plus O(n) work per call, costs O(n log n): there are log n levels of halving, and each level does O(n) work in total. Chapter 15 counts recursive algorithms properly; for now, draw the tree of calls and add up the work on each level.

## 11. Exercises

Solutions are in Appendix C.

1. **Count it.** Give the time cost of each, in terms of `n = length of A`:
   a. A loop over `A` that, for each element, computes `max(A)`.
   b. Sort `A`, then for each element, binary search (O(log n)) for its partner.
   c. A loop over `A` whose body runs a loop that halves a counter from `n` down to 1.
   d. Three nested loops, `i < j < k`, all over `A`.
2. **Read the constraints.** For each, what cost should you aim for? (a) n ≤ 15, "list all the ways to choose a team". (b) n ≤ 2,000. (c) n ≤ 2 × 10⁵. (d) "n up to 10¹⁸".
3. **Spot the hidden cost.** A solution to "find the most common value" loops over the distinct values of `A` and, for each, counts how many times it appears in `A` by scanning. What's the worst-case cost, and for what input? Fix it.
4. **Run the doubling experiment.** Implement `kit/timing`, then time your Python versions of `has_duplicate_brute`, `has_duplicate_sorted` and `has_duplicate` from n = 1,000 upward. Do your ratios match section 8? At what n does each first take more than one second on your machine?
5. **Queue the slow way.** A loop takes items from the front of a list and sometimes adds new items at the end, until the list is empty, processing `n` items in total. What's the cost if "take from the front" is `pop(0)`? With a `deque`? Measure both at n = 100,000.

## 12. Checkpoint

You should now be able to:

- Count the steps of pseudocode and express the result in big-O, dropping constants and smaller terms.
- Recognize O(1), O(log n), O(n), O(n log n), O(n²) and O(2ⁿ) from the shape of the loops, and the triangle `0 + 1 + … + (n − 1)` as O(n²).
- Turn a problem's constraint on n into the cost you need, using about 20 million simple steps per second for Python.
- Name the real cost of common Python operations, especially `in` on a list (O(n)), `insert(0)` and `pop(0)` (O(n)), slicing (a copy), and string building.
- Explain why `append` is amortized O(1).
- Use the doubling experiment to confirm a growth rate by measurement.

Add to `kit/patterns`:

```text
signal: "n up to 10^5 or 10^6"
pattern: aim for O(n log n) or O(n): sort, or one pass with a map/set
example: any duplicates? (ch 2)

signal: "if x is in <a list>" inside a loop
pattern: hidden O(n); keep a set beside the list
example: dedupe keeping order (ch 2)
```

**Next:** [3. Testing Your Own Solutions](03-testing-your-own-solutions.md), where the random comparison from chapter 1 becomes a real tool: a stress tester that finds the smallest input on which two solutions disagree.
