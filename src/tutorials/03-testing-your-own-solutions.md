# 3. Testing Your Own Solutions

## 1. Why This Exists

When you've written a solution, how do you know it's right? The usual answer is to try a few examples, see the expected output, and move on. That catches typos. It doesn't catch the bugs that matter, which live in inputs you didn't think of: the list where every value is equal, the one where all the numbers are negative, the one where the answer is the very first element. If you could think of those inputs, you probably wouldn't have written the bug.

In chapter 1, a version of pair sum with two lines swapped returned answers for every hand example, and three of the five were wrong. It was caught by comparing it against the brute force on random inputs. This chapter turns that comparison into a tool, the **stress tester**, which you'll use for the rest of the book. It generates thousands of small random inputs, runs your fast solution and your brute force on each, and when they disagree, *shrinks* the input to the smallest one that still shows the problem. A failing input of two elements is something you can trace by hand in a minute.

The habit transfers directly to interviews, where you can't run a stress tester but you can do what it does: pick small, nasty inputs on purpose and trace your solution through them. Interviewers notice candidates who test without being asked, and they especially notice candidates who find their own bugs.

## 2. Mental Model

### Three sources of confidence

There are three ways to gain confidence in a solution, and they catch different bugs:

1. **Examples you work out by hand.** They check that you understood the problem. Their weakness: they're the cases you already thought of.
2. **Edge cases chosen on purpose.** Inputs at the boundaries, where loops run zero times, values collide, or the answer sits at an end. They catch the most common bugs, if you remember to try them.
3. **Random comparison against a trusted solution.** It finds the inputs you didn't think of. It needs a second solution you trust, and that's what the brute force is for.

The third is the one most people skip, and it's the most powerful, because it doesn't depend on your imagination.

### The brute force is the oracle

An **oracle** is something that tells you the right answer. For most problems in this book, the brute force is the oracle. It's slow, but it's simple enough to be obviously correct: try every pair, every subarray, every subset. It's usually much easier to get the brute force right than the clever solution, and on small inputs its slowness doesn't matter.

So the plan is: write the brute force *first* (step 3 of the method, which you were doing anyway), keep it, and use it to check the fast solution on small inputs where both run instantly.

### Small inputs find most bugs

You might think bugs need large inputs to show up. Almost always, they don't. A bug is usually a wrong decision in some specific situation: two equal values, a negative number, an empty window. That situation can almost always be built from a handful of elements. A list of six numbers between −10 and 10 can contain duplicates, negatives, zeros, sorted runs and a missing answer. So the stress tester uses small inputs with small values, which also keeps the brute force fast enough for hundreds of thousands of runs.

## 3. The Pattern

### The stress tester

![The stress tester loop: generate a small random input, run brute and fast, check that both answers are valid and agree; if not, shrink the input while it still fails and report the smallest failing input with its seed](../diagrams/ch03-stress-loop.svg)

```text
function stress(brute, fast, generate, agree, tries, seed):
    set the random generator's seed to seed
    repeat tries times:
        input ← generate()
        if not agree(input, brute(input), fast(input)):
            smallest ← shrink(input, a check that brute and fast still disagree)
            report the try number, input, smallest, and seed
            stop
    report "all tries passed"
```

Four parts, each worth getting right:

- **`generate`** makes one random input. It should produce small sizes, *including* 0 and 1, and small values, including negatives if the problem allows them. Section 9 shows what happens with values that are too large.
- **`agree`** decides whether the two answers are both acceptable. When the problem has exactly one correct answer, it's "are they equal?". When several answers are correct (chapter 1's pair sum), it must check that the fast answer is **valid** and that both found an answer or both found none. Comparing them for equality would report false failures.
- **`seed`** makes the run repeatable. Random generators are deterministic given a starting seed, so the same seed produces the same inputs. When a failure is reported with its seed, you can re-run it after your fix and know it's the same test.
- **`shrink`** turns a failing input into a small one.

### Shrinking

The first failing input is usually a jumble: seven numbers, some irrelevant. Shrinking removes the irrelevant parts automatically. The idea is simple: try a smaller version of the input; if it *still fails*, keep it; repeat until no smaller version fails.

