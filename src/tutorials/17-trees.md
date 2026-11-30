# 17. Trees

## 1. Why This Exists

A tree is a linked list where each node can point to more than one next node. That one change makes trees the natural shape for anything hierarchical: file systems, organization charts, the structure of an HTML page or an arithmetic expression, the decisions in chapter 16's backtracking. Binary search trees keep data sorted with fast insertion. Heaps (chapter 18) are trees. And a large share of interview problems are tree problems.

Trees are where recursion (chapter 15) stops being one technique among several and becomes the obvious one. A tree is defined recursively (a node, plus a left subtree and a right subtree, each of which is a tree), so almost every question about a tree has a recursive answer: ask the same question of the two subtrees, and combine. The skill this chapter builds is choosing **what each recursive call should return** so that the parent can combine the answers. Sometimes that's the answer itself. Often it's something slightly different, and the real answer is collected on the side. The worked problem, the diameter of a tree, is the classic example.

## 2. Mental Model

### Nodes, subtrees, height

![A binary tree with root 1, children 2 and 3, and 2's children 4 and 5; the root has no parent, leaves have no children, and every node roots its own subtree](../diagrams/ch17-tree.svg)

A **binary tree** node has a value and up to two children, `left` and `right` (either may be `none`). The node with no parent is the **root**; nodes with no children are **leaves**. Every node is the root of its own **subtree**. The **depth** of a node is the number of edges from the root down to it; the **height** of a node is the number of edges on the longest path from it down to a leaf. (Some problems count nodes instead of edges. Check which, and be consistent.)

### Ask the subtrees, then combine

The recursive recipe for trees:

```text
function f(node):
    if node is none: return the answer for an empty tree
    a ← f(node.left)
    b ← f(node.right)
    return a combination of a, b and node.val
```

The number of nodes: `1 + count(left) + count(right)`, with 0 for an empty tree. The height (in nodes): `1 + max(height(left), height(right))`. The sum of values, the maximum value, whether a value is present: all the same shape. Every node is visited once, so all of these are O(n).

The empty tree is the base case, and handling it makes the code simplest: a leaf is then just a node whose two subtrees are empty, needing no special case.

### Traversal orders

When the recursion visits the node relative to its subtrees determines the **traversal order**:

![Preorder visits 1 2 4 5 3, inorder 4 2 5 1 3, postorder 4 5 2 3 1, and level order 1 2 3 4 5 on the same tree, each suited to different problems](../diagrams/ch17-traversals.svg)

- **Preorder** (node, then left, then right): the node is handled before its children. Good for copying or serializing a tree, and for passing information *down* (a running path sum, bounds).
- **Inorder** (left, node, right): on a binary search tree, this visits values in sorted order.
- **Postorder** (left, right, node): the node is handled after its children have reported back. Good for computing things *up* the tree (heights, sizes, diameters).
- **Level order** (breadth-first): depth 0, then depth 1, and so on. Not recursive; it uses a queue (chapter 14). Good for anything about levels: the rightmost node at each depth, the minimum depth.

## 3. The Pattern

**Information flowing up** (postorder): each call returns a summary of its subtree; the parent combines its children's summaries.

**Information flowing down** (preorder): each call receives something from its parent (a running sum, a range of allowed values, the depth) and passes an updated version to its children.

**Return one thing, track another:** when the answer for a subtree can't be computed from the children's *answers*, but can be computed from some other summary they return, make the recursion return the summary, and update the overall answer in a variable outside the recursion (or return a pair).

**Signals:** the input is a tree (obviously); "height", "depth", "diameter", "path sum", "balanced", "lowest common ancestor", "valid BST", "level", "serialize".

**Testing trees.** Write a builder from a level-order list (with `none` for missing children), as many problem statements use: `[1, 2, 3, none, 4]` is root 1, children 2 and 3, and 4 as 2's right child. A random generator builds random level-order lists. Two warnings from experience: shrinking a level-order list by deleting entries reshapes the tree in surprising ways (which is fine: the shrinker keeps any smaller input that still fails), and Python's recursion limit means a very deep tree (a "stick" of 5,000 nodes) raises `RecursionError` in recursive code, so test deep trees separately if the problem allows them.

## 4. Worked Problem

**Diameter of a binary tree.** The diameter is the number of edges on the longest path between any two nodes. The path may or may not pass through the root. For the tree `[1, 2, 3, 4, 5, none, none, 6, none, none, 7]`, the diameter is 4 (the path 6–4–2–5–7). `n` is up to 10⁴.

### Brute force

Every path between two nodes is the shortest route between them in the tree. So: for every node, find the farthest node from it (with a breadth-first search over the tree treated as an undirected graph), and take the largest distance found. O(n) per search, n searches: O(n²). It's a good oracle because it doesn't use any tree-specific reasoning.

### What should the recursion return?

Try the recipe directly: can the diameter of a tree be computed from the diameters of its two subtrees? No. The longest path might be entirely inside one subtree (then the subtree's diameter is the answer), or it might pass through the current node, going down into both subtrees. The second kind isn't captured by the subtrees' diameters at all.

What does a path through the current node look like? It goes down the left side as far as it can and down the right side as far as it can. "As far as it can" is a height. So the longest path *bending at* a node uses the heights of its two subtrees. Every path bends at exactly one node: its highest point.

So the recursion should return **heights**, and at each node, compute "left height + right height" (in edges through this node) as a candidate diameter, keeping the best candidate seen anywhere:

```text
function diameter(root):
    best ← 0
    function height(node):                   number of nodes on the longest downward path
        if node is none: return 0
        a ← height(node.left)
        b ← height(node.right)
        best ← max(best, a + b)              edges on the longest path bending at node
        return 1 + max(a, b)
    height(root)
    return best
```

With heights counted in nodes, `a + b` is exactly the number of edges on the longest path bending at this node: `a` edges down the left (one to the left child, then `a − 1` more), and `b` down the right.

![A tree whose longest path, 6-4-2-5-7 with four edges, bends at node 2; each node reports its height to its parent, and the sum of its two children's heights is a candidate diameter](../diagrams/ch17-diameter.svg)

One postorder pass: O(n) time, O(height) space for the recursion.

> **Say it out loud.** "Every path has a highest node where it bends. The longest path bending at a node goes down to the deepest leaf on each side, so its length is the sum of the two subtree heights. I do one postorder pass that returns heights and, at each node, updates a global best with left height plus right height. O(n)."

## 5. Test It

Against the O(n²) brute force, on random trees of 0 to 9 nodes: `diameter` passes 30,000 tries.

A version that only measures the path through the root (left height + right height at the root) fails on try 63 and shrinks to a tree whose longest path bends below the root. Section 9.

Edge cases: an empty tree (0), a single node (0), a "stick" (every node has one child: the diameter is n − 1), a perfect tree.

## 6. What the Computer Did

The postorder pass on the example tree, in the order calls finish:

| node | left height a | right height b | candidate a + b | best so far | returns |
|---|---|---|---|---|---|
| 6 | 0 | 0 | 0 | 0 | 1 |
| 4 | 1 | 0 | 1 | 1 | 2 |
| 7 | 0 | 0 | 0 | 1 | 1 |
| 5 | 0 | 1 | 1 | 1 | 2 |
| 2 | 2 | 2 | 4 | 4 | 3 |
| 3 | 0 | 0 | 0 | 4 | 1 |
| 1 | 3 | 1 | 4 | 4 | 4 |

Every node is finished after both its children, which is what postorder means, and what lets each node use its children's heights. The best candidate first appears at node 2; the root ties it on this tree, but on many trees the root's candidate is smaller.

## 7. Why It Works

**Correctness.** Take a longest path. Let `v` be its highest node (the one closest to the root). The path goes from `v` down into `v`'s left subtree and down into its right subtree (or just one side, if it ends at `v`). Each side is a downward path from a child of `v`, and replacing it with the longest downward path from that child can't make the whole path shorter. So the longest path's length equals the candidate computed at `v`: `height(left) + height(right)`. Every candidate is the length of a real path, so `best` can't exceed the true diameter. And at `v`, `best` reaches it. So `best` is the diameter.

That argument has the same shape as Kadane's algorithm (chapter 5): classify every possible answer by one special point (where a subarray ends, where a path bends), compute the best answer for each special point from small summaries, and take the maximum.

**Cost.** Each node is visited once with O(1) work: O(n). The recursion depth is the tree's height: O(log n) for a balanced tree, but O(n) for a stick, which in Python means the recursion limit applies (a stick of 5,000 nodes raised `RecursionError` on this machine). For deep trees, convert to an iterative postorder with an explicit stack.

## 8. Measure

| n | brute force (BFS from every node) | one postorder pass |
|---|---|---|
| 500 | 0.023 s | 0.0001 s |
| 1,000 | 0.090 s | 0.0002 s |
| 2,000 | 0.368 s | 0.0005 s |
| 100,000 | | 0.025 s |
| 1,000,000 | | 0.51 s |

Random trees (which are shallow, about 2 log n deep). The brute force quadruples per doubling; the pass doubles.

## 9. Break It

**Only considering the root.** The tempting shortcut ("the diameter is the left height plus the right height of the root") assumes the longest path passes through the root. The shrunk counterexample:

![A tree where the root has only a right child: the longest path, four edges, bends at that child, so measuring only paths through the root gives 3 instead of 4](../diagrams/ch17-root-bug.svg)

The root has no left subtree, so any path through it is just a downward path: 3 edges at most. The longest path, 4 edges, bends at the root's child. The lesson generalizes: when the answer is "the best X anywhere in the tree", every node is a candidate, so compute a candidate at every node.

**Validating a binary search tree.** A **binary search tree** (BST) has the property that every value in a node's left subtree is smaller than the node, and every value in its right subtree is larger. The tempting check compares each node only with its children. The stress tester (on random trees built by BST insertion, then sometimes perturbed, so that near-BSTs are common) fails on try 11 and shrinks to this:

![A tree with root 1, left child 0, and 0's right child 1: each node is consistent with its children, but the lower 1 sits in the root's left subtree and must be smaller than 1, so the tree is not a binary search tree](../diagrams/ch17-bst-bug.svg)

Each parent–child pair is fine. But the lower 1 is in the root's *left* subtree, so it must be smaller than the root's 1. The property is about whole subtrees, not just children. The fix passes information *down*: each node gets a range `(lo, hi)` of allowed values. Going left narrows the upper bound to the node's value; going right narrows the lower bound:

```text
function is_bst(node, lo, hi):              call with lo = −∞, hi = ∞
    if node is none: return true
    if not (lo < node.val < hi): return false
    return is_bst(node.left, lo, node.val) and is_bst(node.right, node.val, hi)
```

Passes 30,000 tries. (An alternative: do an inorder traversal and check the values come out strictly increasing.)

## 10. Variations

**Maximum depth / minimum depth.** Maximum: `1 + max` of the children. Minimum depth (to the nearest *leaf*) has a trap: a node with one child isn't a leaf, so `1 + min(left, right)` is wrong when one side is empty. Level-order search finds the first leaf directly.

**Path sum.** "Is there a root-to-leaf path whose values sum to the target?" Information flows down: pass the remaining target to each child; at a leaf, check whether it's zero.

**Maximum path sum** (values can be negative, path anywhere). The diameter pattern with sums instead of lengths: return the best downward path sum from each node (dropping a negative side, like Kadane's "start fresh"), and update a global best with node + left + right.

**Lowest common ancestor.** The deepest node that has both p and q in its subtree. Recursively: if the current node is p or q, return it; otherwise, ask both subtrees; if both return something, this node is the LCA; otherwise pass up whichever returned something. In a BST it's simpler: walk down from the root, going left while both values are smaller and right while both are larger.

**Level order.** A queue of nodes; process the queue one level at a time (record its length at the start of each level). It's breadth-first search, chapter 19's main tool, on a tree.

**Serialize and deserialize.** Preorder with a marker for empty children (`1,2,#,#,3,#,#`) captures the shape exactly; reading it back is the same recursion, consuming tokens in order.

**Kth smallest in a BST.** An inorder traversal that stops after k nodes. Iteratively with a stack, it's O(height + k).

## 11. Exercises

Solutions are in Appendix C.

1. **Balanced tree.** A tree is balanced if, at every node, the subtree heights differ by at most 1. Write an O(n) check. *Hint: return the height, or a special value meaning "already unbalanced".*
2. **Invert a tree.** Swap every node's left and right children. Which traversal orders work?
3. **Right side view.** Return the value of the rightmost node at each depth. Do it with level order, then with a preorder that visits right before left and records the first node seen at each depth.
4. **Count good nodes.** A node is "good" if no node on the path from the root to it has a larger value. Which way does the information flow?
5. **Iterative inorder.** Write inorder traversal with an explicit stack, and use it to validate a BST of 100,000 nodes arranged as a stick, which would exceed Python's recursion limit recursively.

## 12. Checkpoint

You should now be able to:

- Describe a binary tree's parts and measure height and depth consistently (edges or nodes).
- Write tree functions as "ask both subtrees, then combine", with the empty tree as the base case.
- Choose a traversal order: preorder to pass information down, postorder to bring it up, inorder for sorted BST order, level order for depths.
- Use "return one thing, track another" when the answer isn't a function of the children's answers, as in the diameter.
- Validate a BST with bounds passed down, and explain why checking only children fails.
- Test trees with a level-order builder and random generator, and watch for recursion depth on stick-shaped trees.

Add to `kit/structures`: a tree node, a level-order builder and printer, and a random tree generator.

Add to `kit/patterns`:

```text
signal: "longest/largest ... anywhere in the tree" (diameter, max path sum)
pattern: postorder; return a downward summary (height, best downward sum);
         update a global best at every node from both children
example: diameter of a binary tree (ch 17)

signal: a property of whole subtrees (BST, ranges), "path from the root"
pattern: pass information down (bounds, running sums) in preorder
example: validate BST (ch 17)
```

**Next:** [18. Heaps and Priority Queues](18-heaps-and-priority-queues.md): a tree kept in a list, which always knows its smallest element and is the tool behind "top k", "merge k sorted" and "running median".
