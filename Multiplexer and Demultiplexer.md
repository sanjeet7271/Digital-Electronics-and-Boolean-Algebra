# Multiplexer and Demultiplexer

## Multiplexer (MUX)

A multiplexer is a combinational circuit that selects one of several data inputs and connects it to a single output. Select lines determine which input is passed through.

For a MUX with `2^n` data inputs, `n` select lines are required. A 4-to-1 MUX has inputs `I0` through `I3`, select lines `S1` and `S0`, and output `Y`.

| S1 | S0 | Selected input |
|---:|---:|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

Its output equation is:

`Y = I0·S1'·S0' + I1·S1'·S0 + I2·S1·S0' + I3·S1·S0`

## Demultiplexer (DEMUX)

A demultiplexer takes one data input and routes it to one of several outputs. Select lines choose the destination; all unselected outputs remain 0.

A 1-to-4 DEMUX with input `D` and select lines `S1`, `S0` has:

| S1 | S0 | Active output |
|---:|---:|---|
| 0 | 0 | Y0 |
| 0 | 1 | Y1 |
| 1 | 0 | Y2 |
| 1 | 1 | Y3 |

The output equations are `Y0 = D·S1'·S0'`, `Y1 = D·S1'·S0`, `Y2 = D·S1·S0'`, and `Y3 = D·S1·S0`.

## Key difference

| Circuit | Function |
|---|---|
| MUX | Many inputs to one output |
| DEMUX | One input to one of many outputs |

Multiplexers are used for data selection and communication channels. Demultiplexers are used for data distribution and output selection.