```text
function shrink(input, still_fails):
    repeat:
        made_progress ← false
        for each position i in input:
            smaller ← input with the element at i deleted
            if still_fails(smaller):
                input ← smaller
                made_progress ← true
                stop this for-loop
        if not made_progress:
            for each position i in input:
                try replacing input[i] with 0, then with input[i] halved toward 0
                if any replacement still fails: keep it, made_progress ← true, stop
        if not made_progress:
            return input
```

It first tries deleting elements, one at a time, keeping any deletion that preserves the failure. When no deletion works, it tries making values smaller (closer to zero). When neither helps, the input is **locally minimal**: removing any element or shrinking any value makes the bug disappear. That doesn't mean it's the smallest failing input in the world, but in practice it's almost always small enough to understand at a glance.

The industrial version of this idea is called **property-based testing**, and Python's library for it is Hypothesis: you describe what inputs look like and what must be true, and it generates, checks and shrinks for you. It's worth learning once the idea is familiar. Building the small version yourself is how the idea becomes familiar, and it's the first real piece of your `kit`: `kit/stress` and `kit/gen`.

## 4. Worked Problem

**Second largest.** Given a list of integers, return the second largest *distinct* value, or `none` if there are fewer than two distinct values. For `[3, 1, 4, 1, 5]` the answer is 4. For `[5, 5, 2]` it's 2, not 5. For `[7, 7]` it's `none`.

### Brute force

The obvious solution: remove duplicates, sort, and take the second from the end.

```text
function second_largest_brute(A):
    D ← the distinct values of A, sorted in increasing order
    if length of D < 2:
        return none
    return D[length of D − 2]
```

O(n log n), and obviously correct. That's what we want from an oracle.

### The one-pass solution

We can do it in one pass, O(n) time and O(1) space, by tracking the two largest distinct values seen so far: `first` and `second`. For each `x`:

- If `x` is bigger than `first`, the old `first` becomes `second`, and `x` becomes `first`.
- Otherwise, if `x` is a *new* value (not equal to `first`) and it's bigger than `second`, it becomes `second`.
- Otherwise, ignore it.

```text
function second_largest(A):
    first ← none
    second ← none
    for each x in A:
        if first is none or x > first:
            second ← first
            first ← x
        else if x ≠ first and (second is none or x > second):
            second ← x
    return second
```

Using `none` for "nothing seen yet", rather than a number like 0, matters, and so does the `x ≠ first` check. Here are three versions a reasonable person might write instead, each missing one detail:

- **Missing `x ≠ first`.** The `else if` reads `second is none or x > second`.
- **Starting at zero.** `first ← 0` and `second ← 0` instead of `none`.
- **Not demoting `first`.** When a new maximum arrives, it updates `first` but forgets `second ← first`.

Try the hand examples on all of them: `[3, 1, 4, 1, 5]` → 4, `[5, 4, 3]` → 4, `[1, 2]` → 1, `[]` → `none`. The first two buggy versions pass **all four**. The third fails `[1, 2]` and `[3, 1, 4, 1, 5]`, but the other two would go into an interview, or into production, looking fine.

## 5. Test It

Now run the stress tester. The generator makes lists of 0 to 8 numbers between −10 and 10. Since the problem has exactly one right answer, `agree` checks equality.

- **The correct version** passes 100,000 tries. On this machine, that took 0.1 s.
- **Missing `x ≠ first`** fails within a few tries: on the 2nd with seed 1, and on the 4th with seed 3, where the failing input is `[-2, 7, -3, -4, 5, 7, 7]`. Shrinking reduces it to `[7, 7]`. The brute force says `none`; the buggy version says 7. The second 7 isn't greater than `first`, so it falls through to the `else if`, which doesn't check whether it's new, and it becomes `second`.
- **Starting at zero** fails on the 1st try with `[8, -8]`, which shrinks to `[0, -1]`. The answer is −1; the buggy version says 0. No negative number can ever beat a starting value of zero.
- **Not demoting `first`** fails on the 10th try (seed 1), shrinking to `[0, 1]`.

Here's the shrinking of the first bug, frame by frame:

![Shrinking a failing input for the second-largest bug: deleting one element at a time while the disagreement persists turns [-2, 7, -3, -4, 5, 7, 7] into [7, 7], where the brute force says none and the buggy version says 7](../diagrams/ch03-shrink.svg)

