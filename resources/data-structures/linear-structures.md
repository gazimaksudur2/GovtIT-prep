# Arrays, linked lists, stacks and queues

[Data structures](README.md) · [Core resources](../README.md)

## Essential — storage and access

An array stores fixed-size elements contiguously. With base address 1000, zero-based index 6 and four bytes per element, the address is 1000 + 6 × 4 = 1024. For a row-major matrix with five columns, element [2][3] is at offset (2 × 5 + 3) × 4 = 52 bytes. Use the column count as the row stride.

A linked list stores a value and a pointer to the next node. A doubly linked list also stores the previous pointer. To insert X after P, first save the suffix with `X.next = P.next`, then set `P.next = X`. Reversing the assignments can create a self-loop.

| Operation | Dynamic array | Singly linked list |
|---|---|---|
| Read by index | Θ(1) | Θ(n) worst case |
| Insert at front | Θ(n) shifts | Θ(1) |
| Append | Amortized Θ(1) with geometric growth | Θ(1) with tail |
| Delete after known node | O(n) shifts if preserving order | Θ(1) given a successor |

Finding the predecessor may still cost Θ(n). Arrays usually offer better locality. Lists avoid shifting but spend space on links.

## Essential — choose an access order

A stack removes the latest item first (LIFO). Use it for nested calls, undo or matching brackets. A queue removes the earliest item first (FIFO). Use it for arrival-order service or breadth-first traversal. A deque supports both ends. Check for underflow before removal and overflow before insertion into a full fixed buffer.

**Postfix trace.** Multiplication binds before subtraction, so `8 − 2 × 3` becomes `8 2 3 * -`. Push operands. On each operator pop the right operand first.

| Token | Stack bottom to top |
|---|---|
| 8 | 8 |
| 2 | 8, 2 |
| 3 | 8, 2, 3 |
| * | 8, 6 |
| - | 2 |

## Important — circular queue

Let front point at the next removal and rear at the next insertion. Start both at 0. Advance each modulo capacity. Track count to distinguish empty from full when the indices coincide.

## Original written practice

**Question.** In a capacity-four circular queue insert A,B,C, remove two items, then insert D,E,F. Show physical and logical order.

**Model answer.** The removals leave C at index 2. D goes to 3, E to 0 and F to 1. Physical slots read E,F,C,D. Starting at front = 2 the queue reads C,D,E,F. Rear = 2 and count = 4, so the next insertion would overflow.

### Worked trace — distinguish slots from service order

Here is the same exercise with one row per operation. A dash means an inactive slot. Removing an item need only advance front and decrease count, even if old bytes remain.

| Operation | Slots 0,1,2,3 | Front | Rear | Count | Service order |
|---|---|---|---|---|---|
| Start | – – – – | 0 | 0 | 0 | Empty |
| Add A | A – – – | 0 | 1 | 1 | A |
| Add B | A B – – | 0 | 2 | 2 | A B |
| Add C | A B C – | 0 | 3 | 3 | A B C |
| Remove A | – B C – | 1 | 3 | 2 | B C |
| Remove B | – – C – | 2 | 3 | 1 | C |
| Add D | – – C D | 2 | 0 | 2 | C D |
| Add E | E – C D | 2 | 1 | 3 | C D E |
| Add F | E F C D | 2 | 2 | 4 | C D E F |

Check rear = (front + count) mod capacity after each operation. For example after E, (2 + 3) mod 4 = 1.

### Original written practice 2

From the full queue above, try to insert G without overwriting. Remove twice and then insert G. Show the indices and order.

**Model answer.** Reject the first insertion without changing either index. Removing C and D advances front to 0. Write G at slot 2 and advance rear to 3. The count is 3 and the order is E,F,G.

### Original written practice 3

Evaluate postfix `18 6 3 - /`. Show why operand order matters.

**Model answer.** Push 18,6,3. Subtraction pops 3 then 6 and pushes 6 − 3 = 3. Division pops 3 then 18 and pushes 18 ÷ 3 = 6. Reversing only the subtraction gives −6 as the final result.

### Original written practice 4

Insert X after P in a singly linked list, then remove Q. Assume P, X and Q are distinct and X is initially detached. Show the links.

**Model answer.**

```text
Start       P → Q → R → null
Insert X    P → X → Q → R → null
Remove Q    P → X → R → null
```

Set X.next to P.next, then P.next to X. Save Q = X.next before setting X.next to Q.next. Release Q only if the list owns it and no live reference needs it. Both changes take constant time given P.

**Revision.** Preserve the remaining chain before changing a link. In a queue, read exactly count entries starting at front.
