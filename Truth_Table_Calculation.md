# Truth Table – Number of Rows and Boolean Functions

## 1. What is a Truth Table?

A Truth Table is a mathematical table used in Digital Electronics and Boolean Algebra to show all possible combinations of binary inputs and their corresponding outputs.

There are only two possible binary values:

- 0 = LOW = FALSE = OFF
- 1 = HIGH = TRUE = ON

## 2. Formula to Calculate Number of Rows

The formula to calculate the number of rows in a truth table is:

Number of Rows = 2^n

Where:

- n = Number of input variables.
- 2 = Each input has two possible values (0 and 1).

### Why do we use 2?

Because every input variable can have only two possible values:

- 0
- 1

Therefore, for every additional input, the number of combinations doubles.

---

## 3. Number of Rows for Different Inputs

| Number of Inputs (n) | Calculation | Number of Rows |
|---:|---:|---:|
| 1 | 2^1 | 2 |
| 2 | 2^2 | 4 |
| 3 | 2^3 | 8 |
| 4 | 2^4 | 16 |
| 5 | 2^5 | 32 |
| 6 | 2^6 | 64 |
| 7 | 2^7 | 128 |
| 8 | 2^8 | 256 |
| 9 | 2^9 | 512 |
| 10 | 2^10 | 1024 |

### Quick Revision Trick

Remember this sequence:

```text
2 → 4 → 8 → 16 → 32 → 64 → 128 → 256 → 512 → 1024
```

Every additional input doubles the number of rows.

---

## 4. Truth Table for One Input (A)

Number of inputs = 1

Calculation:

2^1=2

| A |
|---|
| 0 |
| 1 |

Total Rows = **2**

---

## 5. Truth Table for Two Inputs (A, B)

Number of inputs = 2

Calculation:

2^2=4

| A | B |
|---|---|
| 0 | 0 |
| 0 | 1 |
| 1 | 0 |
| 1 | 1 |

Total Rows = **4**

---

## 6. Truth Table for Three Inputs (A, B, C)

Number of inputs = 3

Calculation:

2^3=8

| A | B | C |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |
| 1 | 1 | 1 |

Total Rows = **8**

---

## 7. Truth Table for Four Inputs (A, B, C, D)

Number of inputs = 4

Calculation:

2^4=16

| A | B | C | D |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 |

Total Rows = **16**

---

## 8. How to Create a Truth Table Quickly?

For three inputs (A, B, C), follow this pattern:

| Variable | Pattern |
|---|---|
| A | 00001111 |
| B | 00110011 |
| C | 01010101 |

For four inputs (A, B, C, D):

| Variable | Pattern |
|---|---|
| A | 0000000011111111 |
| B | 0000111100001111 |
| C | 0011001100110011 |
| D | 0101010101010101 |

### Important Trick

For n inputs:

- First variable changes after every 2^(n-1) rows.
- Second variable changes after every 2^(n-2) rows.
- Last variable changes after every 1 row.

---

## 9. Number of Possible Boolean Functions

Another important formula:

Number of Boolean Functions=2^(2^n)

Where:

- n = Number of input variables.
- 2^n = Number of truth table rows.
- Each row can independently have output 0 or 1.

### Examples

| Variables | Truth Table Rows | Boolean Functions |
|---:|---:|---:|
| 1 | 2 | 2^2 = 4 |
| 2 | 4 | 2^4 = 16 |
| 3 | 8 | 2^8 = 256 |
| 4 | 16 | 2^16 = 65,536 |
| 5 | 32 | 2^32 = 4,294,967,296 |

### Important Difference

For 3 input variables:

**Number of Truth Table Rows:**

2^3=8

**Number of Boolean Functions:**

2^8=256

Remember:

- Number of rows = 2^n
- Number of Boolean functions = 2^(2^n)

---

## 10. Number of Minterms and Maxterms

For n Boolean variables:

Number of Minterms=2^n
Number of Maxterms=2^n

Example: For 3 variables A, B and C:

- Number of minterms = 8
- Number of maxterms = 8

### Minterms

