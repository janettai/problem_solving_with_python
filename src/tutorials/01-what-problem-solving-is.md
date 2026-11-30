# 1. What Problem Solving Is

## 1. Why This Exists

There are thousands of practice problems online and a few dozen ideas behind them. The common way to prepare is to work through hundreds of problems and remember the answers. That works until you meet a problem that's worded differently from the one you remember, or that combines two ideas, or that you simply haven't seen. Then a memorized answer is no help, and what you need is a way of *getting to* an answer.

That's what this book teaches. Experienced problem solvers don't usually see the answer straight away. What they have is a routine: questions they ask in a fixed order, which move them from "I don't know how to do this" to "this is slow but correct" to "this is fast and correct", and which also tell them, when they get stuck, what to try next. The routine is learnable, and it's the same for an interview question, a programming contest and a slow function in production code.

It's also what interviewers are actually assessing. A coding interview has a problem in it, but the interviewer is watching *how you get to the answer*: whether you clarify the question before solving it, whether you can produce a working solution and then improve it, whether you can say why it's correct and what it costs, and whether you test it. A candidate who reaches a good solution by a visible, sensible route does better than one who produces the optimal answer from memory and can't explain it.

This chapter introduces the method and works one problem through it from start to finish. The problem is simple on purpose. The method is the subject; the problem is just something to practise it on.

## 2. Mental Model

### A problem is a relationship between inputs and outputs

Strip away the story in a problem statement and what's left is a relationship: *given this input, produce an output that satisfies this condition*. "Given a list of numbers and a target, find two numbers that add up to the target." The input is a list and a number; the output is a pair of positions; the condition is that the numbers at those positions add up to the target.

Solving the problem means finding a procedure that always produces a valid output. Solving it *well* means finding one that does so with as little work as possible. Those are separate steps, and keeping them separate is the most important habit in this book. First get *any* correct procedure, however slow. Then make it faster without breaking it.

### The method

Every problem in this book is worked with the same six steps:

![The six-step method: understand, examples, brute force, find the bottleneck, improve, verify; a slow result loops back to the bottleneck, a wrong answer loops back to understanding](../diagrams/ch01-method.svg)

1. **Understand.** Restate the problem in your own words. What exactly is the input? What exactly must the output be? What are the constraints: how big can the input be, can values be negative, can they repeat? Most wrong answers come from solving a slightly different problem from the one that was asked.
2. **Examples.** Work two or three small cases by hand, including awkward ones: an empty input, one element, duplicates, no valid answer. Examples check that you understood the problem, and later they become your first tests.
3. **Brute force.** Write the most obvious correct solution, usually one that tries every possibility. It's often far too slow, and that's fine. It shows you understand the problem, it gives you a baseline, and it becomes the reference you test the fast solution against.
4. **Bottleneck.** Look at the brute force and ask where the time goes. Almost always, it's doing the same work over and over: searching the same list again, recomputing the same sum, re-exploring the same possibilities.
5. **Improve.** Find a way to stop repeating that work. This is where patterns come in: each pattern in this book is a standard way of removing one kind of repeated work.
6. **Verify.** Check the fast solution: against your hand examples, against the edge cases, and against the brute force on many random inputs. If it's wrong, go back. If it's still too slow, look for the next bottleneck.

The loops at the end matter. Problem solving isn't a straight line from statement to answer. A wrong answer often means you misunderstood the problem, so you go back to step 1; a slow answer means there's another bottleneck, so you go back to step 4.

### The bottleneck is repeated work

Step 4 is where most of the thinking happens, and it gets easier with one question: **what is this solution doing more than once?** A computer is fast at doing different things and wasteful at doing the same thing again. If a solution searches a list for each element, it searches the same list many times. If it adds up a range of numbers for each position, it adds the same numbers many times. Each repetition is a chance to do the work once, remember the result, and look it up later.

That idea, *remember what you've already worked out instead of redoing it*, is behind more than half the patterns in this book. Hashing (chapter 6) remembers what you've seen. Prefix sums (chapter 9) remember running totals. Dynamic programming (chapter 22) remembers the answers to subproblems. This chapter's problem uses the simplest version.

## 3. The Pattern

This chapter's pattern is the method itself. Before using it, we need a way to write algorithms down.

### Pseudocode

The book writes algorithms in **pseudocode**: a precise, readable notation close to Python, without Python's details. Here are the conventions. Appendix A has them on one page.

