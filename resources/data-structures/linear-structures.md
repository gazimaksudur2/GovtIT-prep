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
