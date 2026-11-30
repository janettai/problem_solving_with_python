# 14. Stacks and Queues

## 1. Why This Exists

A stack and a queue are lists with a rule about where you may add and remove. A **stack** adds and removes at the same end: the last thing in is the first thing out, like a pile of plates. A **queue** adds at the back and removes from the front: first in, first out, like a line at a shop.

Restricting a structure sounds like a loss. It's actually what makes these two useful as problem-solving tools, because the restriction matches the shape of many problems. Anything **nested** (brackets, function calls, undo history, an expression inside an expression) is last-in-first-out: the most recently opened thing must close first. Anything processed **in arrival order** (tasks, messages, the frontier of a breadth-first search in chapter 19) is first-in-first-out.

The most powerful idea in this chapter goes further: the **monotonic stack**, a stack kept in sorted order, which answers "what's the next element greater than this one?" for every position in a single O(n) pass. It, and its cousin the monotonic queue, solve a family of problems whose brute forces are O(n²) and whose fast solutions are hard to find any other way.

## 2. Mental Model

![A stack adds and removes at the same end, so the last item pushed is the first popped; a queue adds at the back and removes from the front, so items leave in arrival order](../diagrams/ch14-stack-queue.svg)

In Python, a **list is a stack**: `append` pushes, `pop` pops, `L[-1]` peeks, all O(1). A **`deque` is a queue** (and also a double-ended queue): `append` adds at the back, `popleft` removes from the front, both O(1). Don't use a list as a queue: `pop(0)` is O(n) (chapter 2 measured it).

### The stack remembers what's unfinished

The way to think about a stack in problem solving: it holds the things you've started and haven't finished, with the most recent on top. When something finishes, it's always the most recent unfinished thing. An opening bracket is unfinished until its closing bracket arrives. A day is "waiting" until a warmer day arrives. The stack holds exactly the waiting items, in the order they'll be resolved.

### Monotonic stacks: discard what can never matter