```text
function pair_sum(A, target):      a function with its inputs
    n ← length of A                ← is assignment: "n becomes the length of A"
    for i from 0 to n − 1:         both ends included; indentation shows what's inside
        if A[i] = target:          = compares (it never assigns)
            return i               ends the function with a result
    for each x in A:               visit every element, in order
    for each (i, x) in A:          ... with its index
    while lo ≤ hi:                 repeat while the condition holds
    seen ← empty map               a lookup table from keys to values
    seen[x] ← i                    store (or overwrite) a value under a key
    if x is in seen:               ask whether a key is present
    return none                    no answer exists
```

Lists are indexed from 0, like Python lists, and `A[i]` is the element at position `i`. Where a detail doesn't matter to the algorithm, the pseudocode says what to do in plain words ("sort A by start time") and leaves *how* to you. Each pseudocode line becomes one or two lines of Python, and chapter 4 lists the Python tool for each operation.

The pseudocode in this book has all been implemented in Python, line for line, and tested. If you translate it faithfully, it will work.

## 4. Worked Problem

**Pair sum.** Given a list of integers `A` and an integer `target`, find two different positions `i` and `j` such that `A[i] + A[j] = target`. Return the two positions, or report that no such pair exists.

This is the problem usually called *two sum*. Let's work it through the method.

### Step 1: Understand

Restate it: *I'm given a list of numbers and a target. I need to find two different positions whose numbers add up to the target.*

Then ask the questions the statement doesn't answer. In an interview, ask them out loud. On your own, write down the answer you're assuming.

