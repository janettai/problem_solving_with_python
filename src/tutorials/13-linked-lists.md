# 13. Linked Lists

## 1. Why This Exists

Python programmers rarely need a linked list: the built-in list does almost everything better. So why do linked lists show up in so many interviews? Because they test something specific and important: whether you can **manipulate references** carefully, keeping track of what points to what while you rewire it, without losing part of the structure. That's the same skill trees (chapter 17) and graphs (chapter 19) need, in its simplest form.

Linked-list problems are short and unforgiving. The algorithms are usually a few lines; the bugs come from doing the right steps in the wrong order. So this chapter is as much about a way of working (draw the boxes and arrows, change one arrow at a time, check the ends) as about the problems themselves. It also introduces two tools you'll use again: the **dummy node**, which removes special cases at the front, and **fast and slow pointers**, which find middles and cycles without extra memory.

## 2. Mental Model

### Nodes and arrows

A linked list is a chain of **nodes**. Each node holds a value and a reference to the next node; the last node's reference is `none`. You hold on to the list by a reference to its first node, the **head**.

![A Python list stores elements in one row so indexing is one step; a linked list stores nodes anywhere in memory, each pointing to the next, so reaching a node means following arrows from the head](../diagrams/ch13-layout.svg)

The costs are the opposite of a Python list's:

| Operation | Python list | linked list |
|---|---|---|
| read the i-th element | O(1) | O(i): follow i arrows |
| insert or remove at the front | O(n) | O(1) |
| insert or remove after a node you hold | O(n) | O(1) |
| find a value | O(n) | O(n) |

In Python, a node is a small class with two fields, `val` and `next`. Variables like `cur` and `prev` don't hold nodes; they *refer to* nodes (chapter 4's names-point-at-objects model). Changing `cur` moves your finger; changing `cur.next` changes the list.

### Work with drawings

Every linked-list operation is a sequence of arrow changes. Before writing one, draw the nodes as boxes, the references as arrows, and your variables as labels pointing at boxes. Then change one arrow at a time, and ask after each change: **can I still reach every node I'll need?** If an arrow you're about to overwrite is the only way to reach the rest of the list, save it in a variable first.

## 3. The Pattern

Three tools cover most linked-list problems.

**Walk with a "previous" pointer.** Many operations need the node *before* the one you're interested in, because that's the node whose `next` you change.

```text
prev ← none
cur ← head
while cur is not none:
    ... use prev and cur ...
    prev ← cur
    cur ← cur.next
```

**A dummy node in front.** Create a throwaway node whose `next` is the head. Now every real node, including the first, has a node before it, and code that removes or inserts "after prev" works at the front too. Return `dummy.next` as the new head.

**Fast and slow pointers.** Two pointers start at the head; `slow` moves one node per step and `fast` moves two. When `fast` reaches the end, `slow` is in the middle. If there's a cycle, `fast` eventually laps `slow` and they meet. A variant starts `fast` *k* nodes ahead, so that when it hits the end, `slow` is k nodes from the end.

**Signals:** the input is a linked list (obviously), "in place", "O(1) extra space", "middle", "cycle", "k-th from the end", "merge", "reverse".

**Testing linked lists.** Write two helpers once: build a linked list from a Python list, and turn a linked list back into a Python list. Then the oracle can work on Python lists (`L[::-1]` for reverse, `sorted(A + B)` for merge), and the stress tester compares the converted result. Give the "to Python list" helper a step limit, so a bug that creates a cycle reports a failure instead of running forever.

## 4. Worked Problem

**Reverse a linked list.** Given the head of a linked list, reverse it in place and return the new head. `1 → 2 → 3` becomes `3 → 2 → 1`. O(n) time, O(1) extra space.

### Understand and examples

"In place" means rewiring the existing nodes, not building new ones. The empty list (`none`) reverses to `none`; a single node to itself. The new head is the old last node.

### The idea

Walk the list once, turning each node's arrow around to point at the node before it. To do that at node `cur`, you need the previous node (to point at) and the next node (to move to afterwards, because once `cur.next` is changed, the old next is unreachable from `cur`).

```text
function reverse(head):
    prev ← none
    cur ← head
    while cur is not none:
        nxt ← cur.next             save the rest of the list
        cur.next ← prev            turn this arrow around
        prev ← cur                 move both pointers one step forward
        cur ← nxt
    return prev                    the old last node is the new head
```

