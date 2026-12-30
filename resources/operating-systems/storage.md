# File systems and disk scheduling

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — files and allocation

A file is a named collection of data. A directory associates names with file identifiers. In a Unix-style system an inode stores metadata such as owner, permissions, size and data block references. The directory entry maps the filename to the inode. Two hard links can name the same inode. A symbolic link stores a path that can become invalid when its target is moved.

| Allocation | How to find data | Strength | Cost |
|---|---|---|---|
| Contiguous | Starting block plus logical block number | Fast sequential and direct access | Growing a file may require relocation |
| Linked | Follow the next-block reference | Easy growth using scattered blocks | Slow random access through a chain |
| Indexed | Look up the block pointer in an index | Efficient direct access | Extra index storage and possible reads |

A free-space bitmap uses one bit per block. For 1,048,576 blocks the bitmap needs 1,048,576/8 = 131,072 bytes = 128 KiB. A file system journal records planned updates for crash recovery. The exact data protected depends on the journaling policy.

## Worked numerical — direct and indirect pointers

Assume an inode contains 12 direct pointers and one single-indirect pointer. A block holds 4 KiB and each pointer occupies 4 bytes.

1. Direct entries address 12 data blocks.
2. The indirect block contains 4,096/4 = 1,024 more pointers.
3. Maximum data = (12 + 1,024) × 4 KiB = 4,144 KiB. The indirect block itself holds metadata and adds no file payload.

For logical block 12 with zero-based numbering, the first 12 direct entries cover 0–11. Read the indirect block and then the data block, giving two storage reads if the inode alone is cached. If the indirect block is cached too, only the data read remains.

## Important — disk scheduling

On a rotating disk, access time includes seek time, rotational latency and transfer time. Scheduling questions often approximate seek work by cylinder movement. This is a teaching model for mechanical drives. SSDs have no moving head.

A disk spans cylinders 0–199. The head starts at 53. All requests are already waiting in this order.

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Start upward for all sweep algorithms. Stop when the last request is served. Count the return jump in circular variants. Endpoints in parentheses are travel positions without requests.

| Policy | Route after 53 | Movement in cylinders |
|---|---|---:|
| FCFS | 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67 | 640 |
| SSTF | 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183 | 236 |
| SCAN | 65 → 67 → 98 → 122 → 124 → 183 → (199) → 37 → 14 | 331 |
| LOOK | 65 → 67 → 98 → 122 → 124 → 183 → 37 → 14 | 299 |
| C-SCAN | 65 → 67 → 98 → 122 → 124 → 183 → (199) → (0) → 14 → 37 | 382 |
| C-LOOK | 65 → 67 → 98 → 122 → 124 → 183 → 14 → 37 | 322 |

**How to reproduce the totals.** Add absolute differences between consecutive positions, including the initial head. For FCFS this gives 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = 640. Shortest seek time first (SSTF) chooses the closest pending request at every step. At 67 choose 37 at distance 30 before 98 at distance 31. Continual nearby arrivals can starve distant requests.

SCAN goes to the physical end before reversing. Movement is (199 − 53) + (199 − 14) = 331. LOOK reverses at the last requested cylinder, giving (183 − 53) + (183 − 14) = 299. Circular variants serve in one direction. C-SCAN travels 146 + 199 + 37 = 382, while C-LOOK travels 130 + 169 + 23 = 322. If a question excludes the jump, state that convention and omit the corresponding term.

## Original written practice

**Question 1.** Repeat LOOK with the same requests but an initial downward direction. Find total movement.

**Model answer.** Visit 37 and 14 before reversing through 65, 67, 98, 122, 124 and 183. Total = (53 − 14) + (183 − 14) = 208 cylinders. The initial direction matters.

**Question 2.** A 7,200 rpm disk has a mean seek time of 5 ms and transfer time of 1 ms. Assume a uniformly random starting angle. Estimate mean access time, ignoring queueing and controller overhead.

**Model answer.** The disk rotates 120 times per second. One revolution takes 1,000/120 ≈ 8.33 ms. Mean rotational latency is half a revolution, about 4.17 ms. Mean access time is 5 + 4.17 + 1 = 10.17 ms.
