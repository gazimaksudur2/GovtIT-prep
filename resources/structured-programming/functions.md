# Functions, pointers and recursion

[Structured programming](README.md) · [Core resources](../README.md)

## Essential — distinguish the pointer from its target

A function declaration specifies the result and parameter types. A call creates local parameters initialized from argument values. C passes every argument by value. A copied address still identifies the same target object.

In a declaration `int *p` means p can point to an int. In an expression `&x` takes the address of x and `*p` accesses the designated int. Dereferencing requires a valid, live target.

```c
#include <stdio.h>

void change(int copy, int *target) {
    copy += 2;
    *target += copy;
    target = &copy;
    *target = 0;
}

int main(void) {
    int a = 3, b = 7;
    int *p = &b;
    change(a, p);
    printf("%d %d %d\n", a, b, *p);
    return 0;
}
```

| Step | copy | target points to | a | b |
|---|---|---|---|---|
| Entry | 3 | b | 3 | 7 |
| Add 2 | 5 | b | 3 | 7 |
| Add through pointer | 5 | b | 3 | 12 |
| Redirect target | 5 | copy | 3 | 12 |
| Store zero | 0 | copy | 3 | 12 |

Output is `3 12 12`. Redirecting the local pointer leaves p pointing to b. To change the caller's pointer itself, pass its address to an `int **` parameter or return a new pointer.

## Important — recursion and stack frames

A recursive call gets a separate set of ordinary local variables. Statements after the call wait until the smaller problem returns. For nonnegative integers, dividing by ten removes the last decimal digit. The remainder gives the removed digit.

```c
#include <stdio.h>

unsigned digit_sum(unsigned n) {
    if (n < 10) return n;
    return n % 10 + digit_sum(n / 10);
}

int main(void) {
    printf("%u\n", digit_sum(4072));
    return 0;
}
```

```text
digit_sum(4072) = 2 + digit_sum(407)
digit_sum(407)  = 7 + digit_sum(40)
digit_sum(40)   = 0 + digit_sum(4)
digit_sum(4)    = 4
```

Return values travel up as 4, 4, 11, 13. Output is `13`. For d digits there are d calls and Θ(d) stack space in a straightforward implementation. An iterative solution using a running sum needs constant auxiliary space. Zero already satisfies the base case.

**Scope and lifetime.** Scope determines where a name can be used. Lifetime determines when its object exists. A block-local `static int calls;` starts at zero, retains its value across calls and is visible only in its block. An ordinary `int calls = 0;` in that block initializes anew on every entry.

## Original written practice

**Question 1.** Write a C function to swap two integers and show the call for x and y. Explain why passing two ints directly fails.

**Model answer.** Assume both addresses are valid. Preserve the first value before overwriting it.

```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
```

Call `swap(&x, &y)`. The stores reach the caller's objects. Swapping two plain int parameters would only exchange the local copies.

**Question 2.** If a recursive function prints n, calls itself on n−1, then prints n again, stopping at zero without printing it, give the trace for 3.

**Model answer.** The descent prints `3 2 1`. The pending statements execute in reverse on return, giving `1 2 3`. The complete sequence is `3 2 1 1 2 3`.
