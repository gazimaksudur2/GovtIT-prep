# Expressions, branches and loops

[Structured programming](README.md) · [Core resources](../README.md)

## Essential — trace the executed path

Sequence executes statements in order. Selection chooses a path with `if` or `switch`. Repetition executes a block while a condition holds. A `while` checks before the first pass. A `do … while` checks after the body and therefore executes at least once.

In C, zero is false and any nonzero value is true. Relational and logical operators produce 0 or 1. With two integer operands, division truncates toward zero. Assigning the result to a floating-point variable afterwards cannot restore a lost fraction.

| Expression | Value | Reason |
|---|---|---|
| `7 / 2 * 2` | 6 | Division and multiplication group left to right |
| `7 / 2.0` | 3.5 | One operand is floating point |
| `-7 % 3` | −1 | The quotient is −2, and −7 = (−2 × 3) − 1 |
| `6 & 3` | 2 | Bitwise AND of 110 and 011 |
| `6 && 3` | 1 | Both operands are true |

The right operand of `&&` is skipped if the left is false. The right operand of `||` is skipped if the left is true. For integer `n`, `n != 0 && 24 % n == 0` safely checks whether n is a nonzero divisor of 24. Reversing the operands loses the guard.

## Worked trace — stop at a sentinel

Predict how many positive values contribute to the average. Zero ends the batch. Negative entries are ignored.

```c
#include <stdio.h>

int main(void) {
    int a[] = {5, -2, 8, 0, 9};
    int sum = 0, count = 0;
    for (size_t i = 0; i < sizeof a / sizeof a[0]; ++i) {
        if (a[i] == 0) break;
        if (a[i] < 0) continue;
        sum += a[i];
        ++count;
    }
    if (count > 0)
        printf("%d %.1f\n", count, (double)sum / count);
    else
        puts("No entries");
    return 0;
}
```

| i | Element | Action | Sum | Count |
|---|---|---|---|---|
| 0 | 5 | Include | 5 | 1 |
| 1 | −2 | Continue to the update step | 5 | 1 |
| 2 | 8 | Include | 13 | 2 |
| 3 | 0 | Break out of the loop | 13 | 2 |

Output is `2 6.5`. The loop visits at most n elements and uses constant extra space. Before each iteration the sum and count describe only positive entries already processed. That statement is a **loop invariant**. It holds initially and stays true whichever branch runs.

## Important — know when a trace has no valid answer

- `if (x = 3)` assigns 3 and enters the branch. Equality uses `==`.
- A `switch` jumps to a matching label or to `default` if present. Without a terminating statement, control flows into the next case.
- In separate statements, `y = x++` copies the old value and `y = ++x` copies the new value. In C17, `i++ + ++i` modifies the same object twice without sequencing. Its behaviour is undefined. A compiler run cannot establish a portable output.

## Original written practice

**Question 1.** Replace the array with `{-4, 0, 6}`. What is printed? What happens if you remove the cast in the original program?

**Model answer.** The negative entry is skipped and zero ends processing. Count stays zero, so the output is `No entries`. With the original array and no cast, integer division gives 6. Passing that integer to `%.1f`, which expects a double, causes undefined behaviour. Assigning `sum / count` to a double first would instead print `6.0`.

**Question 2.** A loop visits i from 1 to n inclusive. Its inner loop visits j = 1, 2, …, i. Write the total number of visits and evaluate for n = 5.

**Model answer.** Add the row lengths to obtain n(n+1)/2. The five rows contribute 1 + 2 + 3 + 4 + 5 = 15. See [complexity and search](../algorithms/complexity-and-search.md) for the growth rate.