Each deletion keeps the bug, until only `[7, 7]` is left. Remove either 7 and both solutions agree. Look at what the shrinker found: **a list with two copies of the maximum**. That's the bug's exact trigger, stated as an input. You don't need to debug a seven-element trace; the two-element input tells you what went wrong.

### Edge cases worth trying by hand

The stress tester finds bugs; your own edge cases find them sooner and also work on a whiteboard. For a problem whose input is a list, run through this checklist:

![Nine kinds of edge case for a list input: empty and tiny sizes, all equal, sorted or reversed, negatives and zero, extreme values, the answer at the ends, no answer, many answers, and duplicates of the answer](../diagrams/ch03-edge-cases.svg)

For second largest, the checklist hits all three bugs: "all equal" catches the first (`[4, 4, 4, 4]` should be `none`), "negatives" catches the second, and "sorted" (`[1, 2, 3]`) catches the third. The checklist is a substitute for the stress tester when you can't run code, and a complement to it when you can.

## 6. What the Computer Did

Here's the correct version on `[5, 7, 7]`, the input just before the shrinker's final step, as a table of the state after each element:

| x | which branch | first | second |
|---|---|---|---|
| (start) | | none | none |
| 5 | `first is none` | 5 | none |
| 7 | `x > first` | 7 | 5 |
| 7 | neither: `x = first` | 7 | 5 |

The last row is where the buggy version differs: without `x ≠ first`, the second 7 takes the `else if` branch (because `7 > 5`) and `second` becomes 7. Tracing the shrunk input by hand, with the state written down after each step, is how you turn "it fails" into "here's why". In later chapters these traces become frame-by-frame diagrams; on paper or a whiteboard, a table like this is quickest.

## 7. Why It Works

**Why the one-pass solution is correct.** The invariant: after processing the first `k` elements, `first` is the largest value among them, and `second` is the largest value among them that's *strictly less than* `first` (or `none` if there's no such value).

- At the start, nothing has been seen and both are `none`. True.
- If `x > first`: `x` is the new largest. The old `first` is now the largest value below it, because everything else was at most the old `first`. Moving `first` into `second` keeps the invariant.
- If `x = first`: nothing changes, and nothing should, since `x` adds no new distinct value.
- If `x < first`: `first` doesn't change. `second` should become `x` exactly when `x` is bigger than the current `second`. That's the `else if`.

When the loop ends, `second` is the largest value strictly below the maximum: the second largest distinct value. Each buggy version breaks exactly one case of this argument, and the shrunk inputs are exactly those cases.

**Why random small inputs find bugs.** A bug needs some specific situation to show. If that situation shows up in, say, 1 in 50 random inputs, then 1,000 tries miss it with probability (49/50)^1000, about 1 in 600 million. Rare-but-possible situations get found quickly, as long as the generator can produce them at all. The danger isn't a rare situation; it's one your generator *can't* make, or makes so rarely it might as well be never. That's section 9.

**Why shrinking can't make things worse.** It only ever keeps an input that still fails. So the result is always a real failing input, and it's never bigger than the original.

## 8. Measure

How hard is each bug to find? Three generators, 100,000 tries each:

| Bug | small values (−10 to 10), length 0–8 | large values (±10⁹), length 0–8 | large values, length 50–100 |
|---|---|---|---|
| missing `x ≠ first` | found on try 2 | **not found** | **not found** |
| starting at zero | found on try 1 | found on try 37 | **not found** |
| not demoting `first` | found on try 10 | found on try 1 | found on try 1 |

Two lessons are in this table.

**Large values hide equality bugs.** The first bug needs two copies of the maximum. With values up to a billion, random lists essentially never contain duplicates at all:

![Random lists of five values from 0 to 9 contain a duplicate 70% of the time, so the duplicate bug is found on the second try; with values up to a billion, none of 100,000 lists had a duplicate and the bug was never found](../diagrams/ch03-value-range.svg)

Of 100,000 random lists of five values from 0 to 9, 70% contained a duplicate. With values from 0 to 10⁹, none did. A generator that looks more "realistic" with big numbers is much worse at finding bugs.

