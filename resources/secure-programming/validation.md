# Input validation and memory safety

[Secure programming](README.md) · [Core resources](../README.md)

## Essential — write a contract before the loop

A fictional report service accepts a branch ID of one to six ASCII decimal digits. The first digit cannot be zero. In the [web example](../web-technologies/server.md), syntax is checked before the database lookup. A valid format still permits an unknown branch such as 9. Access to an existing branch is a separate [authorization decision](web.md).

| Check | Input | Decision |
|---|---|---|
| Presence | Empty field | Reject |
| Representation | A decimal point or a leading space | Reject under this contract |
| Canonical form | 01 | Reject the leading zero |
| Boundary | 999999 | Accept the format |
| Length | 1000000 | Reject before conversion |
| Business state | 9 | Valid format, branch absent in the dataset |

An allowlist describes valid forms. Validate the value in the representation your application actually processes. Decide how to handle duplicate fields and avoid silently discarding significant input. These decisions should match on every route. See the [OWASP input validation guide](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html).

## Worked program — parse a bounded ID in C17

The function takes a buffer, a byte count and an output pointer. The caller must supply at least n readable bytes for any nonempty buffer examined and a writable output object. The code reads a bounded slice and needs no terminating zero byte. Assume an ASCII-compatible execution character set.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>

bool branch_id(const char *s, size_t n, unsigned long *out) {
    if (s == NULL || out == NULL || n == 0 || n > 6) return false;
    if (s[0] == '0') return false;

    unsigned long value = 0;
    for (size_t i = 0; i < n; ++i) {
        if (s[i] < '0' || s[i] > '9') return false;
        value = value * 10UL + (unsigned long)(s[i] - '0');
    }
    *out = value;
    return true;
}

int main(void) {
    unsigned long id = 0;
    bool first = branch_id("204", 3, &id);
    printf("%d %lu\n", first, id);
    bool second = branch_id("20A", 3, &id);
    printf("%d %lu\n", second, id);
    return 0;
}
```

The first call builds 2, then 20, then 204. The second reaches 20 and rejects A. Output is `1 204` followed by `0 204`. Only a complete success writes through the pointer. The caller must check the return value before using the result for a new operation. A previous successful ID can remain in the output object.

With six digits, the largest intermediate value is 999,999, which fits in unsigned long. That reasoning depends on the length bound. An unrestricted conversion would need a checked conversion routine or a range check before each multiplication and addition. A numeric type that stores the final value may still be too narrow for an intermediate expression in another calculation.

## Important — preserve object and buffer boundaries

- Pass actual byte counts with buffers. A pointer alone does not carry the number of readable elements.
- Reserve space for the terminator when the result will be used as a C string. Six input digits need seven bytes when copied as a string.
- Check multiplication before allocating an array and check allocation success before writing. See [dynamic storage](../structured-programming/arrays-and-memory.md).
- Assign ownership clearly. Release owned storage once and stop using every pointer into it after release. A pointer to an ordinary local array expires when its block ends.
- Stop processing on failure. A truncated identifier could designate a different, valid record.

## Original written practice

**Question 1.** A reader accepts at most six digits and stores them in a seven-byte string buffer. It reads the first six digits of a longer line. Does the buffer size alone meet the input contract?

**Model answer.** No. The prefix may look valid while the full field is too long. Confirm the field has ended, reject an overlong field as a unit and handle the rest of that record before processing another. Reserving terminator space solves only the storage requirement.

**Question 2.** Why place the zero-length check before the test of the first character? What should the caller do when parsing fails?

**Model answer.** A zero-length slice supplies no first byte to inspect. Return failure before any read. The caller should stop the lookup and return a suitable validation error without using the previous output value.
