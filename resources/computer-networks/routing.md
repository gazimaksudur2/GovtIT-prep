# Routing, address translation and IPv6

[Computer networks and the Internet](README.md) · [Core resources](../README.md)

## Essential — decide whether the destination is local

A host with a directly attached subnet and a default gateway first checks whether the destination falls in the subnet. More generally, a forwarding table chooses the best matching route. For ordinary Ethernet and IPv4, ARP maps the **next hop's IPv4 address** to its local MAC address.

Consider host H = 192.168.10.141/26 with gateway 192.168.10.129. The [subnet calculation](subnetting.md) gives network .128 through broadcast .191.

| Destination | Decision | MAC address sought if the cache is empty |
|---|---|---|
| 192.168.10.150 | On this subnet | The destination host's MAC |
| 192.168.10.200 | Outside this subnet | The gateway's MAC |
| 203.0.113.8 | Remote network | The gateway's MAC |

A local ARP request is broadcast. The owner normally replies directly. For the third packet, H places the gateway's MAC in the Ethernet destination field and 203.0.113.8 in the IP destination field. The gateway removes the local frame, chooses the next hop and builds another frame.

## Worked problem — longest prefix match

A router has these installed routes. Assume all next hops are reachable.

| Destination prefix | Exit |
|---|---|
| 0.0.0.0/0 | A |
| 10.0.0.0/8 | B |
| 10.4.0.0/16 | C |
| 10.4.8.0/21 | D |
| 10.4.12.0/24 | E |

For 10.4.12.9 all five match. Use E because /24 matches the most leading bits. For 10.4.14.2 use D because the /21 spans third octets 8 through 15. For 10.4.16.1 use C. The default A covers a destination with no more specific match.

**Routing** computes or learns routes. **Forwarding** applies the installed table to a packet. Static routes are configured directly. Dynamic protocols exchange reachability information.

- RIP uses distance vectors and hop count. Routers learn estimates from neighbours.
- OSPF distributes link-state information within an area and computes paths using [Dijkstra's algorithm](../algorithms/graphs.md).
- BGP exchanges reachability between autonomous systems using path attributes and policy. The fewest router hops need not win.

A router discards a packet when its forwarding TTL expires and ordinarily returns ICMP Time Exceeded. TTL limits circulation during routing loops.

## Important — translation and address scope

In a fictional example, a gateway maps internal TCP endpoint 10.8.0.5 port 51000 to external 198.51.100.9 port 40001 for a connection to 203.0.113.8 port 443. Another internal device can share that external address using a different mapped port. The mapping lets the gateway direct a reply back to the appropriate internal endpoint.

Basic network address translation changes addresses. Port address translation also uses transport ports to distinguish flows. ARP resolves a next-hop address locally and performs no such translation. The public-facing examples here use documentation ranges from RFC 5737.

## Important — IPv6 notation

IPv6 uses 128 bits in eight 16-bit hexadecimal groups. Remove leading zeros within each group. Compress one run of consecutive zero groups with `::`. For canonical text choose the longest run, breaking ties in favour of the first. A second `::` would make expansion ambiguous.

```text
2001:0db8:0000:0000:0000:00ab:0000:0001
2001:db8::ab:0:1
```

A /64 leaves 64 bits for interface identifiers in a conventional IPv6 LAN. IPv6 uses multicast instead of broadcast. ICMPv6 Neighbor Discovery handles functions such as resolving link-layer addresses and discovering routers. IPv6 uses Hop Limit in place of IPv4 TTL. Routers do not fragment IPv6 packets in transit. See RFC 8200, RFC 4861 and RFC 5952.

## Original written practice

**Question 1.** Summarize the four routes 10.4.8.0/24 through 10.4.11.0/24 with one exact prefix. Assume they share an exit.

**Model answer.** Four consecutive /24s require two fewer prefix bits. The first third octet, 8, is a multiple of four. Therefore 10.4.8.0/22 covers exactly 8–11. Four blocks starting at 9 would cross an alignment boundary.

**Question 2.** Expand `2001:db8:5::20` and state how many /64 networks fit in a /48.

**Model answer.** The expanded address is `2001:0db8:0005:0000:0000:0000:0000:0020`. Extending the prefix by 16 bits yields 2¹⁶ = 65,536 subnets.
