# Encoder and Decoder

## Encoder

An encoder is a combinational circuit that converts one active input among `2^n` input lines into an `n`-bit binary code. For example, an 8-to-3 encoder represents one of eight active inputs using three output bits.

For a simple 4-to-2 encoder, assuming exactly one input is active:

| Active input | Y1 | Y0 |
|---|---:|---:|
| D0 | 0 | 0 |
| D1 | 0 | 1 |
| D2 | 1 | 0 |
| D3 | 1 | 1 |

If multiple inputs may be active at once, a priority encoder assigns priority to the highest-priority input and may provide a valid-output flag.

## Decoder

A decoder performs the reverse operation: it converts an `n`-bit binary input into one of up to `2^n` active output lines. For a 2-to-4 decoder with active-high outputs:

| A1 | A0 | Active output |
|---:|---:|---|
| 0 | 0 | Y0 |
| 0 | 1 | Y1 |
| 1 | 0 | Y2 |
| 1 | 1 | Y3 |

The outputs are `Y0 = A1'·A0'`, `Y1 = A1'·A0`, `Y2 = A1·A0'`, and `Y3 = A1·A0`.

## Key difference and uses

| Circuit | Conversion | Common uses |
|---|---|---|
| Encoder | Active input line to binary code | Keyboards, data compression, interrupt priority |
| Decoder | Binary code to active output line | Memory address selection, display driving, instruction decoding |

The truth tables above assume active-high signals and, for the encoder, only one active input at a time.