A minterm is an AND product containing every variable exactly once, either complemented or uncomplemented.

For three variables:

```text
m0 = A'B'C'
m1 = A'B'C
m2 = A'BC'
m3 = A'BC
m4 = AB'C'
m5 = AB'C
m6 = ABC'
m7 = ABC
```

### Maxterms

A maxterm is an OR sum containing every variable exactly once.

For three variables, there are eight maxterms:

```text
M0 = A+B+C
M1 = A+B+C'
M2 = A+B'+C
M3 = A+B'+C'
M4 = A'+B+C
M5 = A'+B+C'
M6 = A'+B'+C
M7 = A'+B'+C'
```

---

## 11. Important Related Formulas

| Concept | Formula |
|---|---|
| Number of truth table rows | 2^n |
| Number of input combinations | 2^n |
| Number of Boolean functions | 2^(2^n) |
| Number of minterms | 2^n |
| Number of maxterms | 2^n |
| Number of variables for 16 rows | log2(16) = 4 |
| Number of variables for 32 rows | log2(32) = 5 |
| Number of variables for 64 rows | log2(64) = 6 |

---

## 12. Important MCQs for Bihar TRE

### Q1. How many rows are present in a truth table with 3 input variables?

A. 4  
B. 6  
C. 8  
D. 16

**Answer: C. 8**

Explanation:

2^3 = 8

### Q2. How many rows are present in a truth table with 5 input variables?

A. 16  
B. 25  
C. 32  
D. 64

**Answer: C. 32**

Explanation:

2^5 = 32

### Q3. How many input combinations are possible with 4 binary inputs?

A. 4  
B. 8  
C. 16  
D. 32

**Answer: C. 16**

### Q4. How many rows are present in a truth table with 6 inputs?

A. 16  
B. 32  
C. 64  
D. 128

**Answer: C. 64**

### Q5. How many Boolean functions are possible with 2 variables?

A. 4  
B. 8  
C. 16  
D. 32

**Answer: C. 16**

Explanation:

2^(2^2) = 2^4 = 16

### Q6. How many Boolean functions are possible with 3 variables?

A. 8  
B. 16  
C. 64  
D. 256

**Answer: D. 256**

Explanation:

2^(2^3) = 2^8 = 256

### Q7. A truth table has 128 rows. How many input variables are there?

A. 5  
B. 6  
C. 7  
D. 8

**Answer: C. 7**

Explanation:

2^7 = 128

### Q8. If a truth table has 16 rows, how many input variables are present?

A. 2  
B. 3  
C. 4  
D. 5

**Answer: C. 4**

Explanation:

2^4 = 16

### Q9. How many minterms are possible for 4 Boolean variables?

A. 4  
B. 8  
C. 16  
D. 32

**Answer: C. 16**

### Q10. How many maxterms are possible for 3 Boolean variables?

A. 4  
B. 8  
C. 16  
D. 32

**Answer: B. 8**

### Q11. How many Boolean functions are possible for one variable?

A. 2  
B. 4  
C. 8  
D. 16

**Answer: B. 4**

### Q12. How many rows are present in a truth table with 10 inputs?

A. 100  
B. 512  
C. 1024  
D. 2048

**Answer: C. 1024**

---

## 13. Quick Revision – Bihar TRE Exam

Remember these formulas:

1. Truth Table Rows = 2^n
2. Boolean Functions = 2^(2^n)
3. Number of Minterms = 2^n
4. Number of Maxterms = 2^n
5. Number of Variables = log2(Number of Rows)

### Important Values

| Inputs | Rows | Boolean Functions |
|---:|---:|---:|
| 1 | 2 | 4 |
| 2 | 4 | 16 |
| 3 | 8 | 256 |
| 4 | 16 | 65,536 |
| 5 | 32 | 4,294,967,296 |

### Final Exam Tip

Do not confuse these two formulas:

**If the question asks for the number of rows:**

2^n

**If the question asks for the number of Boolean functions:**
2^{2^n}
\]

These formulas are important for Digital Electronics and Boolean Algebra MCQs in Bihar TRE Computer Science (Class 11–12).
