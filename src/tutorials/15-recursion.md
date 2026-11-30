# 15. Recursion

## 1. Why This Exists

Some problems are naturally described in terms of smaller copies of themselves. The total of a list is its first element plus the total of the rest. A sorted list is two sorted halves, merged. A tree's height is one more than its taller subtree's height. When a problem has that shape, the simplest solution is a function that **calls itself** on the smaller copies: recursion.

Recursion is the gateway to the second half of this book. Backtracking (chapter 16) is recursion over choices. Tree algorithms (chapter 17) are recursion over subtrees. Depth-first search (chapter 19) is recursion over neighbours. Dynamic programming (chapter 22) is recursion with memory. Getting comfortable with it here, on problems where the structure is simple, pays off in every one of those chapters.

The obstacle is usually psychological. People try to trace every call in their head, get lost three levels down, and conclude recursion is magic. The fix is a different way of thinking about it, which this chapter calls **trusting the smaller call**.

## 2. Mental Model

### Trust the smaller call

To write a recursive function, you don't trace it. You answer three questions:

1. **Base case:** what's the smallest input, whose answer you know immediately? (The total of an empty list is 0.)
2. **Reduction:** how do you make the input smaller? (Drop the first element.)
3. **Combination:** *assuming the recursive call returns the right answer for the smaller input*, how do you build the answer for this input? (Add the first element to the total of the rest.)

The assumption in step 3 is the whole trick. You don't ask how the smaller call works; you assume it works, the way you'd assume `sorted` works. If the base case is right, and the combination is right given correct smaller answers, then the function is right for every input. That's mathematical induction, and it's why recursion is reliable when it looks like magic.

### What actually happens

The computer, of course, does trace every call. Each call gets its own copy of its local variables and waits, suspended, while the call it made runs:

![Summing [3, 1, 4] recursively: each call adds its first element to the total of the rest, calls go down to the empty list, whose total is 0, and the results 4, 5, 8 come back up](../diagrams/ch15-calls.svg)

