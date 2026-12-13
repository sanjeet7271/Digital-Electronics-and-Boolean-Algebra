# Flip-Flops

A flip-flop is a bistable sequential circuit that stores one bit. Its output depends on its current input and its previous state. Most flip-flops update on a clock edge; `Q'` denotes the complement of `Q`.

## SR flip-flop

| S | R | Next state Q(next) |
|---:|---:|---|
| 0 | 0 | Q (hold) |
| 0 | 1 | 0 (reset) |
| 1 | 0 | 1 (set) |
| 1 | 1 | Invalid for the basic active-high SR flip-flop |

## JK flip-flop

| J | K | Next state Q(next) |
|---:|---:|---|
| 0 | 0 | Q (hold) |
| 0 | 1 | 0 (reset) |
| 1 | 0 | 1 (set) |
| 1 | 1 | Q' (toggle) |

The JK flip-flop removes the invalid input condition of the basic SR flip-flop. Edge-triggered designs avoid the level-triggered race-around problem.

## D flip-flop

The D (data) flip-flop copies its input to its output at the active clock edge:

`Q(next) = D`

It is commonly used for data storage and pipelines.

## T flip-flop

| T | Next state Q(next) |
|---:|---|
| 0 | Q (hold) |
| 1 | Q' (toggle) |

T flip-flops are useful in counters and frequency division.

## Timing terms

- **Setup time:** Minimum time the input must be stable before the active clock edge.
- **Hold time:** Minimum time the input must remain stable after the active clock edge.
- **Propagation delay:** Time between the active clock edge and the resulting output change.

Violating setup or hold requirements can lead to metastability. Flip-flops are building blocks for registers, counters, and finite-state machines.
