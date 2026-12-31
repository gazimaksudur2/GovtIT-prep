# Binary heaps and priority queues

[Data structures](README.md) · [Binary trees](trees.md)

## Essential — array positions

A binary max-heap is complete with each parent at least as large as its children. For zero-based position i, children are 2i+1 and 2i+2. The parent for i > 0 is floor((i−1)/2). Peek at the maximum in Θ(1). Insert by appending and moving up. Remove the root by moving the last key to the top and swapping down with the larger child. Both repairs take O(log n). Searching for an arbitrary key can take Θ(n).

## Original written practice

**Question.** Insert 9 into max-heap [8,5,7,2,4], then extract the maximum. Is the array sorted?

**Model answer.** Append at index 5, swap with 7 and then 8 to get [9,5,8,2,4,7]. Move 7 to the root and swap with 8 to obtain [8,5,7,2,4]. Only ancestor order is guaranteed. Siblings 5 and 7 demonstrate why the array need not be sorted.

## Important — build a heap from unsorted priorities

For priorities [3,1,6,5,2,4], start at the last parent, floor(6/2) − 1 = 2. Process parents backwards so both child subtrees are heaps before their parent is repaired.

| Parent index | Comparison and action | Array after repair |
|---|---|---|
| 2 | 6 already dominates 4 | 3,1,6,5,2,4 |
| 1 | Swap 1 with larger child 5 | 3,5,6,1,2,4 |
| 0 | Swap 3 with 6, then with 4 | 6,5,4,1,2,3 |

Bottom-up construction takes Θ(n) time. Roughly half the nodes are leaves. At most floor(n/2) nodes can move down one level, floor(n/4) can move two levels and so on. The sum of possible downward steps is less than n, and every parent is examined.

## Original written practice 2

Remove the two highest priorities from the constructed heap. Show every repair.

**Model answer.** Remove 6 and move 3 to the root. From [3,5,4,1,2], swap with 5 to get [5,3,4,1,2]. Now remove 5. Moving 2 gives [2,3,4,1]. Choose the right child 4 to obtain [4,3,2,1]. Choosing 3 instead would leave 4 above its parent in priority.

## Original written practice 3

A colleague says [9,4,8,3,6] is a max-heap because the largest value comes first. Check and repair it.

**Model answer.** Index 4 has parent 1. Since 6 exceeds 4, swap them to get [9,6,8,3,4]. The new parent 6 remains below 9.

**Revision.** Check every parent-child pair. Never assume the largest child is on the left.

Further reading — [OpenDSA on heap construction](https://opendsa-server.cs.vt.edu/ODSA/Books/anderson/cpsc2500/fall-2024/Preston/html/Heaps.html).
