# Does an extra page frame always help?

[Operating systems](README.md) · [Page replacement rules](replacement.md) · [Address translation](memory.md)

## Essential — original written practice 1

A process references pages in this order.

```text
1 2 3 4 1 2 5 1 2 3 4 5
```

Start each trial with empty frames. Run FIFO and LRU with three frames and again with four. Fill the lowest free slot first. Count faults and evictions separately. Use the same reference string in all four runs.

### Worked trace

Digits are page numbers in **fixed physical slot order**. A dash is empty. F means fault and H means hit. Keep the replacement order separately. Reading the leftmost digit as the oldest page will fail after the first replacement.

| Step | Page | FIFO 3 | FIFO 4 | LRU 3 | LRU 4 |
|---:|---:|---|---|---|---|
| 1 | 1 | 1-- F | 1--- F | 1-- F | 1--- F |
| 2 | 2 | 12- F | 12-- F | 12- F | 12-- F |
| 3 | 3 | 123 F | 123- F | 123 F | 123- F |
| 4 | 4 | 423 F | 1234 F | 423 F | 1234 F |
| 5 | 1 | 413 F | 1234 H | 413 F | 1234 H |
| 6 | 2 | 412 F | 1234 H | 412 F | 1234 H |
| 7 | 5 | 512 F | 5234 F | 512 F | 1254 F |
| 8 | 1 | 512 H | 5134 F | 512 H | 1254 H |
| 9 | 2 | 512 H | 5124 F | 512 H | 1254 H |
| 10 | 3 | 532 F | 5123 F | 312 F | 1253 F |
| 11 | 4 | 534 F | 4123 F | 342 F | 1243 F |
| 12 | 5 | 534 H | 4523 F | 345 F | 5243 F |

Before step 7 both four-frame trials show 1234. FIFO still considers page 1 the earliest loaded. LRU has just seen 1 and 2, so its oldest-to-newest order is 3,4,1,2. These different victims explain why only LRU hits at steps 8 and 9 with four frames.

### Model answer

| Trial | Faults | Hits | Evictions |
|---|---:|---:|---:|
| FIFO 3 | 9 | 3 | 9 − 3 = 6 |
| FIFO 4 | 10 | 2 | 10 − 4 = 6 |
| LRU 3 | 10 | 2 | 10 − 3 = 7 |
| LRU 4 | 8 | 4 | 8 − 4 = 4 |

FIFO incurs one more fault with an extra frame on this input. The additional frame changes the sequence of loads and hence later victims. LRU improves here, although FIFO beats LRU in the three-frame trial. A free-frame load counts as a fault without an eviction.

## Important — original written practice 2

At step 10 of the four-frame LRU trial, a read uses virtual byte address 12,305. Page size is 4 KiB. Frame numbers are 0 through 3 from left to right. Find the virtual page, offset and physical address after the fault is handled.

**Model answer.** One page holds 4096 bytes. Divide 12,305 = 3 × 4096 + 17. Page 3 is missing at step 9. It replaces page 4 in frame 3 at step 10. The physical address is 3 × 4096 + 17 = 12,305. The identical numbers are coincidental. At step 11 page 4 occupies frame 2, so its offset 17 maps to 2 × 4096 + 17 = 8209.

## Original written practice 3 — distinguish two causes of delay

Suppose the translation cache is empty immediately before step 8 of LRU with four frames. Does the access to page 1 require a page load?

**Model answer.** No. The translation lookup misses, but the page table identifies resident frame 0. Reload the translation and access that frame. Counting another page fault would incorrectly raise the total to nine.

**Revision.** Faults + hits must equal references. Subtract only the frames actually filled from faults to count evictions in these initially empty trials.

Further reading — [Operating Systems: Three Easy Pieces, replacement policies](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf).
