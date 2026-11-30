# 5. One Pass and Running State

## 1. Why This Exists

A large share of array problems can be solved by reading the input once, left to right, while carrying a few variables that summarize what you've seen so far. Finding the maximum is the simplest example: one variable, updated at each element. The skill this chapter teaches is deciding *which* variables to carry when the answer isn't as obvious as "the maximum".

The question that unlocks these problems is: **when I'm standing at position i, what do I need to remember about everything to my left in order to make the right decision here?** Usually the answer is one or two numbers, not the whole prefix. The best time to sell a stock only needs the lowest price seen so far. The best subarray ending here only needs the best subarray ending one step earlier. Once you know what to remember, the algorithm writes itself, and it runs in O(n) time and O(1) extra space, which is as good as it gets for a problem that has to read every element.

This chapter's worked problem, maximum subarray sum, is also the book's first example of a solution that's reached by removing repeated work *twice*: from O(n³) to O(n²) to O(n).

## 2. Mental Model

### A scan with a notebook

Picture walking along the array with a small notebook. At each element you may read the notebook, update it, and move on. You can't go back. The notebook has room for a few numbers, not a copy of the array.

The design question is what goes in the notebook. It has to satisfy two conditions:

1. **It's enough to decide.** At position `i`, the notebook plus `A[i]` must be enough to update the answer.
2. **It's cheap to maintain.** At position `i`, the notebook plus `A[i]` must be enough to compute the *next* notebook.

Each notebook variable comes with a sentence saying exactly what it holds: "`lo` is the lowest price among positions 0 to i". That sentence is the variable's invariant, and writing it down is most of the work.

### Warm-up: buy low, sell later

**Best time to buy and sell.** Given daily prices, choose one day to buy and a *later* day to sell, to maximize profit. If no profit is possible, the answer is 0.

The brute force tries every pair of days: O(n²). Now ask the notebook question. Standing on day `j`, deciding whether selling today beats everything so far, what do I need from the past? Only the *cheapest* day to have bought: the profit from selling today is `price[j] − (lowest price before j)`. So the notebook holds two things: `lo`, the lowest price so far, and `best`, the best profit so far.

![Prices 7, 1, 5, 3, 6, 4 plotted over time, with the lowest price so far (1) as a line; the best profit is selling at 6 after buying at 1, found by carrying the lowest price and the best profit through one scan](../diagrams/ch05-buy-sell.svg)

```text
function best_profit(price):
    lo ← price[0]                      lowest price on days 0..j−1
    best ← 0                           best profit selling on days 1..j−1
    for j from 1 to length of price − 1:
        best ← max(best, price[j] − lo)
        lo ← min(lo, price[j])
    return best
```

