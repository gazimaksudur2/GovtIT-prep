# Arrays, strings and storage

[Structured programming](README.md) · [Core resources](../README.md)

## Essential — preserve the length

An array of n elements has valid indices 0 through n−1. For an array a, `a[i]` designates the same element as `*(a + i)`. Pointer arithmetic advances in units of the element type. You may form a pointer just past the final element to mark the end, but cannot dereference it.

For a local declaration `int a[6];`, `sizeof a / sizeof a[0]` is 6. Inside `void f(int a[])` the parameter is adjusted to a pointer. Pass the element count separately because `sizeof a` there gives the size of a pointer.

A C string ends at the first zero byte, written `'\0'`. For `char s[] = "AD";`, `sizeof s` is 3 and `strlen(s)` is 2. A buffer holding at most 12 single-byte characters as a C string needs 13 bytes. A UTF-8 Bangla character may occupy several bytes. `strlen` counts bytes before the terminator.

## Worked program — count runs of digits

Count each consecutive group of decimal digits once. In `A12-B007C9` the groups are 12, 007 and 9. A digit starts a group exactly when the previous character was outside a group.

```c
#include <stdio.h>

size_t runs(const char *s) {
    size_t count = 0;
    int inside = 0;
    for (size_t i = 0; s[i] != '\0'; ++i) {
        int digit = s[i] >= '0' && s[i] <= '9';
        if (digit && !inside) ++count;
        inside = digit;
    }
    return count;
}

int main(void) {
    printf("%zu %zu %zu\n", runs("A12-B007C9"), runs(""), runs("00"));
    return 0;
}
```

| Characters | Effect | Total |
|---|---|---|
| A | Outside | 0 |
| 12 | Enter once, stay inside | 1 |
| -B | Leave | 1 |
| 007 | Enter once | 2 |
| C9 | Leave and enter | 3 |

Output is `3 0 1`. Each byte is examined once, so the time is Θ(n) with Θ(1) additional space. Counting every digit instead would give six for the first string.

## Important — storage duration and ownership

| Declaration or operation | Lifetime | Frequent mistake |
|---|---|---|
| Ordinary local array | Until its block exits | Returning a pointer to the expired array |
| Static local array | Entire execution | Assuming each call gets a fresh copy |
| `malloc` | Until released or replaced by successful reallocation | Reading uninitialized storage |
| `calloc` | Same as allocated storage, initially all bits zero | Forgetting to check allocation failure |

For a positive length n, check the byte calculation before allocating. The caller owns a successful result from this function and must eventually pass it to `free`.

```c
#include <stdint.h>
#include <stdlib.h>

int *make_scores(size_t n) {
    if (n == 0 || n > SIZE_MAX / sizeof(int)) return NULL;
    int *scores = malloc(n * sizeof *scores);
    if (scores == NULL) return NULL;
    for (size_t i = 0; i < n; ++i) scores[i] = -1;
    return scores;
}
```

Losing the only pointer to allocated storage without freeing it causes a leak. Accessing an object after freeing it uses a dangling pointer. For a positive checked byte count, assign the result of `realloc` to a temporary pointer. On failure the original allocation remains valid. On success use the new pointer and discard all old pointers into the allocation.

## Original written practice

**Question 1.** Give `sizeof s` and `strlen(s)` for `char s[] = "AB\0CD";`. What would `printf("%s", s)` display?

**Model answer.** Six bytes are stored, A, B, an explicit zero, C, D and the implicit final zero. Length is 2 and the displayed string is `AB`.

**Question 2.** An array contains [4,7,9]. A pointer p refers to its first element. Evaluate `*p++` and then `(*p)++` in separate statements.

**Model answer.** The first expression groups as `*(p++)`. It yields 4 and advances p to the second element. The next yields 7 and changes the second value to 8. The array becomes [4,8,9].
