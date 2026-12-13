# Boolean Algebra – Complete Notes
## Bihar TRE 4.0 | Computer Science (Class 11–12)

## 1. Introduction to Boolean Algebra

Boolean Algebra is a branch of mathematics that deals with logical operations and binary variables.

It was introduced by **George Boole**.

In Boolean Algebra, variables can have only two possible values:

- `0` = False / OFF / LOW
- `1` = True / ON / HIGH

Unlike ordinary algebra, which uses many numerical values, Boolean Algebra uses only two values.

### Example

Let:
- A = 1
- B = 0

Then:
- A AND B = 0
- A OR B = 1
- NOT A = 0

### Applications of Boolean Algebra

1. Digital circuit design.
2. Logic gate implementation.
3. CPU and ALU design.
4. Computer memory circuits.
5. Switching circuits.
6. Control systems.
7. Digital communication systems.
8. Data processing.

---

## 2. Basic Boolean Operators

There are three fundamental Boolean operators:

1. AND
2. OR
3. NOT

### 2.1 AND Operation (Multiplication)

The AND operation produces output 1 only when all inputs are 1.

**Symbol:** `.` or `∧`

**Expression:**

```text
Y = A.B
```

**Truth Table:**

| A | B | Y = A.B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Examples:

```text
1.1 = 1
1.0 = 0
0.1 = 0
0.0 = 0
```

**Remember:** AND means ALL conditions must be TRUE.

### 2.2 OR Operation (Addition)

The OR operation produces output 1 when at least one input is 1.

**Symbol:** `+` or `∨`

**Expression:**

```text
Y = A+B
```

**Truth Table:**

| A | B | Y = A+B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Examples:

```text
0+0 = 0
1+0 = 1
0+1 = 1
1+1 = 1
```

**Remember:** OR means ANY ONE condition can be TRUE.

### 2.3 NOT Operation (Complement)

The NOT operation reverses the input value.

**Symbol:** `¯` or `!`

**Expression:**

```text
Y = A'
```

**Truth Table:**

| A | Y = NOT A |
|---|---|
| 0 | 1 |
| 1 | 0 |

Examples:

```text
NOT 0 = 1
NOT 1 = 0
```

**Remember:** NOT means opposite or complement.

---

## 3. Other Important Boolean Operators

### 3.1 NAND Operation

NAND means NOT AND.

It is the complement of the AND operation.

**Expression:**

```text
Y = (A.B)'
```

**Truth Table:**

| A | B | A.B | NAND |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

Output is 0 only when both inputs are 1.

### 3.2 NOR Operation

NOR means NOT OR.

It is the complement of the OR operation.

**Expression:**

```text
Y = (A+B)'
```

**Truth Table:**

| A | B | A+B | NOR |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |

Output is 1 only when both inputs are 0.

### 3.3 XOR Operation (Exclusive OR)

XOR produces output 1 when both inputs are different.

**Symbol:** `⊕`

**Expression:**

```text
Y = A XOR B
```

**Truth Table:**

| A | B | XOR |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Remember:** XOR means inputs must be DIFFERENT.

### 3.4 XNOR Operation

XNOR is the complement of XOR.

It produces output 1 when both inputs are the same.

**Expression:**

```text
Y = (A XOR B)'
```

**Truth Table:**

| A | B | XNOR |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Remember:** XNOR means inputs must be SAME.

---

## 4. Important Laws of Boolean Algebra

These laws are very important for competitive examinations.

### 4.1 Identity Law

```text
A + 0 = A
A . 1 = A
```

Explanation:
- OR with 0 does not change the value.
- AND with 1 does not change the value.

### 4.2 Null or Domination Law

```text
A + 1 = 1
A . 0 = 0
```

Explanation:
- OR with 1 always produces 1.
- AND with 0 always produces 0.

### 4.3 Idempotent Law

```text
A + A = A
A . A = A
```

Example:

```text
1 + 1 = 1
0 . 0 = 0
```

Important: Boolean addition is not ordinary arithmetic addition.

### 4.4 Complement Law

```text
A + A' = 1
A . A' = 0
```

Explanation:

