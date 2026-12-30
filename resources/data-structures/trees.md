# Binary trees, search trees and heaps

[Data structures](README.md) · [Core resources](../README.md)

## Essential — read a tree

A tree is a connected acyclic undirected graph. With n vertices it has n − 1 edges. Rooting it assigns parent and child relationships. Here height counts edges on the longest downward path. A leaf has height zero. A binary tree has at most two children per node. A full binary tree gives each node zero or two children. A complete binary tree fills levels from left to right, with gaps allowed only at the end of the last level.

Insert distinct keys 8,3,10,1,6,14,4,7 into a binary search tree (BST). At each node follow left for smaller and right for larger until an empty link appears.

```text
        8
      /   \
     3     10
    / \      \
   1   6      14
      / \
     4   7
```

| Traversal | Rule | Output |
|---|---|---|
| Preorder | Root, left, right | 8 3 1 6 4 7 10 14 |
| Inorder | Left, root, right | 1 3 4 6 7 8 10 14 |
| Postorder | Left, right, root | 1 4 7 6 3 14 10 8 |
| Level order | Queue by depth | 8 3 10 1 6 14 4 7 |

Every traversal visits n nodes. Inorder sorts BST keys because the ordering rule applies to entire subtrees. To delete a leaf, detach it. For one child, splice the child into its place. For two children, copy the smallest key of the right subtree and delete its old occurrence. Deleting 3 here promotes 4.

Search takes O(h + 1) for height h. Sorted input can create a chain. An AVL tree keeps child heights within one at each node by rotations. Inserting 30,20,10 requires a right rotation at 30, making 20 the root.

## Important — priority queues

A binary max-heap is complete with each parent at least as large as its children. For zero-based position i, children are 2i+1 and 2i+2. The parent for i > 0 is floor((i−1)/2). Peek at the maximum in Θ(1). Insert by appending and moving up. Remove the root by moving the last key to the top and swapping down with the larger child. Both repairs take O(log n). Searching for an arbitrary key can take Θ(n).

## Original written practice

**Question.** Insert 9 into max-heap [8,5,7,2,4], then extract the maximum. Is the array sorted?

**Model answer.** Append at index 5, swap with 7 and then 8 to get [9,5,8,2,4,7]. Move 7 to the root and swap with 8 to obtain [8,5,7,2,4]. Only ancestor order is guaranteed. Siblings 5 and 7 demonstrate why the array need not be sorted.
