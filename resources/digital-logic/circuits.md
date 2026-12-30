# Combinational and sequential circuits

[Digital logic](README.md) · [Core resources](../README.md)

## Essential — combinational blocks

A combinational output depends on present inputs. A half adder gives sum A XOR B and carry AB. A full adder accepts a carry from the previous position. Connect two half adders and OR their carry outputs.

```text
A,B → [half adder] → P ──┐
           ↓             [half adder] → Sum
           C1      Cin ──┘    ↓
           └──────→ [OR] ←── C2
                     ↓
                    Cout
```

P = A XOR B, Sum = P XOR Cin, Cout = AB + P·Cin. For 1 + 0 + 1, P = 1, Sum = 0 and Cout = 1. Cascading stages propagates carry from low to high bits, which adds delay.

A multiplexer selects one input. A 2-to-1 MUX gives S'I₀ + SI₁. A decoder activates one output per input code. For an active-high 2-to-4 decoder, input 10 selects output 2. A demultiplexer routes one data input to a selected destination. An encoder maps an active line to a code, with priority logic needed to resolve simultaneous requests.

## Important — clocked state

A sequential circuit uses stored state. A level-sensitive latch can follow data throughout its enabled interval. An edge-triggered flip-flop samples at a clock edge. Inputs must remain stable for setup time before and hold time after that edge.

| Device | Inputs at active edge | Next state |
|---|---|---|
| D | D | Copy D |
| T | 0 / 1 | Hold / toggle |
| JK | 00 / 01 / 10 / 11 | Hold / reset / set / toggle |
| Active-high SR | 00 / 01 / 10 / 11 | Hold / reset / set / forbidden |

A register stores a word using several flip-flops. A shift register moves bits one stage per edge. A counter visits a sequence of states. For a synchronous two-bit up counter use T₀ = 1 and T₁ = Q₀. Both use the old state at the same edge. From 01 both bits toggle to 10. The complete cycle is 00 → 01 → 10 → 11 → 00. A ripple counter clocks later stages from earlier outputs, allowing intermediate states during propagation.

## Original written practice

**Question.** Implement Σm(1,2,6,7) with a 4-to-1 MUX using A,B as selectors and C as the remaining variable. How many flip-flops would a separate modulo-10 binary counter need?

**Model answer.** For AB = 00,01,10,11, examine the output pair for C = 0,1. The pairs are 01,10,00,11. Connect the four inputs to C, C', 0, 1 respectively. The counter needs four bits since 8 < 10 ≤ 16. Return to zero after 1001 and define recovery for unused states.
