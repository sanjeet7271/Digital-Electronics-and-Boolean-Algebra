# Multiplexer (MUX) and Demultiplexer (DEMUX) – Basic to Advanced

# 1. Multiplexer (MUX)

## 1.1 What is a Multiplexer?

A **Multiplexer (MUX)** is a combinational logic circuit that selects one input from multiple input lines and forwards the selected input to a single output line.

It is also called:
- Data Selector
- Many-to-One circuit

### Example

A 4:1 Multiplexer has:
- 4 input lines
- 2 select lines
- 1 output line

## 1.2 Basic Structure of MUX

A multiplexer has three important components:

1. Data Inputs – Inputs from which data is selected.
2. Select Lines – Decide which input will be selected.
3. Output – Carries the selected input.

## 1.3 MUX Formula

The number of select lines determines the number of input lines.

**Formula:**

\[
N = 2^n
\]

Where:
- N = Number of input lines
- n = Number of select lines

| Select Lines | Input Lines | MUX |
|---|---|---|
| 1 | 2 | 2:1 |
| 2 | 4 | 4:1 |
| 3 | 8 | 8:1 |
| 4 | 16 | 16:1 |
| 5 | 32 | 32:1 |

To calculate the number of select lines:

\[
n = \log_2 N
\]

**Example:** How many select lines are required for a 16:1 MUX?

\[
n = \log_2 16 = 4
\]

Answer: 4 select lines.

---

# 2. Types of Multiplexer

## 2.1 2:1 Multiplexer

A 2:1 MUX contains:
- 2 inputs: I0, I1
- 1 select line: S
- 1 output: Y

### Truth Table

| Select (S) | Output (Y) |
|---|---|
| 0 | I0 |
| 1 | I1 |

### Explanation

- When S = 0, input I0 is selected.
- When S = 1, input I1 is selected.

### Boolean Expression

\[
Y = \overline{S}I_0 + SI_1
\]

Where:
- S' I0 selects input I0 when S = 0.
- S I1 selects input I1 when S = 1.
- OR operation combines both terms.

### Numerical Example

Suppose:
- I0 = 0
- I1 = 1
- S = 1

Then:

\[
Y = \overline{1}(0) + 1(1)
\]

\[
Y = 0 + 1 = 1
\]

**Answer: 1**

## 2.2 4:1 Multiplexer

A 4:1 MUX contains:
- 4 inputs: I0, I1, I2, I3
- 2 select lines: S1, S0
- 1 output: Y

### Truth Table

| S1 | S0 | Selected Input | Output |
|---|---|---|---|
| 0 | 0 | I0 | I0 |
| 0 | 1 | I1 | I1 |
| 1 | 0 | I2 | I2 |
| 1 | 1 | I3 | I3 |

**Important:** Treat the select lines as a binary number.

| Binary | Decimal | Selected Input |
|---|---|---|
| 00 | 0 | I0 |
| 01 | 1 | I1 |
| 10 | 2 | I2 |
| 11 | 3 | I3 |

### Boolean Expression

\[
Y = \overline{S_1}\overline{S_0}I_0 +
\overline{S_1}S_0I_1 +
S_1\overline{S_0}I_2 +
S_1S_0I_3
\]

### Numerical Example

Suppose:
- I0 = 0
- I1 = 1
- I2 = 1
- I3 = 0
- S1 = 1
- S0 = 0

Step 1: Select lines = 10.

Step 2: Binary 10 = decimal 2.

Step 3: Selected input = I2.

Step 4: I2 = 1.

**Final Answer: 1**

## 2.3 8:1 Multiplexer

An 8:1 MUX contains:
- 8 inputs
- 3 select lines
- 1 output

### Truth Table

| S2 | S1 | S0 | Selected Input |
|---|---|---|---|
| 0 | 0 | 0 | I0 |
| 0 | 0 | 1 | I1 |
| 0 | 1 | 0 | I2 |
| 0 | 1 | 1 | I3 |
| 1 | 0 | 0 | I4 |
| 1 | 0 | 1 | I5 |
| 1 | 1 | 0 | I6 |
| 1 | 1 | 1 | I7 |

**Important:**

\[
2^3 = 8
\]

Therefore, an 8:1 MUX requires 3 select lines.

---

# 3. Demultiplexer (DEMUX)

## 3.1 What is a Demultiplexer?

A **Demultiplexer (DEMUX)** is a combinational logic circuit that takes one input and distributes it to one of several output lines.

It is also called:
- Data Distributor
- One-to-Many circuit

### Example