![Frames of reversing 1, 2, 3: at each step the current node's arrow is turned to point at the previous node, and prev and cur advance; when cur is none, prev is the new head, 3](../diagrams/ch13-reverse.svg)

The four lines in the loop are in the only order that works: save, turn, advance, advance. The next section shows two ways to get it wrong.

> **Say it out loud.** "I walk the list with prev and cur. At each node, I save the next node, point the current node back at prev, then advance both. When cur falls off the end, prev is the old tail, which is the new head. One pass, constant extra space."

## 5. Test It

Random lists of 0 to 6 values, built into linked lists, reversed, converted back, and compared with `L[::-1]`: `reverse` passes 20,000 tries. Two mistakes fail immediately:

- **Turning the arrow before saving it** (`cur.next ← prev`, then `cur ← cur.next`). It fails on the 2nd try and shrinks to the two-node list `0 → 0`. The result is `[0]`: one node lost. Section 9.
- **Returning `cur` instead of `prev`.** It fails on the 1st try and shrinks to `[0]`: the loop ends when `cur` is `none`, so it returns `none`, an empty list. The variable names say it: when the loop ends, `cur` is past the end, and `prev` is the last node it visited.

Edge cases: empty list, one node, two nodes. Two nodes is the smallest list where the arrow-saving order matters, and it's what the shrinker found.

## 6. What the Computer Did

The frames above show the state after each iteration. Written as a table on `1 → 2 → 3`:

| step | nxt | arrow turned | prev | cur | list from prev |
|---|---|---|---|---|---|
| start | | | none | 1 | |
| 1 | 2 | 1 → none | 1 | 2 | 1 |
| 2 | 3 | 2 → 1 | 2 | 3 | 2 → 1 |
| 3 | none | 3 → 2 | 3 | none | 3 → 2 → 1 |

At every step, the nodes behind `cur` form a reversed list starting at `prev`, and the nodes from `cur` onward are the untouched rest. That's the invariant.

## 7. Why It Works

**Invariant:** at the start of each iteration, `prev` is the head of the reversal of the nodes already visited, and `cur` is the head of the unvisited rest of the original list; the two parts don't share nodes.

- Initially nothing is visited (`prev = none`, the empty reversed list) and `cur = head`. True.
- One iteration takes the first unvisited node `cur`, saves its successor (the new head of the unvisited part), points `cur` at the reversed part (making `cur` its new head), then advances. True again.
- The loop ends when the unvisited part is empty, so `prev` heads the reversal of everything.

**Cost:** each node is visited once with O(1) work: O(n) time, and three variables of extra space.

**Floyd's cycle detection.** A different kind of argument, for the fast/slow pattern. Suppose a list's tail points back into the middle, forming a cycle. Once both pointers are inside the cycle, the gap between them (measured along the cycle in the direction of travel) shrinks by exactly one node each step, because `fast` moves two and `slow` moves one. A gap that shrinks by one each step reaches zero: they meet, within one lap of the cycle. Without a cycle, `fast` reaches the end and the loop stops. Either way it's O(n) time and O(1) space.

![A list 0 to 7 whose last node points back to node 3: slow and fast pointers meet at node 5 after five steps; restarting one pointer at the head and stepping both by one makes them meet at node 3, where the cycle starts](../diagrams/ch13-floyd.svg)

There's a second phase that finds *where* the cycle starts: put one pointer back at the head, leave the other at the meeting point, and step both by one; they meet at the cycle's first node. The reason: if the tail before the cycle has length μ and the pointers met k nodes into the cycle, then slow travelled μ + k and fast travelled twice that, and fast's extra distance μ + k is a whole number of laps. So walking μ more steps from the meeting point (k + μ into the cycle) lands exactly on the cycle's start, which is also where μ steps from the head lands. On the example, μ = 3 and they meet at node 5; the second phase meets at node 3. Stress-tested on 20,000 random lists with and without cycles.

## 8. Measure

Reversing is linear: 0.003 s for 100,000 nodes, 0.027 s for a million.

The interesting comparison is memory. Detecting a cycle by storing every visited node in a set is simpler to write, and on a million-node list with a cycle it took 0.021 s and a peak of **50 MB** of extra memory for the set. Floyd's algorithm took 0.007 s and **no measurable extra memory**. When a problem says "O(1) extra space", this is the difference it's asking for.

## 9. Break It

**Losing the rest of the list.** Here's the reversal with the save step dropped:

```text
function reverse_broken(head):
    prev ← none
    cur ← head
    while cur is not none:
        cur.next ← prev
        prev ← cur
        cur ← cur.next             cur.next was just overwritten
    return prev
```

![If the current node's next reference is overwritten before it is saved, the rest of the list becomes unreachable; on the two-node list the result is a single node](../diagrams/ch13-reverse-bug.svg)

After the first iteration, `cur.next` is `none` (the value of `prev`), so `cur ← cur.next` moves to `none`, and the loop stops after one node. The second node still exists in memory, but nothing refers to it any more: it's lost. The general rule: **before overwriting a reference, make sure something else refers to whatever it points at.**

**The special first node.** "Remove the n-th node from the end" with two pointers: move `fast` n nodes ahead, then move both until `fast` reaches the last node; `slow` is now just before the node to remove. Without a dummy node, removing the *head* (when n equals the length) has no "node before" it, and the code needs a special case. A version that forgets it fails on the first try and shrinks to `[0, 0]` with n = 2, returning the list unchanged. With a dummy node in front, the head has a node before it like every other node:

![With a dummy node in front of the list, removing the head works like removing any other node: the dummy's next reference skips it, and dummy.next is the new head](../diagrams/ch13-dummy.svg)

```text
function remove_nth_from_end(head, n):
    dummy ← a new node with next = head
    fast ← dummy
    slow ← dummy
    repeat n + 1 times: fast ← fast.next
    while fast is not none:
        fast ← fast.next
        slow ← slow.next
    slow.next ← slow.next.next
    return dummy.next
```

Passes 20,000 tries. Note `n + 1`: starting from the dummy, `fast` must be n + 1 nodes ahead so that `slow` stops one node *before* the target.

## 10. Variations

**Merge two sorted lists.** A dummy node and a tail pointer; repeatedly attach the smaller front node and advance in that list; at the end, attach whatever remains. O(m + n) time, O(1) extra space, no new nodes. Passes 20,000 tries against `sorted(A + B)`.

**Middle node.** `slow` and `fast` from the head; while `fast` and `fast.next` exist, advance `slow` by one and `fast` by two. For an even length, this gives the second of the two middle nodes. (Starting `fast` one node ahead gives the first; decide which the problem wants.)

**Palindrome linked list.** Find the middle, reverse the second half, compare the two halves node by node, and (politely) reverse the second half back. O(n) time, O(1) space: three of this chapter's tools in one problem.

**Reorder a list** (`L0 → Ln → L1 → Ln−1 → …`). Middle, reverse the second half, then merge alternately. Same tools again.

**Intersection of two lists.** Two lists merge into a shared tail; find the first shared node. Walk both with two pointers; when one reaches the end, restart it at the *other* list's head. They meet at the intersection after at most m + n steps, because both pointers then travel the same total distance.

**Copy a list with random pointers.** Each node also has a reference to an arbitrary node. A map from old node to new node (chapter 6) makes it two passes: create all copies, then wire `next` and `random` through the map.

## 11. Exercises

Solutions are in Appendix C.

1. **Reverse recursively.** Write a recursive reversal. What's its extra space (counting the call stack), and on what length does Python's recursion limit stop it (chapter 4)?
2. **Reverse between positions.** Reverse only the nodes from position `left` to `right` (1-based), in one pass. Where does the dummy node help?
3. **Remove all nodes with value v.** With and without a dummy node. Which inputs need a special case without it?
4. **Add two numbers.** Digits are stored in reverse order in two lists (`2 → 4 → 3` is 342). Return their sum as a list. Handle the final carry.
5. **Cycle length.** Extend Floyd's algorithm to return the length of the cycle. *Hint: after the meeting, keep one pointer still and walk the other around.*

## 12. Checkpoint

You should now be able to:

- Draw a linked-list operation as boxes and arrows and perform it one arrow at a time.
- Reverse a list in place, in the order save, turn, advance, advance.
- Use a dummy node to remove special cases at the head.
- Use fast and slow pointers for the middle, the k-th from the end, and cycle detection, and explain why Floyd's pointers meet.
- Test linked-list code by converting to and from Python lists, with a step limit to catch accidental cycles.

Add to `kit/structures`: a list node, `build(list) → head`, `to_list(head)` with a step limit.

Add to `kit/patterns`:

```text
signal: linked list + "in place", "reverse", "remove", "insert"
pattern: prev/cur walk; save next before overwriting; dummy node in front
example: reverse a list, remove n-th from end (ch 13)

signal: "middle", "cycle", "k-th from the end", O(1) space
pattern: fast and slow pointers (fast moves 2, or starts k ahead)
example: Floyd's cycle detection (ch 13)
```

**Next:** [14. Stacks and Queues](14-stacks-and-queues.md): two structures that restrict where you add and remove, and the problems (brackets, "next greater element", sliding-window maximum) that those restrictions make easy.
