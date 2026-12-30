# Framing, error control and flow control

[Data communication](README.md) · [Core resources](../README.md)

## Essential — recognize boundaries and errors

A receiver needs to locate each frame and determine whether it was damaged. A length field gives the size. A flag-based protocol marks boundaries with a reserved pattern. Bit stuffing inserts a zero after five consecutive data ones in an HDLC-style frame. The receiver removes inserted zeros. For example, the data bits `01111110` become `011111010` inside the frame, keeping the flag distinct.

A single **even parity** bit makes the total number of ones even. Data `1011001` contains four ones, so append 0. An odd number of bit flips changes the parity. Two flipped bits can pass undetected.

A one's complement **checksum** adds fixed-size words and wraps any carry into the low end. In a four-bit illustration, 1011 + 0110 = 10001. Add the carry to 0001 to get 0010, then complement it to send 1101. The receiver obtains 1111 when adding the data and checksum with end-around carry.

## Worked problem — cyclic redundancy check

Use data 1101 and generator 1011. The generator has degree 3, so append three zeros. Divide using XOR without borrowing. At each step align the leading one of the generator with the leading one still present.

```text
  1101000
⊕ 1011000
  -------
  0110000
⊕ 0101100
  -------
  0011100
⊕ 0010110
  -------
  0001010
⊕ 0001011
  -------
  0000001
```

The three-bit remainder is `001`. Send `1101001`, the original four bits followed by the remainder. Dividing the received codeword by 1011 gives remainder 000 when unchanged. A nonzero remainder detects an error. Some corrupted patterns can also divide evenly, so zero means no error was detected.

## Important — locate one flipped bit

A Hamming code can correct a single-bit error. For m data bits choose the smallest r with 2ʳ ≥ m + r + 1. The extra outcome represents no error. Place parity bits at positions 1, 2, 4, 8 and so on. Here positions run **left to right** starting at 1. Use even parity.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Role | p1 | p2 | d1 | p4 | d2 | d3 | d4 |
| Encoding 1011 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |

- p1 checks positions 1,3,5,7. The data there contains two ones, so p1 = 0.
- p2 checks 2,3,6,7. Three ones require p2 = 1.
- p4 checks 4,5,6,7. Two ones require p4 = 0.

If position 6 flips, checks 2 and 4 fail. Their sum 6 identifies the bit to invert under the single-error assumption. The ordinary seven-bit code cannot reliably distinguish all double errors from single errors when correcting. An extra overall parity bit supports single-error correction and double-error detection.

## Important — retransmission versus flow control

Error control recovers from damaged or lost data. Flow control prevents a sender from overrunning a receiver. Acknowledgments and windows can serve both purposes.

| Protocol | Sender behaviour | If frame 2 is lost while 3 and 4 arrive |
|---|---|---|
| Stop-and-wait | One outstanding frame, retry after timeout | Frames 3 and 4 must wait for 2 |
| Go-Back-N | Multiple outstanding frames, cumulative acknowledgments | Standard receiver discards 3 and 4. Sender retransmits from 2 |
| Selective Repeat | Receiver buffers acceptable out-of-order frames | Retransmit 2 while keeping 3 and 4 |

With k sequence bits, the standard Go-Back-N sender window is at most 2ᵏ − 1. For Selective Repeat with equal sender and receiver windows, use at most 2ᵏ⁻¹ so old and new windows do not overlap after wraparound.

## Original written practice

**Question 1.** Transmission takes 2 ms and propagation takes 9 ms each way. Ignore ACK transmission, processing and loss. Find stop-and-wait utilization and a window size that can keep the sender busy.

**Model answer.** One cycle lasts 2 + 9 + 9 = 20 ms. Utilization is 2/20 = 10%. Sending 10 consecutive frames occupies 20 ms, so the first ACK arrives as the tenth transmission finishes. A window of 10 suffices under these assumptions.

**Question 2.** How many parity bits are needed for 11 data bits in a single-error-correcting Hamming code? For the seven-bit example above, what if only checks 1 and 4 fail?

**Model answer.** Three bits give 8 outcomes, fewer than 11 + 3 + 1. Four give 16, exactly 11 + 4 + 1. In the separate seven-bit example, failed checks 1 and 4 locate position 5.
