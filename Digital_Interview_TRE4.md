# Digital Electronics & Boolean Algebra — TRE 4 Interview Notes

Point-wise revision of the concepts and formulas covered in this repository's Markdown notes.

## 1. Number Systems

- A base-\(b\) number uses digits from \(0\) to \(b-1\). Common bases:
  - Decimal: base 10, digits 0–9.
  - Binary: base 2, digits 0 and 1; one binary digit is a bit.
  - Octal: base 8, digits 0–7.
  - Hexadecimal: base 16, digits 0–9 and A–F, where A=10 through F=15.
- One byte is 8 bits. Each octal digit corresponds to 3 bits; each hexadecimal digit corresponds to 4 bits.
- Positional-value formula:
  \[
  (d_k\ldots d_0.d_{-1}\ldots)_b=\sum_i d_i b^i
  \]
- Convert base \(b\) to decimal by multiplying each digit by its positional power and adding.
- Convert a decimal integer to base \(b\) by repeated division by \(b\); read remainders bottom to top.
- Convert a decimal fraction by repeatedly multiplying its fractional part by \(b\); read the integer parts in order.
- Binary to octal: group bits in 3s; binary to hexadecimal: group bits in 4s. Group integer bits right-to-left and fractional bits left-to-right; pad with zeros as needed.
- Octal to binary: replace each digit with its 3-bit equivalent. Hexadecimal to binary: replace each digit with its 4-bit equivalent.
- Binary addition basics: \(0+0=0\), \(0+1=1\), \(1+1=10_2\) (sum 0, carry 1).
- 1's complement: invert every bit. 2's complement: invert every bit and add 1.
- For an \(n\)-bit 2's-complement signed number, the range is:
  \[
  -2^{n-1}\ \text{to}\ 2^{n-1}-1
  \]
  MSB is the leftmost bit; LSB is the rightmost bit.

## 2. Boolean Algebra and Logic Gates

