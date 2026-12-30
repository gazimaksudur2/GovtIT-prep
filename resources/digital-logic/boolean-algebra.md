# Gates, Boolean algebra and Karnaugh maps

[Digital logic](README.md) · [Core resources](../README.md)

## Essential — build an expression

Use + for OR, adjacency for AND and a prime for NOT. NAND and NOR invert AND and OR respectively. XOR detects unlike inputs and XNOR detects equality.

| A | B | AB | A+B | XOR | NAND | NOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

Build sum of products (SOP) by OR-ing one AND term per true row. Row 01 contributes A'B. For product of sums (POS), AND together clauses that vanish on false rows. XOR has SOP A'B + AB' and POS (A+B)(A'+B').

Useful reductions follow from complement and distribution. AB + AB' = A(B+B') = A. Absorption gives A + AB = A(1+B) = A. De Morgan’s laws give (AB)' = A'+B' and (A+B)' = A'B'. Change the operator as well as complementing both inputs.

## Important — minimize and draw

For F(A,B,C) = Σm(0,2,5,7), the indices are binary ABC with A most significant. Use Gray order so adjacent cells differ in one bit.

| A / BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |

Cover all ones with large rectangular groups of 1, 2, 4 or 8 cells. Edges wrap, diagonals do not count. Overlap is allowed. Optional don’t-care cells may enlarge a group. Drop variables that change within a group.

- Top row ends touch. B changes, leaving A'C'.
- Bottom middle pair leaves AC.

Thus F = A'C' + AC, independent of B. Implement with two inverters, two AND gates and one OR, or one XNOR.

```text
A ─ NOT ─┐
         AND ─┐
C ─ NOT ─┘    │
              OR ─ F
A ───────┐    │
         AND ─┘
C ───────┘
```

## Original written practice

**Question.** Reduce AB + A'C + BC and implement using NAND gates alone.

**Model answer.** Expand BC as ABC + A'BC. AB absorbs ABC and A'C absorbs A'BC. Generate A' with NAND(A,A). Form X = NAND(A,B) and Y = NAND(A',C). NAND(X,Y) gives AB + A'C by De Morgan’s law.
