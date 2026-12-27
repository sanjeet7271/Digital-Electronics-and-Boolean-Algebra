# Digital Electronics and Boolean Algebra

## Topic: Number Systems

## 1. What is a Number System?

A number system is a method of representing numbers using a set of
digits or symbols. In digital electronics and computer systems, the four
commonly used number systems are:

1.  Decimal Number System
2.  Binary Number System
3.  Octal Number System
4.  Hexadecimal Number System

The **base** (also called the **radix**) of a number system indicates
the number of distinct digits or symbols it uses.

## 2. Types of Number Systems

### 2.1 Decimal Number System (Base 10)

-   The decimal system is used in everyday life.
-   It has ten digits: `0` to `9`.
-   Its base is 10.

**Example:**

(245) base 10 = 2x10^2 + 4x10^1 + 5x2^0 = 200 + 40 + 5 = 245

### 2.2 Binary Number System (Base 2)

-   The binary system uses only two digits: `0` and `1`.
-   Its base is 2.
-   A binary digit is called a **bit**.
-   Computers use binary representation internally to process and store
    digital information.
-   One byte contains 8 bits.

**Example: Convert `1011₂` to decimal.**

(1011) base 2 = 1x2^3 + 0x2^2 + 1x2^1 + 1x2^0 = 8 + 0 + 2 + 1 = 11 (decimal)

### 2.3 Octal Number System (Base 8)

-   The octal system uses digits from `0` to `7`.
-   Its base is 8.
-   Each octal digit corresponds to exactly 3 binary bits.

**Example: Convert `157₈` to decimal.**

(1570) base 8 = 1x8^2 + 5x8^1 + 7x8^0 = 64 + 40 + 7 = 111 (decimal, i.e base 10)

### 2.4 Hexadecimal Number System (Base 16)

-   The hexadecimal system uses 16 symbols.
-   Its symbols are `0` to `9` and `A` to `F`.
-   The letters represent decimal values from 10 to 15.
-   Each hexadecimal digit corresponds to exactly 4 binary bits.

  Hexadecimal digit     Decimal value
  ------------------- ---------------
  A                                10
  B                                11
  C                                12
  D                                13
  E                                14
  F                                15


  In the Hexadecimal Number System (Base 16), alphabets A to F represent decimal values 10 to 15.
Alphabet	Decimal value	4-bit Binary	Hexadecimal
A	10	1010	A
B	11	1011	B
C	12	1100	C
D	13	1101	D
E	14	1110	E
F	15	1111	F
Complete hexadecimal representation:
0 1 2 3 4 5 6 7 8 9 A B C D E F
Decimal equivalent: 0 to 15

Remember:
- A = 10
- B = 11
- C = 12
- D = 13
- E = 14
- F = 15
Important: Hexadecimal uses 0–9 and A–F. It does not use G, H, I, etc.

**Example: Convert `2A₁₆` to decimal.**

(2A) base 16 = 2x16^1 + 10x16^0 = 32 + 10 = 42 (decimal)

## 3. Number System Conversion

Number conversion means expressing the same value in a different number
system.

### 3.1 Decimal to Binary

**Method:** Divide the decimal number repeatedly by 2. Record each
remainder and read the remainders from bottom to top.

**Example: Convert decimal 25 to binary.**

  Division     Quotient   Remainder
  ---------- ---------- -----------
  25 ÷ 2             12           1
  12 ÷ 2              6           0
  6 ÷ 2               3           0
  3 ÷ 2               1           1
  1 ÷ 2               0           1

Reading the remainders from bottom to top:

\[ 25\_{10} = 11001_2 \]

### 3.2 Binary to Decimal

Multiply each binary digit by its corresponding power of 2, starting
with (2\^0) at the rightmost position. Add the results.

**Example: Convert `11010₂` to decimal.**

\[ 11010_2 = 1(2\^4) + 1(2\^3) + 0(2\^2) + 1(2\^1) + 0(2\^0) \]

\[ = 16 + 8 + 0 + 2 + 0 = 26\_{10} \]

### 3.3 Binary to Octal

**Method:** Group binary digits into sets of 3, starting from the right.
Add leading zeros if necessary. Convert each group to its octal
equivalent.

**Example: Convert `110101₂` to octal.**

``` text
110 101
 6   5
```

\[ 110101_2 = 65_8 \]

### 3.4 Binary to Hexadecimal

