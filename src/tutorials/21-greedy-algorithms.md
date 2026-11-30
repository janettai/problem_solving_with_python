# 21. Greedy Algorithms

## 1. Why This Exists

A **greedy algorithm** builds its answer one step at a time, always taking the option that looks best right now, and never reconsidering. Schedule the meeting that ends first. Pay with the largest coin that fits. Jump to wherever lets you reach farthest. When it works, a greedy algorithm is usually the simplest and fastest solution there is: often a sort followed by one pass.

The catch is that it doesn't always work, and the cases where it fails look just as reasonable as the cases where it succeeds. "Take the largest coin" is optimal for US coins and wrong for coins of 1, 3 and 4. "Schedule the earliest-ending meeting" is optimal; "schedule the shortest meeting" and "schedule the earliest-starting meeting" both sound sensible and aren't.

So greedy problems have two halves: finding the right greedy rule, and **convincing yourself it's right**. This chapter teaches the standard argument for the second half, the **exchange argument**, and leans on the stress tester for the rest. A greedy rule that fails the stress tester against a brute force is wrong, however plausible; a greedy rule with an exchange argument and a passing stress test is one you can trust.

## 2. Mental Model

### Commit and never look back

Backtracking (chapter 16) tries every option and keeps the best; dynamic programming (chapter 22) considers every option but remembers results. Greedy considers *one* option at each step, the locally best, and commits to it. That's why it's fast, and also why it can be wrong: a choice that looks best now might rule out a much better combination later.