A variable and its complement always have opposite values.

### 4.5 Involution Law (Double Complement)

```text
(A')' = A
```

Example:

```text
If A = 1:

(A')' = 1
```

### 4.6 Commutative Law

Changing the order of variables does not change the result.

**OR:**

```text
A + B = B + A
```

**AND:**

```text
A . B = B . A
```

### 4.7 Associative Law

Changing the grouping of variables does not change the result.

**OR:**

```text
(A+B)+C = A+(B+C)
```

**AND:**

```text
(A.B).C = A.(B.C)
```

### 4.8 Distributive Law

Boolean Algebra has two distributive laws.

**First:**

```text
A.(B+C) = A.B + A.C
```

**Second:**

```text
A+(B.C) = (A+B).(A+C)
```

### 4.9 Absorption Law

Very important for simplification.

**First:**

```text
A + A.B = A
```

**Second:**

```text
A.(A+B) = A
```

The additional term does not change the result because A already covers it.

---

## 5. De Morgan's Theorems

De Morgan's Theorems are among the most important concepts in Boolean Algebra.

There are two main theorems.

### First De Morgan's Theorem

The complement of OR is equal to AND of the complements.

```text
(A+B)' = A'.B'
```

Example:

If A = 1 and B = 0:

Left side:

```text
(A+B)' = (1+0)' = 1' = 0
```

Right side:

```text
A'.B' = 1'.0' = 0.1 = 0
```

Both sides are equal.

### Second De Morgan's Theorem

The complement of AND is equal to OR of the complements.

```text
(A.B)' = A'+B'
```

Example:

If A = 1 and B = 1:

Left side:

```text
(A.B)' = (1.1)' = 1' = 0
```

Right side:

```text
A'+B' = 1'+1' = 0+0 = 0
```

Both sides are equal.

**Easy trick to remember:**

- AND changes to OR.
- OR changes to AND.
- Every variable gets complemented.

---

## 6. Principle of Duality

The Principle of Duality states that if a Boolean expression is valid, its dual expression is also valid.

To obtain the dual:

1. Replace `+` with `.`
2. Replace `.` with `+`
3. Replace `0` with `1`
4. Replace `1` with `0`
5. Variables remain unchanged.

Example:

Original identity:

```text
A + 0 = A
```

Dual:

```text
A . 1 = A
```

Both are valid Boolean identities.

---

## 7. Boolean Algebra Truth Tables

Truth tables show all possible input combinations and their corresponding outputs.

### Formula

```text
Number of rows = 2^n
```

Where:
- n = Number of input variables.

| Number of Inputs | Calculation | Number of Rows |
|---|---|---|
| 1 | 2^1 | 2 |
| 2 | 2^2 | 4 |
| 3 | 2^3 | 8 |
| 4 | 2^4 | 16 |
| 5 | 2^5 | 32 |
| 6 | 2^6 | 64 |
| 8 | 2^8 | 256 |

### Example: Three Input Variables

For three inputs A, B, C:

```text
Number of rows = 2^3 = 8
```

Truth Table:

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

---

## 8. Simplification of Boolean Expressions

Boolean Algebra is used to simplify complex logical expressions.

Simplification reduces the number of gates required in a digital circuit.

### Example 1

Simplify:

```text
A + A.B
```

Using Absorption Law:

```text
A + A.B = A
```

**Answer: A**

### Example 2

Simplify:

```text
A.(A+B)
```

Using Absorption Law:

```text
A.(A+B) = A
```

**Answer: A**

### Example 3

Simplify:

```text
A + A'.B
```

Using distributive law:

```text
= (A+A').(A+B)
```

Using complement law:

```text
= 1.(A+B)
```

Using identity law:

```text
= A+B
```

**Answer: A+B**

### Example 4

Simplify:

```text
A.B + A.B'
```

Taking A common:

```text
= A.(B+B')
```

Using complement law:

```text
= A.1
```

Therefore:

```text
= A
```

**Answer: A**

---

## 9. SOP and POS Forms

These are important concepts in digital electronics.

### 9.1 SOP – Sum of Products

SOP means Sum of Products.

It is an OR operation of multiple AND terms.

