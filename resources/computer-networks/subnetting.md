# IPv4 subnetting, CIDR and VLSM

[Computer networks and the Internet](README.md) · [Core resources](../README.md)

## Essential — read a prefix

An IPv4 address has 32 bits in four octets. A CIDR prefix /p reserves the first p bits for the network. The remaining h = 32 − p bits give 2ʰ addresses per block. The subnet mask has p leading ones and then zeros.

For a conventional broadcast subnet, reserve the all-zero host part for the network address and the all-one host part for the directed broadcast. The ordinary usable count is 2ʰ − 2. A /31 on a point-to-point link can use both addresses under RFC 3021. A /32 identifies a single address. Do not subtract two for those cases.

| Prefix | Mask | Addresses | Conventional usable hosts |
|---|---|---:|---:|
| /23 | 255.255.254.0 | 512 | 510 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

Historical class A, B and C default masks were /8, /16 and /24. Use the supplied prefix for a classless question. Private IPv4 ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16 (RFC 1918). The second range ends at 172.31.255.255.

## Worked problem — host to subnet

Find the subnet of 192.168.10.141/26. First calculate the network by bitwise AND. The first 24 bits stay unchanged.

```text
Host octet       10001101   141
Mask octet       11000000   192
AND              10000000   128
Set host bits    10111111   191
```

The network is 192.168.10.128/26. Broadcast is 192.168.10.191. Hosts range from .129 through .190 inclusive, giving 62 usable addresses. The next block starts at .192.

**Shortcut.** In the partially masked octet, subtract the mask value from 256. Here 256 − 192 = 64. Block starts are 0, 64, 128 and 192. Choose the largest start no greater than 141. For a mask that splits the third octet, set all subsequent octets to zero for network and 255 for broadcast.

## Worked problem — fixed-length subnets

Split 10.20.0.0/22 into at least six equal subnets. Borrow the smallest b with 2ᵇ ≥ 6. Three borrowed bits give eight /25 networks. Each has 128 addresses and 126 ordinary usable hosts. The parent spans 10.20.0.0 through 10.20.3.255. Each of those four /24 blocks contains two /25s starting at .0 and .128. The sixth subnet counting from one is 10.20.2.128/25.

## Important — variable-length subnet masks

Assign 10.8.0.0/24 to four groups needing 100, 50, 25 and 10 usable addresses **including gateways**. Sort largest first. For each group find the smallest power of two that fits demand plus two reserved addresses. Place the block on an aligned boundary.

| Demand | Subnet | Usable range in 10.8.0.x | Broadcast | Capacity |
|---:|---|---|---|---:|
| 100 | 10.8.0.0/25 | .1–.126 | .127 | 126 |
| 50 | 10.8.0.128/26 | .129–.190 | .191 | 62 |
| 25 | 10.8.0.192/27 | .193–.222 | .223 | 30 |
| 10 | 10.8.0.224/28 | .225–.238 | .239 | 14 |

The assigned blocks occupy 128 + 64 + 32 + 16 = 240 addresses. The unassigned block 10.8.0.240/28 contains 16 addresses. Unused host capacity within assigned blocks is separate from this free block. An address such as .144 cannot start a /26 because it is not a multiple of 64.

## Original written practice

**Question 1.** For 172.18.77.209/20, give mask, network, broadcast and usable range.

**Model answer.** The mask is 255.255.240.0. Third-octet blocks advance by 16. The interval containing 77 is 64–79. Network = 172.18.64.0, broadcast = 172.18.79.255. Usable addresses run from 172.18.64.1 through 172.18.79.254. There are 2¹² − 2 = 4,094.

**Question 2.** A LAN needs 30 workstations plus one gateway. Is a /27 sufficient?

**Model answer.** A /27 supplies 30 ordinary usable addresses. Demand is 31. A /26 is the smallest suitable conventional subnet, with 62 usable addresses.