A greedy algorithm is correct when the problem has the **greedy-choice property**: some optimal solution starts with the greedy choice. If that holds at every step (because after the first choice, what's left is a smaller instance of the same problem), the greedy algorithm builds an optimal solution.

### The exchange argument

How do you show some optimal solution starts with the greedy choice? Take *any* optimal solution. If it already starts with the greedy choice, done. If not, **exchange** its first choice for the greedy one, and show the result is still valid and no worse. Then an optimal solution starting with the greedy choice exists.

![An optimal schedule 2–6, 7–9, 10–13 and greedy's first choice 1–4, which ends earlier; swapping it in keeps the schedule valid and the same size, which shows some optimal schedule starts with the greedy choice](../diagrams/ch21-exchange.svg)

Here, greedy's first meeting ends no later than the optimal schedule's first meeting, so swapping it in can't create an overlap with the optimal schedule's second meeting. The swapped schedule is valid and has the same number of meetings. That's the whole proof for the first step, and the same argument applies to what remains.

## 3. The Pattern

```text
sort the items by the greedy key (if the choice depends on an order)
for each item in that order:
    if taking it keeps the solution valid:
        take it
```

**Designing a greedy algorithm:**

1. Write the brute force (exhaustive search over choices) as the oracle.
2. Propose a greedy rule. Usually: sort by something, take what fits.
3. Stress-test it against the brute force. If it fails, the shrunk counterexample tells you why; try another rule.
4. When a rule passes, write the exchange argument. If you can't, be suspicious: test harder (more tries, different generators).

**Signals:**

- "Maximum number of…" or "minimum number of…" with intervals, deadlines, or capacities.
- Choosing items in an order (by end time, by ratio, by size) seems natural.
- The constraints want O(n log n) and the problem is an optimization.
- But: if small cases show that an early choice can force a bad later one, the problem probably needs dynamic programming instead (coin change with arbitrary coins, knapsack).

## 4. Worked Problem

**Most meetings in one room.** Given meetings as `[start, end)` intervals, choose the largest number that don't overlap (a meeting may start exactly when another ends). For `(1,4), (3,5), (0,6), (5,7), (3,9), (5,9), (6,10), (8,11), (8,12), (2,14), (12,16)`, the answer is 4. n is up to 10⁵.

### Brute force

Try every subset, from largest to smallest, and return the size of the first one with no overlaps. O(2ⁿ × n). Fine for n ≤ 15 as an oracle.

### Three greedy rules

Each "takes the best meeting first", by a different meaning of best:

- **Earliest start:** get going as soon as possible.
- **Shortest:** use as little time as possible per meeting.
- **Earliest end:** free the room as soon as possible.

The stress tester settles it. On random sets of up to 6 meetings with times 0 to 10, against the brute force:

- **Earliest start** fails on the 5th try, shrinking to `[(3,7), (0,9), (8,9)]`.
- **Shortest first** (taking each shortest meeting that doesn't overlap any already taken) survives much longer, failing on **try 318**, and shrinks to `[(7,9), (8,10), (5,8)]`.
- **Earliest end** passes 30,000 tries.

![Counterexamples found by the stress tester: earliest start first takes 0–9 and blocks 3–7 and 8–9; shortest first takes 7–9 and blocks 5–8 and 8–10; both get one meeting where two are possible](../diagrams/ch21-wrong.svg)

The shortest-first counterexample is worth studying: a short meeting in the middle can overlap *two* meetings that would otherwise both fit. It took 318 random tries to find. A rule that survives a handful of hand examples, or even a hundred random ones, isn't proven.

### Earliest end first

```text
function max_meetings(I):
    sort I by end time
    count ← 0
    last_end ← −∞
    for each (s, e) in I:
        if s ≥ last_end:                  doesn't overlap the last meeting taken
            count ← count + 1
            last_end ← e
    return count
```

![Eleven intervals sorted by end time; greedily taking each interval that starts after the last taken one ends selects 1–4, 5–7, 8–11 and 12–16, the maximum of four](../diagrams/ch21-schedule.svg)

O(n log n) for the sort, O(n) for the scan. Because the meetings are taken in order of end time, checking against the *last* taken meeting is enough: every earlier one ended even sooner.

> **Say it out loud.** "Greedy: sort by end time and take every meeting that starts after the last one I took ends. Ending earliest leaves the most room for the rest. Exchange argument: any optimal schedule's first meeting can be swapped for the earliest-ending one without creating an overlap, so some optimal schedule starts with my choice, and the same holds for the rest. O(n log n)."

## 5. Test It

The stress test above is the testing: brute force over subsets, small random inputs, and the earliest-end rule passing 30,000 tries while the alternatives fail. Two habits from it are worth keeping for every greedy problem:

- **Run many tries.** Greedy failures can be rare, as the shortest-first rule showed. Run tens of thousands, and vary the generator (more meetings, longer meetings, many ties).
- **Test ties on purpose.** Meetings that touch (`(1,3)` and `(3,5)`), equal end times, and identical meetings are where greedy implementations most often differ from the brute force. The generator's small time range (0 to 10) makes them common.

## 6. What the Computer Did

On the example, sorted by end time, the scan takes `(1,4)`; skips `(3,5)` and `(0,6)` (they start before 4); takes `(5,7)`; skips `(3,9)`, `(5,9)` and `(6,10)` (they start before 7); takes `(8,11)`; skips `(8,12)` and `(2,14)`; takes `(12,16)`. Four meetings, matching the brute force. Notice that the long meeting `(2,14)` is considered late, because it ends late, and by then it overlaps everything taken: ending times, not start times or lengths, are what decide how much room is left.

## 7. Why It Works

**Claim:** earliest-end-first returns the maximum number of non-overlapping meetings.

**The exchange step.** Let g be the meeting with the earliest end. Take any optimal schedule O, with meetings o₁, o₂, … in time order. Since g ends no later than any meeting, g ends no later than o₁. Replace o₁ with g. The new schedule doesn't overlap: g ends by the time o₁ ended, and o₂ started after o₁ ended. It has the same size as O, so it's optimal too, and it starts with g.

**The rest.** After taking g, the remaining problem is "the most meetings among those starting at or after g ends", which is the same problem on fewer meetings. Applying the exchange step again shows the second greedy choice can be in an optimal schedule of what's left, and so on. By induction, the whole greedy schedule is optimal.

**Why the other rules fail the same argument.** For earliest start: the earliest-starting meeting may end very late, and swapping it in for o₁ can overlap o₂. For shortest: a short meeting may sit across the boundary between o₁ and o₂, overlapping both. In each case, the exchange step is exactly where the counterexample lives.

## 8. Measure

Earliest-end-first on a million random meetings: 0.52 s, almost all of it the sort. The brute force is exponential in n (2ⁿ subsets): exhaustively checking subsets is only practical up to about 20 meetings. When the constraint says 10⁵, an O(n log n) greedy is the expected solution; the brute force is only for testing.

## 9. Break It

**Coin change.** "Pay an amount with the fewest coins." The greedy rule: take the largest coin that fits, repeatedly. For US coins (1, 5, 10, 25), this matched the optimal answer (computed by dynamic programming, chapter 22) for every amount from 0 to 499. For other coin sets it fails:

![With coins 1, 3 and 4, taking the largest coin first pays 6 as 4 + 1 + 1, three coins, while 3 + 3 uses two; greedy is optimal for US coins but not for every coin set](../diagrams/ch21-coins.svg)

With coins 1, 3 and 4 and amount 6, greedy takes 4, then 1 and 1: three coins. Two 3s do it in two. The stress tester (random coin sets containing 1, against dynamic programming) finds such failures within ten tries; one of its shrunk examples is coins 1, 4 and 9 with amount 16, where greedy uses 9 + 4 + 1 + 1 + 1 and the optimum is 4 + 4 + 4 + 4.

The exchange argument fails visibly here: an optimal solution for 6 with coins {1, 3, 4} doesn't contain a 4 at all, so "swap the greedy choice in" has nothing to swap with that keeps the count. When an early choice can make the rest more expensive, greedy is the wrong tool, and the problem needs to consider every choice: dynamic programming.

**Greedy on the wrong key.** The interval rules in section 4 are the general lesson: the greedy *structure* (sort, take what fits) was the same in all three versions, and only the key differed. The key is the algorithm, and the exchange argument is how you choose it.

## 10. Variations

**Jump game.** Each position holds a maximum jump length; can you reach the last index? Greedy: scan left to right carrying the farthest reachable index; if the current index is beyond it, the answer is no.

![The jump game on [2, 3, 1, 1, 0, 4]: the farthest reachable index grows to 4, index 4 has jump 0, and index 5 lies beyond the farthest reach, so the end is unreachable](../diagrams/ch21-jump.svg)

It's chapter 5's running state, with "the farthest I can reach" as the notebook. Stress-tested against a reachability brute force on 30,000 random lists.

**Gas station.** A circular route with gas `G[i]` available and cost `C[i]` to drive on from each station; find a start that completes the loop. If total gas is less than total cost, it's impossible. Otherwise, scan once with a running tank; whenever it goes negative, no station from the current start to here can be the start, so restart just after here. Stress-tested on 30,000 random routes with a validity check (any valid start is accepted).

**Minimum arrows to burst balloons.** Intervals again: sort by end, shoot at the first end, skip every balloon that covers that point, repeat. It's the meeting rule with "overlaps" in place of "doesn't overlap".

**Assign cookies.** Children have greed levels, cookies have sizes; maximize satisfied children. Sort both, and give each child (smallest greed first) the smallest cookie that satisfies them. Exchange argument: a bigger cookie is never better spent on a less greedy child.

**Fractional knapsack.** If items can be split, take items in order of value per weight. (If they can't be split, greedy fails, and it's dynamic programming: chapter 22.)

**Huffman coding, Kruskal, Dijkstra.** Three famous greedy algorithms. Dijkstra (chapter 20) is greedy: it finalizes the closest vertex and never reconsiders, and its correctness proof is an exchange-style argument that needs non-negative weights.

## 11. Exercises

Solutions are in Appendix C.

1. **Non-overlapping intervals.** Find the minimum number of intervals to remove so the rest don't overlap. Relate it to the worked problem.
2. **Jump game II.** Every position is reachable; find the fewest jumps to reach the end. *Hint: BFS by levels, done greedily with "current reach" and "next reach".*
3. **Partition labels.** Split a string into as many pieces as possible so each letter appears in at most one piece. *Hint: record each letter's last position.*
4. **Two-city scheduling.** 2n people each have a cost to fly to city A or city B; send n to each at minimum total cost. Find the greedy key and test it against brute force for n ≤ 4.
5. **Break a greedy.** For "pay an amount with the fewest coins", find the smallest coin set (containing 1) and amount for which largest-first fails, by searching with your stress tester. Is {1, 3, 4} with 6 the smallest?

## 12. Checkpoint

You should now be able to:

- Recognize problems where a greedy choice might work, and propose candidate greedy keys.
- Use the stress tester against a brute force to reject wrong greedy rules, with many tries and tie-heavy inputs.
- Prove a greedy algorithm with an exchange argument, and see where the argument breaks for wrong rules.
- Solve interval scheduling by earliest end, and explain why earliest start and shortest fail.
- Recognize when greedy fails (coin change with arbitrary coins, 0/1 knapsack) and dynamic programming is needed.

Add to `kit/patterns`:

```text
signal: "maximum number of non-overlapping …", "minimum number of … to cover/remove"
pattern: greedy: sort by END, take each one that fits; prove with an exchange argument
example: most meetings in one room (ch 21)

signal: a greedy rule that "seems obvious"
pattern: stress-test against brute force with many tries before trusting it
example: shortest-first scheduling fails on try 318 (ch 21)
```

**Next:** [22. Dynamic Programming](22-dynamic-programming.md): for problems where greedy fails because every choice matters, but where the same subproblems keep recurring, so remembering their answers makes considering every choice affordable.
