# Number systems and signed arithmetic

[Digital logic](README.md) · [Core resources](../README.md)

## Essential — place value

In base b, each position has b times the weight of its right neighbour. The first digit after the point weighs 1/b. For decimal 45.625, split the integer into 32 + 8 + 4 + 1. For the fraction, repeatedly double and record the integer part.

| Fraction doubled | Bit | Remaining fraction |
|---|---|---|
| 0.625 × 2 | 1 | 0.25 |
| 0.25 × 2 | 0 | 0.5 |
| 0.5 × 2 | 1 | 0 |

Together these give binary `101101.101`. Group outward from the point in threes for octal (`55.5`) or fours for hexadecimal (`0010 1101.1010` gives `2D.A`). Pad only at the outer ends. In 8421 BCD, decimal 45 is `0100 0101` because each decimal digit gets four bits.

## Important — subtraction and overflow

For n bits the unsigned range is 0 through 2ⁿ − 1. In two’s complement the top bit weighs −2ⁿ⁻¹ and the range is −2ⁿ⁻¹ through 2ⁿ⁻¹ − 1. To negate a value, invert all bits and add one at the chosen width.

Compute 13 − 22 in eight bits. Start with 22 = `00010110`. Inversion gives `11101001`, adding one gives `11101010`.

```text
  00001101
+ 11101010
----------
  11110111
```

Decode as −128 + 64 + 32 + 16 + 4 + 2 + 1 = −9. Extend a signed value by copying its sign bit. Zero padding this result would change its value.

For signed addition, overflow occurs when equal-sign inputs produce the opposite sign. Carry out alone tests unsigned overflow.

## Original written practice

**Question.** Interpret four-bit `0111 + 0011` both ways. Does it overflow?

**Model answer.** The stored sum is `1010`. Unsigned 7 + 3 = 10 fits. Signed 10 exceeds 7, so the pattern reads −6 and signed overflow occurred despite no carry out.
