# Packet timing across links with unequal rates

[Data communication](README.md) · [Delay and throughput](delay.md) · [Signals and units](signals.md)

## Essential — original written practice 1

A branch sends 3840 useful bytes in four packets. Each carries 960 useful bytes and 40 header bytes. Two store-and-forward routers connect three links. The source transmits continuously from time zero. Assume decimal rates, sufficient buffers and no processing time, losses, acknowledgments or other traffic.

```text
Source ── 8 Mb/s ── R1 ── 4 Mb/s ── R2 ── 8 Mb/s ── Destination
          2 ms            1 ms            3 ms
```

The times below the links are propagation delays. Find the complete arrival time of each packet, the queueing delay at R1 and the average useful data rate over this transfer.

### Worked method

Each packet occupies (960 + 40) × 8 = 8000 bits. Dividing by the respective rates gives transmission times of 1, 2 and 1 ms. The first packet takes 1 + 2 + 2 + 1 + 1 + 3 = 10 ms.

For later packets, an output can start when both the packet and the link are ready. Use the later of the complete input arrival and the previous output transmission finish. A propagating packet no longer occupies the transmitter.

| Packet | Source sends | Full at R1 | R1 sends | R1 wait | Full at R2 | R2 sends | Full at destination |
|---|---|---:|---|---:|---:|---|---:|
| 1 | 0–1 | 3 | 3–5 | 0 | 6 | 6–7 | 10 |
| 2 | 1–2 | 4 | 5–7 | 1 | 8 | 8–9 | 12 |
| 3 | 2–3 | 5 | 7–9 | 2 | 10 | 10–11 | 14 |
| 4 | 3–4 | 6 | 9–11 | 3 | 12 | 12–13 | 16 |

All table times are milliseconds. Packet 4 reaches R1 at 6 but packet 3 finishes using its output at 9. Thus packet 4 waits 9 − 6 = 3 ms. At R2 each packet finishes transmitting before the next one arrives.

### Model answer

Complete arrivals are 10, 12, 14 and 16 ms. Mean wait at R1 is (0 + 1 + 2 + 3)/4 = 1.5 ms. Useful rate is 3840 × 8 / 0.016 = 1,920,000 bit/s = 1.92 Mb/s. Counting headers instead gives 2 Mb/s for the transmitted packet bits over the same interval.

## Important — original written practice 2

Change the rates to 4, 8 and 8 Mb/s in order. Retain the same propagation delays. Does removing the queue at R1 reduce completion time?

**Model answer.** The source now spends 2 ms per packet. Complete arrivals at R1 are 4, 6, 8 and 10 ms. Its output needs only 1 ms per packet, so none waits. Packet 4 reaches R2 at 10 + 1 + 1 = 12 ms and the destination at 12 + 1 + 3 = 16 ms. The same bottleneck spacing now comes from the sender.

## Original written practice 3 — trade headers for delay

Return to the original rates. Use two packets with 1920 useful bytes and 40 header bytes each. Assume every link accepts this size. Compare completion time and header cost.

**Model answer.** Each packet has 1960 × 8 = 15,680 bits. Transmission times are 1.96, 3.92 and 1.96 ms. The first arrival is 1.96 + 3.92 + 1.96 + 6 = 13.84 ms. The second follows 3.92 ms later at 17.76 ms. Headers fall from 160 to 80 bytes at the source. The larger packets still take 1.76 ms longer to deliver this batch because the first packet takes longer to cross all three links.

## Original written practice 4 — check a claimed rate

An answer sheet reports 3.84 Mb/s of useful data for the four-packet transfer. Explain the calculation and when it applies.

**Model answer.** A continuing full stream at the bottleneck can carry 4 × 960/1000 = 3.84 Mb/s of payload. That calculation ignores the time until the first packet arrives. For this short batch use the whole 16 ms from the start of transmission.

**Revision.** Include headers for transmission, exclude them for useful bits and convert milliseconds to seconds before dividing. Check that successive full arrivals on the last link respect the bottleneck spacing for this equal-packet stream.

Further reading — Kurose and Ross, *Computer Networking: A Top-Down Approach*, eighth edition, chapter 1.
