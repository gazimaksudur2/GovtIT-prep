# From a branch subnet plan to a TCP acknowledgment

[Computer networks](README.md) · [Subnetting](subnetting.md) · [Routing](routing.md) · [TCP](transport.md)

## Essential — original written practice 1

Allocate 10.24.6.0/23 to four fictional LANs. They need 200, 100, 50 and 28 workstations respectively. Add one gateway to each LAN. Use ordinary IPv4 network and broadcast reservations. Allocate largest first from the lowest available address and identify the unused block.

### Worked calculation

The /23 mask is 255.255.254.0. The third octet advances in steps of 256 − 254 = 2. Starting at 6 gives third octets 6 and 7. There are 2⁹ = 512 addresses.

For each LAN choose the smallest host bit count h for which 2ʰ − 2 covers the workstations plus gateway. For 100 workstations, six host bits give 62 usable addresses and seven give 126. Choose /25. Align the start on a 128-address boundary.

### Model answer

All abbreviated addresses below begin with 10.24. Use the first usable address as each gateway.

| LAN | Required usable | Network | First usable | Last usable | Broadcast | Usable capacity |
|---|---:|---|---|---|---|---:|
| A | 201 | 6.0/24 | 6.1 | 6.254 | 6.255 | 254 |
| B | 101 | 7.0/25 | 7.1 | 7.126 | 7.127 | 126 |
| C | 51 | 7.128/26 | 7.129 | 7.190 | 7.191 | 62 |
| D | 29 | 7.192/27 | 7.193 | 7.222 | 7.223 | 30 |

Allocated blocks consume 256 + 128 + 64 + 32 = 480 addresses. The remaining 32 form 10.24.7.224/27 through 10.24.7.255. Unused host slots inside assigned LANs are separate from this unallocated block.

## Original written practice 2 — change a boundary

D grows to 30 workstations plus its gateway. Can D keep its network address? Which addresses change role?

**Model answer.** D needs 31 usable addresses and /27 supplies only 30. Combine D with the unused adjacent /27. The lower block starts at 192, a multiple of 64, so 10.24.7.192/26 is aligned. The gateway stays at .193. The former broadcast .223 and former spare network address .224 become usable. The new broadcast is .255. No spare block remains.

## Important — original written practice 3

Use the **original** allocation. Host H is 10.24.7.150/26 on LAN C. Its Ethernet address cache is empty. For each destination select a route and identify whose MAC address H resolves. Treat the following as H's complete forwarding table for this exercise.

| Prefix | Action |
|---|---|
| 10.24.7.128/26 | Direct on LAN C |
| 10.24.6.0/23 | Via 10.24.7.129 |
| 10.24.7.192/27 | Via 10.24.7.130 |
| 0.0.0.0/0 | Via 10.24.7.129 |

### Model answer

Choose the longest matching prefix. Both routers are reachable on LAN C. Assume ordinary routing without address translation. See [RFC 4632, section 5.1](https://www.rfc-editor.org/rfc/rfc4632.html#section-5.1).

| Destination | Matching route selected | ARP target |
|---|---|---|
| 10.24.7.190 | Direct /26 | 10.24.7.190 |
| 10.24.7.200 | Specific /27 | 10.24.7.130 |
| 10.24.6.90 | Aggregate /23 | 10.24.7.129 |
| 192.0.2.40 | Default /0 | 10.24.7.129 |

For .200 the /23 also matches, but the /27 supplies more matching bits. H sends an Ethernet frame to the router at .130 while keeping 10.24.7.200 as the IP destination. Removing the /27 would change the first hop to .129.

## Original written practice 4 — fill a gap in a byte stream

A TCP receiver expects byte 1001. In arrival order the segments carry (first sequence number, payload bytes) of (1001,300), (1501,200), (1601,200), (1301,200) and (1501,200). Assume an established connection, ample receive space, consistent overlapping data, buffering and an immediate cumulative ACK after each arrival. No SYN or FIN is present. Find the ACKs and total unique bytes received.

### Model answer

The last byte is first + length − 1. The cumulative ACK gives the next missing byte in the contiguous stream. See [RFC 9293, sequence numbers](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.4).

| Received range | New bytes | Buffered beyond gap | ACK |
|---|---:|---|---:|
| 1001–1300 | 300 | None | 1301 |
| 1501–1700 | 200 | 1501–1700 | 1301 |
| 1601–1800 | 100 | 1501–1800 | 1301 |
| 1301–1500 | 200 | None | 1801 |
| 1501–1700 | 0 | None | 1801 |

The third segment overlaps 100 bytes already stored. The fourth closes the gap, advancing the ACK by 500 even though it carries only 200 bytes. The last segment is a duplicate. Unique payload is 300 + 200 + 100 + 200 = 800 bytes. Cross-check 1801 − 1001 = 800.

**Revision.** Distinguish the assigned LAN from the aggregate, the next hop from the IP destination and the highest received byte from the next missing byte.
