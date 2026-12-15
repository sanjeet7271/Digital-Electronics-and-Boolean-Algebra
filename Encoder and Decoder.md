# Encoder and Decoder – Digital Electronics (Basic to Advanced)

# 1. Encoder

## 1.1 What is an Encoder?

An **Encoder** is a combinational logic circuit that converts multiple input lines into a smaller number of binary output lines.

It converts an active input into its corresponding binary code.

An encoder performs the opposite operation of a decoder.

### Example

An 8-to-3 encoder contains:
- 8 input lines
- 3 output lines

### Important Formula

\[
2^n=N
\]

Where:
- N = Number of input lines
- n = Number of output lines

| Input Lines | Output Lines | Encoder |
|---|---|---|
| 2 | 1 | 2-to-1 |
| 4 | 2 | 4-to-2 |
| 8 | 3 | 8-to-3 |
| 16 | 4 | 16-to-4 |
| 32 | 5 | 32-to-5 |

**Remember:** Encoder reduces the number of bits.

---

# 2. Types of Encoder

## 2.1 Binary Encoder

A binary encoder converts an active input line into its corresponding binary representation.

Examples:
- 4-to-2 Encoder
- 8-to-3 Encoder
- 16-to-4 Encoder

## 2.2 4-to-2 Binary Encoder

A 4-to-2 encoder contains:
- 4 input lines: D0, D1, D2, D3
- 2 output lines: Y1, Y0

### Truth Table

Assumption: Only one input is HIGH (1) at a time.

| D3 | D2 | D1 | D0 | Y1 | Y0 |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

### Explanation

- When D0 = 1, output = 00.
- When D1 = 1, output = 01.
- When D2 = 1, output = 10.
- When D3 = 1, output = 11.

### Boolean Expressions

For output Y1:

\[
Y_1=D_2+D_3
\]

For output Y0:

\[
Y_0=D_1+D_3
\]

Here, + represents the OR operation.

**Important:** A basic encoder assumes only one input is active at a time. If multiple inputs become HIGH simultaneously, its output can become ambiguous.

## 2.3 8-to-3 Binary Encoder

An 8-to-3 encoder contains:
- 8 inputs: D0 to D7
- 3 outputs: Y2, Y1, Y0

### Truth Table

| Active Input | Y2 | Y1 | Y0 |
|---|---|---|---|
| D0 | 0 | 0 | 0 |
| D1 | 0 | 0 | 1 |
| D2 | 0 | 1 | 0 |
| D3 | 0 | 1 | 1 |
| D4 | 1 | 0 | 0 |
| D5 | 1 | 0 | 1 |
| D6 | 1 | 1 | 0 |
| D7 | 1 | 1 | 1 |

**Example:**

If D5 = 1, the output is:

\[
5=(101)_2
\]

Therefore:

\[
Y_2Y_1Y_0=101
\]

## 2.4 Priority Encoder

A **Priority Encoder** is an advanced encoder that assigns priority to inputs.

If multiple inputs are HIGH simultaneously, it generates the binary output corresponding to the highest-priority input.

### Example: 4-to-2 Priority Encoder

Assume the priority order is:

\[
D_3>D_2>D_1>D_0
\]

D3 has the highest priority and D0 has the lowest priority.

### Truth Table

| D3 | D2 | D1 | D0 | Y1 | Y0 | V |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | X | X | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | X | 0 | 1 | 1 |
| 0 | 1 | X | X | 1 | 0 | 1 |
| 1 | X | X | X | 1 | 1 | 1 |

Where:
- X = Don't care (0 or 1)
- V = Valid output indicator

### Explanation

**Case 1:**

D3 = 0, D2 = 0, D1 = 1, D0 = 1.

D1 and D0 are both HIGH.

Since D1 has higher priority:

\[
Output=01
\]

**Case 2:**

D3 = 1, D2 = 1, D1 = 1, D0 = 1.

D3 has the highest priority.

\[
Output=11
\]

### Difference Between Encoder and Priority Encoder

