# Virtual memory and page replacement

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — handle a page fault

Demand paging brings a page into memory when it is referenced. Temporal locality means recently used data may be used again soon. Spatial locality means nearby addresses may be used together. These properties often keep a program's active set smaller than its entire virtual space.

For a valid reference to a page currently outside RAM, the kernel typically does the following.

1. Check that the address and access are allowed.
2. Obtain a free frame or choose a victim. Save a modified victim to its backing store if required and invalidate its old mapping.
3. Load or initialize the requested page, then update the page table and any affected cached translations.
4. Resume the faulting instruction. During a slow read another ready task may run.

A page fault takes much longer when it requires storage I/O. **Thrashing** occurs when tasks spend most of their time moving pages instead of executing. If the active working sets exceed available frames, reducing the number of active tasks or allocating more frames can help.

## Worked trace — compare three policies

Use three initially empty frames. References in order are `7 0 1 2 0 3 0 4 2 3 0 3 2`. Each table entry shows physical frame slots in fixed order. A dash is empty, H is a hit and F is a fault, including first loads.

- **FIFO** evicts the earliest loaded resident page. A hit does not change arrival order.
- **LRU** evicts the resident page whose most recent use lies farthest in the past. Refresh recency even on a hit.
- **Optimal** evicts the page used farthest in the future. Treat no future use as infinity. On a tie here choose the lowest frame index. This is an offline benchmark.

| Step | Page | FIFO | LRU | Optimal |
|---:|---:|---|---|---|
| 1 | 7 | 7-- F | 7-- F | 7-- F |
| 2 | 0 | 70- F | 70- F | 70- F |
| 3 | 1 | 701 F | 701 F | 701 F |
| 4 | 2 | 201 F | 201 F | 201 F |
| 5 | 0 | 201 H | 201 H | 201 H |
| 6 | 3 | 231 F | 203 F | 203 F |
| 7 | 0 | 230 F | 203 H | 203 H |
| 8 | 4 | 430 F | 403 F | 243 F |
| 9 | 2 | 420 F | 402 F | 243 H |
| 10 | 3 | 423 F | 432 F | 243 H |
| 11 | 0 | 023 F | 032 F | 203 F |
| 12 | 3 | 023 H | 032 H | 203 H |
| 13 | 2 | 023 H | 032 H | 203 H |
| **Faults** | | **10** | **9** | **7** |

At step 6, FIFO removes 0, the oldest arrival. LRU remembers the hit at step 5 and removes 1. Optimal removes 1 because it never appears again. At step 8, optimal keeps 2 and 3 because both will be used before 0.

The LRU hit count is 13 − 9 = 4 and the hit ratio is 4/13 ≈ 30.77%. A fault that fills an empty frame does not evict a page. LRU causes nine faults but only six replacements.

**Belady's anomaly** means that adding frames can increase FIFO faults for certain strings. LRU and optimal replacement have the stack property under consistent tie handling, so increasing capacity cannot raise their fault count.

## Original written practice

**Question 1.** With three empty frames and references `1 2 3 1 4 1`, compare FIFO and LRU faults.

**Model answer.** Both start with three faults and a hit. FIFO evicts 1 for 4 and faults again on 1, totaling five. LRU evicts 2 for 4 because 1 was refreshed. The last 1 hits, totaling four faults.

**Question 2.** A normal access takes 100 ns. One reference in 100,000 faults. A faulting access takes 8 ms in total, including restart. Estimate average access time.

**Model answer.** First convert 8 ms to 8,000,000 ns. The weighted time is 0.99999 × 100 + 0.00001 × 8,000,000 = 179.999 ns, about 180 ns. Counting another normal access on the fault branch would double-count the included restart.
