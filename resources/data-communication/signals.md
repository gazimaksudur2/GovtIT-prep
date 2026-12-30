# Signals, media and channel capacity

[Data communication](README.md) · [Core resources](../README.md)

## Essential — distinguish the quantities

A communication system has a sender, receiver, message, medium and rules for exchanging the message. A **protocol** specifies the format, meaning and timing of exchanges. A **signal** is the physical variation carrying the data.

| Quantity | Meaning | Unit |
|---|---|---|
| Amplitude | Magnitude of a signal relative to a reference | For example, volts |
| Frequency f | Cycles per second | Hz |
| Period T | Duration of one cycle, 1/f | Seconds |
| Phase | Position within a cycle relative to a reference | Degrees or radians |
| Frequency bandwidth B | Upper minus lower frequency of the band | Hz |
| Bit rate | Bits conveyed per second | bit/s |
| Symbol rate | Signalling symbols per second | Baud |

A 2 kHz signal has period 1/2,000 second = 0.5 ms. A band extending from 1 kHz to 4 kHz has bandwidth 3 kHz. A link advertised in Mb/s describes a data rate. A frequency band in MHz alone cannot determine that rate.

With eight possible symbols, each can label three bits because 2³ = 8. At 2,400 baud this gives 7,200 bit/s before coding overhead. A protocol that uses some transmitted bits for synchronization or error correction carries fewer application bits.

## Essential — transmission choices

- **Simplex** carries data in one direction, as in a broadcast to a receiver. **Half duplex** allows both directions in turns, as in a push-to-talk radio. **Full duplex** permits simultaneous exchange.
- **Serial** transmission sends bits successively along a lane. **Parallel** transmission uses multiple paths at once. Differences in arrival time across paths complicate long-distance parallel transmission.
- **Asynchronous** character transmission can mark each character with start and stop bits. **Synchronous** transmission groups data into timed blocks or frames.
- **Line coding** maps bits to a baseband waveform. Manchester encoding uses a mid-bit transition to help recover timing. **Modulation** varies a carrier. ASK changes amplitude, FSK changes frequency, PSK changes phase and QAM uses combinations of amplitude and phase.

Twisted pair is convenient for office cabling. Coaxial cable uses shielding around a central conductor. Optical fibre carries light and resists electromagnetic interference. Radio supports mobility but shares spectrum and can suffer interference. Attenuation weakens a signal, distortion changes its shape and noise adds unwanted energy.

## Important — share a medium

Frequency division multiplexing (FDM) assigns simultaneous frequency bands. Time division multiplexing (TDM) assigns recurring time slots. Statistical TDM allocates slots to active senders, which can improve utilization when inputs are bursty. Wavelength division multiplexing (WDM) carries optical channels on different wavelengths in a fibre.

**Worked calculation.** Four 64 kbit/s sources each contribute one byte per synchronous TDM frame. Each source needs 64,000/8 = 8,000 frames per second. One framing bit adds overhead to every frame. The link needs (4 × 8 + 1) × 8,000 = 264,000 bit/s. Useful input totals 256,000 bit/s.

## Worked problem — two channel limits

Consider a 3,000 Hz low-pass channel using four signal levels. Signal-to-noise ratio is 30 dB.

1. For ideal noiseless signalling, the Nyquist bit-rate limit with M levels is 2B log₂ M. Substitution gives 2 × 3,000 × 2 = 12,000 bit/s.
2. Shannon capacity for the standard additive white Gaussian noise model uses the **linear** power ratio. Since SNR in dB = 10 log₁₀(S/N), the ratio is 10³ = 1,000.
3. Capacity = 3,000 log₂(1 + 1,000) ≈ 29,902 bit/s.

The tighter classroom bound for this fixed four-level design is 12 kbit/s. These are ideal limits. Real coding, interference and implementation choices determine the achieved rate. Substituting 30 directly into Shannon's expression would treat decibels as a linear ratio.

## Original written practice

**Question 1.** A noiseless 4 kHz channel must carry 32 kbit/s. How many levels are needed at the ideal maximum symbol rate?

**Model answer.** The ideal symbol rate is 2 × 4,000 = 8,000 baud. Each symbol must carry 32,000/8,000 = 4 bits. The minimum number of levels is 2⁴ = 16.

**Question 2.** Sample a voice signal band-limited to 4 kHz at 8,000 samples per second. Each sample uses 256 quantization levels. Find the raw pulse code modulation rate.

**Model answer.** Each sample needs log₂ 256 = 8 bits. Rate = 8,000 × 8 = 64 kbit/s. The sampling rule concerns samples per second. The bit-rate calculation additionally needs bits per sample.