| Normal Encoder | Priority Encoder |
|---|---|
| Only one input should be HIGH | Multiple inputs can be HIGH |
| No priority mechanism | Has priority mechanism |
| Multiple active inputs cause ambiguity | Selects the highest-priority input |
| Simpler circuit | More complex circuit |

## 2.5 Decimal-to-BCD Encoder

A Decimal-to-BCD encoder converts one of ten decimal input lines into a 4-bit BCD output.

It has:
- 10 input lines (0–9)
- 4 output lines (A, B, C, D)

### Truth Table

| Decimal Input | BCD Output |
|---:|---|
| 0 | 0000 |
| 1 | 0001 |
| 2 | 0010 |
| 3 | 0011 |
| 4 | 0100 |
| 5 | 0101 |
| 6 | 0110 |
| 7 | 0111 |
| 8 | 1000 |
| 9 | 1001 |

**Important:** BCD stands for Binary Coded Decimal.

Each decimal digit is represented using 4 binary bits.

Example:

\[
(9)_{10}=(1001)_{BCD}
\]

---

# 3. Decoder

## 3.1 What is a Decoder?

A **Decoder** is a combinational logic circuit that converts binary input data into a corresponding output line.

It performs the opposite operation of an encoder.

A decoder takes a smaller number of binary input lines and activates one of multiple output lines.

### Example

A 2-to-4 decoder contains:
- 2 input lines
- 4 output lines

### Important Formula

\[
N=2^n
\]

Where:
- N = Number of output lines
- n = Number of input lines

| Input Lines | Output Lines | Decoder |
|---|---|---|
| 1 | 2 | 1-to-2 |
| 2 | 4 | 2-to-4 |
| 3 | 8 | 3-to-8 |
| 4 | 16 | 4-to-16 |
| 5 | 32 | 5-to-32 |

**Remember:** Decoder increases the number of output lines.

## 3.2 2-to-4 Decoder

A 2-to-4 decoder contains:
- 2 inputs: A1, A0
- 4 outputs: Y0, Y1, Y2, Y3

### Truth Table

| A1 | A0 | Y0 | Y1 | Y2 | Y3 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

### Explanation

- Input 00 activates Y0.
- Input 01 activates Y1.
- Input 10 activates Y2.
- Input 11 activates Y3.

Only one output is HIGH at a time in this active-HIGH decoder.

### Boolean Expressions

For output Y0:

\[
Y_0=\overline{A_1}\overline{A_0}
\]

For output Y1:

\[
Y_1=\overline{A_1}A_0
\]

For output Y2:

\[
Y_2=A_1\overline{A_0}
\]

For output Y3:

\[
Y_3=A_1A_0
\]

**Important:** Each output corresponds to one minterm of the input variables.

## 3.3 3-to-8 Decoder

A 3-to-8 decoder contains:
- 3 input lines: A2, A1, A0
- 8 output lines: Y0 to Y7

### Truth Table

| A2 | A1 | A0 | Active Output |
|---|---|---|---|
| 0 | 0 | 0 | Y0 |
| 0 | 0 | 1 | Y1 |
| 0 | 1 | 0 | Y2 |
| 0 | 1 | 1 | Y3 |
| 1 | 0 | 0 | Y4 |
| 1 | 0 | 1 | Y5 |
| 1 | 1 | 0 | Y6 |
| 1 | 1 | 1 | Y7 |

### Example

If the input is:

\[
A_2A_1A_0=101
\]

Binary 101 = Decimal 5.

Therefore:

\[
Y_5=1
\]

All other outputs are 0.

---

# 4. Types of Decoder

## 4.1 Binary Decoder

A binary decoder converts binary input into a corresponding output line.

Examples:
- 2-to-4 decoder
- 3-to-8 decoder
- 4-to-16 decoder

Applications:
- Memory address decoding
- Instruction decoding
- Digital systems

## 4.2 BCD-to-Decimal Decoder

A BCD-to-decimal decoder converts a 4-bit BCD input into one of ten decimal output lines.

