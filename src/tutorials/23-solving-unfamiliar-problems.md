# 23. Solving Unfamiliar Problems

## 1. Why This Exists

Every chapter so far has told you its pattern in its title. Real problems don't. An interview question, a contest problem or a slow function at work arrives as a story, and the first job is to work out which of the book's ideas it needs, or which two. Sometimes the wording gives it away ("contiguous subarray", "k largest"). Sometimes the obvious pattern is wrong. Sometimes nothing comes to mind at all.

This chapter is about that situation. It gives you a map from a problem's signals to patterns, a sequence of questions to ask when you're stuck, a worked problem that needs two patterns at once, and the habits that make the difference under interview conditions: clarifying, narrating, managing time and testing by hand. It ends with two mock interviews, worked as they'd actually go, with debriefs.

None of it replaces practice. But practice is far more effective when each problem you solve updates your pattern table (`kit/patterns`) and your sense of which signals mean what. That's been the habit since chapter 1, and this chapter is where it pays off.

## 2. Mental Model

### Recognize, then verify

Recognizing a pattern is a guess, not a solution. The process is: read the problem, notice its signals, propose a pattern, and then *verify* the guess against the constraints and a small example before committing. Here's the map, collected from the 22 chapters before this one:

![A table from signals in a problem's wording to the pattern to try first, with the chapter for each: pairs to hashing or two pointers, contiguous pieces to windows and prefix sums, intervals to sorting, and so on down to dynamic programming](../diagrams/ch23-map.svg)

Two checks turn a guess into a plan:

- **Constraints** (chapter 2). n ≤ 20 says exponential is fine; n ≤ 10⁵ says O(n log n); n ≤ 10⁹ says logarithmic or a formula. If your candidate pattern's cost doesn't fit, it's the wrong pattern, or the right pattern needs improving.
- **A small example by hand.** Run your idea on three or four elements. Patterns that don't fit usually fail visibly in the first few steps.

### The method still applies

When recognition fails, fall back on the method from chapter 1, which never depended on recognizing anything: understand, examples, brute force, bottleneck, improve, verify. The brute force always exists. The bottleneck is always some repeated work. And the patterns in this book are a catalogue of ways to remove repeated work, so finding the bottleneck usually leads back to a pattern.

## 3. The Pattern

### When you're stuck

![Seven questions for when you are stuck, in order: restate the problem, examine the brute force, find repeated work, consider sorting or binary search, change the viewpoint, solve an easier version, and look for two patterns combined](../diagrams/ch23-stuck.svg)

Each question has rescued a problem earlier in the book:

1. **Restate it, and work a tiny example.** Chapter 1's clarifying questions; chapter 3's "the oracle comes from re-reading the problem".
2. **What does the brute force do?** Every chapter started there.
3. **What does it repeat?** Hashing (6), prefix sums (9), memoization (22).
4. **Would sorting help? Is the answer monotone?** Chapters 10 and 11.
5. **Change the viewpoint.** "Ending here" instead of "starting here" gave Kadane's algorithm (5) and the diameter (17); processing from the right gave leaders (5); "let each new element resolve old ones" gave the monotonic stack (14); "the last choice" gave every DP recurrence (22).
6. **Solve an easier version.** Drop a constraint, solve that, then add it back. Three sum was pair sum plus a loop (7).
7. **Is it two patterns?** Many harder problems are a familiar pattern whose inner step needs a second pattern. The worked problem is one.

### Interview habits

![A 45-minute interview divided into clarifying and examples (5 minutes), brute force (5), a better idea with its cost (8), writing code (15), testing by hand (7) and questions (5)](../diagrams/ch23-interview.svg)

- **Clarify first.** Inputs, outputs, edge cases, size. Ask; don't assume. It's the cheapest five minutes of the interview.
- **Say the brute force out loud, with its cost.** It shows you understand the problem, and it's a fallback if the better idea doesn't come.
- **Narrate.** Every chapter's "say it out loud" box is the model: the bottleneck, the idea, the cost, in three or four sentences. An interviewer can help someone whose thinking they can see.
- **Settle the idea before coding.** Code written before the idea is clear gets rewritten, and rewriting is where the time goes.
- **Test by hand.** Trace a small example through your code, line by line, out loud. Then run the edge-case checklist (chapter 3). Finding your own bug scores better than not having one found.

## 4. Worked Problem

**Longest calm stretch.** Given a list of integers and a limit L, find the length of the longest contiguous subarray in which the difference between the largest and smallest element is at most L. For `[10, 1, 2, 4, 7, 2]` with L = 5, the answer is 4 (`[2, 4, 7, 2]`: max 7, min 2). n is up to 10⁵.

### Recognize

"Longest contiguous subarray" plus a condition: the map says sliding window (chapter 8). Check monotonicity: if a window's max − min is at most L, so is every smaller window inside it, and if it exceeds L, every larger window containing it does too. Monotone, so the window applies. Constraint 10⁵: O(n) or O(n log n) needed.

### Brute force

Every subarray, computing its max and min: O(n³), or O(n²) by extending each start's running max and min. The cubic version is the oracle.

### The bottleneck inside the window

The window template needs a summary that updates in O(1) when elements enter on the right and leave on the left. A running max and min handle *entering*. But when the current maximum *leaves* on the left, what's the new maximum? A plain variable can't say. That's exactly the problem chapter 14 solved with a **monotonic deque**: it keeps, in order, the elements that could still become the maximum, so the front is always the window's maximum, even after elements leave.

So this problem is **two patterns**: a sliding window, whose summary is two monotonic deques (one for the maximum, one for the minimum).

```text
function longest_calm(A, L):
    maxq ← empty deque           indices; values decrease from front to back
    minq ← empty deque           indices; values increase from front to back
    left ← 0
    best ← 0
    for right from 0 to n − 1:
        while maxq not empty and A[back of maxq] < A[right]: pop back of maxq
        add right to the back of maxq
        while minq not empty and A[back of minq] > A[right]: pop back of minq
        add right to the back of minq
        while A[front of maxq] − A[front of minq] > L:
            left ← left + 1
            if front of maxq < left: pop front of maxq
            if front of minq < left: pop front of minq
        best ← max(best, right − left + 1)
    return best
```

![A sliding window over [10, 1, 2, 4, 7, 2] with a decreasing deque for the maximum and an increasing deque for the minimum; the window shrinks whenever max minus min exceeds 5, and the longest valid window is [2, 4, 7, 2]](../diagrams/ch23-window.svg)

Each index enters and leaves each deque at most once, and `left` moves at most n times: O(n).

> **Say it out loud.** "Longest contiguous subarray with a monotone condition, so a sliding window. The window needs its max and min as elements leave, so I'll keep a monotonic deque for each. I extend right, update both deques, shrink from the left while max minus min is over the limit, and record the window length. Every index enters and leaves each deque once: O(n)."

## 5. Test It

Against the cubic brute force, on 1 to 8 values from 0 to 9 with L from 0 to 5: the two-deque window passes 50,000 tries.

A version that tracks the max and min in plain variables (updated only as elements enter) fails on the 6th try and shrinks to `[5, 0, 0]` with L = 4. Section 9.

A curiosity the stress tester turned up: replacing the shrinking `while` with an `if` (move `left` at most one step per new element) *also* passes 50,000 tries. For "longest window" problems, a window that never shrinks below its best length still reports the right maximum, because it only grows when a longer valid window appears. It's a known trick, but notice how you'd find out: by testing, not by guessing. When an "obviously wrong" change passes a thorough stress test, it's worth understanding why.

## 6. What the Computer Did

The frames above: at index 1, the 1 can't share a window with the 10 (difference 9), so `left` moves past the 10 and both deques lose it. At index 4, the 7 makes max − min = 7 − 1 = 6 > 5, so `left` moves past the 1, and the min deque's front (the 1) expires. At index 5, the 2 pops the larger minimum candidates from the min deque's back, and the window `[2, 4, 7, 2]` reaches length 4.

The max deque holds `[7, 2]` at the end: 7 is the current maximum, and the trailing 2 is kept because it would become the maximum if the 7 left the window first.

## 7. Why It Works

The window part is chapter 8's argument: the condition is monotone, so for each `right`, the window `A[left..right]` after shrinking is the longest valid window ending at `right`, and the best over all `right` is the answer.

The deque part is chapter 14's invariant, applied twice: the max deque holds the indices in the window that are larger than everything after them, in decreasing order of value, so its front is the window's maximum; the min deque is the mirror image. Elements popped from the back can never be a future maximum (a larger, later element will outlast them in the window), and the front is popped exactly when it leaves the window.

Combining patterns works when each one's invariant only depends on things the other maintains. Here, the window needs "the current max and min" in O(1), and the deques need "which indices are in the window", which the window's `left` provides.

## 8. Measure

| n | brute force (cubic) | window + two deques |
|---|---|---|
| 500 | 0.23 s | 0.0001 s |
| 1,000 | 1.76 s | 0.0002 s |
| 2,000 | 13.4 s | 0.0004 s |
| 1,000,000 | | 0.19 s |

## 9. Break It

**A summary that can't handle removals.** Here's the plain-variables version's shrunk failure: `[5, 0, 0]`, L = 4. The right answer is 2 (`[0, 0]`). The window starts with 5, then 0 arrives: max − min = 5 > 4, so `left` moves past the 5. But the variable `max` still says 5, because nothing can tell it the next-largest value. The window never looks valid again, and the answer comes out as 1.

It's the same lesson as chapter 8's sliding window maximum: when a summary has to survive elements *leaving*, a running value isn't enough. Sums can be subtracted; counts can be decremented; maxima and minima need a structure that remembers the runners-up. Recognizing *that* requirement is how you know a second pattern is needed.

**Interview-shaped failures.** The common ways a correct idea still fails in an interview are not algorithmic: starting to write before the approach is clear, falling silent while thinking, skipping the hand test, and running out of time with half-written code. The time budget above exists to prevent the last one: if the better idea hasn't come after about ten minutes, write the brute force cleanly and improve it if time remains. A working O(n²) solution beats an unfinished O(n) one.

## 10. Variations

### A mixed problem set

For each problem, the first job is to name the signal and the pattern. Try that before reading the notes.

1. **Given a list of daily prices, find the maximum profit with at most one buy and one sell.** Signal: order matters, best pair with the buy before the sell. Pattern: one pass carrying the minimum so far (chapter 5).
2. **Count the subarrays whose sum is divisible by k.** Signal: contiguous subarray, a condition on its sum, negatives allowed. Pattern: prefix sums with remainders as map keys (chapter 9).
3. **Given meetings, can one person attend all of them?** Signal: intervals. Pattern: sort by start, check neighbours (chapter 10).
4. **Find the minimum number of days to make m bouquets, if flower i blooms on day `bloom[i]` and a bouquet needs k adjacent flowers.** Signal: "minimum day such that…", and if day d works, every later day works. Pattern: binary search on the answer with an O(n) check (chapter 11).
5. **Return the k most frequent words.** Signal: top k. Pattern: count with a map, then a heap of size k (chapters 6 and 18).
6. **Given a grid of 0s and 1s, find the distance from every cell to the nearest 0.** Signal: distances on a grid, many sources. Pattern: multi-source BFS (chapter 19).
7. **Can a string be segmented into dictionary words?** Signal: choices over a sequence, where a greedy split can fail. Pattern: DP over prefixes (chapter 22).
8. **Find all the ways to place n non-attacking queens on an n × n board.** Signal: "all arrangements", small n. Pattern: backtracking with pruning (chapter 16).

### Mock interview 1: a common meeting slot

*The interviewer:* "Two people each have a list of free time slots, as `[start, end]` pairs that don't overlap within a person's list. Given a duration, find the earliest slot of that length when both are free, or report there isn't one."

*Clarifying (2 minutes).* Are the lists sorted? (Not necessarily.) Inclusive or half-open? (Treat a slot `[s, e]` as usable from s to e, so a meeting fits if `e − s ≥ duration`.) How long are the lists? (Up to 10⁴ each.) What should come back? (The meeting `[start, start + duration]`.) An example: person A free `[10, 50], [60, 120], [140, 210]`, person B free `[0, 15], [60, 70]`, duration 8: the answer is `[60, 68]`.

*Brute force, out loud (2 minutes).* "Every pair of slots, one from each person: their overlap is from the later start to the earlier end. Keep the earliest overlap that's long enough. O(m × n), 10⁸ in the worst case: too slow, but correct."

*Better idea (4 minutes).* "The overlap of two slot lists is the interval intersection from chapter 10's exercise 2. If both lists are sorted by start, I can walk them with two pointers. At each step I look at one slot from each list; if their overlap is long enough, it's the earliest possible answer, since everything earlier has been checked. Otherwise, whichever slot ends first can't overlap anything later in the other list, so I advance that pointer. Sorting is O(m log m + n log n), the walk is O(m + n)."

```text
function earliest_common_slot(A, B, d):
    sort A and B by start
    i ← 0; j ← 0
    while i < length of A and j < length of B:
        s ← max(A[i].start, B[j].start)
        e ← min(A[i].end, B[j].end)
        if e − s ≥ d: return (s, s + d)
        if A[i].end < B[j].end: i ← i + 1
        else: j ← j + 1
    return none
```

*Testing by hand (3 minutes).* Sorted, A is `[10,50], [60,120], [140,210]` and B is `[0,15], [60,70]`. Step 1: `[10,50]` and `[0,15]` overlap 10–15, length 5 < 8; B's slot ends first, so j moves. Step 2: `[10,50]` and `[60,70]`: no overlap (s = 60 > e = 50); A's slot ends first, i moves. Step 3: `[60,120]` and `[60,70]`: 60–70, length 10 ≥ 8: return `[60, 68]`. Edge cases: an empty list (loop doesn't run: none), slots that only touch (length 0: not enough unless d = 0).

*Debrief.* This is chapter 7's two pointers on chapter 10's sorted intervals; the key sentence is "the slot that ends first can't overlap anything later", which is the reason each pointer move is safe. (Stress-tested afterwards against the all-pairs brute force on 50,000 random slot lists: it passes.) A weaker answer would have jumped to code without the "why is advancing safe?" argument, and then hesitated over which pointer to move.

### Mock interview 2: decoding a message

*The interviewer:* "Letters are encoded as numbers: A is 1, B is 2, up to Z is 26. Given a string of digits, how many ways can it be decoded?" Example: `"226"` can be 2 2 6, 22 6 or 2 26: three ways.

*Clarifying.* Can the string contain 0? (Yes: `"10"` is J, but `"06"` isn't valid, and neither is a lone `"0"`.) Empty string? (Say 1 way: the empty decoding. Worth asking; it becomes the base case.) Length? (Up to 100.) Is the answer small? (It can be large, but fits in Python's integers.)

*Brute force.* "Recursively: the first letter uses one digit (if it's not 0) or two digits (if they form 10 to 26); count the decodings of the rest for each. That branches twice at almost every step, so it's exponential: for a string of 30 ones, it makes over a million recursive calls." (Measured afterwards: 0.20 s for 30 ones, growing about 10 times for every 5 extra digits.)

*Better idea.* "The recursion only ever asks about suffixes, or equivalently prefixes, and there are only n + 1 of them, so this is DP. Let `ways[i]` be the number of ways to decode the first i digits. The last letter used either the last digit alone (allowed if it isn't 0) or the last two digits (allowed if they form 10 to 26). So `ways[i]` is `ways[i − 1]` (if the last digit isn't 0) plus `ways[i − 2]` (if the last two form 10 to 26). `ways[0] = 1`. O(n) time, and only the last two values are needed, so O(1) space."

![The table of decoding counts for 11106: ways start at 1 for the empty prefix and become 1, 2, 3, 2, 2; a zero can only join the digit before it as 10 or 20](../diagrams/ch23-decode.svg)

*Testing by hand.* `"226"`: ways = 1, 1, 2, 3. `"06"`: the first digit is 0, so `ways[1] = 0`, and `"06"` isn't 10 to 26, so `ways[2] = 0`. `"11106"`: 1, 1, 2, 3, 2, 2 (the 0 must join the 1 before it as "10"; decodings are 1 1 10 6 and 11 10 6).

*Debrief.* The zero rule is where candidates lose points. A version that forgets "the last digit alone must not be 0" fails the stress tester on the very first try, shrinking to `"0"`: it reports 1 way where there are none. The clarifying question about zeros exists precisely to surface that rule before coding. (The DP passed 50,000 random strings over the digits `0`, `1`, `2` and `6`, chosen to make zeros and the 10–26 boundary common, against the recursive brute force.)

## 11. Exercises

Solutions are in Appendix C.

1. **Name the pattern.** For each, give the signal and the pattern before solving: (a) the minimum number of jumps to reach the end of a list; (b) the longest substring with at most two distinct characters; (c) the number of distinct islands' shapes in a grid; (d) the maximum sum of a subarray of length at most k.
2. **Two patterns.** "The longest subarray whose sum is at most S, with negative numbers allowed." Why doesn't a plain window work, and what combination of prefix sums and another structure does?
3. **Run a mock interview.** Pick a problem from your pattern table you haven't solved, set a 45-minute timer, and follow the budget out loud. Afterwards, stress-test your solution. Where did the time go?
4. **Grow your table.** For every problem in this chapter's mixed set, add a line to `kit/patterns` in your own words: the signal you'd notice next time.
5. **Find the trick's limit.** Section 5 noted that the "if instead of while" window passes for the longest calm stretch. Does the same change work for chapter 8's *shortest* window problems? Predict, then test.

## 12. Checkpoint

You should now be able to:

- Map a problem's signals to candidate patterns, and verify a guess against the constraints and a small example.
- Work through the seven questions when stuck, and recognize when a problem needs two patterns combined.
- Combine a sliding window with monotonic deques, and explain why each invariant holds.
- Run an interview: clarify, state the brute force, settle the idea, narrate, code, test by hand, within a time budget.
- Keep practising in a way that compounds: every problem ends with a stress test and a line in your pattern table.

Final entries for `kit/patterns`:

```text
signal: a familiar pattern whose inner step is the bottleneck
pattern: combine patterns: window + deque, sort + heap, prefix sums + map, DP + binary search
example: longest calm stretch (ch 23)

signal: stuck
pattern: restate → brute force → what repeats? → sort / monotone? → change viewpoint
         → easier version → two patterns?
example: every chapter of this book
```

That's the end of the main text. Appendix A collects the pseudocode conventions and Python costs, Appendix B is the full pattern table, Appendix C has the exercise solutions, and Appendix D suggests where to go next.
