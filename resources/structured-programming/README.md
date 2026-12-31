# Structured programming

[Core resources](../README.md)

Structured programs combine sequence, selection and repetition in small functions. To trace one, record how variables change. To write one, first state what each function accepts and guarantees.

These examples use C17. The same control structures apply in many languages. Each complete program has a `main` function. Try it on paper first, then save the block as `example.c` and run `gcc -std=c17 -Wall -Wextra -pedantic example.c -o example && ./example`.

## Study sequence

- [ ] [Expressions, branches and loops](control-flow.md) — trace a loop and identify invalid output questions.
- [ ] [Functions, pointers and recursion](functions.md) — draw a call stack and show which assignments reach the caller.
- [ ] [Arrays, strings and storage](arrays-and-memory.md) — count runs of digits and diagnose lifetime errors.
- [ ] [Structures and files](records.md) — read a batch of records and distinguish a bad record from end of input.
- [ ] [Writing a C program from a problem statement](written-programs.md) — find the second largest distinct value without sorting.
- [ ] [Trace a batch through pointers](batch-trace.md) — repair an overwrite and trace recursive returns.

## Quick revision

| When the question asks for… | Put this on your answer sheet |
|---|---|
| Output | Variable types, initial values, one row per iteration and exact output |
| Pointer effects | One box per object and an arrow for each pointer |
| A recursive solution | Base case, smaller subproblem, combination step and maximum depth |
| A program | Assumptions, function, sample run and one boundary case |

A local variable can have static storage duration. An array parameter loses the array length. A C string needs a terminating zero. These three facts resolve many tracing mistakes.

## Further reading

Kernighan and Ritchie, *The C Programming Language*, second edition, chapters 2–7, for expressions, control flow, functions, pointers, records and I/O. The examples here use later C syntax where convenient.
