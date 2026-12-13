Below is the complete **Markdown (.md) format**. You can directly copy it into your notes or VS Code and save it as `Half_Adder_Full_Adder.md`.

# Half Adder and Full Adder – Digital Electronics

## 1. What is an Adder?

An **Adder** is a combinational logic circuit used to perform binary addition of binary numbers (0 and 1).

There are two main types of adders:

1. Half Adder
2. Full Adder

---

## 2. Half Adder

### Definition

A Half Adder is a combinational logic circuit that adds two single-bit binary inputs and produces two outputs:

- Sum (S)
- Carry (C)

### Inputs and Outputs

- Inputs: A and B
- Outputs: Sum (S) and Carry (C)

### Boolean Expressions

**Sum:**

[\
S = A \oplus B\
]

**Carry:**

[\
C = A \cdot B\
]

Where:

- XOR (⊕) = Exclusive OR gate
- AND (·) = AND gate

### Half Adder Logic Gates

A Half Adder uses two logic gates:

1. XOR gate – generates Sum.
2. AND gate – generates Carry.

### Half Adder Truth Table

| A | B | Sum (S) | Carry (C) |
| - | - | ------- | --------- |
| 0 | 0 | 0       | 0         |
| 0 | 1 | 1       | 0         |
| 1 | 0 | 1       | 0         |
| 1 | 1 | 0       | 1         |

### Working of Half Adder

| Binary Addition | Sum | Carry |
| --------------- | --- | ----- |
| 0 + 0           | 0   | 0     |
| 0 + 1           | 1   | 0     |
| 1 + 0           | 1   | 0     |
| 1 + 1           | 0   | 1     |

**Important:**

1 + 1 = 10 in binary.

Therefore:

- Sum = 0
- Carry = 1

---

## 3. Full Adder

### Definition

A Full Adder is a combinational logic circuit that adds three single-bit binary inputs and produces two outputs:

- Sum (S)
- Carry-out (Cout)

### Inputs and Outputs

- Inputs: A, B and Carry-in (Cin)
- Outputs: Sum (S) and Carry-out (Cout)

The additional Carry-in input is the main difference between a Half Adder and a Full Adder.

### Boolean Expressions

**Sum:**

[\
S = A \oplus B \oplus Cin\
]

**Carry-out:**

[\
Cout = AB + ACin + BCin\
]

Where:

- Cin = Carry input
- Cout = Carry output
- XOR = Exclusive OR
- AND = Logical AND
- OR = Logical OR

### Full Adder Logic Gates

A Full Adder can be implemented using:

- Two XOR gates
- Two AND gates
- One OR gate

### Full Adder Truth Table

| A | B | Cin | Sum | Cout |
| - | - | --- | --- | ---- |
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

### Working of Full Adder

**Example 1:**

Given:

A = 0, B = 1, Cin = 1

Binary addition:

0 + 1 + 1 = 10

Therefore:

- Sum = 0
- Carry-out = 1

**Example 2:**

Given:

A = 1, B = 1, Cin = 1

Binary addition:

1 + 1 + 1 = 11

Therefore:

- Sum = 1
- Carry-out = 1

---

## 4. Full Adder Using Two Half Adders

A Full Adder can be constructed using:

- Two Half Adders
- One OR gate

### Step 1: First Half Adder

Inputs: A and B

Sum:

[\
S1 = A \oplus B\
]

Carry:

[\
C1 = A \cdot B\
]

### Step 2: Second Half Adder

Inputs: S1 and Cin

Sum:

[\
S = S1 \oplus Cin\
]

Carry:

[\
C2 = S1 \cdot Cin\
]

### Step 3: OR Gate

Combine both carry outputs using an OR gate.

[\
Cout = C1 + C2\
]

Therefore:

[\
Cout = AB + (A \oplus B)Cin\
]

Equivalent expression:

[\
Cout = AB + ACin + BCin\
]

### Important Exam Point

A Full Adder requires two Half Adders and one OR gate.

---

## 5. Difference Between Half Adder and Full Adder

