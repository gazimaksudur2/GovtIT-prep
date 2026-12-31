# Deriving a synchronous counter from a state table

[Digital logic](README.md) · [Flip-flop behavior](circuits.md)

## Essential — read the required change

A state table lists the desired next state. An excitation table gives the inputs needed to cause that change. For a D flip-flop, D equals the desired next bit. For a T flip-flop, write 1 wherever the bit must change and 0 wherever it must stay. Equivalently T = current bit XOR next bit.

## Important — design a modulo-three counter

Use 00 → 01 → 10 → 00. Two bits suffice because one bit represents only two states. Specify that unused state 11 must recover to 00 on the next active edge.

| Current AB | Next AB | T for A | T for B | D for A | D for B |
|---|---|---|---|---|---|
| 00 | 01 | 0 | 1 | 0 | 1 |
| 01 | 10 | 1 | 1 | 1 | 0 |
| 10 | 00 | 1 | 0 | 0 | 0 |
| 11 | 00 | 1 | 1 | 0 | 0 |

For T devices, A changes in every row except 00. B changes wherever A is zero or B is one. For D devices each column contains a single one.

- T implementation gives T_A = A + B and T_B = A' + B.
- D implementation gives D_A = A'B and D_B = A'B'.

Choose one implementation. The T version feeds both outputs back into the input logic.

```text
A,B  ── OR ── T [flip-flop A] ── A
clock ────────> [           ]
A',B ── OR ── T [flip-flop B] ── B
clock ────────> [           ]
```

Both clock labels mean the same wire. At 01 both T inputs are high immediately before the edge. Both bits toggle together to give 10. Updating one bit and recomputing the other input halfway through the edge gives an incorrect trace.

## Original written practice 1

Reverse the cycle to 00 → 10 → 01 → 00. Keep recovery from 11 to 00. Derive both T inputs.

**Model answer.** In current-state order 00, 01, 10, 11 the required T pairs are 10, 01, 11, 11. T_A is low only at 01, so T_A = A + B'. T_B is low only at 00, so T_B = A + B. At 11 both toggle to zero.

## Original written practice 2

A three-bit synchronous binary up counter begins at 101. Give the T inputs as functions of current bits ABC, with C least significant. Trace four rising edges.

**Model answer.** C toggles every edge. B toggles when C carries, and A toggles when both lower bits carry. Thus T_C = 1, T_B = C and T_A = BC. The states after successive edges are 110, 111, 000, 001.

**Revision.** Specify unused states before simplifying. A required recovery row cannot be treated as a don't-care.

Further reading — [All About Circuits on synchronous counters](https://www.allaboutcircuits.com/textbook/digital/chpt-11/synchronous-counters).
