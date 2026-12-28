# Logic Gates – Digital Electronics & Boolean Algebra

## 1. What are Logic Gates?

A **Logic Gate** is an electronic circuit that performs a logical operation on one or more binary inputs and produces a single binary output.

There are two possible binary values:

- **0 = LOW = FALSE = OFF**
- **1 = HIGH = TRUE = ON**

There are seven basic logic gates:

1. AND Gate
2. OR Gate
3. NOT Gate
4. NAND Gate
5. NOR Gate
6. XOR Gate
7. XNOR Gate

---

## 2. AND Gate

### Definition
AND Gate produces output 1 only when ALL inputs are 1.

### Boolean Expression

```text
Y = A . B
```

### Truth Table

| A | B | Output (Y) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Real-Life Example
Imagine a room with two switches. The light will turn ON only when both switches are ON.

**Remember:** Both inputs must be 1.

---

## 3. OR Gate

### Definition
OR Gate produces output 1 when at least one input is 1.

### Boolean Expression

```text
Y = A + B
```

### Truth Table

| A | B | Output (Y) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### Real-Life Example
An alarm activates if either of two sensors detects movement.

**Remember:** At least one input must be 1.

---

## 4. NOT Gate

### Definition
NOT Gate reverses the input value. It is also called an **Inverter**.

### Boolean Expression

```text
Y = A'
```

### Truth Table

| A | Output (Y) |
|---|---|
| 0 | 1 |
| 1 | 0 |

**Remember:** NOT always reverses the input.

---

## 5. NAND Gate

### Definition
NAND means NOT + AND.

It is the opposite of an AND gate.

### Boolean Expression

```text
Y = (A . B)'
```

### Truth Table

| A | B | AND | NAND |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

### Important Points

- NAND output is 0 only when both inputs are 1.
- NAND is a Universal Gate.
- All basic gates can be implemented using only NAND gates.

---

## 6. NOR Gate

### Definition
NOR means NOT + OR.

It is the opposite of an OR gate.

### Boolean Expression

```text
Y = (A + B)'
```

### Truth Table

| A | B | OR | NOR |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |

### Important Points

- NOR output is 1 only when both inputs are 0.
- NOR is also a Universal Gate.
- All basic gates can be implemented using only NOR gates.

---

## 7. XOR Gate (Exclusive OR)

### Definition
XOR produces output 1 when both inputs are DIFFERENT.

### Boolean Expression

```text
Y = A XOR B

Y = A'B + AB'
```

### Truth Table

| A | B | Output (Y) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Important Points

- Different inputs = 1.
- Same inputs = 0.
- XOR is used in Half Adder and Full Adder circuits to calculate Sum.

---

## 8. XNOR Gate (Exclusive NOR)

### Definition
XNOR produces output 1 when both inputs are SAME.

### Boolean Expression

```text
Y = (A XOR B)'
```

### Truth Table

| A | B | Output (Y) |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### Important Points

- Same inputs = 1.
- Different inputs = 0.
- XNOR is the opposite of XOR.
- XNOR is used in equality checking circuits.

---

## 9. Comparison of All Seven Logic Gates

| Gate | Boolean Expression | Output 1 Condition |
|---|---|---|
| AND | AB | Both inputs are 1 |
| OR | A+B | At least one input is 1 |
| NOT | A' | Input is 0 |
| NAND | (AB)' | Not both inputs are 1 |
| NOR | (A+B)' | Both inputs are 0 |
| XOR | A XOR B | Inputs are different |
| XNOR | (A XOR B)' | Inputs are same |

---

## 10. Complete Truth Table – All Logic Gates

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

---

## 11. Universal Gates

Two logic gates are called Universal Gates:

1. NAND Gate
2. NOR Gate

### Why are NAND and NOR called Universal Gates?

Because all basic logic gates (AND, OR and NOT) can be implemented using only NAND gates or only NOR gates.

### NAND Gate Implementation

| Gate | NAND Implementation |
|---|---|
| NOT | A NAND A |
| AND | (A NAND B) NAND (A NAND B) |
| OR | (A NAND A) NAND (B NAND B) |

### NOR Gate Implementation

