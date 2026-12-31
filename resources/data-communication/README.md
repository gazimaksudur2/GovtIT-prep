# Data communication

[Core resources](../README.md)

Start with the physical signal, then follow a block of bits onto a link. By the end you should be able to calculate how fast the link can carry data, when the last bit arrives and how the receiver detects a damaged frame.

## Study sequence

- [ ] [Signals, media and capacity](signals.md) — distinguish bit rate from symbol rate and apply Nyquist and Shannon.
- [ ] [Delay, throughput and switching](delay.md) — draw a transmission timeline for one or more links.
- [ ] [Calculate router waiting times and useful data rates](packet-practice.md).
- [ ] [Framing, error control and flow control](error-control.md) — calculate a CRC, locate a flipped bit and size a sender window.

## Quick revision

| Given | Use | Check |
|---|---|---|
| M possible symbols | Bits per symbol = log₂ M for equally sized binary labels | M is a power of two in these exercises |
| Ideal noiseless low-pass channel | Maximum bit rate = 2B log₂ M | Bandwidth B in Hz |
| Noisy channel | Capacity = B log₂(1 + S/N) | Convert decibels to a power ratio |
| Packet of L bits on an R bit/s link | Transmission time = L/R | Convert bytes to bits first |
| Path length d and speed v | Propagation time = d/v | Use consistent distance units |
| Generator of degree r | Append r zeros before division | Keep leading zeros in the r-bit remainder |

Next, see how [network layers](../computer-networks/layers.md) carry frames between machines.

## Further reading

Behrouz A. Forouzan, *Data Communications and Networking*, fifth edition, on signals, transmission, multiplexing, switching and error control. Kurose and Ross, *Computer Networking: A Top-Down Approach*, eighth edition, chapter 1 on packet delay and throughput.