- **Positions or values?** Positions. (If it were values, we'd return `3` and `7` rather than `1` and `4`.)
- **Can I use the same position twice?** No. "Two different positions". If the target is 10 and the list contains one 5, the answer isn't `5 + 5`. If it contains two 5s, it is.
- **Can the numbers repeat? Be negative? Be zero?** Yes to all three. Don't assume anything the problem doesn't promise.
- **Is the list sorted?** Not necessarily. (If it were, there's a better approach in chapter 7.)
- **What if several pairs work?** Return any one of them.
- **What if none works?** Report that, with `none`.
- **How big can the list be?** Up to a million numbers. That one matters most, and the next chapter explains why: it tells you how fast the solution has to be.

### Step 2: Examples

Work some small cases by hand.

- `A = [8, 3, 11, 5, 7, 2]`, `target = 10`. Two pairs work: `8 + 2` (positions 0 and 5) and `3 + 7` (positions 1 and 4). Either answer is correct.
- `A = [5, 1, 5]`, `target = 10`. The answer is positions 0 and 2: two different 5s.
- `A = [5]`, `target = 10`. No answer: there's only one 5.
- `A = []`, `target = 0`. No answer: there's nothing to pick.
- `A = [-4, 9, 1]`, `target = 5`. Positions 0 and 1: `-4 + 9 = 5`.

The first example already shows something useful: there can be more than one correct answer. Remember it; it matters when we test.

### Step 3: Brute force

The obvious approach is to try every pair of positions and check whether it adds up to the target:

```text
function pair_sum_brute(A, target):
    n ← length of A
    for i from 0 to n − 1:
        for j from i + 1 to n − 1:
            if A[i] + A[j] = target:
                return (i, j)
    return none
```

The inner loop starts at `i + 1` for two reasons: it never pairs a position with itself, and it never checks the same pair twice (pair `(1, 4)` is the same pair as `(4, 1)`).

Here's every pair the brute force can check on the first example, laid out as a grid. Row `i` and column `j` hold `A[i] + A[j]`, and only the cells above the diagonal (`j > i`) are checked:

![The brute force fills the upper triangle of an n-by-n grid of pairs: 15 pairs for 6 numbers, n(n-1)/2 in general; on the example it finds 8 + 2 in row 0](../diagrams/ch01-pairs-grid.svg)

The brute force reads the grid row by row and stops at the first 10. On this input, that's the fifth cell it checks: `8 + 2`, positions `(0, 5)`.

It's correct, and you can see why at a glance: it checks every pair, so if a valid pair exists, it finds one. That's the value of a brute force. It's the solution you trust.

### Step 4: Bottleneck

How much work is it? With 6 numbers there are 15 pairs. In general, with `n` numbers there are `n(n − 1) / 2` pairs, roughly `n² / 2`. When no pair adds up to the target, the brute force checks all of them. For a million numbers that's about 500 billion checks. Section 8 measures what that means in practice: hours.

So where's the repeated work? Look at what the inner loop is doing for a fixed `i`. It walks along the rest of the list asking "is this the number that goes with `A[i]`?". But we know exactly which number goes with `A[i]`: it's `target − A[i]`. For `A[i] = 8` and a target of 10, the inner loop is *searching the list for a 2*.

So the brute force is really this: *for each number, search the list for its partner*. That's `n` searches through the same list. The list doesn't change between searches; we're scanning it again and again for different values. That's the bottleneck.

### Step 5: Improve

The fix for "searching the same data over and over" is to put the data somewhere that answers "is this value here?" instantly. A **map** (a Python `dict`) does that: you can ask whether a key is present, and get the value stored under it, in about the same time no matter how many entries it holds. Chapter 6 explains how.

We could put the whole list into a map first and then look up each number's partner. But there's a neater version that needs only one pass. Walk through the list once. For each number, ask: *have I already seen its partner?* If yes, we've found a pair. If no, remember this number (and where it was) and move on.

```text
function pair_sum(A, target):
    seen ← empty map                   number → the position where we saw it
    for each (j, x) in A:
        need ← target − x
        if need is in seen:
            return (seen[need], j)
        seen[x] ← j
    return none
```

Every pair gets found when the scan reaches its *second* element: by then, the first element is already in the map. Each number is looked at once, and each lookup is quick, so the whole thing takes time proportional to `n` instead of `n²`.

Notice the order of the last three lines: look up the partner *first*, then store the current number. That order is deliberate, and section 9 shows what happens if you swap it.

> **Say it out loud.** In an interview, narrate the step from brute force to improvement: "The brute force checks all pairs, which is quadratic. For each number, I already know the partner I'm looking for, so the inner loop is just a search. If I keep the numbers I've seen in a hash map, each search becomes a constant-time lookup, and the whole thing is linear, at the cost of linear extra memory." That's the reasoning the interviewer wants to hear, and it takes fifteen seconds.

## 5. Test It

Step 6 of the method is *verify*. Start with the hand examples from step 2.

| Input | Expected | `pair_sum` returns |
|---|---|---|
| `[8, 3, 11, 5, 7, 2]`, 10 | `(0, 5)` or `(1, 4)` | `(1, 4)` |
| `[5, 1, 5]`, 10 | `(0, 2)` | `(0, 2)` |
| `[5]`, 10 | `none` | `none` |
| `[]`, 0 | `none` | `none` |
| `[-4, 9, 1]`, 5 | `(0, 1)` | `(0, 1)` |

Then think about **edge cases**, the inputs at the boundaries where bugs live:

- **Empty and tiny inputs:** zero or one element. No pair is possible.
- **Duplicates:** two equal numbers that form the pair (`[5, 5]`, target 10), and one number that would need to be used twice (`[5]`, target 10).
- **Negatives and zero:** `[0, 0]` with target 0; `[-3, 3]` with target 0.
- **No answer at all:** the case where the brute force does the most work.
- **The pair at the very ends:** the first and last elements.

Hand examples catch misunderstandings, but they're only as good as your imagination. The stronger test is to **compare the fast solution with the brute force on many random inputs**. Generate a small random list and a random target, run both, and check that they agree. Do that thousands of times. Chapter 3 turns this into a reusable tool; here's the idea:

```text
repeat 20,000 times:
    A ← a random list of 0 to 8 numbers, each between −5 and 5
    target ← a random number between −10 and 10
    slow ← pair_sum_brute(A, target)
    fast ← pair_sum(A, target)
    check that both found a pair, or both found none
    check that fast's answer is a valid pair
```

There's a subtlety in those last two lines. On the first example the brute force returns `(0, 5)` and the fast version returns `(1, 4)`. Both are right. Checking `slow = fast` would report a bug that isn't there. When a problem allows several correct answers, the test must check that the answer is **valid**, not that it equals another solution's answer. In a run of 2,000 random lists of eight numbers, the two algorithms returned different but valid pairs on 322 of them.

`pair_sum` passed all 20,000 random cases.

## 6. What the Computer Did

Here's `pair_sum` on the first example, one frame per step. The map `seen` grows as the scan moves right, and each step asks one question of it:

![Frames of the one-pass algorithm on [8, 3, 11, 5, 7, 2] with target 10: at each index it computes the partner it needs, checks the seen map, and stores the number; at index 4, 7 needs 3, which was seen at index 1](../diagrams/ch01-hash-frames.svg)

Look at frame `j = 3`. The number is 5 and the partner it needs is also 5. Is 5 in `seen`? Not yet, because we check *before* storing, so the 5 can't pair with itself. That's the "two different positions" rule enforced by the order of two lines.

At `j = 4` the number is 7, it needs a 3, and the 3 was stored at position 1. The answer is `(1, 4)`. The brute force found a different pair, `(0, 5)`, because it searches in a different order: it fixes the *first* position and looks right, while the one-pass algorithm fixes the *second* position and looks left. Each finds the pair that comes first in its own search order.

On this input both algorithms did about the same amount of work: five checks for the brute force, five steps for `pair_sum`. Small inputs don't separate algorithms. The difference shows on large inputs, and it's largest when there is no answer:

| n | pairs the brute force checks | steps `pair_sum` takes |
|---|---|---|
| 6 | 15 | 6 |
| 1,000 | 499,500 | 1,000 |
| 8,000 | 31,996,000 | 8,000 |
| 1,000,000 | 499,999,500,000 | 1,000,000 |

## 7. Why It Works

"It passed the tests" is evidence. An argument for *why* it's correct is better, because it covers inputs you didn't test. The argument here uses an **invariant**: a statement that's true at every step of the loop. Invariants are the main tool this book uses to explain why algorithms work.

**Invariant:** when the loop is about to look at position `j`, the map `seen` contains every number at positions `0` to `j − 1`, each with a position where it occurs.

It's true before the first step (`j = 0`: no positions before it, and `seen` is empty), and each step keeps it true by adding `A[j]` at the end. Now the argument:

- **If it returns a pair, the pair is valid.** It returns `(seen[need], j)` only when `need` is in `seen`. By the invariant, `seen[need]` is a position before `j` holding the value `need = target − A[j]`. So the two positions are different, and their numbers add up to `target`.
- **If a valid pair exists, it returns one.** Take any valid pair `(i, j)` with `i < j`. If the loop hasn't already returned when it reaches `j`, then by the invariant `A[i]` is in `seen`, and `A[i] = target − A[j]` is exactly what it looks up. So it returns at `j` or earlier.
- **If it returns `none`, there's no pair.** That's the previous point turned around.

**Cost.** The loop runs at most `n` times. Each step does a subtraction, one map lookup and one map store, and a Python `dict` does lookups and stores in constant time on average (chapter 6 explains the "on average"). So the time is proportional to `n`, written **O(n)**; chapter 2 defines the notation properly. The brute force is **O(n²)**.

The improvement isn't free: the map holds up to `n` entries, so `pair_sum` uses O(n) extra memory where the brute force used almost none. **Trading memory for time** is the most common deal in this book, and it's almost always a good one: memory is plentiful, and an O(n²) algorithm on a million inputs never finishes.

## 8. Measure

Theory says the brute force grows with `n²` and `pair_sum` with `n`. Here are the measurements, on inputs with no valid pair (the worst case for both), from Python implementations of the two pseudocode functions:

| n | brute force | `pair_sum` |
|---|---|---|
| 1,000 | 0.011 s | 0.00004 s |
| 2,000 | 0.044 s | 0.00008 s |
| 4,000 | 0.187 s | 0.00016 s |
| 8,000 | 0.731 s | 0.00033 s |
| 100,000 | | 0.005 s |
| 1,000,000 | | 0.055 s |

Read the columns as *ratios*. Each time `n` doubles, the brute force takes about **four times** as long (0.044 → 0.187 → 0.731), which is what `n²` predicts: twice the numbers, four times the pairs. `pair_sum` takes about **twice** as long, as `n` predicts.

The brute force wasn't run at a million. Extending the pattern from 8,000 (125 times as many numbers means 125² times as long), it would take about 0.731 × 15,625 ≈ 11,400 seconds: **over three hours**, against 0.055 seconds for `pair_sum`. Same answers, same machine; the difference is entirely in the algorithm. At the sizes interview problems usually state, that's the difference between passing and timing out.

## 9. Break It

Here's a version that looks equivalent. It stores the current number first, then looks for its partner:

```text
function pair_sum_broken(A, target):
    seen ← empty map
    for each (j, x) in A:
        seen[x] ← j                     stored first...
        need ← target − x
        if need is in seen:             ...so x can find itself
            return (seen[need], j)
    return none
```

Run it on the hand examples from step 2 and it returns something for every one of them: `(3, 3)` for the first, `(0, 0)` for `[5, 1, 5]`, `(0, 0)` for `[5]`. If you only glance at whether a pair came back, it looks fine. Check each answer against the problem and three of the five are wrong. The random comparison with the brute force catches it at once, because it checks every answer for validity, and the smallest failing input it finds is `A = [1]`, `target = 2`:

![With the two lines swapped, the number 1 is stored before its partner is looked up, so it finds itself and the algorithm returns (0, 0) for [1] with target 2](../diagrams/ch01-store-first.svg)

The number 1 needs a partner of 1, and because it was stored a moment earlier, it finds *itself*. The broken version returns `(0, 0)`, using one position twice. The brute force correctly says `none`. It's exactly the "two different positions" rule from step 1, broken by the order of two lines.

Two lessons. First, this is why the invariant said "positions `0` to `j − 1`": the map must hold only what came *before* the current position. Storing first breaks the invariant. Second, notice how the bug was found. Not by reading the code, which looks fine, but by comparing against a slow solution that's obviously correct, on inputs small enough to understand. That's the testing habit this book builds, and chapter 3 makes it a tool.

## 10. Variations

Each of these is solved with the same idea, *remember what you've seen so you can ask about it in one step*, adjusted to the question.

**Yes or no.** "Does any pair add up to the target?" Positions aren't needed, so the map can be a **set** of seen values. The structure of the loop doesn't change.

**A pair with difference `k`.** "Find two positions whose numbers differ by exactly `k`." For each `x`, the partner could be `x − k` or `x + k`, so check both. With `k = 0`, this asks for a repeated number, and checking before storing makes that case come out right too.

**Count the pairs.** "How many pairs `i < j` have `A[i] + A[j] = target`?" Instead of storing one position per value, store *how many times* each value has been seen. When the scan reaches `x`, every earlier copy of `target − x` forms a pair with it:

```text
function count_pairs(A, target):
    count ← empty map                  number → how many times seen so far
    pairs ← 0
    for each x in A:
        pairs ← pairs + (count[target − x], or 0 if absent)
        count[x] ← (count[x], or 0 if absent) + 1
    return pairs
```

**The list is sorted.** Then there's a way that uses no extra memory: one pointer at each end, moving inward. That's chapter 7, and it's a good example of how one extra fact in the problem (sorted!) changes the best approach. Always ask whether the input has structure you can use.

**Three numbers.** "Find three positions whose numbers add up to the target." Fix the first number, then solve pair sum on the rest for `target − A[i]`. That's `n` runs of an O(n) algorithm: O(n²), against O(n³) for trying every triple. Using a solved problem as a step in a bigger one is the most common way hard problems are solved.

## 11. Exercises

Work each one through all six steps, and write down your step-1 questions and step-2 examples, not just the final pseudocode. Solutions are in Appendix C.

1. **Pair sum, two lists.** Given lists `A` and `B` and a target, find a position `i` in `A` and `j` in `B` with `A[i] + B[j] = target`. Brute force, then improve. *Hint: which list should go into the map?*
2. **Nearby duplicate.** Given a list and a number `k`, decide whether some value appears at two positions at most `k` apart. *Hint: for each value, which earlier position is the only one worth remembering?*
3. **Pair product.** Find two positions whose numbers multiply to a given target. *Hint: division replaces subtraction, but think hard about zero, both as a number in the list and as the target.*
4. **Count the pairs, carefully.** Run `count_pairs` by hand on `A = [5, 5, 5]`, target 10. How many pairs should there be? Does the order of the two lines in the loop matter here, as it did in section 9?
5. **Closest pair sum.** Find the pair whose sum is *closest* to the target, without having to equal it. Why doesn't the map help any more? Write the brute force, and keep it: chapter 7 comes back to this one.

## 12. Checkpoint

You should now be able to:

- Name the six steps of the method and say what each produces: a restated problem, examples, a brute force, a bottleneck, an improvement, verification.
- Ask clarifying questions before solving, especially about duplicates, empty input, multiple answers and input size.
- Write a brute force and use it as the reference for testing a faster solution.
- Find a bottleneck by asking "what work is repeated?", and recognize *searching the same data again and again* as a job for a map or set.
- State an invariant for a loop and use it to argue the loop is correct.
- Explain why a test must check that an answer is valid, not that it equals another solution's answer, when several answers are correct.
- Read and write the book's pseudocode.

Add your first entry to `kit/patterns`:

```text
signal: "find two elements that combine to X" (sum, difference, match)
pattern: one pass + a map of what you've seen; look up the partner before storing
example: pair sum (ch 1)
```

**Next:** [2. Counting the Cost](02-counting-the-cost.md), where the O(n) and O(n²) of this chapter get precise definitions, and where we work out from a problem's input size how fast a solution has to be.