Example:

```text
Y = A.B + A'.C
```

Here:
- A.B is a product term.
- A'.C is another product term.
- Both terms are connected using OR.

SOP is also called the AND-OR form.

### 9.2 POS – Product of Sums

POS means Product of Sums.

It is an AND operation of multiple OR terms.

Example:

```text
Y = (A+B).(A'+C)
```

Here:
- A+B is a sum term.
- A'+C is another sum term.
- Both terms are connected using AND.

POS is also called the OR-AND form.

### SOP vs POS

| SOP | POS |
|---|---|
| Sum of Products | Product of Sums |
| AND followed by OR | OR followed by AND |
| Uses minterms in canonical form | Uses maxterms in canonical form |
| Based on truth table output 1 rows | Based on truth table output 0 rows |

---

## 10. Minterms and Maxterms

### 10.1 Minterm

A minterm is an AND term in which every variable appears exactly once, either in normal or complemented form.

For two variables A and B:

| A | B | Minterm |
|---|---|---|
| 0 | 0 | A'.B' |
| 0 | 1 | A'.B |
| 1 | 0 | A.B' |
| 1 | 1 | A.B |

Minterms are represented by:

```text
m0, m1, m2, m3
```

### 10.2 Maxterm

A maxterm is an OR term in which every variable appears exactly once, either in normal or complemented form.

| A | B | Maxterm |
|---|---|---|
| 0 | 0 | A+B |
| 0 | 1 | A+B' |
| 1 | 0 | A'+B |
| 1 | 1 | A'+B' |

Maxterms are represented by:

```text
M0, M1, M2, M3
```

---

## 11. Karnaugh Map (K-Map)

A Karnaugh Map is a graphical method used to simplify Boolean expressions.

It reduces complex Boolean expressions into simpler forms.

### Common K-Maps

| Variables | Number of Cells |
|---|---|
| 2-variable K-Map | 4 |
| 3-variable K-Map | 8 |
| 4-variable K-Map | 16 |
| 5-variable K-Map | 32 |

### Rules of K-Map

1. Group adjacent 1s for SOP simplification.
2. Group adjacent 0s for POS simplification.
3. Groups must contain 1, 2, 4, 8, or 16 cells.
4. Groups should be as large as possible.
5. Overlapping is allowed when helpful.
6. Diagonal cells are not adjacent.
7. Opposite edges are considered adjacent.

### Advantages of K-Map

- Simplifies Boolean expressions.
- Reduces the number of logic gates.
- Reduces circuit complexity.
- Helps design efficient digital circuits.

---

## 12. Applications of Boolean Algebra

Boolean Algebra is widely used in computer science and electronics.

1. Digital circuit design.
2. Logic gate implementation.
3. CPU and ALU design.
4. Computer memory circuits.
5. Switching circuits.
6. Control systems.
7. Data processing.
8. Digital communication systems.

---