| Gate | NOR Implementation |
|---|---|
| NOT | A NOR A |
| OR | (A NOR B) NOR (A NOR B) |
| AND | (A NOR A) NOR (B NOR B) |

**Exam Fact:** NAND and NOR are the two Universal Gates.

---

## 12. Important Boolean Algebra Formulas

| Law | Formula |
|---|---|
| Identity | A + 0 = A |
| Identity | A . 1 = A |
| Null | A + 1 = 1 |
| Null | A . 0 = 0 |
| Idempotent | A + A = A |
| Idempotent | A . A = A |
| Complement | A + A' = 1 |
| Complement | A . A' = 0 |
| Absorption | A + AB = A |
| Absorption | A(A+B) = A |
| De Morgan's | (AB)' = A' + B' |
| De Morgan's | (A+B)' = A'B' |
| Distributive | A + BC = (A+B)(A+C) |

---

## 13. Important Applications of Logic Gates

| Logic Gate | Application |
|---|---|
| AND | Enable circuits, control circuits |
| OR | Alarm systems, control circuits |
| NOT | Inverter circuits |
| NAND | Universal digital circuit design |
| NOR | Universal digital circuit design |
| XOR | Half Adder, Full Adder, parity generation |
| XNOR | Equality checking, digital comparators |

---

## 14. Important MCQs for Bihar TRE

### Q1. Which gate produces output 1 only when both inputs are 1?

A. OR  
B. AND  
C. XOR  
D. NOR

**Answer: B. AND**

### Q2. Which of the following are Universal Gates?

A. AND and OR  
B. XOR and XNOR  
C. NAND and NOR  
D. NOT and AND

**Answer: C. NAND and NOR**

### Q3. Which gate is also known as an inverter?

A. AND  
B. OR  
C. NOT  
D. XOR

**Answer: C. NOT**

### Q4. XOR gate produces output 1 when:

A. Inputs are same  
B. Inputs are different  
C. Both inputs are 0  
D. Both inputs are 1

**Answer: B. Inputs are different**

### Q5. XNOR gate produces output 1 when:

A. Inputs are different  
B. Both inputs are 1 only  
C. Inputs are same  
D. Both inputs are 0 only

**Answer: C. Inputs are same**

### Q6. What is the Boolean expression of NAND?

A. A+B  
B. AB  
C. (AB)'  
D. (A+B)'

**Answer: C. (AB)'**

### Q7. How many rows are present in the truth table of a 3-input logic gate?

A. 4  
B. 6  
C. 8  
D. 16

**Answer: C. 8**

Explanation:

Number of rows = 2^n

For 3 inputs:

2^3 = 8

### Q8. Which gate is commonly used to generate the Sum output of a Half Adder?

A. AND  
B. XOR  
C. NOR  
D. XNOR

**Answer: B. XOR**

Explanation:

Half Adder:

Sum = A XOR B

Carry = A AND B

---

## 15. Quick Revision – Important Exam Facts

1. AND Gate: Output 1 only when all inputs are 1.
2. OR Gate: Output 1 when at least one input is 1.
3. NOT Gate: Reverses the input.
4. NAND Gate: Opposite of AND.
5. NOR Gate: Opposite of OR.
6. XOR Gate: Output 1 when inputs are different.
7. XNOR Gate: Output 1 when inputs are same.
8. NAND and NOR are Universal Gates.
9. NOT Gate is also called an Inverter.
10. XOR is used in Half Adder and Full Adder circuits.
11. Number of truth table rows = 2^n.
12. Half Adder Sum = A XOR B.
13. Half Adder Carry = A AND B.

---

## 16. Preparation Strategy for Bihar TRE Computer Science

Study these topics in the following order:

1. Basic Logic Gates and Truth Tables.
2. Universal Gates (NAND and NOR).
3. Boolean Algebra Laws.
4. De Morgan's Theorem.
5. SOP and POS.
6. Boolean Expression Simplification.
7. Karnaugh Map (K-Map).
8. Half Adder and Full Adder.
9. Multiplexer and Demultiplexer.
10. Encoder and Decoder.

**Exam Tip:** Memorize the complete truth table first. Then practise Boolean expressions and logic gate implementation questions. These are the foundation of Digital Electronics and Boolean Algebra.
