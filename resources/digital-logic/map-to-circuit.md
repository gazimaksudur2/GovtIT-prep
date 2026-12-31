# From four-variable maps to working circuits

[Digital logic](README.md) · [Boolean notation and grouping rules](boolean-algebra.md)

## Important — decide which inputs matter

A controller raises F on codes 0, 2, 5, 7, 8, 10 and 13. Code 15 is unused and its output may be either value. All other codes must give zero. Read ABCD as a binary number with A first.

Write row and column labels before placing the ones. For example 13 = 1101 goes in row 11, column 01.

| AB / CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 0 | 1 | 1 | 0 |
| 11 | 0 | 1 | X | 0 |
| 10 | 1 | 0 | 0 | 1 |

1. The four corners touch across both boundaries. A and C vary. B and D stay zero, giving B'D'.
2. Include X in the centre square. B and D stay one, giving BD.
3. F = B'D' + BD. This is XNOR of B and D. A and C need no wires.

Check the simplification by enumerating both terms. B'D' covers 0, 2, 8, 10. BD covers 5, 7, 13, 15. The only extra code is permitted.

### Implement using two-input NAND gates

Use tied inputs to invert. Each intermediate name denotes a wire.

```text
U = NAND(B,B)       V = NAND(D,D)
P = NAND(U,V)       Q = NAND(B,D)
F = NAND(P,Q)
```

De Morgan gives F = P' + Q' = B'D' + BD. For B = 1 and D = 0 both intermediate outputs P and Q are high, so F is low. A frequent error is to OR the two inverted product outputs directly.

## Important — use a multiplexer instead

A 4-to-1 MUX selects input number 2B + C when its selectors are B,C in that order. With B = 0 the function is D', regardless of C. With B = 1 it is D. Wire inputs 0 through 3 to D', D', D, D. In a circuit drawing label both selector positions. Swapping the selector wires changes which codes reach each input.

## Original written practice 1

The specification changes. Code 15 must produce zero. Repair the expression and explain why the old circuit fails.

**Model answer.** The corners still give B'D'. Pair 5 with 7 to get A'BD and 5 with 13 to get BC'D. Thus F = B'D' + A'BD + BC'D. Sharing 5 is legal. At 1111 all three terms vanish, whereas the old BD term produced one.

## Original written practice 2

Realize G(A,B,C) = Σm(0,3,4,5,7) with A,C as selectors. Show the working.

**Model answer.** Hold A,C fixed and vary B. Read indices in binary ABC order.

| AC | Indices for B = 0,1 | Outputs | Data wire |
|---|---|---|---|
| 00 | 0,2 | 10 | B' |
| 01 | 1,3 | 01 | B |
| 10 | 4,6 | 10 | B' |
| 11 | 5,7 | 11 | 1 |

**Revision.** Use Gray order on the map and binary selector order on the MUX. Check every required zero as well as every one.

Further reading — [All About Circuits on Karnaugh maps](https://www.allaboutcircuits.com/textbook/digital/chpt-8/introduction-to-karnaugh-mapping/).
