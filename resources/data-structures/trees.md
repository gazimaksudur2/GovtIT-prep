# Binary trees and search trees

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

Search takes O(h + 1) for height h. Sorted input can create a chain. See [AVL rotations](avl-rotations.md) for maintaining logarithmic height and [binary heaps](heaps.md) for priority access.

## Important — delete without losing a subtree

Delete 40 using its inorder successor. In the right subtree walk left from 70 to 50. Although 50 has no left child, it has a right child, 55.

```text
Before                  After
      40                      50
     /  \                    /  \
   20    70                20    70
        /  \                    /  \
       50   80                 55   80
         \
          55
```

Copy the successor's key and associated record into the root. Set the left link of 70 to the old successor's right child before removing the old node. Setting the link to null would also disconnect 55. The inorder sequence changes from 20,40,50,55,70,80 to 20,50,55,70,80. Finding and removing the successor takes O(h + 1) time.

## Original written practice

**Question 1.** In the resulting tree delete 80, then 70. Give the link changes and preorder.

**Model answer.** Clear the right link of 70 because 80 is a leaf. Replace 70 by its only child 55 at the right link of 50. Preorder is 50,20,55.

**Question 2.** Insert 2,4,6,8,10 into an empty ordinary BST. Give the height and comparison count for finding 10. Reorder the insertions to lower the height.

**Model answer.** Each key extends the right chain. Height is four edges and the search visits five keys. Insert 6,4,8,2,10 to put 6 at the root and 2 and 10 at depth two. Finding 10 now visits 6,8,10.

**Revision.** Check that inorder is sorted and that exactly the requested key disappeared. Sorted order alone will miss a lost subtree.
