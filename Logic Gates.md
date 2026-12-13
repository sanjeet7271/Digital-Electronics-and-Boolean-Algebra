# Logic Gates: AND, OR, NOT, NAND, NOR, XOR and XNOR

Logic gates are digital circuits that apply Boolean operations to binary inputs. Each input and output is either `0` (LOW/FALSE) or `1` (HIGH/TRUE).

## Basic gates

| Gate | Boolean expression | Output is 1 when... |
|---|---|---|
| AND | `Y = A · B` | Both inputs are 1 |
| OR | `Y = A + B` | At least one input is 1 |
| NOT | `Y = A'` | The input is 0 |

## Universal gates

| Gate | Boolean expression | Output is 1 when... |
|---|---|---|
| NAND | `Y = (A · B)'` | At least one input is 0 |
| NOR | `Y = (A + B)'` | Both inputs are 0 |

NAND and NOR are called universal gates because circuits for any Boolean function can be built using only NAND gates or only NOR gates.

## Exclusive gates

| Gate | Boolean expression | Output is 1 when... |
|---|---|---|
| XOR | `Y = A ⊕ B` | The inputs are different |
| XNOR | `Y = (A ⊕ B)'` | The inputs are the same |

## Two-input truth table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

The NOT gate has one input: when `A = 0`, `A' = 1`; when `A = 1`, `A' = 0`.