## 13. Important Boolean Algebra Formulas – Quick Revision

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
| Involution | (A')' = A |
| Commutative | A + B = B + A |
| Commutative | A . B = B . A |
| Absorption | A + A.B = A |
| Absorption | A.(A+B) = A |
| De Morgan | (A+B)' = A'.B' |
| De Morgan | (A.B)' = A'+B' |

---

## 14. Important MCQs for Bihar TRE 4.0

### Q1. Who is known as the father of Boolean Algebra?

A. Isaac Newton  
B. George Boole  
C. Charles Babbage  
D. Alan Turing

**Answer: B. George Boole**

### Q2. What is the value of A + 0?

A. 0  
B. 1  
C. A  
D. A'

**Answer: C. A**

### Q3. What is the value of A . 0?

A. A  
B. 1  
C. 0  
D. A'

**Answer: C. 0**

### Q4. What is A + A' equal to?

A. 0  
B. 1  
C. A  
D. A'

**Answer: B. 1**

### Q5. Which gate produces output 1 only when both inputs are different?

A. AND  
B. OR  
C. XOR  
D. XNOR

**Answer: C. XOR**

### Q6. How many rows are there in a truth table with 4 input variables?

A. 4  
B. 8  
C. 12  
D. 16

**Answer: D. 16**

### Q7. Which law states that A + AB = A?

A. Identity Law  
B. Absorption Law  
C. Associative Law  
D. Complement Law

**Answer: B. Absorption Law**

### Q8. What is the complement of A.B?

A. A'.B'  
B. A'+B'  
C. A+B  
D. A.B

**Answer: B. A'+B'**

### Q9. Which gate is called a universal gate?

A. XOR  
B. AND  
C. NAND  
D. NOT

**Answer: C. NAND**

**Note:** NOR is also a universal gate.

### Q10. SOP stands for:

A. Sum of Products  
B. Sequence of Products  
C. Sum of Powers  
D. System of Processing

**Answer: A. Sum of Products**

---

## 15. Important Topics to Revise for Bihar TRE 4.0

Focus on these topics:

1. Boolean Algebra definition and basic concepts.
2. AND, OR and NOT operations.
3. NAND, NOR, XOR and XNOR gates.
4. Truth tables and number of rows calculation.
5. All Boolean Algebra laws.
6. De Morgan's Theorems.
7. Principle of Duality.
8. Simplification of Boolean expressions.
9. SOP and POS forms.
10. Minterms and Maxterms.
11. Karnaugh Map (K-Map).
12. Applications of Boolean Algebra.

**Preparation Tip:** Master Boolean laws, De Morgan's theorems, truth tables and expression simplification before moving to K-Map numerical problems.

---

# 16. Karnaugh Map (K-Map) – Detailed Explanation with Solved Examples

## 16.1 What is a Karnaugh Map?

A Karnaugh Map (K-Map) is a graphical technique used to simplify Boolean expressions.

It helps reduce the number of variables and logic gates required to implement a digital circuit.

K-Map was introduced by **Maurice Karnaugh in 1953**.

### Advantages of K-Map

1. Simplifies complex Boolean expressions.
2. Reduces the number of logic gates.
3. Reduces circuit complexity.
4. Saves hardware cost.
5. Makes digital circuit design easier.

## 16.2 Number of Cells in K-Map

The number of cells in a K-Map depends on the number of variables.

Formula:

```text
Number of cells = 2^n
```

Where n = Number of variables.

| Number of Variables | Number of Cells | K-Map Structure |
|---|---:|---|
| 2 Variables | 4 | 2 × 2 |
| 3 Variables | 8 | 2 × 4 |
| 4 Variables | 16 | 4 × 4 |
| 5 Variables | 32 | Two 4 × 4 maps |
| 6 Variables | 64 | Four 4 × 4 maps |

## 16.3 Important K-Map Rules

Remember these rules before solving numerical problems.

1. For SOP simplification, group adjacent 1s.
2. For POS simplification, group adjacent 0s.
3. Groups must contain powers of 2:
   - 1 cell
   - 2 cells
   - 4 cells
   - 8 cells
   - 16 cells
4. Always try to make the largest possible groups.
5. Diagonal cells cannot be grouped.
6. The first and last columns are adjacent.
7. The first and last rows are adjacent.
8. Overlapping groups are allowed.
9. Every required 1 (for SOP) or 0 (for POS) must be covered.
10. A group can wrap around the edges of a K-Map.

### Important Shortcut

| Group Size | Variables Eliminated |
|---|---:|
| 1 cell | 0 |
| 2 cells | 1 |
| 4 cells | 2 |
| 8 cells | 3 |
| 16 cells | 4 |

**Formula:**

```text
Number of remaining variables = n - log2(group size)
```

For example, in a 4-variable K-Map:

- Group of 2: 3 variables remain.
- Group of 4: 2 variables remain.
- Group of 8: 1 variable remains.
- Group of 16: 0 variables remain.

---

# 17. Two-Variable K-Map

A two-variable K-Map contains 4 cells.

Variables: A and B.

### K-Map Structure

| A \ B | 0 | 1 |
|---|---|---|
| 0 | m0 | m1 |
| 1 | m2 | m3 |

Minterms:

| A | B | Minterm |
|---|---|---|
| 0 | 0 | A'B' |
| 0 | 1 | A'B |
| 1 | 0 | AB' |
| 1 | 1 | AB |

## Solved Example 1: Two-Variable K-Map

Simplify:

```text
F(A,B) = Σm(1,3)
```

### Step 1: Identify the minterms

The expression contains minterms 1 and 3.

| Minterm | A | B |
|---|---|---|
| m1 | 0 | 1 |
| m3 | 1 | 1 |

### Step 2: Fill the K-Map

| A \ B | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 1 |

### Step 3: Make groups

Group the two adjacent 1s in the second column.

### Step 4: Identify the common variable

For both cells:

- A changes from 0 to 1.
- B remains 1.

Therefore, A is eliminated and B remains.

### Final Answer

```text
F = B
```

**Explanation:** Whenever B = 1, the output is 1, regardless of A.

---

## Solved Example 2: Two-Variable K-Map

Simplify:

```text
F(A,B) = Σm(0,1)
```

### Step 1: Fill the K-Map

| A \ B | 0 | 1 |
|---|---|---|
| 0 | 1 | 1 |
| 1 | 0 | 0 |

### Step 2: Make groups

Group the two adjacent 1s in the first row.

### Step 3: Identify the common variable

- A remains 0.
- B changes from 0 to 1.

Therefore, A' remains.

### Final Answer

```text
F = A'
```

---

# 18. Three-Variable K-Map

A three-variable K-Map contains 8 cells.

Variables: A, B and C.

The K-Map has 2 rows and 4 columns.

### K-Map Structure

The column order follows Gray code:

```text
00, 01, 11, 10
```

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | m0 | m1 | m3 | m2 |
| 1 | m4 | m5 | m7 | m6 |

**Important:** Gray code changes only one bit between adjacent columns.

## Solved Example 3: Three-Variable K-Map

Simplify:

```text
F(A,B,C) = Σm(1,3,5,7)
```

### Step 1: Identify the minterms

| Minterm | A | B | C |
|---|---|---|---|
| m1 | 0 | 0 | 1 |
| m3 | 0 | 1 | 1 |
| m5 | 1 | 0 | 1 |
| m7 | 1 | 1 | 1 |

### Step 2: Fill the K-Map

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 |

### Step 3: Make groups

Make one group of four 1s in columns 01 and 11.

### Step 4: Identify the common variable

- A changes.
- B changes.
- C remains 1.

Therefore, A and B are eliminated.

### Final Answer

```text
F = C
```

---

## Solved Example 4: Three-Variable K-Map

Simplify:

```text
F(A,B,C) = Σm(0,2,4,6)
```

### Step 1: Identify the minterms

| Minterm | A | B | C |
|---|---|---|---|
| m0 | 0 | 0 | 0 |
| m2 | 0 | 1 | 0 |
| m4 | 1 | 0 | 0 |
| m6 | 1 | 1 | 0 |

### Step 2: Fill the K-Map

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |

### Step 3: Make groups

Make a group of four 1s using the first and last columns.

Remember: The first and last columns are adjacent.

### Step 4: Identify the common variable

- A changes.
- B changes.
- C remains 0.

Therefore, the remaining variable is C'.

### Final Answer

```text
F = C'
```

**Important Exam Point:** The first and last columns of a K-Map are adjacent because of wraparound adjacency.

---

## Solved Example 5: Three-Variable K-Map with Two Groups

Simplify:

```text
F(A,B,C) = Σm(0,1,2,3,6,7)
```

### Step 1: Fill the K-Map

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |

### Step 2: Make groups

Group 1: Four 1s in the first row.

Group 2: Four 1s in columns 11 and 10, covering both rows.

### Step 3: Simplify Group 1

In the first row:

- A = 0 remains constant.
- B and C change.

Therefore:

```text
Group 1 = A'
```

### Step 4: Simplify Group 2

In columns 11 and 10:

- A changes.
- B = 1 remains constant.
- C changes.

Therefore:

```text
Group 2 = B
```

### Final Answer

```text
F = A' + B
```

---

# 19. Four-Variable K-Map

A four-variable K-Map contains 16 cells.

Variables: A, B, C and D.

It has 4 rows and 4 columns.

Both row and column labels follow Gray code:

```text
00, 01, 11, 10
```

### K-Map Structure

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | m0 | m1 | m3 | m2 |
| 01 | m4 | m5 | m7 | m6 |
| 11 | m12 | m13 | m15 | m14 |
| 10 | m8 | m9 | m11 | m10 |

## Solved Example 6: Four-Variable K-Map

Simplify:

```text
F(A,B,C,D) = Σm(0,1,2,3,8,9,10,11)
```

### Step 1: Identify the minterms

The expression contains:

```text
0,1,2,3,8,9,10,11
```

### Step 2: Fill the K-Map

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 1 | 1 |
| 01 | 0 | 0 | 0 | 0 |
| 11 | 0 | 0 | 0 | 0 |
| 10 | 1 | 1 | 1 | 1 |

### Step 3: Make groups

Make one group of eight 1s using the first and last rows.

### Step 4: Identify common variables

- A changes.
- B remains 0.
- C changes.
- D changes.

Only B remains constant at 0.

### Final Answer

```text
F = B'
```

---

## Solved Example 7: Four-Variable K-Map with Two Groups

Simplify:

```text
F(A,B,C,D) = Σm(0,2,5,7,8,10,13,15)
```

### Step 1: Fill the K-Map

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 0 | 1 | 1 | 0 |
| 11 | 0 | 1 | 1 | 0 |
| 10 | 1 | 0 | 0 | 1 |

### Step 2: Make groups

Group 1: Four corner cells:

```text
m0, m2, m8, m10
```

Group 2: Four middle cells:

```text
m5, m7, m13, m15
```

### Step 3: Simplify Group 1

For the corner cells:

- A changes.
- B = 0 remains constant.
- C changes.
- D = 0 remains constant.

Therefore:

```text
Group 1 = B'D'
```

### Step 4: Simplify Group 2

For the middle cells:

- A changes.
- B = 1 remains constant.
- C changes.
- D = 1 remains constant.

Therefore:

```text
Group 2 = BD
```

### Final Answer

```text
F = B'D' + BD
```

This is equivalent to:

```text
F = B XNOR D
```

---

# 20. POS Simplification Using K-Map

In SOP, we group 1s.

In POS, we group 0s.

### Important Rules

| SOP | POS |
|---|---|
| Group 1s | Group 0s |
| Use minterms | Use maxterms |
| AND terms connected by OR | OR terms connected by AND |
| Output 1 cells are grouped | Output 0 cells are grouped |

## Solved Example 8: Three-Variable POS

Simplify:

```text
F(A,B,C) = ΠM(0,2,4,6)
```

### Step 1: Fill the K-Map

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 |

### Step 2: Group the zeros

Group the four zeros in the first and last columns.

### Step 3: Identify common variables

- A changes.
- B changes.
- C = 0 remains constant.

For POS, a variable that remains 0 appears in normal form.

Therefore:

```text
F = C
```

**Final Answer:**

```text
F = C
```

---

# 21. Don't Care Conditions in K-Map

Sometimes a Boolean function has input combinations for which the output does not matter.

These are called Don't Care Conditions.

Symbol:

```text
X
```

or

```text
d
```

### Why are Don't Care Conditions Used?

They help make larger groups and simplify Boolean expressions.

### Important Rules

1. Don't care cells can be treated as either 0 or 1.
2. Use them only when they help simplify the expression.
3. They do not have to be included in a group.
4. They cannot be grouped alone unless useful for simplification.

## Solved Example 9: Don't Care Condition

Simplify:

```text
F(A,B,C) = Σm(1,3,7) + d(5)
```

### Step 1: Fill the K-Map

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | X | 1 | 0 |

### Step 2: Group the cells

Treat the Don't Care cell m5 as 1.

Make a group of four cells:

```text
m1, m3, m5, m7
```

### Step 3: Identify common variable

- A changes.
- B changes.
- C remains 1.

### Final Answer

```text
F = C
```

Without using the Don't Care condition, the simplified result would be less simple.

---

# 22. Important K-Map Shortcuts for Examinations

| Group Size | Variables Eliminated |
|---|---:|
| 1 | 0 |
| 2 | 1 |
| 4 | 2 |
| 8 | 3 |
| 16 | 4 |

### Remember These Points

1. Always use Gray code ordering: `00, 01, 11, 10`.
2. Never group diagonal cells.
3. First and last columns are adjacent.
4. First and last rows are adjacent.
5. Larger groups produce simpler expressions.
6. Overlapping is allowed.
7. In SOP, group 1s.
8. In POS, group 0s.
9. Use Don't Care conditions only when beneficial.
10. A group of all 1s gives output 1.

---

# 23. Important K-Map MCQs for Bihar TRE 4.0

### Q1. Who introduced the Karnaugh Map?

A. George Boole  
B. Maurice Karnaugh  
C. Charles Babbage  
D. Alan Turing

**Answer: B. Maurice Karnaugh**

### Q2. How many cells are present in a 3-variable K-Map?

A. 2  
B. 4  
C. 8  
D. 16

**Answer: C. 8**

### Q3. How many cells are present in a 4-variable K-Map?

A. 4  
B. 8  
C. 16  
D. 32

**Answer: C. 16**

### Q4. Which groups are allowed in a K-Map?

A. 3, 5, 7  
B. 1, 2, 4, 8, 16  
C. 2, 3, 6, 9  
D. 5, 10, 15

**Answer: B. 1, 2, 4, 8, 16**

### Q5. In SOP simplification, which cells are grouped?

A. 0s  
B. 1s  
C. Both always  
D. None

**Answer: B. 1s**

### Q6. In POS simplification, which cells are grouped?

A. 0s  
B. 1s  
C. Both always  
D. None

**Answer: A. 0s**

### Q7. What is the Gray code sequence used in a 4-variable K-Map?

A. 00, 01, 10, 11  
B. 00, 10, 01, 11  
C. 00, 01, 11, 10  
D. 11, 00, 01, 10

**Answer: C. 00, 01, 11, 10**

### Q8. A group of 8 cells in a 4-variable K-Map eliminates how many variables?

A. 1  
B. 2  
C. 3  
D. 4

**Answer: C. 3**

### Q9. Can the first and last columns of a K-Map be grouped?

A. Yes  
B. No  
C. Only diagonally  
D. Only in a 2-variable K-Map

**Answer: A. Yes**

### Q10. What is the purpose of Don't Care conditions?

A. Increase circuit complexity  
B. Reduce input variables  
C. Help simplify Boolean expressions  
D. Increase the number of gates

**Answer: C. Help simplify Boolean expressions**

---

# 24. Practice Questions – Solve Yourself

### Q1. Simplify using a 2-variable K-Map:

```text
F(A,B) = Σm(0,2)
```

### Q2. Simplify using a 2-variable K-Map:

```text
F(A,B) = Σm(2,3)
```

### Q3. Simplify using a 3-variable K-Map:

```text
F(A,B,C) = Σm(0,1,4,5)
```

### Q4. Simplify using a 3-variable K-Map:

```text
F(A,B,C) = Σm(2,3,6,7)
```

### Q5. Simplify using a 4-variable K-Map:

```text
F(A,B,C,D) = Σm(0,1,4,5,8,9,12,13)
```

### Q6. Simplify using a 4-variable K-Map:

```text
F(A,B,C,D) = Σm(3,7,11,15)
```

---

# 25. Final Revision – K-Map

| Topic | Important Point |
|---|---|
| K-Map | Graphical Boolean simplification |
| 2 variables | 4 cells |
| 3 variables | 8 cells |
| 4 variables | 16 cells |
| Gray Code | 00, 01, 11, 10 |
| SOP | Group 1s |
| POS | Group 0s |
| Grouping | Powers of 2 |
| Don't Care | X |
| Largest Group | Best simplification |
| Edge Grouping | Allowed |
| Diagonal Grouping | Not allowed |

**Preparation Tip for Bihar TRE 4.0:** Practise 2-variable and 3-variable K-Maps first. Then move to 4-variable K-Maps, POS simplification and Don't Care conditions. Focus on identifying common variables in each group, as this is the most important step in solving K-Map questions.
