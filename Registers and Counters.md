# Registers and Counters

## Registers

A register is a group of flip-flops that stores a multi-bit binary value. An `n`-bit register stores `n` bits. Registers may load, hold, clear, or shift data under control of clock and control signals.

### Shift-register types

| Type | Input | Output | Operation |
|---|---|---|---|
| SISO | Serial | Serial | Shifts data in and out one bit at a time |
| SIPO | Serial | Parallel | Converts a serial stream to parallel data |
| PISO | Parallel | Serial | Loads parallel data and shifts it out |
| PIPO | Parallel | Parallel | Loads and reads all bits together |

## Counters

A counter is a sequential circuit that advances through a defined sequence of states in response to clock events. An `n`-bit binary counter has up to `2^n` states.

- **Asynchronous (ripple) counter:** Only the first flip-flop is driven by the external clock; later stages are clocked by preceding stages. It is simple but accumulates propagation delay.
- **Synchronous counter:** All flip-flops share the same clock, so state changes occur together. Additional logic determines which bits toggle.
- **Up counter:** Counts in increasing order.
- **Down counter:** Counts in decreasing order.
- **Mod-n counter:** Repeats after `n` states. A mod-10 counter, for example, cycles through ten states.

## Example: 3-bit binary up-counter

Starting from `000`, its states are:

`000 → 001 → 010 → 011 → 100 → 101 → 110 → 111 → 000`

Registers are commonly used in processors and data paths. Counters are used for event counting, timing, frequency division, and sequence control.
