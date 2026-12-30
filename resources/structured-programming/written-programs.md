# Writing a C program from a problem statement

[Structured programming](README.md) · [Core resources](../README.md)

## Essential — original written practice

**Question.** Write a C function that finds the second largest distinct integer in an unsorted array in one pass. Return whether a result exists. Show the output for [7, 7, −2, 10, 10, 4], and explain the time and space costs. Do not rearrange the input.

Try writing a solution before reading on. Pay attention to three details.

1. Distinct means a second copy of the maximum cannot be the answer.
2. Negative numbers are valid. Initializing the answer to zero could produce a value absent from the input.
3. If the input contains fewer than two different values the caller needs to distinguish failure from a legitimate answer of −1.

## Model answer

Assume a readable array of n integers and a valid output pointer. Keep the largest value seen so far and a flag indicating whether a smaller distinct candidate exists. A new maximum moves the old maximum into second place. A smaller value can improve second place without changing the maximum.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>

bool second_largest(const int a[], size_t n, int *out) {
    if (n < 2) return false;
    int largest = a[0], second = 0;
    bool found = false;
    for (size_t i = 1; i < n; ++i) {
        int x = a[i];
        if (x > largest) {
            second = largest;
            largest = x;
            found = true;
        } else if (x < largest && (!found || x > second)) {
            second = x;
            found = true;
        }
    }
    if (found) *out = second;
    return found;
}

int main(void) {
    int a[] = {7, 7, -2, 10, 10, 4};
    int result;
    if (second_largest(a, sizeof a / sizeof a[0], &result))
        printf("%d\n", result);
    else
        puts("No second distinct value");
    return 0;
}
```

| Value read | Largest | Second if found | Reason |
|---:|---:|---:|---|
| 7 | 7 | — | Initialize |
| 7 | 7 | — | Duplicate maximum |
| −2 | 7 | −2 | First smaller value |
| 10 | 10 | 7 | Promote previous maximum to second place |
| 10 | 10 | 7 | Duplicate maximum |
| 4 | 10 | 7 | Below current second |

Output is `7`. Each iteration preserves the two largest distinct values of the processed prefix whenever they exist. Once a larger value arrives, no previous value can outrank the old maximum for second place. Otherwise only a smaller value greater than the current runner-up can improve it. The scan takes Θ(n) time and Θ(1) extra space.

The initial value zero in `second` is a placeholder. Short-circuit evaluation ensures that the first smaller value is accepted regardless of its sign. On failure the function leaves the output object unchanged.

## Follow-up practice

**Question.** Supply one input that exposes each of these errors. First, an implementation accepts a duplicate maximum as second place. Second, it assumes second place must be positive. Third, it unconditionally reads the first element.

**Model answer.** For [5, 5, 3], the answer is 3. For [−9, −4, −7], the answer is −7. For a length of zero the function must return false before accessing any element. Also check [4, 4], which has no second distinct value.

**Revision prompt.** How would you adapt the solution to find the second smallest distinct value? Reverse all three comparisons involving the largest and second variables, rename them to reflect their roles and keep the equality and failure handling unchanged.
