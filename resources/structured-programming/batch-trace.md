# Trace a batch of requests through C pointers

[Structured programming](README.md) · [Functions and recursion](functions.md) · [Arrays and storage](arrays-and-memory.md)

## Essential — state the contract

Process withdrawals in arrival order under the fictional [account rules](../object-oriented-programming/classes.md). The opening balance is nonnegative. Accept a positive amount if it fits the remaining balance. Return the number accepted and replace each request with its decision, 1 or 0. The caller permits destruction of the original amounts.

The balance pointer refers to a separate writable integer. For n positive, the array must contain at least n writable integers. For n zero the function must leave the balance alone and may receive a null array pointer.

## Worked C17 program

```c
#include <stddef.h>
#include <stdio.h>

size_t process(int *balance, int requests[], size_t n) {
    size_t accepted = 0;
    for (size_t i = 0; i < n; ++i) {
        int amount = requests[i];
        int ok = amount > 0 && amount <= *balance;
        if (ok) {
            *balance -= amount;
            ++accepted;
        }
        requests[i] = ok;
    }
    return accepted;
}

int main(void) {
    int cash = 500;
    int batch[] = {120, 400, 0, 380};
    size_t n = sizeof batch / sizeof batch[0];
    size_t count = process(&cash, batch, n);
    printf("%zu %d\n", count, cash);
    for (size_t i = 0; i < n; ++i)
        printf("%d%c", batch[i], i + 1 == n ? '\n' : ' ');
}
```

| i | Saved amount | Cash before | Cash after | Array after write | Accepted |
|---|---:|---:|---:|---|---:|
| 0 | 120 | 500 | 380 | 1,400,0,380 | 1 |
| 1 | 400 | 380 | 380 | 1,0,0,380 | 1 |
| 2 | 0 | 380 | 380 | 1,0,0,380 | 1 |
| 3 | 380 | 380 | 0 | 1,0,0,1 | 2 |

Output follows. The zero at index 2 looks unchanged even though the program writes a rejection there.

```text
2 0
1 0 0 1
```

### Draw the storage after iteration 0

```text
process locals             main objects
balance ─────────────────► cash [380]
requests ────────────────► batch [1][400][0][380]
amount [120]   i [0]   accepted [1]
```

The function receives copies of pointer values. Writes through them reach the caller's objects. The array parameter is adjusted to a pointer, so calculate the element count in main while batch still has array type. See the [C array parameter rules](https://cppreference.com/c/language/array).

After i completed iterations the prefix contains i decisions, the suffix still contains amounts and cash equals opening cash less accepted amounts. Each iteration preserves this statement. The work is Θ(n) with Θ(1) extra space.

## Original written practice 1 — repair the update

A student writes `requests[i] = ok;` and then `if (ok) *balance -= requests[i];`. Predict the first incorrect state and repair the code.

**Model answer.** At index 0 the amount becomes 1 before subtraction. Cash becomes 499 instead of 380. Subtract the saved amount. A test with amount 1 alone conceals the defect.

## Original written practice 2 — boundary cases

For each independent call below start at 6. Predict count, cash and decisions. Explain why the last request in the second call matters.

| Input | Model answer |
|---|---|
| NULL, n = 0 | Count 0, cash 6, no decisions. The loop never reads an element. |
| [−1, 7, 6, 1] | Count 1, cash 0, decisions [0,0,1,0]. The last 1 exceeds the updated balance. |
| [3, 3] | Count 2, cash 0, decisions [1,1]. Equality must pass. |

## Original written practice 3 — trace recursive returns

After processing, count the accepted flags with the following function. Draw the calls for the worked batch and compare stack usage with the loop.

```c
size_t ones(const int *p, size_t n) {
    if (n == 0) return 0;
    size_t tail = ones(p + 1, n - 1);
    return (p[0] == 1) + tail;
}
```

**Model answer.** Each call advances a local pointer, leaving the caller's pointer unchanged.

| Offset from batch | n | Return calculation in unwind order |
|---|---:|---|
| 4 | 0 | 0, no dereference |
| 3 | 1 | 1 + 0 = 1 |
| 2 | 2 | 0 + 1 = 1 |
| 1 | 3 | 0 + 1 = 1 |
| 0 | 4 | 1 + 1 = 2 |

Without optimization the deepest point has n + 1 active calls to ones, giving Θ(n) stack space. The loop already computed this count in constant extra space.

**Revision.** Mark each variable as local or reachable through a pointer. Record an amount before overwriting it. Test empty input, exact balance and the request after exhaustion.
