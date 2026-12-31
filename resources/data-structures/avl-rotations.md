# Restoring AVL balance after insertion

[Data structures](README.md) · [Search tree operations](trees.md)

## Important — locate the first imbalance

Use height −1 for an empty subtree and 0 for a leaf. A node's balance factor is left height minus right height. An AVL tree requires −1, 0 or +1 at every node. This keeps search paths logarithmic even when keys arrive in sorted order.

Insert as in an ordinary BST. Walk back from the new leaf and find the first ancestor whose balance factor has magnitude two. Read the first two directions from **that ancestor** toward the new key.

| Path | Example insertion order | Repair |
|---|---|---|
| Left, left | 30,20,10 | Rotate right at 30 |
| Right, right | 10,20,30 | Rotate left at 10 |
| Left, right | 30,10,20 | Rotate left at 10, then right at 30 |
| Right, left | 10,30,20 | Rotate right at 30, then left at 10 |

Each example ends with root 20 and children 10 and 30. A rotation changes links while preserving inorder.

### Worked example with a middle subtree

Insert 10 into the tree built from 50,30,70,20,40. Before repair, node 30 has balance +1 and node 50 has balance +2. The path from 50 begins left, left.

```text
After insertion         Right rotation at 50
        50                    30
       /  \                  /  \
      30   70               20   50
     /  \                  /    /  \
    20   40               10   40   70
   /
  10
```

Save 40, the right subtree of 30. Set the left child of 50 to 40, then the right child of 30 to 50. Reconnect 30 as root. The key 40 belongs between 30 and 50. Leaving it in its old position would prevent 50 from occupying that link.

## Original written practice 1

Insert 30,10,20 and draw the intermediate tree. Why does a single right rotation fail?

**Model answer.**

```text
Initial        Left at 10       Right at 30
  30              30                20
 /               /                 /  \
10              20                10   30
  \            /
   20         10
```

A right rotation alone would make 10 the root with an empty left side and a right subtree of height 1. Its balance would be −2.

## Original written practice 2

Insert 40,20,60,50,55. Identify the first unbalanced ancestor and give the final preorder.

**Model answer.** Walking up from 55, node 50 has balance −1 and 60 has +2. Rotate left at 50 and right at 60. Attach 55 to the right of 40 with children 50 and 60. Preorder is 40,20,55,50,60.

**Revision.** Check height differences and sorted inorder separately. A valid BST can still be unbalanced.

Further reading — [OpenDSA on AVL trees](https://opendsa-server.cs.vt.edu/ODSA/Books/duke/cs201/spring-2025/MW/html/AVL.html).