**Method:** Group binary digits into sets of 4, starting from the right.
Add leading zeros if necessary. Convert each group to its hexadecimal
equivalent.

**Example: Convert `10101111₂` to hexadecimal.**

``` text
1010 1111
  A    F
```

\[ 10101111_2 = AF\_{16} \]

### 3.5 Octal to Binary

Convert each octal digit into its 3-bit binary equivalent.

**Example: Convert `57₈` to binary.**

-   `5` = `101`
-   `7` = `111`

\[ 57_8 = 101111_2 \]

### 3.6 Hexadecimal to Binary

Convert each hexadecimal digit into its 4-bit binary equivalent.

**Example: Convert `3B₁₆` to binary.**

-   `3` = `0011`
-   `B` = `1011`

\[ 3B\_{16} = 00111011_2 \]

## 4. Binary Arithmetic

Binary arithmetic follows the same general principles as decimal
arithmetic, but it uses only the digits 0 and 1.

### 4.1 Binary Addition

  Addition   Result
  ---------- ---------------------
  0 + 0      0
  0 + 1      1
  1 + 0      1
  1 + 1      10 (sum 0, carry 1)

**Example:**

``` text
   101
 + 011
 -----
  1000
```

### 4.2 Binary Subtraction

  Subtraction   Result
  ------------- --------------------------------------------
  0 − 0         0
  1 − 0         1
  1 − 1         0
  0 − 1         1 (with a borrow from the next higher bit)

**Example:**

``` text
   1010
 - 0011
 ------
   0111
```

### 4.3 Binary Multiplication

  Multiplication   Result
  ---------------- --------
  0 × 0            0
  0 × 1            0
  1 × 0            0
  1 × 1            1

**Example:**

``` text
    101
  ×  10
  -----
    000
   101
  -----
   1010
```

## 5. 1's Complement and 2's Complement

Complements are used in digital systems to represent signed binary
numbers and perform subtraction.

### 5.1 1's Complement

The 1's complement of a binary number is obtained by changing every `0`
to `1` and every `1` to `0`.

**Example:**

``` text
Original number:  101100
1's complement:   010011
```

### 5.2 2's Complement

The 2's complement is obtained by adding 1 to the 1's complement.

**Steps:** 1. Find the 1's complement by inverting every bit. 2. Add
binary `1` to the result.

**Example: Find the 2's complement of `101100`.**

``` text
Original number:  101100
1's complement:   010011
                  +    1
                  ------
2's complement:   010100
```

### 5.3 Important Signed-Binary Facts

-   In the common signed 2's-complement representation, the most
    significant bit (MSB) is `0` for non-negative values and `1` for
    negative values.
-   The MSB is the leftmost bit.
-   The least significant bit (LSB) is the rightmost bit.
-   For an (n)-bit 2's-complement number, the representable range is:

\[ -2\^{n-1} `\text{ to }`{=tex} 2\^{n-1}-1 \]

## 6. Comparison of Number Systems

  Number system     Base Digits or symbols     Binary bits per digit
  --------------- ------ ------------------- -----------------------
  Decimal             10 0--9                                    ---
  Binary               2 0, 1                                      1
  Octal                8 0--7                                      3
  Hexadecimal         16 0--9, A--F                                4

## 7. Important Points to Remember

-   Binary has base 2 and uses digits `0` and `1`.
-   Octal has base 8 and uses digits `0` to `7`.
-   Decimal has base 10 and uses digits `0` to `9`.
-   Hexadecimal has base 16 and uses digits `0` to `9` and `A` to `F`.
-   One byte contains 8 bits.
-   One octal digit represents 3 binary bits.
-   One hexadecimal digit represents 4 binary bits.
-   1's complement is obtained by inverting all bits.
-   2's complement is obtained by adding 1 to the 1's complement.
-   Most modern computers use 2's complement to represent signed
    integers.
-   The MSB is the leftmost bit; the LSB is the rightmost bit.

## 8. Exam Preparation Focus

For the Bihar Computer Science Teacher examination (Class 11--12), focus
on:

1.  Understanding the base and allowed digits of each number system.
2.  Converting decimal, binary, octal and hexadecimal numbers.
3.  Binary addition, subtraction and multiplication.
4.  Finding 1's complement and 2's complement.
5.  Understanding bits, bytes, MSB and LSB.
6.  Learning the relationship between binary, octal and hexadecimal
    representations.

Practise conversion problems step by step and check each result by
converting it back to the original number system.