A 1:4 DEMUX has:
- 1 input line
- 2 select lines
- 4 output lines

## 3.2 Basic Structure of DEMUX

A demultiplexer has three important components:

1. Single Data Input
2. Select Lines
3. Multiple Output Lines

## 3.3 DEMUX Formula

\[
N = 2^n
\]

Where:
- N = Number of output lines
- n = Number of select lines

| Select Lines | Output Lines | DEMUX |
|---|---|---|
| 1 | 2 | 1:2 |
| 2 | 4 | 1:4 |
| 3 | 8 | 1:8 |
| 4 | 16 | 1:16 |

---

# 4. Types of Demultiplexer

## 4.1 1:2 Demultiplexer

A 1:2 DEMUX contains:
- 1 input: D
- 1 select line: S
- 2 outputs: Y0, Y1

### Truth Table

| S | D | Y0 | Y1 |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 |

### Explanation

- S = 0: Input D goes to Y0.
- S = 1: Input D goes to Y1.

### Boolean Expressions

\[
Y_0 = D\overline{S}
\]

\[
Y_1 = DS
\]

## 4.2 1:4 Demultiplexer

A 1:4 DEMUX contains:
- 1 input: D
- 2 select lines: S1, S0
- 4 outputs: Y0, Y1, Y2, Y3

### Truth Table

| S1 | S0 | D | Y0 | Y1 | Y2 | Y3 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 1 |

**Important:** When D = 0, all outputs are 0.

### Boolean Expressions

\[
Y_0 = D\overline{S_1}\overline{S_0}
\]

\[
Y_1 = D\overline{S_1}S_0
\]

\[
Y_2 = DS_1\overline{S_0}
\]

\[
Y_3 = DS_1S_0
\]

---

# 5. Difference Between MUX and DEMUX

| Multiplexer (MUX) | Demultiplexer (DEMUX) |
|---|---|
| Data selector | Data distributor |
| Many-to-One | One-to-Many |
| Multiple inputs | Single input |
| Single output | Multiple outputs |
| Selects one input | Selects one output |
| Used in data selection | Used in data distribution |
| Example: 4:1 | Example: 1:4 |

---

# 6. Advanced Concepts

## 6.1 Cascading of Multiplexers

Cascading means connecting multiple smaller multiplexers to create a larger multiplexer.

Example: Constructing a 4:1 MUX using three 2:1 MUX circuits.

Working:

1. First MUX selects between I0 and I1.
2. Second MUX selects between I2 and I3.
3. Third MUX selects between the outputs of the first two.

Total MUX required:

\[
3
\]

Another example:

An 8:1 MUX using 2:1 MUX circuits requires:

\[
7 \text{ MUX}
\]

### General Formula

For constructing a \(2^n:1\) MUX using 2:1 MUX circuits:

\[
\boxed{2^n - 1}
\]

Examples:

| Required MUX | Number of 2:1 MUX |
|---|---|
| 4:1 | 3 |
| 8:1 | 7 |
| 16:1 | 15 |
| 32:1 | 31 |
| 64:1 | 63 |

## 6.2 Implementing Boolean Functions Using MUX

Multiplexers can be used to implement Boolean functions.

Example:

\[
F(A,B) = \overline{A}B + A\overline{B}
\]

This is the XOR function.

### Truth Table

| A | B | F |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Using a 4:1 MUX:

- S1 = A
- S0 = B
- I0 = 0
- I1 = 1
- I2 = 1
- I3 = 0

The MUX output becomes:

\[
F = A \oplus B
\]

## 6.3 MUX as a Universal Logic Circuit

A multiplexer can implement different logic functions by appropriately connecting its inputs to 0, 1, or variables.

Example using a 2:1 MUX:

| Function | I0 | I1 | Select |
|---|---|---|---|
| NOT A | 1 | 0 | A |
| A | 0 | 1 | A |
| Constant 0 | 0 | 0 | A |
| Constant 1 | 1 | 1 | A |

For XOR, use a 4:1 MUX as explained above.

## 6.4 Difference Between Decoder and Demultiplexer

| Decoder | Demultiplexer |
|---|---|
| Converts binary input into one active output | Routes input data to one output |
| Usually has n input lines | Has one data input |
| Has 2^n outputs | Has 2^n outputs |
| Does not require a data input | Requires a data input |
| Used in address decoding | Used in data distribution |

**Important Concept:** A decoder with an enable input can function like a demultiplexer when the enable signal is used as the data input.

---

# 7. Important Numerical Questions