It has:
- 4 input lines
- 10 output lines

### Truth Table

| BCD Input | Decimal Output |
|---|---|
| 0000 | Y0 |
| 0001 | Y1 |
| 0010 | Y2 |
| 0011 | Y3 |
| 0100 | Y4 |
| 0101 | Y5 |
| 0110 | Y6 |
| 0111 | Y7 |
| 1000 | Y8 |
| 1001 | Y9 |

**Important:** BCD combinations 1010 through 1111 are invalid BCD digit representations.

These six combinations are often treated as don't-care conditions in BCD logic design.

## 4.3 BCD-to-7-Segment Decoder

A BCD-to-7-segment decoder converts a 4-bit BCD number into signals that display a decimal digit on a 7-segment display.

### What is a 7-Segment Display?

A 7-segment display contains seven LED segments:

- a
- b
- c
- d
- e
- f
- g

These segments are arranged to display decimal digits from 0 to 9.

### Segment Arrangement

```text
      a
    -----
 f |     | b
   |  g  |
    -----
 e |     | c
   |     |
    -----
      d
```

### Segment Table

The following table assumes an active-HIGH display (common-cathode type).

| Decimal | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

**Important Exam Facts:**

- A 7-segment display has 7 segments.
- Common Cathode: Logic 1 generally turns ON a segment.
- Common Anode: Logic 0 generally turns ON a segment.
- A BCD-to-7-segment decoder is used in digital clocks, calculators and electronic counters.

## 4.4 Decoder with Enable Input

Some decoders have an additional Enable (E) input.

The decoder operates only when the enable input is activated.

Example: 2-to-4 decoder with active-HIGH enable.

### Truth Table

| E | A1 | A0 | Active Output |
|---|---|---|---|
| 0 | X | X | None |
| 1 | 0 | 0 | Y0 |
| 1 | 0 | 1 | Y1 |
| 1 | 1 | 0 | Y2 |
| 1 | 1 | 1 | Y3 |

When E = 0, all outputs remain LOW.

When E = 1, normal decoding takes place.

---

# 5. Difference Between Encoder and Decoder

| Encoder | Decoder |
|---|---|
| Converts multiple inputs into binary code | Converts binary code into multiple outputs |
| Many-to-Fewer | Fewer-to-Many |
| Has more input lines | Has fewer input lines |
| Has fewer output lines | Has more output lines |
| Reduces the number of bits | Expands the number of output lines |
| Example: 8-to-3 | Example: 3-to-8 |
| Used in keyboard encoding | Used in memory address decoding |

### Easy Trick to Remember

- Encoder = Encoding = Binary representation.
- Decoder = Decoding = Activating the corresponding output.

---

# 6. Advanced Concepts

## 6.1 Cascading of Decoders

Cascading means connecting multiple smaller decoders to construct a larger decoder.

Example: Constructing a 4-to-16 decoder using 2-to-4 decoders.

A typical implementation uses:

- One 2-to-4 decoder in the first stage to decode the two most significant bits.
- Four 2-to-4 decoders in the second stage to decode the two least significant bits.
- The first-stage outputs enable the appropriate second-stage decoder.

Total:

\[
1+4=5
\]

Therefore, 5 decoders are required.

## 6.2 Implementing Boolean Functions Using Decoder

A decoder can implement Boolean functions using its output minterms and OR gates.

Example:

\[
F(A,B)=\overline{A}B+A\overline{B}
\]

This is an XOR function.

### Truth Table

| A | B | F |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The function is HIGH for input combinations 01 and 10.

Therefore:

\[
F(A,B)=\Sigma m(1,2)
\]

Using a 2-to-4 decoder:

\[
F=Y_1+Y_2
\]

Where Y1 and Y2 are the decoder's active-HIGH outputs.

## 6.3 Decoder as a Demultiplexer

A decoder with an enable input can function as a demultiplexer.

For example:

- A 2-to-4 decoder has 2 selection inputs and 4 outputs.
- Its Enable input can be used as the data input.
- When Enable = 1, the selected output becomes HIGH.
- When Enable = 0, all outputs become LOW.