The waiting calls are kept on the **call stack** (chapter 14's stack, managed by Python). That has two costs. Each waiting call uses memory, so recursion depth n costs O(n) space even if the function stores nothing else. And Python limits the depth: a function that recursed 990 levels deep worked on this book's machine, 1,000 raised `RecursionError` (chapter 4). Recursion that goes one element deeper per call, like the list total, is fine for small inputs and fails for long lists. Recursion that halves the input each time goes only log₂ n deep, and never comes close to the limit.

## 3. The Pattern

```text
function solve(problem):
    if problem is small enough:
        return the answer directly                 base case
    split problem into smaller subproblems          reduction
    solve each subproblem with solve(...)           trust these
    return the combination of their answers         combination
```

When the split produces two or more parts of roughly equal size, this is called **divide and conquer**.

**Signals:**

- The problem is defined in terms of smaller instances ("a list is a first element and the rest", "a tree is a root and two subtrees").
- Splitting the input in half seems natural, and combining two half-answers is easier than solving the whole.
- The input is a nested structure (trees, nested lists, expressions).

**The cost** is computed from the **recursion tree**: draw the calls as a tree, add up the work done at each level, and add up the levels.

## 4. Worked Problem

**Sort a list with merge sort.** Python already sorts, so why? Because merge sort is the cleanest example of divide and conquer, its merge step is a two-pointer technique you'll reuse, its cost analysis is the template for analysing recursion, and its structure solves problems that *aren't* sorting (section 10).

### The three questions

1. **Base case:** a list of zero or one elements is already sorted.
2. **Reduction:** split the list into two halves.
3. **Combination:** assuming both halves come back sorted, merge them into one sorted list.

```text
function merge_sort(A):
    if length of A ≤ 1:
        return A
    m ← (length of A) div 2
    left ← merge_sort(A[0..m − 1])
    right ← merge_sort(A[m..])
    return merge(left, right)
```

The only real work is the merge. Given two sorted lists, repeatedly take the smaller of their front elements:

```text
function merge(L, R):
    i ← 0
    j ← 0
    out ← empty list
    while i < length of L and j < length of R:
        if L[i] ≤ R[j]:
            append L[i] to out;  i ← i + 1
        else:
            append R[j] to out;  j ← j + 1
    append the rest of L (from i) and the rest of R (from j) to out
    return out
```

![Merging [2, 4, 5, 7] and [1, 2, 3, 6]: pointers into each half, and at each step the smaller front element is appended to the output; four elements have been placed so far](../diagrams/ch15-merge-step.svg)

Using `≤` (take from the left on ties) keeps equal elements in their original order, which makes merge sort **stable**, like Python's sort.

The whole computation, splitting down and merging back up:

![Merge sort on [5, 2, 4, 7, 1, 3, 2, 6]: the list is split in halves down to single elements, then pairs of sorted halves are merged back up to [1, 2, 2, 3, 4, 5, 6, 7]](../diagrams/ch15-merge-tree.svg)

> **Say it out loud.** "Split the list in half, sort each half recursively, and merge the two sorted halves with two pointers. The recursion is log n deep, each level does O(n) merging work, so it's O(n log n) time, with O(n) extra space for the merged lists."

## 5. Test It

`sorted` is a perfect oracle. On random lists of 0 to 8 values from 0 to 9 (duplicates common, so stability and ties get exercised), `merge_sort` passes 50,000 tries.

Recursion bugs often don't produce wrong answers: they recurse forever, until Python raises `RecursionError`. Treat that as a failure in the stress tester, and set a low recursion limit while testing (say 200), so a runaway recursion fails fast instead of slowly filling the stack:

- **A split that doesn't always shrink** (halves `A[0..m]` and `A[m+1..]`): fails on the 1st try and shrinks to `[0, 0]`. Section 9.
- **A base case of `length = 0` only**: fails on the 1st try and shrinks to `[0]`. A one-element list splits into an empty list and *itself*, forever. The base case must cover every input the reduction can't make smaller.

## 6. What the Computer Did

The recursion tree for merge sort on 8 elements has 4 levels of lists: sizes 8, 4, 2, 1. Every level of the tree, taken together, contains all 8 elements. At the merge stage, each level's merges together touch all 8 elements once:

![The recursion tree of merge sort: level 0 merges n elements, level 1 two halves of n/2, level 2 four quarters, and so on for log n levels, each doing n work, for O(n log n) in total](../diagrams/ch15-levels.svg)

That picture *is* the cost analysis: n work per level, log₂ n levels, O(n log n) total. Use the same picture for any divide-and-conquer algorithm: if each level does O(n) work and the input halves each time, it's O(n log n). If each level does O(1) work per call and only one half is followed (as in binary search), it's O(log n).

The depth is only log₂ n, about 20 for a million elements, so Python's recursion limit is never an issue. The extra memory comes from the merged lists, O(n) at any moment.

## 7. Why It Works

**Correctness, by induction on the length.**

- **Base:** lists of length 0 or 1 are sorted, and `merge_sort` returns them unchanged.
- **Step:** for a list of length n ≥ 2, both halves are strictly shorter (lengths ⌊n/2⌋ and ⌈n/2⌉, both less than n when n ≥ 2). By the induction hypothesis, the recursive calls return them sorted. `merge` of two sorted lists is sorted: each step appends the smallest remaining element, since the smallest remaining element of a sorted list is at its front.

The induction needs every recursive call to be on a strictly smaller input, and every small enough input to be a base case. Both bugs in section 5 break exactly one of those.

**Cost, from the recurrence.** If T(n) is the time for n elements, then T(n) = 2T(n/2) + O(n): two half-size calls plus a linear merge. The recursion tree adds up to O(n log n). (Compare T(n) = T(n/2) + O(1) for binary search: O(log n). And T(n) = T(n − 1) + O(n), "do linear work and recurse on one element fewer", which is O(n²): that's insertion sort.)

## 8. Measure

Merge sort against insertion sort (O(n²)), both written in Python:

| n | insertion sort | merge sort |
|---|---|---|
| 1,000 | 0.005 s | 0.0006 s |
| 2,000 | 0.020 s | 0.0012 s |
| 4,000 | 0.075 s | 0.0024 s |
| 100,000 | | 0.081 s |
| 1,000,000 | | 1.00 s |

Insertion sort grows 4 times per doubling, merge sort a little over 2. And `sorted`, which is also O(n log n) but written in C: 0.0075 s at 100,000 and 0.097 s at a million, ten times faster than merge sort in Python. Same big-O, very different constant. In real code, use `sorted`; learn merge sort for its structure.

## 9. Break It

**A split that doesn't shrink.** Here's merge sort with the halves taken as `A[0..m]` and `A[m+1..]` (an off-by-one in where the left half ends):

![With halves A[0..m] and A[m+1..] for m = n div 2, the list [0, 0] splits into itself and an empty list, so the recursion never shrinks and ends in RecursionError](../diagrams/ch15-bad-split.svg)

For a list of two elements, `m = 1`, and the left half `A[0..1]` is the entire list. The call recurses on the same input forever. Longer lists eventually reach a two-element piece and hit the same trap. The shrunk input, `[0, 0]`, is the smallest list that gets split at all.

The rule behind both recursion bugs in this chapter: **every recursive call must be on a strictly smaller input, and the base case must catch every input that can't be made smaller.** When you write a recursive function, check the smallest inputs that *aren't* base cases (here, length 2), and confirm each of their recursive calls is smaller.

**Plain recursion that repeats work.** The Fibonacci numbers are defined recursively: fib(n) = fib(n − 1) + fib(n − 2), with fib(0) = 0 and fib(1) = 1. The direct recursive translation is correct and terribly slow:

![The call tree of fib(5): fib(3) appears twice and fib(2) three times, showing how plain recursion repeats work; fib(30) makes over 2.6 million calls](../diagrams/ch15-fib.svg)

The two recursive calls overlap: fib(n − 1) computes fib(n − 2) again. The number of calls grows exponentially: fib(20) made 21,891 calls, fib(30) made 2,692,537. Divide and conquer works when the subproblems are *independent* (merge sort's halves share nothing). When they overlap, recursion needs memory: store each answer the first time and look it up after that. That's chapter 22, and with it fib(30) computes each of its 31 distinct values once.

## 10. Variations

**Count inversions.** How many pairs `i < j` have `A[i] > A[j]`? (It measures how far a list is from sorted.) The brute force is O(n²). Merge sort counts them for free: during a merge, whenever an element of the right half is taken before the remaining elements of the left half, it forms an inversion with each of them, so add `length of L − i`. O(n log n). Stress-tested on 50,000 lists against the brute force.

**Quickselect: the k-th smallest element.** Pick a pivot, partition into "less than", "equal to" and "greater than" the pivot (chapter 7), then recurse into only the part that contains position k. With a random pivot, the expected work is n + n/2 + n/4 + … = O(n), better than sorting's O(n log n). (The worst case, with consistently bad pivots, is O(n²), which random pivots make vanishingly unlikely.) In Python, though, `sorted` written in C beat a Python quickselect for the median of a million values: 0.10 s against 0.16 s. Big-O wins eventually; at these sizes, C wins.

**Fast power.** x^n = (x^(n/2))² for even n, and x × (x^((n−1)/2))² for odd n. One recursive call per level, log₂ n levels: O(log n) multiplications instead of n. The same idea computes large powers modulo a number (which `pow(x, n, m)` does in Python), used by the rolling hash in chapter 12.

**Recursion over nested structures.** "Flatten a nested list", "evaluate an arithmetic expression", "the depth of nested brackets": the input's nesting matches the recursion's nesting. A function that handles one level and calls itself for anything nested inside is usually the clearest solution.

**Converting to iteration.** When recursion would go too deep (one level per element of a long list), convert it to a loop with an explicit stack: push what the recursive call would have received, and pop it when you'd have made the call. It's the same algorithm with the call stack made visible. Chapter 19 does this for depth-first search.

## 11. Exercises

Solutions are in Appendix C.

1. **Recursive maximum.** Write `maximum(A)` recursively in two ways: "first element vs maximum of the rest" and "maximum of the two halves". What's the depth of each? Which one fails on a list of 5,000 elements in Python?
2. **Reverse a string recursively.** Then compute its cost: what does slicing cost at each level (chapter 2)?
3. **Count inversions.** Implement the merge sort version and stress-test it against the O(n²) brute force.
4. **Power set size.** Write a recursive function that returns all subsets of a list. How many are there, and what does that say about its cost? (Chapter 16 builds on it.)
5. **Recurrences.** Give the cost of: T(n) = 2T(n/2) + O(1); T(n) = T(n/2) + O(n); T(n) = 2T(n − 1) + O(1). Draw the recursion tree for each.

## 12. Checkpoint

You should now be able to:

- Write a recursive function by answering three questions: base case, reduction, combination, trusting the smaller call.
- Explain recursion as induction, and check that every call is on a strictly smaller input.
- Picture the call stack, and know its costs: O(depth) memory and Python's limit of about 1,000.
- Implement merge sort and its merge step, and explain why ties taken from the left make it stable.
- Analyse divide and conquer with a recursion tree: work per level times number of levels.
- Recognize overlapping subproblems (as in Fibonacci) as a sign that recursion needs memory.

Add to `kit/patterns`:

```text
signal: a problem defined by smaller copies of itself; nested input; "split in half"
pattern: recursion: base case, reduction, combination; trust the smaller call
example: merge sort, count inversions (ch 15)

signal: recursive solution recomputes the same subproblems
pattern: add memory (memoization): chapter 22
example: Fibonacci (ch 15)
```

**Next:** [16. Backtracking](16-backtracking.md): recursion over a tree of choices, for problems that ask for every subset, permutation or arrangement that satisfies a rule.