The order inside the loop matters for the same reason as in chapter 1: `best` must use the lowest price from *before* day `j`, so it's updated before `lo` absorbs today's price. (Here, swapping the lines happens to be harmless, because selling and buying on the same day gives a profit of 0. In most running-state problems it isn't harmless; keep the habit.)

## 3. The Pattern

```text
function scan(A):
    state ← initial value for "nothing seen yet" (or for A[0])
    answer ← initial value
    for each x in A (or from position 1):
        answer ← best of answer and what state + x makes possible
        state ← updated state, now including x
    return answer
```

**Signals that suggest a one-pass scan:**

- The answer is a single number or position: a maximum, minimum, count, or "best" something.
- The problem involves **contiguous** pieces (subarrays, runs) or **ordered** choices ("buy before you sell").
- The constraint wants O(n), and sorting would destroy an order the problem depends on.

**The design steps:**

1. Write the brute force.
2. Ask: at position `i`, what single fact about the prefix would let me decide without looking back?
3. Write that fact as a sentence. That's the invariant.
4. Work out how to update it with one new element.
5. Choose initial values that make the invariant true *before* the first element, carefully. Section 9 is about getting this wrong.

## 4. Worked Problem

**Maximum subarray sum.** Given a non-empty list of integers, find the largest sum of a non-empty contiguous subarray. For `[2, −3, 4, −1, 2, −5, 3]`, the answer is 5, from `[4, −1, 2]`. `n` is up to 10⁵.

### Understand and examples

"Contiguous" means a run of adjacent elements; `[4, 2]` isn't allowed because −1 sits between them. "Non-empty" means at least one element, which matters when everything is negative: for `[−3, −1, −2]`, the answer is −1, not 0. If all numbers are positive, the answer is the sum of the whole list. Constraint: 10⁵, so O(n log n) or better.

### Brute force, and the first bottleneck

Try every subarray, `A[i..j]` for all `i ≤ j`, and add it up. (From here on, `n` in pseudocode means the length of the main input, and the `n ← length of A` line is left out.)

```text
function max_subarray_cubic(A):
    best ← −∞
    for i from 0 to n − 1:
        for j from i to n − 1:
            s ← 0
            for k from i to j:
                s ← s + A[k]
            best ← max(best, s)
    return best
```

Three nested loops: O(n³). Here are all the sums it computes for a five-element list, one cell per subarray:

![The subarrays of [2, -3, 4, -1, 2] as a triangle of sums indexed by start and end; the cubic brute force re-adds each sum from scratch, while the quadratic version extends each row's sum by one element](../diagrams/ch05-subarrays.svg)

The repeated work is visible along each row. The sum of `A[0..4]` re-adds everything in `A[0..3]`, then adds one more element. Each cell is the cell to its left plus one element. So instead of restarting the sum for every `j`, extend it:

```text
function max_subarray_quadratic(A):
    best ← −∞
    for i from 0 to n − 1:
        s ← 0
        for j from i to n − 1:
            s ← s + A[j]                   s is now the sum of A[i..j]
            best ← max(best, s)
    return best
```

O(n²). That's already a different class: at n = 800, the cubic version took 1.25 s and this one 0.006 s. But n = 10⁵ means 5 × 10⁹ steps. Still too slow.

### The second bottleneck

The quadratic version organizes subarrays by where they *start*. Try organizing them by where they *end*, and ask the notebook question: standing at position `i`, what's the best subarray that ends exactly here?

A subarray ending at `i` is either just `[A[i]]` on its own, or it's a subarray ending at `i − 1` with `A[i]` stuck on the end. If we already know the best sum of a subarray ending at `i − 1` (call it `cur`), the best ending at `i` is one of two things:

![At each element x, the best run ending at x either extends the best run ending just before it (cur + x) or starts fresh at x; take the larger, which means starting fresh exactly when cur is negative](../diagrams/ch05-kadane-choice.svg)

So the notebook holds `cur`, the best sum of a subarray ending at the previous position, and `best`, the best sum seen anywhere. Each step is two `max` operations:

```text
function max_subarray(A):
    cur ← A[0]                             best sum of a subarray ending at position i
    best ← A[0]                            best sum of any subarray within A[0..i]
    for i from 1 to n − 1:
        cur ← max(A[i], cur + A[i])
        best ← max(best, cur)
    return best
```

This is **Kadane's algorithm**. O(n) time, O(1) space.

The step from quadratic to linear came from a change of viewpoint, not a trick: instead of asking "what's the best subarray starting at `i`?", which needs a scan to the right, we asked "what's the best subarray *ending* at `i`?", which can be built from the answer one step earlier. That reframing, from "start here" to "end here", recurs throughout the book, and it's the seed of dynamic programming (chapter 22).

> **Say it out loud.** "The brute force is cubic; keeping a running sum per start gets it to quadratic. To get linear, I'll track the best sum of a subarray ending at each position. That's either the element alone, or the element added to the best sum ending one step earlier, whichever is larger. The overall answer is the best of those."

## 5. Test It

Three solutions, and the slowest is the simplest, so it's the oracle. With the `kit` from chapter 3: lists of 1 to 8 values between −10 and 10.

- `max_subarray_quadratic` agrees with the cubic version on 20,000 tries.
- `max_subarray` agrees with the quadratic version on 100,000 tries.

One detail about the generator: the problem says the list is **non-empty**, so the generator never makes an empty list, and the shrinker must not shrink to one either. A shrinker that deletes elements without that check reduces a failing input to `[]`, and then both solutions crash on `A[0]`, which tells you nothing. Give the shrinker the problem's preconditions: it should only keep a smaller input that's still a *valid* input. Add a `valid` check to your `kit/stress`.

Edge cases from the checklist: one element (`[−7]` → −7), all negative (`[−3, −1, −2]` → −1), all positive (sum of everything), zeros (`[0, −1, 0]` → 0), the best run at the very start or very end.

## 6. What the Computer Did

Kadane's algorithm on the example, one frame per element. The yellow cells are the run that `cur` describes; the green outline is the best run found so far:

![Frame by frame, Kadane's algorithm on [2, -3, 4, -1, 2, -5, 3]: the current run and its sum cur, and the best run so far; it restarts at 4 because the previous cur was -1, and finishes with best 5 for the run [4, -1, 2]](../diagrams/ch05-kadane-frames.svg)

The key frame is `x = 4`. The run ending just before it, `[2, −3]`, has sum −1. Extending it gives 3; starting fresh gives 4. A negative prefix only drags the total down, so the run restarts at 4. From there, `cur` grows to 5 at `[4, −1, 2]`, and `best` records it. The −5 brings `cur` down to 0 (extending gives 0, which beats starting at −5), and the final 3 brings it to 3, which doesn't beat 5.

The algorithm never stores the subarrays themselves, only two numbers. If the problem asks for the subarray and not just its sum, also carry the start of the current run and the start and end of the best run, updated at the same moments `cur` restarts and `best` improves. That's exercise 2.

## 7. Why It Works

**Invariant:** after processing position `i`, `cur` is the largest sum of a subarray that *ends at* `i`, and `best` is the largest sum of any subarray within `A[0..i]`.

- **Initially** (`i = 0`): the only subarray ending at 0 is `[A[0]]`, and it's also the only subarray within `A[0..0]`. Both start at `A[0]`. True.
- **Step for `cur`.** Every subarray ending at `i` is either `[A[i]]` alone or `A[j..i]` for some `j < i`, which is `A[j..i−1]` plus `A[i]`. The best of the second kind is (best sum ending at `i − 1`) + `A[i]` = old `cur` + `A[i]`. So the best overall is `max(A[i], cur + A[i])`. That's the update.
- **Step for `best`.** Every subarray within `A[0..i]` either ends at `i` (the best of those is the new `cur`) or ends before `i` (the best of those is the old `best`). So the new `best` is `max(best, cur)`.

At the end, `best` covers all of `A`. Notice the argument for `cur` is the "extend or start fresh" picture, written out. It also shows why "start fresh exactly when `cur` is negative" is the same rule: `A[i] > cur + A[i]` exactly when `cur < 0`.

**Cost:** one pass, constant work per element: O(n) time, O(1) extra space.

## 8. Measure

| n | cubic | quadratic | Kadane |
|---|---|---|---|
| 200 | 0.014 s | 0.0003 s | 0.00001 s |
| 400 | 0.134 s | 0.0015 s | 0.00002 s |
| 800 | 1.249 s | 0.0063 s | 0.00005 s |
| 1,600 | | 0.025 s | 0.0001 s |
| 3,200 | | 0.099 s | 0.0001 s |
| 100,000 | | | 0.004 s |
| 1,000,000 | | | 0.043 s |

The cubic column grows about 9 to 10 times per doubling (n³ predicts 8; the excess is the cache effects mentioned in chapter 2), the quadratic about 4 times, Kadane about 2. At the constraint, n = 10⁵, Kadane takes 4 ms. The quadratic version would take roughly 0.099 × (10⁵ / 3,200)² ≈ 97 seconds, and the cubic one months.

## 9. Break It

The most common bug in running-state solutions is in the **initial values**. Here's Kadane's algorithm with both variables starting at 0, a natural choice that looks harmless (0 is "nothing yet", isn't it?), and with the loop starting at position 0:

```text
function max_subarray_broken(A):
    cur ← 0
    best ← 0
    for each x in A:
        cur ← max(x, cur + x)
        best ← max(best, cur)
    return best
```

The stress tester fails on the 6th try, with `[−10]`, and shrinks it to `[−1]`. The answer should be −1; the broken version returns 0.

![With best starting at 0, an all-negative list like [-3, -1, -2] returns 0, the sum of an empty subarray, instead of -1; the shrunk failing input is [-1]](../diagrams/ch05-break-zero.svg)

0 is the sum of the *empty* subarray. Starting `best` at 0 quietly assumes the empty subarray is allowed, and the problem says it isn't. On any list with at least one non-negative number, the two versions agree, which is why ordinary examples don't catch it. A popular variant that resets a running sum to 0 whenever it goes negative ("if cur < 0: cur ← 0") has the same flaw, and the stress tester finds it on the same input.

The fix is the rule from section 3: **choose initial values that make the invariant true before the loop starts.** "`best` is the best sum of a non-empty subarray within the elements seen so far" can't be true of zero elements, so start after the first element, with `best ← A[0]`. Alternatively, start `best` at −∞, which is the honest value for "no subarray yet". Either way, never pick 0 just because it looks neutral. Chapter 3's second-largest bug was the same mistake.

## 10. Variations

**Maximum product subarray.** The same "ending here" idea, but a negative number can turn the *smallest* product into the largest. So carry both: `hi` and `lo`, the largest and smallest products of a subarray ending here. At each `x`, the candidates are `x`, `hi × x` and `lo × x`. The new `hi` is the largest candidate, and the new `lo` is the smallest. Stress-tested on 50,000 random lists of values from −4 to 4, zeros included.

**Majority element.** A value appears more than n/2 times; find it in O(1) space. Carry a `candidate` and a `count`. When the count is 0, adopt the current element as the candidate; otherwise add 1 if it matches and subtract 1 if it doesn't. Each mismatch cancels one copy of the candidate against one other element, and a true majority can't be fully cancelled. (This is the Boyer–Moore voting algorithm. It's only correct if a majority is guaranteed. Without the guarantee, make a second pass to count the candidate.)

**Leaders.** "List every element that's larger than everything to its right." Scan from the *right*, carrying the maximum seen so far. Direction is a choice: scan in whichever direction makes the needed fact a prefix fact.

**Longest increasing run.** The length of the longest contiguous strictly increasing run. Carry the length of the run ending here: it's one more than the previous run's length if `A[i] > A[i − 1]`, and 1 otherwise.

**Best time to buy and sell, any number of transactions.** If you may buy and sell as often as you like (holding at most one share), the answer is the sum of every positive day-to-day increase. The notebook needs nothing at all beyond the running total.

## 11. Exercises

Solutions are in Appendix C.

1. **Minimum subarray sum.** Adapt Kadane's algorithm. Then use it to find the maximum *circular* subarray sum, where a subarray may wrap from the end to the start. *Hint: a wrapping subarray is the whole list minus a non-wrapping one in the middle. What goes wrong when every number is negative?*
2. **Return the subarray.** Extend `max_subarray` to return the start and end positions of a best subarray. Stress-test it with a validity check: the returned range must have the claimed sum, and the sum must equal the oracle's.
3. **Buy and sell with a fee.** Each sale costs a fixed fee, and you may trade any number of times. Carry two values: the best profit if you're holding a share now, and if you're not. Write the updates.
4. **Maximum average subarray of length k.** All subarrays of exactly `k` elements; find the largest average. What state do you need when the window moves one step? (Chapter 8 generalizes this.)
5. **Running state from the right.** For each position, compute the product of all *other* elements, without division, in O(n) time. *Hint: two passes, one from each side.*

## 12. Checkpoint

You should now be able to:

- Ask "what do I need to remember about the prefix?" and design a one-pass scan from the answer.
- Write each state variable's invariant as a sentence and check the updates against it.
- Choose initial values that make the invariants true before the loop, and recognize "starting at 0" as a common bug.
- Derive Kadane's algorithm by changing the viewpoint from "subarrays starting here" to "subarrays ending here".
- Tell the shrinker about the problem's preconditions, so it only produces valid inputs.

Add to `kit/patterns`:

```text
signal: "maximum/minimum ... contiguous subarray", "buy then sell later"
pattern: one pass; carry the best thing ENDING at i, plus the best overall
example: max subarray (Kadane), best time to buy and sell (ch 5)

signal: "initial value" of running state
pattern: make the invariant true before the loop: start from A[0] or ±∞, never a "neutral" 0
example: max subarray with all negatives (ch 5)
```

**Next:** [6. Hashing: Remember What You've Seen](06-hashing-remember-what-you-ve-seen.md), where the notebook gets bigger: a map that remembers every element, with O(1) lookups.