## Q1. How many select lines are required for a 32:1 MUX?

Solution:

\[
n = \log_2 32
\]

\[
n = 5
\]

**Answer: 5 select lines.**

## Q2. How many input lines are present in a MUX with 4 select lines?

Solution:

\[
N = 2^n
\]

\[
N = 2^4 = 16
\]

**Answer: 16 input lines.**

## Q3. How many output lines are present in a 1:16 DEMUX?

Solution:

\[
N = 2^4 = 16
\]

**Answer: 16 output lines.**

## Q4. How many 2:1 MUX are required to construct a 16:1 MUX?

Solution:

\[
N - 1 = 16 - 1 = 15
\]

**Answer: 15 MUX circuits.**

## Q5. A MUX has 8 input lines. How many select lines are required?

Solution:

\[
n = \log_2 8 = 3
\]

**Answer: 3 select lines.**

---

# 8. Applications of MUX and DEMUX

## Applications of Multiplexer

1. Data selection in digital circuits.
2. Communication systems.
3. CPU data path selection.
4. Selecting signals from multiple sensors.
5. Parallel-to-serial data selection.
6. Implementing Boolean functions.

## Applications of Demultiplexer

1. Data distribution.
2. Serial-to-parallel data distribution.
3. Communication systems.
4. Memory address selection and control.
5. Digital signal routing.
6. Enabling one of multiple devices.

---

# 9. Important MCQs for Bihar TRE / Competitive Exams

### Q1. A 16:1 Multiplexer requires how many select lines?

A. 2  
B. 3  
C. 4  
D. 5  

**Answer: C. 4**

Explanation:

\[
2^4 = 16
\]

### Q2. A multiplexer is also known as:

A. Data Distributor  
B. Data Selector  
C. Encoder  
D. Decoder  

**Answer: B. Data Selector**

### Q3. How many inputs does an 8:1 MUX have?

A. 2  
B. 4  
C. 8  
D. 16  

**Answer: C. 8**

### Q4. A 1:8 DEMUX requires how many select lines?

A. 2  
B. 3  
C. 4  
D. 8  

**Answer: B. 3**

### Q5. A 4:1 MUX has how many output lines?

A. 1  
B. 2  
C. 4  
D. 8  

**Answer: A. 1**

### Q6. Which circuit is called a data distributor?

A. MUX  
B. Encoder  
C. DEMUX  
D. Half Adder  

**Answer: C. DEMUX**

### Q7. How many 2:1 MUX circuits are needed to construct an 8:1 MUX?

A. 4  
B. 5  
C. 7  
D. 8  

**Answer: C. 7**

Explanation:

\[
8 - 1 = 7
\]

### Q8. In a 4:1 MUX, select lines S1S0 = 10 select which input?

A. I0  
B. I1  
C. I2  
D. I3  

**Answer: C. I2**

### Q9. A 2:1 MUX has how many select lines?

A. 1  
B. 2  
C. 3  
D. 4  

**Answer: A. 1**

### Q10. Which circuit can be used to implement Boolean functions?

A. Only Decoder  
B. Only Encoder  
C. Multiplexer  
D. None  

**Answer: C. Multiplexer**

---

# 10. Quick Revision Notes

| Topic | Important Point |
|---|---|
| MUX | Many-to-One |
| DEMUX | One-to-Many |
| MUX | Data Selector |
| DEMUX | Data Distributor |
| 2:1 MUX | 2 inputs, 1 select, 1 output |
| 4:1 MUX | 4 inputs, 2 select, 1 output |
| 8:1 MUX | 8 inputs, 3 select, 1 output |
| 1:4 DEMUX | 1 input, 2 select, 4 outputs |
| 1:8 DEMUX | 1 input, 3 select, 8 outputs |
| Formula | N = 2^n |
| 8:1 using 2:1 MUX | 7 circuits |
| 16:1 using 2:1 MUX | 15 circuits |

## Important Formulas

1. Number of input/output lines:

\[
N = 2^n
\]

2. Number of select lines:

\[
n = \log_2 N
\]

3. Number of 2:1 MUX circuits required to construct a larger MUX:

\[
\text{MUX Count} = N - 1
\]

---

# 11. Next Topics to Study

After completing MUX and DEMUX, study these Digital Electronics topics:

1. Encoder and Priority Encoder
2. Decoder
3. Half Adder
4. Full Adder
5. Half Subtractor
6. Full Subtractor
7. SR Flip-Flop
8. JK Flip-Flop
9. D Flip-Flop
10. T Flip-Flop
11. Counters
12. Registers
