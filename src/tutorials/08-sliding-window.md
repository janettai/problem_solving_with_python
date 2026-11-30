# 8. Sliding Window

## 1. Why This Exists

Many problems ask about **contiguous** pieces of a list or string: the longest substring with no repeated characters, the shortest subarray whose sum reaches a target, the largest sum of any k consecutive elements. The brute force looks at every piece, all `n(n + 1) / 2` of them, and usually recomputes something about each from scratch. That's O(n²) pieces, often with O(n) work each.

A **sliding window** looks at the pieces in a clever order. It keeps a window `A[left..right]` and moves its two edges forward, never backward, updating a summary of what's inside as elements enter on the right and leave on the left. Each element enters once and leaves at most once, so the whole scan is O(n), even though it considers every piece that could be the answer.

It's the third use of two indices in a row (after chapter 7's two shapes), and the one that comes up most in interviews, especially for strings.

## 2. Mental Model

### Fixed size: slide and update

The simplest window has a fixed width. "What's the largest sum of any 3 consecutive elements?" The brute force sums each window from scratch: O(n × k). But consecutive windows overlap in all but two elements. Sliding one step right means one element leaves and one enters:

![A window of three elements slides along [2, 1, 5, 1, 3, 2]; each step subtracts the element leaving and adds the element entering, so the sums 8, 7, 9, 6 cost two operations each](../diagrams/ch08-fixed-window.svg)

Two operations per step instead of k. That's the same "extend the previous result" idea as the running sums of chapter 5, applied to both ends.

### Variable size: grow on the right, shrink on the left

Most window problems don't fix the width. They have a **condition** on the window ("no repeated characters", "sum at least 8", "at most 2 distinct values") and ask for the longest or shortest window that satisfies it. The window then breathes:

- **Grow:** move `right` one step, adding a new element.
- **Shrink:** while the window breaks the condition (for "longest") or still satisfies it (for "shortest"), move `left` one step, removing an element.
- **Record** the window's length at the right moment.

The summary of what's inside (a set of characters, a sum, a map of counts) must be cheap to update when an element enters or leaves. Choosing that summary is the design step, the same as choosing the notebook in chapter 5.

### Why it's allowed: monotonicity

The window can only move forward because of one property, and it's the property to check before using the pattern. For "longest window with no repeats": if a window has a repeat, so does every larger window containing it. So once the window starting at `left` breaks the condition, there's no point extending it further, and `left` can move on and never return. Conditions with this property are called **monotone**: making the window bigger can only break them (or only satisfy them), never flip back and forth. When the condition isn't monotone, the window gives wrong answers, and section 9 shows one.

## 3. The Pattern

**Longest window satisfying a condition:**

```text
left ← 0
summary ← empty
best ← 0
for right from 0 to n − 1:
    add A[right] to summary
    while the window A[left..right] breaks the condition:
        remove A[left] from summary
        left ← left + 1
    best ← max(best, right − left + 1)          the window is valid here
return best
```

**Shortest window satisfying a condition:**

```text
left ← 0
summary ← empty
best ← ∞
for right from 0 to n − 1:
    add A[right] to summary
    while the window A[left..right] satisfies the condition:
        best ← min(best, right − left + 1)      record before shrinking
        remove A[left] from summary
        left ← left + 1
return best (or none if it's still ∞)
```

**Signals:**

- "Contiguous subarray" or "substring" (not subsequence).
- "Longest", "shortest", "at most k", "at least", "contains all of".
- A condition that's monotone in the window size.
- n is large enough that O(n²) won't do.

## 4. Worked Problem

**Longest substring without repeating characters.** Given a string, find the length of the longest substring in which no character appears twice. For `"abcabcbb"`, the answer is 3 (`"abc"`). For `"bbbb"`, it's 1. `n` is up to 10⁵.

### Brute force

Check every substring for repeats:

```text
function longest_unique_brute(s):
    best ← 0
    for i from 0 to n − 1:
        for j from i to n − 1:
            if s[i..j] has no repeated character:
                best ← max(best, j − i + 1)
    return best
```

Checking a substring of length L for repeats (with a set) costs O(L), so this is O(n³). At n = 2,000, it took 4.9 s.

### Bottleneck

Two kinds of repeated work. For a fixed `i`, checking `s[i..j]` and then `s[i..j+1]` re-examines all the same characters. And once `s[i..j]` has a repeat, every longer `s[i..j+k]` does too, so checking them is pointless. The first suggests keeping a running set; the second is monotonicity, which suggests a window.

### The window

The condition is "no character appears twice in the window". The summary is the **set of characters in the window**. When `right` brings in a character that's already in the set, the window breaks the condition, and `left` moves forward, removing characters, until the earlier copy of that character is gone:

```text
function longest_unique(s):
    in_window ← empty set
    left ← 0
    best ← 0
    for right from 0 to n − 1:
        c ← s[right]
        while c is in in_window:
            remove s[left] from in_window
            left ← left + 1
        add c to in_window
        best ← max(best, right − left + 1)
    return best
```