- Boolean variables take values 0 or 1. \(+\) means OR, \(\cdot\) means AND, and a prime (') means NOT/complement.
- Gate expressions and key behavior:

| Gate | Expression | Output is 1 when |
|---|---|---|
| AND | \(Y=AB\) | All inputs are 1 |
| OR | \(Y=A+B\) | At least one input is 1 |
| NOT | \(Y=A'\) | Input \(A\) is 0 |
| NAND | \(Y=(AB)'\) | Not all inputs are 1 |
| NOR | \(Y=(A+B)'\) | All inputs are 0 |
| XOR | \(Y=A\oplus B=A'B+AB'\) | Inputs differ |
| XNOR | \(Y=(A\oplus B)'=AB+A'B'\) | Inputs match |

- NAND and NOR are universal gates: either gate type alone can implement any Boolean function.
- Two-input truth table:

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

  NOT inverts its single input: \(0\to1,\ 1\to0\).
- Universal-gate implementations:
  - NAND only: \(A'=A\ NAND\ A;\quad AB=(A\ NAND\ B)\ NAND\ (A\ NAND\ B);\quad A+B=(A\ NAND\ A)\ NAND\ (B\ NAND\ B)\).
  - NOR only: \(A'=A\ NOR\ A;\quad A+B=(A\ NOR\ B)\ NOR\ (A\ NOR\ B);\quad AB=(A\ NOR\ A)\ NOR\ (B\ NOR\ B)\).
- Common uses: AND for enable/control logic; OR for combining conditions or alarms; NOT for inversion; XOR for adder sums and parity; XNOR for equality checks. NAND/NOR are used to build general logic circuits.
- Important Boolean laws:

| Law | Identities |
|---|---|
| Identity | \(A+0=A;\quad A\cdot1=A\) |
| Domination | \(A+1=1;\quad A\cdot0=0\) |
| Idempotent | \(A+A=A;\quad AA=A\) |
| Complement | \(A+A'=1;\quad AA'=0\) |
| Involution | \((A')'=A\) |
| Commutative | \(A+B=B+A;\quad AB=BA\) |
| Associative | \((A+B)+C=A+(B+C);\quad (AB)C=A(BC)\) |
| Distributive | \(A(B+C)=AB+AC;\quad A+BC=(A+B)(A+C)\) |
| Absorption | \(A+AB=A;\quad A(A+B)=A\) |

- De Morgan's theorems:
  \[
  (A+B)'=A'B',\qquad (AB)'=A'+B'
  \]
  Complement each variable and interchange AND/OR when complementing an expression.
- Duality: interchange \(+\) with \(\cdot\), and 0 with 1; variables and complements remain unchanged.
- Useful simplifications:
  \[
  A+A'B=A+B,\qquad AB+AB'=A
  \]
- SOP (sum of products): OR of AND terms; canonical SOP uses minterms (rows where output is 1).
- POS (product of sums): AND of OR terms; canonical POS uses maxterms (rows where output is 0).
- A minterm is an AND term containing each variable once; a maxterm is an OR term containing each variable once.

## 3. Truth Tables and Karnaugh Maps

- For \(n\) binary inputs:
  \[
  \text{truth-table rows}=\text{input combinations}=2^n
  \]
  \[
  \text{Boolean functions}=2^{2^n},\qquad
  \text{minterms}=\text{maxterms}=2^n
  \]
- Number of inputs for a table with \(R\) rows: \(n=\log_2 R\).
- A K-map has \(2^n\) cells for \(n\) variables: 2-variable = 4, 3-variable = 8, 4-variable = 16.
- K-map row/column labels use Gray-code order, commonly \(00,01,11,10\), so adjacent cells differ in one bit.
- SOP simplification groups 1s; POS simplification groups 0s.
- Groups must contain a power of two cells (1, 2, 4, 8, …); make groups as large as possible. Overlap is allowed.
- Edges wrap: the first and last rows/columns are adjacent. Diagonal cells are not adjacent.
- A group of \(2^k\) cells eliminates \(k\) variables; remaining literals are the variables constant throughout the group.
- Don't-care cells (X) may be treated as 0 or 1 when that makes a simpler result; they need not be used.

## 4. Combinational Circuits

### Half and Full Adders

- Half adder adds two bits \(A,B\); outputs Sum \(S\) and Carry \(C\):
  \[
  S=A\oplus B,\qquad C=AB
  \]
- Full adder adds \(A,B,C_{in}\):
  \[
  S=A\oplus B\oplus C_{in}
  \]
  \[
  C_{out}=AB+AC_{in}+BC_{in}
          =AB+(A\oplus B)C_{in}
  \]
- A full adder can be built from two half adders and one OR gate. Half adder has 2 inputs (4 rows); full adder has 3 inputs (8 rows).

### Multiplexers and Demultiplexers

- **Multiplexer (MUX)** = data selector, many-to-one: it forwards one of \(N\) data inputs to a single output. With \(s\) select lines:
  \[
  N_{\text{inputs}}=2^s,\qquad s=\log_2 N_{\text{inputs}}
  \]
- For a 2:1 MUX, \(S=0\) selects \(I_0\) and \(S=1\) selects \(I_1\):
  \[
  Y=S'I_0+SI_1
  \]
- A 4:1 MUX has two select bits; the select value is the binary index of the chosen input:

| \(S_1S_0\) | Selected input |
|---|---|
| 00 | \(I_0\) |
| 01 | \(I_1\) |
| 10 | \(I_2\) |
| 11 | \(I_3\) |

  Its output equation is:
  \[
  Y=S_1'S_0'I_0+S_1'S_0I_1+S_1S_0'I_2+S_1S_0I_3
  \]
- A MUX can implement a Boolean function by connecting data inputs to 0, 1, or variables according to the function's truth table.
- A binary tree of 2:1 MUXes needs \(N-1\) devices to build an \(N:1\) MUX (for power-of-two \(N\)).
- **Demultiplexer (DEMUX)** = data distributor, one-to-many: it routes one data input \(D\) to one selected output. With \(s\) select lines, it has \(2^s\) outputs. For a 1:2 DEMUX:
  \[
  Y_0=DS',\qquad Y_1=DS
  \]
- For a 1:4 DEMUX with select lines \(S_1,S_0\):
  \[
  Y_0=DS_1'S_0',\quad Y_1=DS_1'S_0,\quad
  Y_2=DS_1S_0',\quad Y_3=DS_1S_0
  \]
  When \(D=0\), all outputs are 0; when \(D=1\), the selected output is 1 and the others are 0.
- **Difference:** MUX selects one of many data inputs for one output; DEMUX routes one data input to one of many outputs. A decoder selects an output from a binary code but does not normally have a separate data input; a decoder with enable can act as a DEMUX by using enable as data.
- **Applications:** MUX—data-path/source selection, sensor or communication signal selection, parallel-to-serial selection, and Boolean-function implementation. DEMUX—signal routing, serial-to-parallel distribution, device selection, and control/data distribution.

### Encoders and Decoders

- Encoder converts one active input into a binary code. A \(2^n\)-to-\(n\) encoder has \(2^n\) inputs and \(n\) outputs; a basic encoder assumes only one input is active.
- Priority encoder resolves multiple active inputs by encoding the highest-priority one; a valid output can indicate whether any input is active.
- Decoder converts \(n\) binary inputs into up to \(2^n\) active output lines. A 2-to-4 decoder outputs:
  \[
  Y_0=A_1'A_0',\quad Y_1=A_1'A_0,\quad
  Y_2=A_1A_0',\quad Y_3=A_1A_0
  \]
- BCD represents each decimal digit using 4 bits; valid digits are 0000–1001. The six remaining 4-bit patterns are invalid BCD digits.
- BCD-to-7-segment decoders drive segments a–g. Common-cathode displays are generally active-HIGH; common-anode displays are generally active-LOW.

## 5. Sequential Circuits: Flip-Flops

- A flip-flop stores one bit; its next state depends on inputs and current state. \(Q^+\) means next state; \(Q'\) is the complement of \(Q\).
- Characteristic equations and key actions:

| Flip-flop | Characteristic equation | Key behavior |
|---|---|---|
| SR (active-HIGH) | \(Q^+=S+R'Q\) | 00 hold, 01 reset, 10 set; 11 invalid |
| JK | \(Q^+=JQ'+K'Q\) | 00 hold, 01 reset, 10 set, 11 toggle |
| D | \(Q^+=D\) | Copies D at the active clock edge |
| T | \(Q^+=T\oplus Q\) | T=0 hold; T=1 toggle |

- In the JK excitation table, required inputs are:

| Transition | J | K |
|---|---:|---:|
| 0 to 0 | 0 | X |
| 0 to 1 | 1 | X |
| 1 to 0 | X | 1 |
| 1 to 1 | X | 0 |

  X means don't care. A characteristic table maps inputs/current state to next state; an excitation table gives inputs needed for a desired transition.
- A latch is level-triggered; a flip-flop is typically edge-triggered.
- Setup time is the minimum input-stable time before the active edge; hold time is the minimum time after it. Violations can cause metastability. Propagation delay is the clock-to-output response time.
- Race-around can occur in a level-triggered JK flip-flop when \(J=K=1\) and the active clock pulse is too long, causing repeated toggles. Edge-triggered or master-slave designs prevent this behavior.
- A T flip-flop with \(T=1\) divides frequency by 2. For \(n\) cascaded toggle stages:
  \[
  f_{out}=\frac{f_{in}}{2^n}
  \]
- Common conversions:
  \[
  JK\to D:\ J=D,\ K=D';\qquad JK\to T:\ J=K=T;\qquad D\to T:\ D=T\oplus Q
  \]

## 6. Registers and Counters

- An \(n\)-bit register is a group of \(n\) flip-flops and stores \(n\) bits. It can load, hold, clear, or shift data.
- Shift-register types:
  - SISO: serial in, serial out.
  - SIPO: serial in, parallel out.
  - PISO: parallel in, serial out.
  - PIPO: parallel in, parallel out.
- A counter advances through states on clock events. An \(n\)-bit binary counter has up to:
  \[
  2^n\ \text{states}
  \]
- A MOD-\(m\) counter cycles through \(m\) states; minimum flip-flops required:
  \[
  n=\lceil\log_2 m\rceil
  \]
- Asynchronous (ripple) counters clock later stages from earlier stages and accumulate propagation delay. Synchronous counters share a clock so state changes occur together.
- Up counters increase state; down counters decrease state. Counters are used for event counting, timing, sequence control, and frequency division.

## Rapid Recall

- NAND/NOR: universal gates.
- XOR: different inputs; XNOR: same inputs.
- Truth-table rows: \(2^n\); Boolean functions: \(2^{2^n}\).
- Half adder: \(S=A\oplus B,\ C=AB\).
- Full adder: \(S=A\oplus B\oplus C_{in}\), carry is the majority of \(A,B,C_{in}\).
- MUX selects; DEMUX distributes; encoder compresses to code; decoder activates a corresponding output.
- SR has an invalid active-HIGH input \(S=R=1\); JK toggles for \(J=K=1\); D copies input; T toggles when enabled.
- K-map: group powers of two, wrap edges, never group diagonals.
