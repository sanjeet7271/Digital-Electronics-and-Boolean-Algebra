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

# **Flip-Flops and Numerical Questions – TRE 4 Computer Science**

Flip-Flops are one of the most important topics in **Digital Electronics** for the Bihar TRE 4 Computer Science examination.

You should focus on:

1. Types of Flip-Flops.
2. Truth tables.
3. Characteristic tables.
4. Excitation tables.
5. Characteristic equations.
6. Conversion of Flip-Flops.
7. Race-around condition.
8. Master-Slave Flip-Flops.
9. Numerical questions based on present state and next state.

Let's understand everything step by step.

# **1. What is a Flip-Flop?**

A **Flip-Flop** is a sequential logic circuit that stores exactly **one bit of binary information (0 or 1)**.

- It is a basic memory element.
- It has two stable states: 0 and 1.
- Its output depends on the present input and previous state.
- It is generally controlled by a clock signal.

**Example:**

A Flip-Flop can store:

- 0 = LOW
- 1 = HIGH

[What is a D Flip-Flop ??? (Using Discrete Transistors)](https://images.openai.com/static-rsc-4/MdSzZXRnn3ZABDfmWhkDmTYpoJcT1NxhLENB-CKRYyTGHZdbn6nY7Yu6ekZVAv8gLXcu861Mbe610KbNUcKC7m45WpueDRhX4nFYBcXdFtR3-4TIIFD1T5JoerpvidGEqPDMVVUV1NYTTDPeRsSbFKVgCB5GSW3y2yYA2oiCZiU?purpose=inline)

[0creativeengineering0.blogspot.com](https://0creativeengineering0.blogspot.com/2019/03/what-is-d-flip-flop-using-discrete.html?utm_source=chatgpt.com)

### **Flip-Flop vs Latch**

| Latch                           | Flip-Flop                           |
| ------------------------------- | ----------------------------------- |
| Level triggered                 | Edge triggered (typically)          |
| Controlled by enable            | Controlled by clock                 |
| Output can change while enabled | Output changes at active clock edge |
| Simpler circuit                 | More complex circuit                |

# **2. Types of Flip-Flops**

There are four basic types:

[File:SR (NAND) Flip-flop.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/iUi7AlDWT9Q8iyLfcgVlwpkFU48PNoqYKP4g_36v1xzaxjQmRYpvnnIdU-tVzWE1_xlfROlMJA92yvqHlgOMXhNSuQpQM8F5niCn2tMTGGL4kUrL6Ocag-xJz2pFWfJTL1Uq_QzGrmqkw3ZYcHqK8ZmAOXtg05KjON6umdvJSoY?purpose=inline)

**1. SR Flip-Flop**

Set-Reset Flip-Flop. Used to set or reset the output.

[File:JK Flip-flop (Simple) Symbol.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/oQ-CHqoI-vEHi1lM6XllbyU6IWZ99UKN4VJosp7iDCLRGT83S--NcInY6vUAx2tjEdTGGjTlYQSrlR4B0GzulJqoI7xlg0v25YPKtY4Ije5NhVVWu8FwPiP5a7uONQtf2rDE2bsjqNNzhodVzpMs41h--BVAiPvp1yiYU1un4xE?purpose=inline)

**2. JK Flip-Flop**

Improved SR Flip-Flop. It eliminates the invalid input condition.

[D Flip Flop: Definition, Working, Truth Table & Applications in Digital Electronics](https://images.openai.com/static-rsc-4/-zXbSysbJ_3OgaSSTJGn6FOqpx3eWJTrkKpBHldPhfiw5CXBgl4C1BxIy6LrnK6IZjfT44R3xSVxhYfVmDIW-tYuAXaVkAGI1tt_mt6Eiw0bVQclT1cncK3MxFMI7ZFOS2NZ_mzk8UJAkWRAC1RVbtdJ7YZOMSbyvlF8MhBBLTw?purpose=inline)

**3. D Flip-Flop**

Data or Delay Flip-Flop. Stores the input data at the active clock edge.

[CircuitVerse - Flip-Flops](https://images.openai.com/static-rsc-4/6kNuq6HQ7BONX74mpB0jlQiU3Hlyy2wvpRtgv4RWm2Kw_T_A_rKQpJ1jWsmVst8GymYE7H2D1H7CS4DBWYhl-ZgYDj5WuB_-y2RYwJUu9NSQqFBbYEgpG9x7TMxXdNZO3hH_Lb9hjbC7fJhvxdbKp0Iw8n1cq1LNVY0GUaYzb3E?purpose=inline)

**4. T Flip-Flop**

Toggle Flip-Flop. Changes its output when T = 1.

# **3. SR Flip-Flop (Set-Reset)**

SR stands for Set-Reset.

It has two inputs:

- S = Set
- R = Reset

And two outputs:

- Q = Normal output
- Q̅ = Complement output

### **Truth Table**

| S | R | Q(next)     | Operation |
| - | - | ----------- | --------- |
| 0 | 0 | Q(previous) | No Change |
| 0 | 1 | 0           | Reset     |
| 1 | 0 | 1           | Set       |
| 1 | 1 | Invalid     | Forbidden |

**Important:** For the basic NOR-gate SR Flip-Flop, S = 1 and R = 1 is invalid.

### **Explanation**

**Case 1: S = 0, R = 0**

Output remains unchanged.

If previous Q = 1, next Q = 1.

**Case 2: S = 0, R = 1**

Reset operation.

Next Q = 0.

**Case 3: S = 1, R = 0**

Set operation.

Next Q = 1.

**Case 4: S = 1, R = 1**

Invalid condition for the NOR-based SR Flip-Flop.

### **Characteristic Equation**

\\[ Q\_{next}=S+\overline R Q \\]

This equation is valid for the allowed input combinations.

# **4. JK Flip-Flop**

JK Flip-Flop is an improved version of SR Flip-Flop.

It has two inputs:

- J = Set
- K = Reset

The main advantage is that it does not have an invalid input condition.

### **Truth Table**

| J | K | Q(next) | Operation |
| - | - | ------- | --------- |
| 0 | 0 | Q       | No Change |
| 0 | 1 | 0       | Reset     |
| 1 | 0 | 1       | Set       |
| 1 | 1 | Q̅      | Toggle    |

### **What is Toggle?**

Toggle means changing the current output to its opposite value.

Example:

| Present Q | Next Q |
| --------- | ------ |
| 0         | 1      |
| 1         | 0      |

### **Characteristic Equation**

\\[ Q\_{next}=J\overline Q+\overline K Q \\]

### **Numerical Example**

If J = 1, K = 1 and present Q = 0, find next Q.

**Solution:**

J = 1 and K = 1 means Toggle.

Present Q = 0.

Therefore:

\\[ Q\_{next}=\overline 0=1 \\]

Answer: 1

# **5. D Flip-Flop (Data Flip-Flop)**

D stands for Data or Delay.

It has only one input:

\- D = Data

### **Truth Table**

| D | Q(next) | Operation |
| - | ------- | --------- |
| 0 | 0       | Reset     |
| 1 | 1       | Set       |

**Important concept:**

The next output is always equal to the D input at the active clock edge.

### **Characteristic Equation**

\\[ Q\_{next}=D \\]

### **Numerical Example**

If D = 1 and present Q = 0, find next Q.

Solution:

\\[ Q\_{next}=D=1 \\]

Answer: 1

Notice that the previous output does not affect the next output.

# **6. T Flip-Flop (Toggle Flip-Flop)**

T stands for Toggle.

It has one input:

\- T = Toggle

### **Truth Table**

| T | Present Q | Next Q | Operation |
| - | --------- | ------ | --------- |
| 0 | 0         | 0      | No Change |
| 0 | 1         | 1      | No Change |
| 1 | 0         | 1      | Toggle    |
| 1 | 1         | 0      | Toggle    |

### **Characteristic Equation**

\\[ Q\_{next}=T\oplus Q \\]

Here, XOR (⊕) means Exclusive OR.

### **Numerical Example**

If T = 1 and present Q = 1, find next Q.

Solution:

\\[ Q\_{next}=1\oplus1=0 \\]

Answer: 0

# **7. Comparison of All Four Flip-Flops**

This table is very important for TRE 4.

| Feature                 | SR             | JK        | D              | T              |
| ----------------------- | -------------- | --------- | -------------- | -------------- |
| Number of inputs        | 2              | 2         | 1              | 1              |
| Hold condition          | 00             | 00        | Not applicable | 0              |
| Set condition           | 10             | 10        | D=1            | Not applicable |
| Reset condition         | 01             | 01        | D=0            | Not applicable |
| Toggle condition        | Not applicable | 11        | Not applicable | 1              |
| Invalid condition       | 11             | None      | None           | None           |
| Characteristic equation | S + R̅Q        | JQ̅ + K̅Q | D              | T ⊕ Q          |

# **8. Characteristic Table vs Excitation Table**

These are frequently tested concepts.

### **A. Characteristic Table**

It tells us the next state based on the present state and inputs.

Example: JK Flip-Flop.

| J | K | Present Q | Next Q |
| - | - | --------- | ------ |
| 0 | 0 | 0         | 0      |
| 0 | 0 | 1         | 1      |
| 0 | 1 | 0         | 0      |
| 0 | 1 | 1         | 0      |
| 1 | 0 | 0         | 1      |
| 1 | 0 | 1         | 1      |
| 1 | 1 | 0         | 1      |
| 1 | 1 | 1         | 0      |

### **B. Excitation Table**

It tells us which inputs are required to change the present state into the desired next state.

**JK Flip-Flop Excitation Table**

| Present Q | Next Q | J | K |
| --------- | ------ | - | - |
| 0         | 0      | 0 | X |
| 0         | 1      | 1 | X |
| 1         | 0      | X | 1 |
| 1         | 1      | X | 0 |

Here, X means Don't Care (0 or 1).

**Remember:**

- Characteristic table: Input to output.
- Excitation table: Required input to achieve desired output.

# **9. Race-Around Condition**

This is an important theoretical question.

Race-around condition occurs in a level-triggered JK Flip-Flop when:

- J = 1
- K = 1
- Clock pulse remains HIGH for longer than the propagation delay.

The output toggles repeatedly while the clock is active, making the final output unpredictable.

[Race conditions | CircuitVerse](https://images.openai.com/static-rsc-4/WgSNk9uYF0MysmcXNwrmj4x5BDUulS95lvDMWSkJiELh2J1-8fSo4IKhxVSc6zcX7W4KhjPZRSgtBDw2TAOWB4UkXOC8Xl8g8uAPbohowbxu3sEcD0PpjuVuKa3dgUtAKXfdK6YaXg1aJ-MNoKsDiI6ixxe-F-5AbO8ptuePkQo?purpose=inline)

[learn.circuitverse.org](https://learn.circuitverse.org/docs/seq-design/race-conditions.html?utm_source=chatgpt.com)

### **How to avoid Race-Around?**

1. Use Master-Slave JK Flip-Flop.
2. Use Edge-Triggered Flip-Flop.
3. Keep clock pulse width sufficiently small.

**Exam point:** Race-around condition occurs in JK Flip-Flop, not in the ordinary D Flip-Flop.

# **10. Master-Slave Flip-Flop**

A Master-Slave Flip-Flop consists of two stages:

1. Master Flip-Flop.
2. Slave Flip-Flop.

The master receives input during one clock phase, and the slave updates the output during the opposite phase.

[Master Slave Flip-Flop - Tech Amplifiers](https://images.openai.com/static-rsc-4/z_46TH0rq1YiGwVBfH8WaxTprS5j5AacJLOcU7QTRvo2KElteSYUMcSw7ugow8qj0tYJI363CRtXRmrtQYTNltl1q1dtVZUsnCq2WLoVMFbv1NAA_irSmfEZVe0IHIBiNR7vZbMT7Xg8FJ6T5BP-wj6Y-WG2LScNgKg8aB56BJQ?purpose=inline)

[techamplifiers.com](https://techamplifiers.com/2024/10/23/master-slave-flip-flop/?utm_source=chatgpt.com)

**Advantages:**

- Prevents race-around in the conventional JK implementation.
- Provides controlled output transitions.
- Improves predictable operation.

# **11. Numerical Questions – TRE 4 Practice**

Now let's solve the important numerical questions.

## **Numerical 1: JK Flip-Flop**

Given:

- J = 1
- K = 1
- Present Q = 0

Find next state.

Solution:

When J = 1 and K = 1, output toggles.

\\[ Q\_{next}=\overline Q \\]

\\[ Q\_{next}=\overline 0=1 \\]

**Answer = 1**

## **Numerical 2: D Flip-Flop**

Given:

- D = 0
- Present Q = 1

Find next state.

Solution:

\\[ Q\_{next}=D \\]

\\[ Q\_{next}=0 \\]

**Answer = 0**

## **Numerical 3: T Flip-Flop**

Given:

- T = 1
- Present Q = 0

Find next state.

Solution:

\\[ Q\_{next}=T\oplus Q \\]

\\[ Q\_{next}=1\oplus0=1 \\]

**Answer = 1**

## **Numerical 4: SR Flip-Flop**

Given:

- S = 1
- R = 0
- Present Q = 0

Find next state.

Solution:

S = 1 and R = 0 means Set.

\\[ Q\_{next}=1 \\]

**Answer = 1**

## **Numerical 5: JK Flip-Flop – Multiple Clock Pulses**

Given:

- Initial Q = 0
- J = 1
- K = 1
- Number of clock pulses = 5

Find final Q.

Solution:

J = 1, K = 1 means Toggle on every active clock edge.

| Clock pulse | Output Q |
| ----------- | -------- |
| Initial     | 0        |
| 1           | 1        |
| 2           | 0        |
| 3           | 1        |
| 4           | 0        |
| 5           | 1        |

**Answer = 1**

Shortcut:

For a continuously toggling Flip-Flop:

- Even number of pulses → Original state.
- Odd number of pulses → Opposite state.

## **Numerical 6: T Flip-Flop – Multiple Clock Pulses**

Given:

- Initial Q = 1
- T = 1
- Number of clock pulses = 8

Find final output.

Solution:

Since T = 1, output toggles after every pulse.

8 is an even number.

Therefore:

\\[ Q\_{final}=1 \\]

**Answer = 1**

## **Numerical 7: Frequency Division**

A T Flip-Flop receives a clock frequency of 1000 Hz.

Find output frequency when T = 1.

Solution:

A T Flip-Flop divides the input frequency by 2 when T = 1.

\\[ f\_{out}=\frac{f\_{in}}{2} \\]

\\[ f\_{out}=\frac{1000}{2} \\]

\\[ \boxed{500\ Hz} \\]

**Answer = 500 Hz**

## **Numerical 8: Cascaded Flip-Flops**

Three T Flip-Flops are connected in cascade, with T = 1 for each stage.

Input frequency = 8000 Hz.

Find output frequency.

Solution:

Each Flip-Flop divides the frequency by 2.

\\[ f\_{out}=\frac{f\_{in}}{2^n} \\]

Where n = number of Flip-Flops.

\\[ f\_{out}=\frac{8000}{2^3} \\]

\\[ =\frac{8000}{8} \\]

\\[ \boxed{1000\ Hz} \\]

**Answer = 1000 Hz**

# **12. Flip-Flop Conversion**

Another important examination topic is converting one type of Flip-Flop into another.

For example:

- JK to D
- JK to T
- D to JK
- SR to JK

### **Important Conversion Equations**

| Conversion | Required input equations |
| ---------- | ------------------------ |
| JK to D    | J = D, K = D̅            |
| JK to T    | J = T, K = T             |
| D to T     | D = T ⊕ Q                |
| D to JK    | D = JQ̅ + K̅Q            |

These equations are obtained by making the next-state equations of the two Flip-Flops equal.

# **13. Important Formula Revision**

| Flip-Flop | Characteristic Equation             |
| --------- | ----------------------------------- |
| SR        | \\(Q^+=S+\overline RQ\\)            |
| JK        | \\(Q^+=J\overline Q+\overline KQ\\) |
| D         | \\(Q^+=D\\)                         |
| T         | \\(Q^+=T\oplus Q\\)                 |

Here, \\(Q^+\\) means next state.

# **14. TRE 4 Important MCQs**

Try these questions yourself before checking the answers.

**Practice test**

10/10 attempted

**Q1. Which Flip-Flop has no invalid state?**

A. SR

B. JK

C. D

D. Both JK and D

**Correct**

JK eliminates the invalid SR input condition, and D has no invalid input combination.

**Q2. What happens when J = 1 and K = 1 in a JK Flip-Flop?**

A. Set

B. Reset

C. Toggle

D. No change

**Correct**

Both inputs HIGH cause the output to toggle.

**Q3. Which Flip-Flop is also known as a Delay Flip-Flop?**

A. SR

B. JK

C. D

D. T

**Correct**

D stands for Data or Delay.

**Q4. What is the characteristic equation of a T Flip-Flop?**

A. Q⁺ = TQ

B. Q⁺ = T ⊕ Q

C. Q⁺ = T + Q

D. Q⁺ = T̅Q

**Correct**

T = 0 holds the state, and T = 1 toggles it.

**Q5. Race-around condition occurs when:**

A. J=0, K=0

B. J=1, K=0

C. J=0, K=1

D. J=1, K=1

**Correct**

In a level-triggered JK Flip-Flop, J = K = 1 with a sufficiently long active clock pulse causes repeated toggling.

**Q6. A T Flip-Flop has an initial state of 0. After 7 clock pulses with T = 1, the output is:**

A. 0

B. 1

C. 7

D. Undefined

**Correct**

Odd pulses invert the initial state. Therefore, the output is 1.

**Q7. Three cascaded divide-by-2 Flip-Flops receive 1600 Hz. Output frequency is:**

A. 800 Hz

B. 400 Hz

C. 200 Hz

D. 100 Hz

**Correct**

1600 / 2³ = 200 Hz.

**Q8. In the JK excitation table, for transition 1 → 0, the inputs are:**

A. J=0, K=X

B. J=X, K=1

C. J=1, K=X

D. J=X, K=0

**Correct**

To move from 1 to 0, K must be 1; J is don't care.

**Q9. Which Flip-Flop has the characteristic equation Q⁺ = D?**

A. SR

B. JK

C. D

D. T

**Correct**

The next state directly follows the D input at the active clock edge.

**Q10. What is the output frequency of a T Flip-Flop with T=1 and input frequency 200 Hz?**

A. 200 Hz

B. 100 Hz

C. 400 Hz

D. 50 Hz

**Correct**

A T Flip-Flop divides frequency by 2.

Submit and check answers

# **Score: 10/10**

Retry test

# **15. What to Prioritize for TRE 4**

My recommended study order:

| Priority  | Topic                                   |
| --------- | --------------------------------------- |
| Very High | Truth tables of SR, JK, D, T            |
| Very High | Characteristic equations                |
| Very High | Present state and next state numericals |
| Very High | Excitation tables                       |
| High      | Race-around condition                   |
| High      | Frequency division                      |
| High      | Flip-Flop conversions                   |
| Medium    | Master-Slave Flip-Flop                  |
| Medium    | Flip-Flop vs Latch                      |

**Exam tip:** Practise at least 20–30 numerical questions involving present state, next state, clock pulses, and frequency division. These are particularly useful for building speed and accuracy in Digital Electronics.

Violating setup or hold requirements can lead to metastability. Flip-flops are building blocks for registers, counters, and finite-state machines.