Therefore, a decoder with an enable input can perform the function of a 1:4 DEMUX.

## 6.4 Priority Encoder vs Normal Encoder

Consider four inputs:

\[
D_3,D_2,D_1,D_0
\]

Normal encoder:
- Requires only one active input.
- Multiple HIGH inputs create ambiguity.

Priority encoder:
- Supports multiple active inputs.
- Selects the highest-priority active input.
- Often provides a Valid output signal.

---

# 7. Important Numerical Questions

## Q1. How many output lines are required for a 4-input encoder?

Solution:

\[
2^n=N
\]

\[
2^n=4
\]

\[
n=\log_2 4=2
\]

**Answer: 2 output lines.**

## Q2. How many output lines are present in a 16-to-4 encoder?

A 16-to-4 encoder has:
- 16 input lines
- 4 output lines

**Answer: 4 output lines.**

## Q3. How many output lines are present in a 5-to-32 decoder?

\[
N=2^n
\]

\[
N=2^5=32
\]

**Answer: 32 output lines.**

## Q4. How many input lines are required for a decoder having 64 output lines?

\[
n=\log_2 64
\]

\[
n=6
\]

**Answer: 6 input lines.**

## Q5. How many 2-to-4 decoders are required to construct a 4-to-16 decoder?

Using the cascading method:

\[
1+4=5
\]

**Answer: 5 decoders.**

## Q6. What is the binary output of an 8-to-3 encoder when input D5 is HIGH?

Decimal 5 in binary:

\[
5=(101)_2
\]

**Answer: 101.**

## Q7. In a 4-to-2 priority encoder, D3 and D1 are HIGH. What will be the output?

Assume D3 has the highest priority.

D3 has priority over D1.

\[
D_3=1 \Rightarrow Output=11
\]

**Answer: 11.**

---

# 8. Applications of Encoder and Decoder

## Applications of Encoder

1. Keyboard encoding.
2. Digital communication systems.
3. Data encoding in digital circuits.
4. Interrupt handling in processors.
5. Priority-based request handling.
6. Converting decimal inputs into binary codes.

## Applications of Decoder

1. Memory address decoding.
2. CPU instruction decoding.
3. BCD-to-7-segment display.
4. Digital clocks and calculators.
5. Display systems.
6. Selecting memory locations.
7. Digital control systems.

---

# 9. Difference Between MUX, DEMUX, Encoder and Decoder

| Feature | MUX | DEMUX | Encoder | Decoder |
|---|---|---|---|---|
| Function | Selects data | Distributes data | Binary encoding | Binary decoding |
| Input Lines | Multiple | One data input | Multiple | Fewer |
| Output Lines | One | Multiple | Fewer | Multiple |
| Operation | Many-to-One | One-to-Many | Many-to-Fewer | Fewer-to-Many |
| Example | 4:1 | 1:4 | 8:3 | 3:8 |
| Main Purpose | Data selection | Data distribution | Code generation | Code conversion |

---

# 10. Important MCQs – Bihar TRE Computer Science

## Q1. An encoder is a:

A. Sequential circuit  
B. Combinational circuit  
C. Memory circuit  
D. Arithmetic circuit  

**Answer: B. Combinational circuit**

Explanation: An encoder produces outputs based on the current input combinations.

## Q2. How many output lines are required for an 8-to-3 encoder?

A. 2  
B. 3  
C. 4  
D. 8  

**Answer: B. 3**

## Q3. A 3-to-8 decoder has how many input lines?

A. 2  
B. 3  
C. 4  
D. 8  

**Answer: B. 3**

## Q4. Which encoder handles multiple active inputs?

A. Binary encoder  
B. Priority encoder  
C. Decimal decoder  
D. BCD decoder  

**Answer: B. Priority encoder**

## Q5. Which circuit converts BCD into a seven-segment display signal?

A. Multiplexer  
B. Encoder  
C. BCD-to-7-segment decoder  
D. Demultiplexer  

