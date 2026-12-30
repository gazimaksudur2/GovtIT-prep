# TCP, UDP and reliable delivery

[Computer networks and the Internet](README.md) · [Core resources](../README.md)

## Essential — compare the services

IP routes packets to hosts. Transport protocols use ports to deliver data to application endpoints. One established TCP connection is distinguished by its source IP, source port, destination IP and destination port. Include the protocol when describing a flow across different transports.

| Question | TCP | UDP |
|---|---|---|
| What does the application receive? | Ordered byte stream | Individual datagrams |
| Setup | Connection handshake | No transport handshake |
| Delivery | Detects loss and retransmits, or reports connection failure | No built-in guarantee of arrival, order or uniqueness |
| Regulation | Receiver flow control and network congestion control | Application or higher protocol supplies any needed controls |
| Minimum header | 20 bytes | 8 bytes |
| Example | HTTP/1.1 over TCP | A conventional short DNS lookup |

TCP can deliver two writes through one read or several reads. An application must define its message boundaries. UDP preserves datagram boundaries. An application using UDP may still implement reliable transfers. QUIC does so for streams used by HTTP/3.

## Worked trace — three-way handshake

Assume no data in handshake segments. Each side chooses its own starting sequence number. SYN consumes one sequence number. An acknowledgment without data, SYN or FIN consumes none.

```text
Client                                 Server
  | ---- SYN, seq=1000 -----------------> |
  | <--- SYN+ACK, seq=5000, ack=1001 ---- |
  | ---- ACK, seq=1001, ack=5001 -------> |
```

The first two messages announce starting sequence numbers. The final message confirms that the client received the server's starting number. Both sides can now interpret byte positions in each direction. A normal close can use a FIN and an ACK for each direction. FIN consumes one sequence number. ACK and FIN can be combined.

## Important — trace a gap

The client sends the following segments, and the middle one is delayed. Assume cumulative acknowledgments, buffering of out-of-order bytes and no loss of ACKs.

| Event at server | Bytes now received in that segment | Next byte expected |
|---|---|---:|
| First segment arrives | 1001–1500 | 1501 |
| Third segment arrives early | 1801–2000 | 1501 |
| Missing second segment arrives | 1501–1800 | 2001 |

TCP acknowledges the next contiguous byte expected. The second event cannot advance the cumulative ACK past the missing bytes. Once the gap closes, 1,000 bytes starting at 1001 have arrived. A timeout or suitable loss evidence can cause retransmission. A repeated ACK alone does not prove a segment has been lost.

## Important — two windows serve different purposes

The advertised receive window (rwnd) reflects how much more data the receiver can accommodate. The congestion window (cwnd) limits outstanding data based on the sender's estimate of network conditions. For a simple exercise, the flight limit is the smaller window. Subtract unacknowledged bytes to find room for new data.

If rwnd = 24 KiB, cwnd = 16 KiB and 10 KiB is outstanding, at most 6 KiB more fits before further acknowledgments, ignoring other limits. Raising rwnd alone cannot increase that allowance. For the amount needed to fill a link, see [bandwidth-delay product](../data-communication/delay.md).

In the classical TCP model, slow start grows the congestion window rapidly while acknowledgments arrive. Congestion avoidance increases it more gradually. Loss can trigger a reduction. The exact rule depends on the congestion-control algorithm.

## Original written practice

**Question 1.** An established connection sends 350 bytes starting at sequence 8,000, then FIN immediately after those bytes. What acknowledgment covers the data and FIN?

**Model answer.** Data occupies 8,000–8,349. FIN occupies 8,350. The next expected sequence number is 8,351.

**Question 2.** Two browsers on a single host open separate TCP connections from the same IP to the same server IP and port. How can replies be separated?

**Model answer.** The connections use different client ports. The returned TCP segments carry the server endpoint as the source and the corresponding client endpoint as the destination. The operating system selects the matching socket using the connection tuple.

## Further reading

RFC 9293 for TCP sequence and acknowledgment semantics, RFC 768 for UDP and RFC 5681 for classical TCP congestion control.
