# Memory allocation, paging and address translation

[Operating systems](README.md) · [Core resources](../README.md)

## Essential — contiguous allocation

In contiguous allocation each process occupies a continuous region. **External fragmentation** leaves enough total free memory in separate holes but no large enough single region. **Internal fragmentation** wastes space inside allocated units. Compaction can join separated holes when relocation is possible. It cannot remove slack inside fixed-size allocations.

Consider free holes in address order [100,500,200,300,600] KiB. Allocate requests of 212, 417, 112 and 426 KiB in order. Split a chosen hole and leave its remainder in place.

| Policy | 212 uses | 417 uses | 112 uses | 426 uses | Final holes in KiB |
|---|---|---|---|---|---|
| First fit | 500 | 600 | 288 | Fails | 100,176,200,300,183 |
| Best fit | 300 | 500 | 200 | 600 | 100,83,88,88,174 |
| Worst fit | 600 | 500 | 388 | Fails | 100,83,200,300,276 |

First fit takes the first sufficient hole. Best fit takes the smallest sufficient one. Worst fit takes the largest. Under first fit, 959 KiB remains before the last request but the largest hole is only 300 KiB. Best fit succeeds on this sequence. Other workloads can leave it with many tiny holes.

## Essential — paging versus segmentation

Paging splits virtual space into fixed-size pages and physical memory into equal-size frames. A page table maps each virtual page to a frame and stores status and permission information. A process can occupy scattered frames. Paging removes the requirement for one contiguous physical region but can waste space in a partially used final page.

Segmentation divides a program into variable-size logical regions, for example code and stack. A segment has a base and a limit. With a byte length of 800, offsets 0 through 799 are valid. For base 12,000 and offset 300 the address is 12,300. Offset 800 fails the bounds check. Pure contiguous segmentation can suffer external fragmentation.

## Worked numerical — translate an address

Assume byte-addressable memory, a 16-bit virtual address and 1 KiB pages. Here 1 KiB = 1,024 bytes = 2¹⁰ bytes.

1. The offset uses 10 bits. The page number uses 16 − 10 = 6 bits, so the address space has 64 virtual pages.
2. For virtual address 5,300, divide by 1,024. Quotient 5 identifies the page. Remainder 180 is the offset.
3. Suppose page 5 is present in frame 12. Physical address = 12 × 1,024 + 180 = 12,468.

```text
Virtual   [ page 5   | offset 180 ]
               ↓ page table
Physical  [ frame 12 | offset 180 ]
```

The offset stays unchanged. A valid page currently absent from RAM requires [page fault handling](replacement.md). A forbidden access requires a protection response.

## Important — translation lookaside buffer

A TLB caches recent address translations. Assume a serial 10 ns TLB lookup, 100 ns per memory access, a single-level page table in RAM and no page faults or data caches. The hit ratio is 95%.

| Event | Steps | Total |
|---|---|---:|
| Hit | TLB and data | 110 ns |
| Miss | TLB, page-table entry and data | 210 ns |

Effective access time = 0.95 × 110 + 0.05 × 210 = 115 ns. A TLB miss can find a present page in the page table, so it need not cause a page fault.

## Original written practice

**Question 1.** A 32-bit byte address space uses 4 KiB pages and four-byte page table entries. Calculate the length of a complete single-level page table.

**Model answer.** A page occupies 2¹² bytes. There are 2²⁰ virtual pages. The table needs 2²⁰ × 4 bytes = 4 MiB per complete address space. A multilevel table can omit lower-level tables for unused regions.

**Question 2.** A program needs 18,500 bytes and receives whole 4 KiB frames. How many frames are necessary and how many allocated bytes remain unused?

**Model answer.** Four frames provide only 16,384 bytes. Five provide 20,480 bytes. Internal fragmentation is 20,480 − 18,500 = 1,980 bytes.
