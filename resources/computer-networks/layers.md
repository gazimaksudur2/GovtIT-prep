# Network layers, devices and LANs

[Computer networks and the Internet](README.md) · [Core resources](../README.md)

## Essential — compare the models

The OSI reference model separates seven functions. The four-layer TCP/IP model groups several together. Some textbooks split the link layer into physical and data link layers to teach a five-layer model.

| OSI layer | Job | Example | TCP/IP grouping |
|---|---|---|---|
| 7 Application | Application services and message rules | HTTP, DNS | Application |
| 6 Presentation | Representation, serialization and compression | Character encoding | Application |
| 5 Session | Manage dialogue and checkpoints | Resume a dialogue | Application |
| 4 Transport | Deliver between application endpoints | TCP segment, UDP datagram | Transport |
| 3 Network | Address and forward across networks | IP packet | Internet |
| 2 Data link | Deliver frames on one link | Ethernet, Wi-Fi | Link |
| 1 Physical | Transmit signals representing bits | Optical or electrical signalling | Link |

Treat these as functional mappings. Real protocols can perform functions associated with several OSI layers.

## Worked trace — encapsulation

Suppose an application hands 500 bytes to TCP. Assume one TCP segment and IPv4 packet with no options. On this Ethernet link use a 14-byte header and four-byte frame check sequence (FCS). Exclude VLAN tags, preamble and interframe gap.

```text
Application data                                      500 bytes
TCP header 20 + application data                      520 bytes
IPv4 header 20 + TCP segment                          540 bytes
Ethernet header 14 + IP packet + FCS 4                558 bytes
```

At a router the incoming link frame ends. The router checks the destination IP, decrements the IPv4 time to live (TTL), updates the header checksum and creates a new frame for the next link. On an ordinary routed path without translation, the original source and destination IP addresses remain the same. The receiving host removes the headers and delivers data to the application.

An Ethernet IP MTU of 1,500 bytes limits the IP packet, including its IP header. With the same minimum IPv4 and TCP headers the maximum TCP data is 1,460 bytes. TCP options can reduce that amount.

## Essential — devices and boundaries

| Device | Decision | What happens to a broadcast? |
|---|---|---|
| Repeater or hub | Regenerate signals, no address lookup | Repeated on other attached segments |
| Bridge or Layer 2 switch | Learn source MAC and forward by destination MAC | Flood within the VLAN except the incoming port |
| Router | Look up the destination IP prefix | Ordinary local link broadcasts stop at the router |
| Wireless access point in bridge mode | Connect wireless stations to a LAN | Participates in the configured broadcast domain |

A hub creates a shared collision domain. A switch separates ports. Full-duplex switched Ethernet avoids collisions. Older shared half-duplex Ethernet uses CSMA/CD to detect collisions. Wi-Fi uses CSMA/CA with contention and backoff to reduce collision probability. A wireless sender cannot reliably detect every collision while transmitting.

A **VLAN** creates a logical broadcast domain. An access port normally connects a host to one VLAN. A trunk can carry multiple VLANs using tags. Traffic between VLANs needs routing. Redundant switch paths can create loops, so spanning tree can block selected paths while retaining redundancy.

## Important — scope and topology

A LAN covers a local site, a MAN covers a metropolitan area and a WAN connects distant networks. A star has a central connection point. A ring connects neighbours in a cycle. A bus uses a shared backbone. A full mesh provides one direct link per unordered pair of nodes. For n nodes, count n(n−1) link ends and divide by two.

## Original written practice

**Question 1.** A switch starts with an empty forwarding table. A on port 1 sends to B on port 2. B replies. C is on port 3. All are in one VLAN. Which ports see each frame?

**Model answer.** Learn A on port 1. B is unknown, so flood the first frame to ports 2 and 3. On the reply learn B on port 2. A is known, so forward the reply only to port 1. The switch learns from sources and looks up destinations.

**Question 2.** Six sites form a full mesh. How many links are needed? How many additional links does a seventh site need?

**Model answer.** Six sites need 6 × 5 / 2 = 15 links. A seventh connects to all six existing sites, bringing the total to 21.