**Answer: C. BCD-to-7-segment decoder**

## Q6. A decoder with 4 input lines has how many output lines?

A. 4  
B. 8  
C. 16  
D. 32  

**Answer: C. 16**

## Q7. Which of the following is an application of an encoder?

A. Memory address decoding  
B. Keyboard encoding  
C. Seven-segment display  
D. Instruction decoding  

**Answer: B. Keyboard encoding**

## Q8. Which of the following is an application of a decoder?

A. Keyboard encoding  
B. Priority encoding  
C. Memory address decoding  
D. Binary encoding  

**Answer: C. Memory address decoding**

## Q9. A BCD number requires how many bits?

A. 2  
B. 3  
C. 4  
D. 8  

**Answer: C. 4**

## Q10. How many invalid combinations are there in a 4-bit BCD representation?

A. 2  
B. 4  
C. 6  
D. 8  

**Answer: C. 6**

Explanation:

A 4-bit number has 16 possible combinations (0000–1111).

Valid BCD digits: 0000–1001 (10 combinations).

Invalid combinations:

\[
16-10=6
\]

## Q11. Which logic gate is commonly used to construct the outputs of a basic 4-to-2 encoder?

A. AND  
B. OR  
C. XOR  
D. NAND  

**Answer: B. OR**

## Q12. A priority encoder generates output based on:

A. Lowest input  
B. Highest-priority active input  
C. All active inputs  
D. Clock pulse  

**Answer: B. Highest-priority active input**

## Q13. A decoder with 5 input lines has how many outputs?

A. 16  
B. 24  
C. 32  
D. 64  

**Answer: C. 32**

## Q14. A common-cathode seven-segment display generally requires which logic level to turn ON a segment?

A. Logic 0  
B. Logic 1  
C. Both 0 and 1  
D. High impedance  

**Answer: B. Logic 1**

## Q15. Which device can work as a DEMUX when appropriately configured?

A. Encoder  
B. Decoder with Enable  
C. Half Adder  
D. Flip-Flop  

**Answer: B. Decoder with Enable**

---

# 11. Quick Revision Notes

| Topic | Important Fact |
|---|---|
| Encoder | Many-to-Fewer |
| Decoder | Fewer-to-Many |
| Encoder | Converts input into binary code |
| Decoder | Activates corresponding output |
| 4-to-2 Encoder | 4 inputs, 2 outputs |
| 8-to-3 Encoder | 8 inputs, 3 outputs |
| 2-to-4 Decoder | 2 inputs, 4 outputs |
| 3-to-8 Decoder | 3 inputs, 8 outputs |
| Priority Encoder | Handles multiple active inputs |
| BCD | 4 bits per decimal digit |
| BCD Valid Range | 0000 to 1001 |
| BCD Invalid Combinations | 6 |
| Seven-Segment Display | 7 segments |
| Common Cathode | Active HIGH |
| Common Anode | Active LOW |

## Important Formulas

### 1. Number of outputs in a decoder

\[
N=2^n
\]

### 2. Number of outputs in an encoder

\[
n=\log_2 N
\]

### 3. Number of possible combinations for n binary bits

\[
N=2^n
\]

### 4. Number of invalid BCD combinations

\[
16-10=6
\]

---

# 12. Recommended Study Sequence

After completing Encoder and Decoder, follow this order for Digital Electronics:

| No. | Topic | Importance |
|---:|---|---|
| 1 | Logic Gates | Very High |
| 2 | Boolean Algebra | Very High |
| 3 | K-Map | Very High |
| 4 | Multiplexer and Demultiplexer | Very High |
| 5 | Encoder and Decoder | Very High |
| 6 | Half Adder and Full Adder | Very High |
| 7 | Half Subtractor and Full Subtractor | High |
| 8 | SR Flip-Flop | Very High |
| 9 | JK Flip-Flop | Very High |
| 10 | D and T Flip-Flops | High |
| 11 | Counters | Very High |
| 12 | Registers | High |
