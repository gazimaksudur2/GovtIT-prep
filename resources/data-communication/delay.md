# Delay, throughput and switching

[Data communication](README.md) · [Core resources](../README.md)

## Essential — separate putting bits on the wire from moving them

Assume decimal link rates, so 1 Mb/s = 1,000,000 bit/s. A byte contains eight bits. State whether the size includes headers. In these examples all transmitted bits are counted unless specified.

| Component | Cause | Calculation |
|---|---|---|
| Processing | Examine headers and decide where to forward | Given or measured |
| Queueing | Wait behind earlier packets | Depends on traffic |
| Transmission | Place all L bits on an output link at rate R | L/R seconds |
| Propagation | A signal travels distance d at speed v | d/v seconds |

A 1,500-byte packet travels 600 km on a 12 Mb/s link. Signal speed is 2 × 10⁸ m/s. Processing takes 0.2 ms and queueing takes 0.8 ms.

- Transmission = (1,500 × 8) / 12,000,000 = 0.001 s = 1 ms.
- Propagation = 600,000 / 200,000,000 = 0.003 s = 3 ms.
- Total from entry into processing to arrival of the last bit = 0.2 + 0.8 + 1 + 3 = 5 ms.

After the first bit enters the link it reaches the far end in 3 ms. The last bit follows 1 ms later. Doubling the bit rate saves 0.5 ms of transmission time. The distance and propagation speed remain unchanged.

## Essential — choose a switching model

Circuit switching reserves capacity along a path, usually after a setup phase. It can provide predictable service but idle reservations waste capacity. Packet switching divides messages into packets that share links. It handles bursts efficiently, with variable queueing and possible loss during congestion. A datagram network forwards individual packets. A virtual circuit maintains path state for a flow.

In **store-and-forward** operation a router receives the entire packet before starting to transmit it. In the older message-switching model the entire message is the unit stored at an intermediate node. Splitting a long message into packets allows different links to work simultaneously.

## Worked timeline — two links, three packets

A sender sends three 1,000-byte packets through one router. Each link is 4 Mb/s with 1 ms propagation. Ignore processing, competing traffic and acknowledgments. Each transmission occupies a link for 8,000/4,000,000 = 2 ms.

| Packet | Sender transmits | Router has full packet | Router transmits | Destination has full packet |
|---|---|---:|---|---:|
| 1 | 0–2 ms | 3 ms | 3–5 ms | 6 ms |
| 2 | 2–4 ms | 5 ms | 5–7 ms | 8 ms |
| 3 | 4–6 ms | 7 ms | 7–9 ms | 10 ms |

The first packet crosses both links in 6 ms. Each subsequent packet adds 2 ms because the transmissions overlap. Sending the same 3,000 bytes as a single store-and-forward packet would take 2 × (6 + 1) = 14 ms under these assumptions.

For N equal packets and H equal-rate links with propagation p per link, completion time is (H + N − 1)L/R + Hp. For unequal rates, draw the timeline. Each outgoing transmission must wait for both the complete packet and an available output link.

## Important — throughput and utilization

Throughput is the achieved transfer rate. Goodput counts useful application data. With link rates 100, 20 and 50 Mb/s, the ideal steady stream cannot exceed the 20 Mb/s bottleneck. If each 1,000 transmitted bytes carries only 960 useful bytes, goodput at that rate is 19.2 Mb/s, ignoring retransmissions.

The bandwidth-delay product equals rate × delay. Use one-way propagation to estimate bits physically in flight in one direction. Use round-trip time (RTT) to estimate how much unacknowledged data a sender might need to keep outstanding. State which delay you use.

## Original written practice

**Question 1.** A 10 Mb/s path has 40 ms RTT. Estimate how many bytes a sender needs outstanding to sustain the rate, ignoring headers and losses.

**Model answer.** 10,000,000 × 0.040 = 400,000 bits = 50,000 bytes. A much smaller sender window could leave the link idle while the sender waits for acknowledgments.

**Question 2.** A router receives 1,000-byte packets at an average rate of 900 packets/s. Its only output link is 8 Mb/s. Compute traffic intensity and explain what changes at 1,100 packets/s.

**Model answer.** Offered load is 8,000 × 900 = 7.2 Mb/s. Intensity is 7.2/8 = 0.9. At 1,100 packets/s it becomes 1.1. Sustained arrivals exceed service capacity, so a finite queue eventually drops packets if the offered load continues.
