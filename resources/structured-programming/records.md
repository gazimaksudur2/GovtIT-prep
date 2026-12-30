# Structures and file processing

[Structured programming](README.md) · [Core resources](../README.md)

## Essential — choose a record representation

A structure groups related fields, possibly of different types. An array of structures holds many records of the same layout. For `struct Entry e` use `e.id`. For a pointer p to e, `p->id` means `(*p).id`.

| Feature | Structure | Union |
|---|---|---|
| Member storage | Distinct locations for ordinary fields | Shared storage |
| Use | ID and amount needed together | One of several alternative payloads |
| Size | Includes any alignment padding | Enough for the largest member, possibly padded |

When alternatives vary, store a separate tag such as an enum to identify the active union member. Inferring exact record size from field sizes alone ignores padding.

## Worked program — scan a batch

Read pairs of integers from standard input, which can be redirected from a text file. A valid record has a positive ID and a nonnegative amount. Count accepted and rejected pairs. Stop on a malformed pair and report incomplete processing. Assume all numeric tokens fit in an int and counts fit in unsigned.

```c
#include <stdio.h>

struct Entry {
    int id;
    int amount;
};

int valid(const struct Entry *e) {
    return e->id > 0 && e->amount >= 0;
}

int main(void) {
    struct Entry row;
    unsigned accepted = 0, rejected = 0;
    int fields;
    while ((fields = fscanf(stdin, "%d%d", &row.id, &row.amount)) == 2) {
        if (valid(&row)) ++accepted;
        else ++rejected;
    }
    if (ferror(stdin) || fields != EOF) {
        puts("Incomplete batch");
        return 1;
    }
    printf("%u accepted, %u rejected\n", accepted, rejected);
    return 0;
}
```

Input for a hand trace follows.

```text
101 500
0 25
103 -5
104 0
```

Rows 1 and 4 qualify. Row 2 fails the ID test and row 3 fails the amount test. Output is `2 accepted, 2 rejected`. Empty input gives two zero counts. Appending a lone `105` produces `Incomplete batch` because only one conversion succeeded.

The loop treats all whitespace alike. A missing field on one line could consume the first token on the next line. If each line must be one record, use a bounded line reader such as `fgets`, detect truncated lines and validate each line separately.

## Important — stream operations

With a named input file, open using `fopen("batch.txt", "r")` and check for a null result before reading. Mode `"w"` creates or truncates a file. Mode `"a"` appends output at the end. Close an opened stream with `fclose` and check for errors, especially when writing buffered data.

A successful `fscanf` returns its assignment count. Failure to match the first integer returns 0. Input failure before any conversion returns `EOF`. Check `ferror` to distinguish a read error from normal exhaustion. Testing `feof` before reading can process stale data because the flag records a past attempt to read beyond the end.

## Original written practice

**Question.** A program copies records using `while (!feof(fp))` and prints the current record even when its read fails. Explain why a final record may appear twice and how to fix it.

**Model answer.** A successful final read can leave the end flag clear. The next read fails, leaving old field values available for printing. Make the expected number of successful assignments the loop condition. After the loop, distinguish a malformed record, an I/O error and clean end of input.