Suppose you're scanning temperatures and, for each day, want the number of days until a warmer one. Keep a stack of the days that are **still waiting**. When a new day arrives, it resolves every waiting day that's colder than it, and those are all on top of the stack (because the stack is in decreasing order: a colder day can't sit beneath a warmer waiting day, or the warmer one would have resolved it). Pop them, record their answers, and push the new day.

The stack stays in decreasing order from bottom to top. That's what "monotonic" means, and it's what makes the pops correct: the items to resolve are always a run at the top.

## 3. The Pattern

**Matching and nesting:**

```text
stack ← empty
for each item:
    if it opens something: push it
    if it closes something:
        if the stack is empty or the top doesn't match: fail
        pop
at the end: success only if the stack is empty
```

**Next greater element** (monotonic stack of indices):

```text
answer ← a list of "none" (or 0) for every position
stack ← empty                                 indices whose answer isn't known yet
for i from 0 to n − 1:
    while the stack isn't empty and A[top of stack] < A[i]:
        j ← pop
        answer[j] ← i                         i is j's next greater element
    push i
```

**Signals:**

- Brackets, tags, nested structures, "valid", "balanced", "decode `3[ab]`", evaluate an expression.
- "Next greater/smaller element", "how many days until", "span", "the nearest larger to the left/right".
- "Largest rectangle", "trapping rain water": problems where each element's answer depends on the nearest larger or smaller elements on both sides.
- "Maximum/minimum of every window of size k": a monotonic queue.

## 4. Worked Problem

**Days until warmer.** Given daily temperatures, return for each day the number of days until a strictly warmer temperature, or 0 if there's none. For `[73, 74, 75, 71, 69, 72, 76, 73]`, the answer is `[1, 1, 4, 2, 1, 1, 0, 0]`. `n` is up to 10⁵.

### Brute force

For each day, scan forward for the first warmer day:

```text
function days_until_warmer_brute(T):
    answer ← a list of n zeros
    for i from 0 to n − 1:
        for j from i + 1 to n − 1:
            if T[j] > T[i]:
                answer[i] ← j − i
                stop the inner loop
    return answer
```

O(n²) in the worst case: a strictly decreasing sequence, where no day ever finds a warmer one and every scan runs to the end.

### Bottleneck

Many scans cover the same days. In `75, 71, 69, 72`, the scans from 71 and from 69 both walk forward to 72. More importantly, a scan from 75 walks past 71 and 69, which are colder and therefore irrelevant to 75's answer. The repeated work is scanning days that can't be the answer.

Turn the question around: instead of each day searching forward for its answer, let each new day **resolve** the earlier days it answers. A new day answers every earlier unresolved day that's colder. Which earlier days are unresolved? Exactly those that haven't yet seen a warmer day, and they form a decreasing sequence (otherwise a later warmer one would have resolved an earlier colder one). So keep them on a stack:

```text
function days_until_warmer(T):
    answer ← a list of n zeros
    waiting ← empty stack                   indices of days with no warmer day yet
    for i from 0 to n − 1:
        while waiting is not empty and T[top of waiting] < T[i]:
            j ← pop from waiting
            answer[j] ← i − j
        push i onto waiting
    return answer
```

![Day by day, a stack of earlier days still waiting for a warmer temperature: each new day pops every colder day from the top and records how long it waited, then is pushed itself, so the stack stays decreasing](../diagrams/ch14-monotonic.svg)

Days still on the stack at the end never found a warmer day, and keep their 0.

> **Say it out loud.** "I keep a stack of days that haven't found a warmer day yet; their temperatures decrease from bottom to top. Each new day pops every colder day off the top, which gives those days their answers, and then waits on the stack itself. Each day is pushed and popped at most once, so it's O(n)."

## 5. Test It

Against the brute force, with temperatures from 0 to 5 (so equal temperatures are common): `days_until_warmer` passes 50,000 tries.

Popping on `≤` instead of `<` fails on the 2nd try and shrinks to `[3, 3]`. Section 9.

**Valid brackets** (the matching template), against an oracle that repeatedly deletes adjacent matching pairs `()` and `[]` until nothing changes: passes 50,000 tries on random strings of brackets. Two shortcuts fail:

- **Not checking that the stack is empty at the end** fails on the 1st try and shrinks to `"["`: an unclosed bracket.
- **Just counting** that each kind of bracket has as many openers as closers fails on try 26. The one-deletion shrinker stops at `")[[][]]("`, eight characters, because deleting any single character unbalances the counts and makes both versions say "invalid". A shrinker that also tries deleting *two* characters at once gets it down to `")("`: equal counts, wrong order. A shrinker that only removes one element at a time can get stuck when the bug needs elements removed in pairs, so when a shrunk input still looks big, try a stronger shrink.

![Processing {[]()} with a stack: opening brackets are pushed, each closing bracket pops and must match the top, and the stack is empty at the end; in ([)] the closing parenthesis meets [ on top, so it is invalid](../diagrams/ch14-brackets.svg)

## 6. What the Computer Did

The frames above trace the stack on the example. Look at day 5 (72): the stack holds 75, 71, 69. 69 < 72, pop: day 4 waited 1 day. 71 < 72, pop: day 3 waited 2 days. 75 > 72, stop. Push 72. Then day 6 (76) pops 72 (day 5 waited 1) and 75 (day 2 waited 4), and the stack is just 76.

Count the operations: 8 pushes and 6 pops. Every day is pushed exactly once, and popped at most once. That's the whole cost argument.

## 7. Why It Works

**Invariant:** after processing day `i`, the stack holds exactly the days among `0..i` that haven't seen a strictly warmer later day, in increasing order of index, and their temperatures are non-increasing from bottom to top.

- When day `i` arrives, the days it resolves are the waiting days colder than `T[i]`. Because temperatures on the stack are non-increasing upward, those days form a contiguous run at the top: the `while` loop pops exactly them.
- Is `i` the *first* warmer day for each popped day `j`? Yes: if an earlier day between `j` and `i` had been warmer than `T[j]`, it would have popped `j` already.
- After the pops, the top (if any) is at least `T[i]`, so pushing `i` keeps the order. Day `i` itself hasn't seen a warmer day yet, so it belongs on the stack.

**Cost:** n pushes, at most n pops, O(1) each: O(n) time, O(n) space for the stack. This is chapter 8's pointer-movement argument in another form: count how many times each element can move, not how many times the inner loop might run.

## 8. Measure

| n | brute force, random | brute force, decreasing | stack, decreasing |
|---|---|---|---|
| 2,000 | 0.0005 s | 0.022 s | 0.00008 s |
| 4,000 | 0.0013 s | 0.085 s | 0.00014 s |
| 8,000 | 0.0059 s | 0.335 s | 0.00027 s |

On random temperatures, a warmer day usually comes soon, so the brute force looks fast. Its worst case, a decreasing sequence, is quadratic: 4 times slower per doubling. The stack is linear on every input: 0.0056 s for 100,000 days and 0.058 s for a million. As in chapter 12, the worst case had to be constructed on purpose.

## 9. Break It

**The wrong comparison.** Here's the shrunk failure for the version that pops while `T[top] ≤ T[i]`:

![With temperatures [3, 3], popping when the top is less than or equal to today wrongly reports that day 0 waited one day for a warmer day; the correct comparison is strictly less than](../diagrams/ch14-equal-bug.svg)

Equal isn't warmer. With `≤`, the second 3 pops the first and reports a wait of 1. The comparison in a monotonic stack decides *which question it answers*: `<` for "next strictly greater", `≤` for "next greater or equal". Both are useful, for different problems. Random tests with a small value range (0 to 5 here) are what make equal neighbours common enough to catch it on the second try.

**Popping from an empty stack.** In bracket matching, a closing bracket with nothing on the stack (`")"`) must fail, not crash or be ignored. Check emptiness before every pop.

## 10. Variations

**Sliding window maximum.** The maximum of every window of size k. A max can't be "subtracted" when it leaves the window (chapter 8), so keep a **monotonic queue**: a deque of indices whose values decrease from front to back. When a new element arrives, pop from the back every element that's smaller or equal (they can never be a window maximum again, because the new element is larger and will stay in the window longer). Then, if the front index has slid out of the window, pop it from the front. The front is the maximum:

![For each position of a window of three over [1, 3, -1, -3, 5, 3, 6, 7], the deque holds decreasing candidates; the front is the maximum, giving 3, 3, 5, 5, 6, 7](../diagrams/ch14-window-max.svg)

```text
function window_max(A, k):
    dq ← empty deque                     indices; values decrease from front to back
    out ← empty list
    for i from 0 to n − 1:
        while dq is not empty and A[back of dq] ≤ A[i]:
            pop from the back of dq
        add i at the back of dq
        if front of dq ≤ i − k:           the front has left the window
            pop from the front of dq
        if i ≥ k − 1:
            append A[front of dq] to out
    return out
```

O(n), whatever k is. Forgetting the "left the window" check fails on the 1st try and shrinks to `[1, 0]` with k = 1: it reports 1 for the second window, which contains only 0. At n = 20,000 and k = n/2, recomputing each window's max took 0.71 s; the deque took 0.0017 s.

**Largest rectangle in a histogram.** For each bar, the widest rectangle of its height extends left and right until a shorter bar. A monotonic stack of increasing heights finds both boundaries in one pass: when a shorter bar arrives, every taller bar popped has found its right boundary, and the bar beneath it on the stack is its left boundary. Passes 50,000 tries against the O(n²) brute force.

**Evaluate an expression** (`"3 + 2 * (4 − 1)"`). A stack of numbers and a stack of operators, or a recursive descent parser (chapter 15). Parentheses push a new context; closing one pops it.

**Decode a string** (`"3[a2[c]]"` → `"accaccacc"`). On `[`, push the current string and repeat count; on `]`, pop and repeat. Nested structure, so a stack.

**Min stack.** A stack that also returns its minimum in O(1). Push pairs `(value, minimum so far)`; the minimum is always in the top pair.

**Queue from two stacks.** Push onto an "in" stack; to dequeue, pop from an "out" stack, refilling it from "in" (reversing the order) only when it's empty. Each element moves at most twice: amortized O(1).

## 11. Exercises

Solutions are in Appendix C.

1. **Next greater element, circular.** The list wraps around (after the last element comes the first). Find each element's next greater value. *Hint: scan the list twice.*
2. **Stock span.** For each day, how many consecutive days up to and including today had a price at most today's? Which direction does the monotonic stack face?
3. **Remove adjacent duplicates.** Repeatedly delete pairs of adjacent equal letters (`"abbaca"` → `"ca"`). One pass with a stack.
4. **Sliding window minimum.** Adapt `window_max`. What changes, and what stays the same?
5. **Trapping rain water.** Bars of given heights; how much water is trapped between them after rain? Solve it with a monotonic stack, then with two pointers (chapter 7), and stress-test both against an O(n²) brute force.

## 12. Checkpoint

You should now be able to:

- Use a list as a stack and a `deque` as a queue, at O(1) per operation.
- Recognize nesting (LIFO) and arrival order (FIFO) in a problem.
- Validate brackets: match on every close, check emptiness before popping and at the end.
- Build a monotonic stack for "next greater/smaller", choose `<` or `≤` deliberately, and prove it's O(n) by counting pushes and pops.
- Maintain a monotonic deque for sliding-window maximum, expiring indices that leave the window.
- Recognize when a one-deletion shrinker gets stuck, and try deleting pairs.

Add to `kit/structures`: a monotonic queue (deque of indices with "push" that pops smaller values, and "expire" for the front).

Add to `kit/patterns`:

```text
signal: brackets, nesting, "decode", "evaluate"
pattern: stack of unfinished things; match on close; empty at the end
example: valid brackets (ch 14)

signal: "next greater/smaller", "days until", "span", "largest rectangle"
pattern: monotonic stack of indices; each new element resolves the ones it beats
example: days until warmer (ch 14)

signal: "max/min of every window of size k"
pattern: monotonic deque; pop smaller from the back, expire from the front
example: sliding window maximum (ch 14)
```

**Next:** [15. Recursion](15-recursion.md): solving a problem by solving smaller copies of it, and trusting that the smaller copies work.