![Frames of the sliding window on abcabcbb: the window grows to abc, then each repeated character makes the left edge advance past its earlier copy; the best length is 3](../diagrams/ch08-variable.svg)

### A faster shrink: jump

Instead of stepping `left` forward one character at a time, remember the **last position** of each character. When `c` repeats, `left` can jump straight past its previous occurrence:

```text
function longest_unique_jump(s):
    last ← empty map                        character → last position seen
    left ← 0
    best ← 0
    for right from 0 to n − 1:
        c ← s[right]
        if c is in last and last[c] ≥ left:
            left ← last[c] + 1
        last[c] ← right
        best ← max(best, right − left + 1)
    return best
```

The condition `last[c] ≥ left` matters: the map remembers *every* character ever seen, including ones that have already left the window. Section 9 is about that condition.

> **Say it out loud.** "I'll keep a window with no repeated characters. I extend it one character at a time; when the new character is already inside, I move the left edge past its previous occurrence. Both edges only move forward, so it's O(n), and the answer is the largest window I see."

## 5. Test It

The brute force is the oracle. Random strings of 0 to 8 characters over the alphabet `"abc"`: a three-letter alphabet makes repeats frequent, which is where the bugs are (chapter 3's small-values lesson, for strings). The string shrinker deletes characters one at a time while the failure persists.

Both `longest_unique` and `longest_unique_jump` pass 50,000 tries. Two near-miss versions fail on the 5th try with `"bcacaba"`, and both shrink to the same four characters:

- **`if` instead of `while`** in the set version: when `c` repeats, it removes only *one* character from the left.
- **Dropping `last[c] ≥ left`** in the jump version: it jumps whenever `c` has *ever* been seen.

The shrunk input is `"baab"`. Section 9 traces it.

Fixed-window sums (the largest sum of k consecutive elements) pass 50,000 tries against a brute force that sums every window.

## 6. What the Computer Did

Look at how the two pointers move on `"abcabcbb"`, step by step:

![Positions of left and right at each step on abcabcbb: both only move forward, right n times and left at most n times in total, so the nested shrinking loop costs O(n) overall](../diagrams/ch08-pointer-moves.svg)

`right` advances one position per step. `left` sometimes stays still, sometimes jumps by one, sometimes by two (at `right = 6`, to get past the earlier `b` at position 4). It never moves backward. So across the whole run, `left` makes at most n moves. That's the whole cost argument, in a picture.

In the set version, every character is added to the set once (when `right` reaches it) and removed at most once (when `left` passes it). That's at most 2n set operations, each O(1): O(n) in total, even though there's a `while` loop inside the `for` loop. It's the aggregate counting from chapter 6 again: **count how far the pointers travel, not how many times the inner loop could run per step.**

## 7. Why It Works

**Invariant:** at the end of each step, `s[left..right]` contains no repeated character, and it's the longest such substring *ending at* `right`.

- **No repeats.** Before adding `s[right]`, the window `s[left..right−1]` had no repeats (by the invariant from the previous step). The `while` loop removes characters from the left until `s[right]`'s earlier copy, if any, is gone. Then adding `s[right]` creates no repeat.
- **Longest ending at `right`.** Could a valid substring ending at `right` start before `left`? `left` only moved past position `p` when the window `s[p..right]` contained a repeat of `s[right]`. By monotonicity, any substring starting at `p` or earlier and ending at `right` contains that same repeat. So no valid substring ending at `right` starts before `left`.

Every substring without repeats ends *somewhere*, and at that `right`, the window is at least as long. So `best`, the maximum over all `right`, is the answer. This is chapter 5's "best ending here" idea again: the window is the best substring ending at each position, maintained incrementally.

**Cost:** each pointer moves at most n times; each move does O(1) work. O(n) time. The extra space is the set or map of characters: at most the size of the alphabet.

## 8. Measure

| n | brute force | window with set | window with jumps |
|---|---|---|---|
| 500 | 0.085 s | 0.00005 s | 0.00003 s |
| 1,000 | 0.653 s | 0.00009 s | 0.00006 s |
| 2,000 | 4.90 s | 0.00018 s | 0.00012 s |
| 100,000 | | 0.0071 s | 0.0052 s |
| 1,000,000 | | 0.072 s | 0.054 s |

Random lowercase strings. The brute force grows 7 to 8 times per doubling (cubic); both windows grow 2 times (linear). The jump version is about 1.3 times faster, because it replaces a loop of set removals with one assignment. Both are well inside the constraint.

## 9. Break It

**Moving the left edge backwards.** Here are both buggy versions from section 5 on their shrunk input, `"baab"`. The right answer is 2 (`"ba"` or `"ab"`). Both say 3.

![On baab, the jump-to-last-occurrence bug moves left backwards from 2 to 1 when it meets the old b at position 0, producing the window aab, which contains a repeat; left must never decrease](../diagrams/ch08-baab.svg)

In the jump version without `last[c] ≥ left`: at `right = 2`, the second `a` makes `left` jump to 2. At `right = 3`, `b` was last seen at position 0, *outside* the window, but the code jumps anyway, to `0 + 1 = 1`. That moves `left` backwards, the window becomes `"aab"`, which contains a repeat, and its length 3 becomes the answer. The fix is the condition (or, equivalently, `left ← max(left, last[c] + 1)`): an occurrence that has already left the window must not pull `left` back.

In the set version with `if` instead of `while`: at `right = 2`, the second `a` triggers one removal, of `b`, leaving `"aa"` in the window with only one `a` recorded in the set. The set and the window now disagree, and at `right = 3` the code accepts `b` and reports `"aab"`. One removal isn't always enough; the shrink must continue *until* the condition holds.

Both bugs break the same rule: **the summary must always describe exactly the window `s[left..right]`**, and `left` must never decrease.

**Using a window where the condition isn't monotone.** "Shortest subarray with sum at least `target`" is a standard window problem when the numbers are **non-negative**: growing the window can only increase the sum, and shrinking can only decrease it. With negatives allowed, the stress tester fails on the 7th try and shrinks to `[−1, 4, 4]` with target 8:

![The shrinking window fails on [-1, 4, 4] with target 8: the running sum never reaches 8 because the -1 is never dropped, so it reports none instead of 2; the window rule assumes non-negative numbers](../diagrams/ch08-negatives.svg)

The answer is 2 (`[4, 4]`). The window only shrinks when the sum reaches the target, which it never does, because the −1 at the front drags it down and is never removed. With negatives, the condition "sum ≥ target" isn't monotone in the window, and the window's rule for moving `left` is wrong. The right tools for that version are prefix sums (chapter 9) combined with a monotonic queue (chapter 14). Before reaching for a sliding window, check monotonicity, and note any precondition (like "non-negative") the argument depends on.

## 10. Variations

**Longest substring with at most k distinct characters.** Summary: a map from character to count in the window, plus the number of keys. Shrink while there are more than k distinct characters, removing a key when its count drops to 0.

**Minimum window containing all of a set of characters.** The hardest classic window problem. Summary: counts of each needed character in the window, and how many needed characters are fully covered. Grow until everything is covered, then shrink while it stays covered, recording the shortest. O(n + m).

**Count the subarrays with product less than k** (positive numbers). For each `right`, after shrinking, every window `A[i..right]` with `i ≥ left` qualifies: that's `right − left + 1` new subarrays. Counting windows instead of measuring them is a useful twist.

**Longest run of 1s after flipping at most k 0s.** Condition: "the window contains at most k zeros". Summary: the zero count. Monotone, so it's the standard longest-window template.

**Maximum of every window of size k.** The window slides, but a maximum can't be "subtracted" when an element leaves. It needs a smarter summary, a monotonic queue, which is chapter 14.

## 11. Exercises

Solutions are in Appendix C.

1. **Fixed window average.** Find the largest average of any k consecutive elements, with one pass and O(1) extra space.
2. **Permutation in a string.** Does `t` contain a substring that's a rearrangement of `s`? Use a fixed window of size `len(s)` and compare counts. How do you make the comparison O(1) per step instead of O(26)?
3. **At most two kinds.** A row of trees, each with a fruit type; you have two baskets, each holding one type. What's the longest contiguous stretch you can pick? Identify the condition and the summary.
4. **Shortest subarray, non-negative.** Implement the shortest-subarray-with-sum-at-least-target window. Stress-test it with non-negative inputs, then with negatives, and confirm the shrunk failure.
5. **Exactly k distinct.** Count the subarrays with *exactly* k distinct values. *Hint: exactly k = (at most k) − (at most k − 1).*

## 12. Checkpoint

You should now be able to:

- Recognize sliding-window problems from "contiguous", "longest/shortest" and a condition on the window.
- Write the longest-window and shortest-window templates, and say where each records its answer.
- Choose a summary (set, sum, count map) that updates in O(1) as elements enter and leave.
- Check that the condition is monotone before using a window, and name the precondition (like non-negative values) when it depends on one.
- Prove a window algorithm is O(n) by counting pointer movement.
- Keep the summary exactly matched to `A[left..right]`, and never move `left` backwards.

Add to `kit/patterns`:

```text
signal: "longest/shortest contiguous subarray or substring" + a monotone condition
pattern: sliding window; grow right, shrink left while invalid (longest)
         or while valid (shortest); summary updated in O(1)
example: longest substring without repeats (ch 8)

signal: window problem with negative numbers
pattern: the window's rule may be wrong; think prefix sums (ch 9)
example: shortest subarray with sum ≥ target, negatives allowed (ch 8)
```

**Next:** [9. Prefix Sums](09-prefix-sums.md): precompute running totals once, and the sum of any range becomes one subtraction. Prefix sums don't care about negative numbers, which makes them the starting point when a window won't work.