| Feature          | Half Adder    | Full Adder           |
| ---------------- | ------------- | -------------------- |
| Inputs           | 2             | 3                    |
| Outputs          | 2             | 2                    |
| Input variables  | A, B          | A, B, Cin            |
| Sum expression   | A XOR B       | A XOR B XOR Cin      |
| Carry expression | AB            | AB + ACin + BCin     |
| Carry input      | Not available | Available            |
| Truth table rows | 4             | 8                    |
| Complexity       | Simple        | More complex         |
| Construction     | XOR + AND     | Two Half Adders + OR |

---

## 6. Number of Truth Table Rows

The formula for calculating the number of rows in a truth table is:

[\
\boxed{Rows = 2^n}\
]

Where n = Number of input variables.

### Half Adder

Number of inputs = 2

[\
Rows = 2^2 = 4\
]

### Full Adder

Number of inputs = 3

[\
Rows = 2^3 = 8\
]

### Important Table

| Number of Inputs | Truth Table Rows |
| ---------------- | ---------------- |
| 1                | 2                |
| 2                | 4                |
| 3                | 8                |
| 4                | 16               |
| 5                | 32               |
| 6                | 64               |

---

## 7. Applications of Adders

### Half Adder Applications

1. Binary addition of two bits.
2. Arithmetic circuits.
3. Basic digital calculators.
4. Digital logic circuits.

### Full Adder Applications

1. CPU Arithmetic Logic Unit (ALU).
2. Binary addition of multiple-bit numbers.
3. Microprocessors.
4. Digital signal processing.
5. Ripple Carry Adder circuits.

---

## 8. Important Exam Points

### Half Adder

- Number of inputs = 2
- Number of outputs = 2
- Sum = XOR
- Carry = AND
- Truth table rows = 4
- Does not have Carry-in.

### Full Adder

- Number of inputs = 3
- Number of outputs = 2
- Sum = Three-input XOR
- Carry = Majority function
- Truth table rows = 8
- Can be constructed using two Half Adders and one OR gate.

---

## 9. Important MCQs – Bihar TRE Computer Science

### Q1. How many inputs does a Half Adder have?

A. 1\
B. 2\
C. 3\
D. 4

**Answer: B. 2**

Explanation: A Half Adder has two inputs A and B.

### Q2. Which gates are used in a Half Adder?

A. OR and NOT\
B. XOR and AND\
C. NAND and NOR\
D. XOR and OR

**Answer: B. XOR and AND**

Explanation: XOR produces Sum and AND produces Carry.

### Q3. What is the Sum expression of a Half Adder?

A. A + B\
B. A.B\
C. A XOR B\
D. A AND B

**Answer: C. A XOR B**

### Q4. How many rows are in a Full Adder truth table?

A. 2\
B. 4\
C. 8\
D. 16

**Answer: C. 8**

Explanation: A Full Adder has three inputs, so 2³ = 8 combinations.

### Q5. How many Half Adders are required to construct a Full Adder?

A. 1\
B. 2\
C. 3\
D. 4

**Answer: B. 2**

Explanation: Two Half Adders and one OR gate make a Full Adder.

### Q6. What is the Carry output when A=1, B=1 and Cin=1?

A. 0\
B. 1\
C. 10\
D. 11

**Answer: B. 1**

Explanation: 1 + 1 + 1 = 11 in binary. Carry = 1 and Sum = 1.

### Q7. Which gate combines the two carry outputs in a Full Adder constructed from Half Adders?

A. AND\
B. XOR\
C. OR\
D. NOT

**Answer: C. OR**

### Q8. A Full Adder has how many outputs?

A. 1\
B. 2\
C. 3\
D. 4

**Answer: B. 2**

Explanation: The two outputs are Sum and Carry-out.

---

## 10. Quick Revision

| Topic    | Half Adder | Full Adder         |
| -------- | ---------- | ------------------ |
| Inputs   | 2          | 3                  |
| Outputs  | 2          | 2                  |
| Sum      | XOR        | XOR                |
| Carry    | AND        | AND/OR combination |
| Rows     | 4          | 8                  |
| Carry-in | No         | Yes                |

**Most Important Formulas:**

Half Adder:

[\
S = A \oplus B\
]

[\
C = AB\
]

Full Adder:

[\
S = A \oplus B \oplus Cin\
]

[\
Cout = AB + ACin + BCin\
]

**Exam Tip:** Remember the truth tables, Boolean expressions, number of inputs, number of outputs and Full Adder construction using two Half Adders. These are important objective-question concepts for Bihar TRE Computer Science.