**Long inputs hide small-case bugs.** The starting-at-zero bug needs every value to be negative or zero. In a list of 50 to 100 random values, that never happens; in a list of two, it happens a quarter of the time. Long random inputs are also harder to shrink and to read.

So the default generator is **short lists, small values, with sizes 0 and 1 included**. Add a second generator with larger inputs only when you need to test something that only shows up at size, such as running time.

## 9. Break It

The stress tester itself has bugs to avoid. Here are the four that make it useless while it reports "all tries passed".

- **A generator that can't produce the trigger.** The large-value generator in section 8 ran 100,000 tries without finding a bug that small values found on the second try. "All tries passed" means only "no failure among the inputs this generator makes". When the stress tester passes, ask what inputs it *can't* make. Does it ever produce an empty list? Duplicates? Negatives? A single element?
- **A wrong oracle.** If the brute force has the same misunderstanding as the fast solution (both treat "second largest" as not requiring distinct values, say), they agree, and the test passes. The brute force must come from re-reading the problem statement, not from the fast solution. That's another reason to write it first.
- **Equality where validity is needed.** For problems with several correct answers, comparing answers for equality reports failures that aren't bugs, and after a few of those, people stop trusting the tester. Check validity.
- **No seed.** A failure you can't reproduce is a failure you can't confirm you've fixed. Always record the seed, and re-run the failing seed after every fix.

## 10. Variations

**Checking without a brute force.** Some problems have no simple brute force, or one too slow even for small inputs. You can still check **properties** of the output: a sorted output must be in order and contain the same elements as the input; a path in a graph must use real edges; a claimed subarray must actually have the claimed sum. Property checks don't prove the answer is *optimal*, but they catch a lot.

**Generators for other shapes.** `kit/gen` will grow throughout the book: random strings over a small alphabet (`"ab"` finds more bugs than all 26 letters, for the same reason small values do), random intervals, random trees, random graphs. The principle stays the same: small, and dense in the situations that cause bugs.

**Shrinking other shapes.** For strings, delete characters. For intervals, delete intervals and shorten them. For graphs, delete edges, then vertices. The shrinker's rule never changes: try something smaller, keep it if it still fails.

**Testing for speed.** The stress tester checks correctness on small inputs. Speed is checked separately, with chapter 2's doubling experiment on large worst-case inputs. A solution can be correct and still be O(n²) by accident.

## 11. Exercises

Solutions are in Appendix C.

1. **Build the kit.** Implement `kit/stress` and `kit/gen` in Python from the pseudocode in section 3. Test the tester: give it chapter 1's `pair_sum_broken` and check that it reports a failure and shrinks it to a one- or two-element list.
2. **Second smallest.** Write the brute force and the one-pass solution for the second *smallest* distinct value. Before running the stress tester, predict which edge cases from the checklist will matter. Then run it.
3. **Find the bug's trigger.** A solution to "is the list sorted in non-decreasing order?" compares each element with the next using `<` instead of `≤`. What's the smallest input on which it gives the wrong answer? Check your answer with the stress tester.
4. **A weak generator.** Write a generator for chapter 1's pair sum that never produces a failure for `pair_sum_broken`, even over a million tries. What does it have in common with the large-value generator in section 8?
5. **Validity checker.** For chapter 1's pair sum, write `agree` as a validity check. Then deliberately use equality instead, and count how many of 10,000 random tries report a false failure.

## 12. Checkpoint

You should now be able to:

- Explain why hand examples aren't enough, and what random comparison against a brute force adds.
- Write a stress tester: generator, oracle, agreement check, seed and shrinker.
- Design a generator that finds bugs: short inputs, small values, sizes 0 and 1 included.
- Write `agree` as a validity check when a problem has several correct answers.
- Read a shrunk failing input as a statement of the bug's trigger, and trace it by hand with a state table.
- Use the edge-case checklist when you can't run code.

Add to `kit/patterns`:

```text
signal: "track the top two / top k while scanning"
pattern: running state + an invariant for each variable; use "none", not 0, for "nothing yet"
example: second largest distinct (ch 3)
```

**Next:** [4. From Pseudocode to Python](04-from-pseudocode-to-python.md), the translation guide: each pseudocode operation, the Python tool that implements it, and what it costs.
