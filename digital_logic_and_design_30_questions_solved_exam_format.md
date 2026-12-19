# Digital Logic and Design: Solved Question Bank (30 Questions)

*(Exam-ready formatting: each **3-Mark** answer is structured with clear points, tables, and steps to fill approximately **1 exam page**, and each **6-Mark** answer includes full derivations, truth tables, and ASCII diagrams to fill approximately **2 exam pages**.)*

---

## Section A: 3-Mark Questions (15)

### Q1. Differentiate between analog and digital signals.

**Answer:**

In electronics and communication systems, information is transmitted using electrical signals that fall into two main categories: **analog** and **digital**.

| Feature | Analog Signal | Digital Signal |
| :--- | :--- | :--- |
| **Nature of Signal** | Continuous in both time and amplitude; can take an infinite number of intermediate values. | Discrete in both time and amplitude; represented by finite binary levels ($0$ and $1$). |
| **Waveform Shape** | Smooth, continuous wave (such as a sine wave or irregular voice wave). | Square wave with sharp, step-like transitions between LOW ($0$) and HIGH ($1$). |
| **Noise Immunity** | Highly susceptible to electrical noise; noise directly distorts the signal and is hard to remove. | Highly immune to noise; minor voltage fluctuations are ignored and signals can be regenerated cleanly. |
| **Hardware & Storage** | Requires complex analog components; difficult to store, copy, or encrypt accurately. | Easily stored in digital memory (RAM, SSD), compressed, encrypted, and processed by CPUs. |
| **Bandwidth & Cost** | Typically requires less bandwidth, but precision analog circuits are expensive to maintain. | Requires slightly more bandwidth, but digital ICs are cheap, reliable, and scalable. |
| **Real-World Examples** | Human voice, sound waves, temperature, analog radio, mercury thermometer. | Binary computer data, digital clocks, logic voltage levels ($0\text{ V}$ and $5\text{ V}$), USB signals. |

---

### Q2. Convert $(2\text{FA})_{16}$ to decimal.

**Answer:**

**Concept:**
To convert a hexadecimal (base $16$) number to decimal (base $10$), multiply each digit by its positional weight ($16^i$), starting from $16^0$ at the rightmost digit, and sum all the products.

**Hexadecimal Digit Values:**
- $2_{16} = 2_{10}$
- $\text{F}_{16} = 15_{10}$
- $\text{A}_{16} = 10_{10}$

**Step-by-Step Positional Expansion:**

$$
(2\text{FA})_{16} = (2 \times 16^2) + (\text{F} \times 16^1) + (\text{A} \times 16^0)
$$

Substitute the decimal equivalents of $\text{F}$ and $\text{A}$:

$$
(2\text{FA})_{16} = (2 \times 256) + (15 \times 16) + (10 \times 1)
$$

Calculate each term:
- $2 \times 256 = 512$
- $15 \times 16 = 240$
- $10 \times 1 = 10$

Add the results together:

$$
512 + 240 + 10 = 762
$$

**Final Answer:** $(2\text{FA})_{16} = (762)_{10}$.

---

### Q3. Find the 2's complement of `11001100`.

**Answer:**

**Definition:**
The **2's complement** of a binary number is obtained by first finding its **1's complement** (inverting every bit) and then **adding $1$** to the least significant bit (LSB).

**Given Binary Number:** `11001100`

**Step 1: Find the 1's Complement**
Replace every `0` with `1` and every `1` with `0`:
- Original: `1 1 0 0 1 1 0 0`
- 1's Complement: `0 0 1 1 0 0 1 1`

**Step 2: Add $1$ to the 1's Complement**

```text
  Carry:        1 1
           0 0 1 1 0 0 1 1
         +               1
         -----------------
           0 0 1 1 0 1 0 0
```

**Shortcut Verification Method:**
Copy all bits from right to left up to and including the first `1` (`100`), then invert all remaining bits to the left (`11001` $\rightarrow$ `00110`), giving `00110100`.

**Final Answer:** The 2's complement of `11001100` is **`00110100`**.

---

### Q4. State the absorption laws and prove that $A + AB = A$.

**Answer:**

**Statement of Absorption Laws:**
In Boolean algebra, the absorption laws state that a redundant term can be absorbed into a simpler term without changing the logical value of the expression. There are two dual forms:

1. **First Absorption Law (OR form):**
   $$
   A + AB = A
   $$
2. **Second Absorption Law (AND form):**
   $$
   A(A + B) = A
   $$

**Algebraic Proof of $A + AB = A$:**

| Step | Expression | Boolean Law Applied |
| :--- | :--- | :--- |
| 1 | $\text{LHS} = A + AB$ | Given |
| 2 | $= A \cdot 1 + A \cdot B$ | Identity Law ($A = A \cdot 1$) |
| 3 | $= A(1 + B)$ | Distributive Law |
| 4 | $= A \cdot 1$ | Null / Dominance Law ($1 + B = 1$) |
| 5 | $= A = \text{RHS}$ | Identity Law ($A \cdot 1 = A$) |

**Truth Table Verification:**

| $A$ | $B$ | $AB$ | $A + AB$ |
| :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | $0$ |
| $0$ | $1$ | $0$ | $0$ |
| $1$ | $0$ | $0$ | $1$ |
| $1$ | $1$ | $1$ | $1$ |

Since the column $A + AB$ is identical to column $A$, $A + AB = A$ is proved.

---

### Q5. Define minterm and maxterm.

**Answer:**

**1. Minterm ($m_i$):**
- A **minterm** is a standard **product (AND) term** that contains every variable of a Boolean function **exactly once**, either in true (uncomplemented) or complemented form.
- **Variable Rule:** A variable with value $1$ is written uncomplemented (e.g., $A$), and a variable with value $0$ is written complemented (e.g., $A'$).
- **Property:** A minterm evaluates to **$1$** for exactly **one** input combination and $0$ for all others.
- **Usage:** Used to write canonical **Sum of Products (SOP)** expressions ($\Sigma m$).
- **Example (2 variables):** For $A = 0, B = 1$, the minterm is $m_1 = A'B$.

**2. Maxterm ($M_i$):**
- A **maxterm** is a standard **sum (OR) term** that contains every variable of a Boolean function **exactly once**, either in true or complemented form.
- **Variable Rule:** A variable with value $0$ is written uncomplemented (e.g., $A$), and a variable with value $1$ is written complemented (e.g., $A'$).
- **Property:** A maxterm evaluates to **$0$** for exactly **one** input combination and $1$ for all others.
- **Usage:** Used to write canonical **Product of Sums (POS)** expressions ($\Pi M$).
- **Example (2 variables):** For $A = 0, B = 1$, the maxterm is $M_1 = A + B'$.

---

### Q6. Why are NAND and NOR called universal gates?

**Answer:**

**Definition:**
**NAND** and **NOR** gates are called **universal gates** because any of the three basic logic gates (**NOT**, **AND**, **OR**) and, consequently, **any Boolean function or digital circuit** can be constructed using **only NAND gates** or **only NOR gates**, without needing any other gate type.

**Key Reasons for Their Universality and Importance:**
1. **Complete Functional Set:**
   - Using only **NAND**: NOT $= (A \cdot A)'$, AND $= ((AB)')'$, OR $= (A' \cdot B')'$.
   - Using only **NOR**: NOT $= (A + A)'$, OR $= ((A + B)')'$, AND $= (A' + B')'$.
2. **Lower Manufacturing Cost:** Integrated Circuit (IC) manufacturers can fabricate chips using a single uniform gate structure (e.g., 7400 quad NAND IC), reducing design and production costs.
3. **Faster & More Compact in CMOS:** In CMOS transistor technology, NAND and NOR gates require fewer transistors (4 transistors each) and switch faster than basic AND/OR gates (which require 6 transistors).

---

### Q7. State the grouping rules for K-map cells (group sizes and adjacency).

**Answer:**

Karnaugh Map (K-map) simplification relies on grouping adjacent cells containing `1`s (for SOP) or `0`s (for POS) according to the following rules:

1. **Power-of-2 Group Sizes:**
   - Every group must contain a number of cells equal to a power of $2$: **$1, 2, 4, 8, 16, \dots$** ($2^k$).
   - Groups of size $3, 5, 6, 7$, etc. are strictly invalid.
2. **Horizontal and Vertical Adjacency Only:**
   - Cells in a group must be adjacent horizontally or vertically (differing in only **1 variable**).
   - **Diagonal cells cannot be grouped** together.
3. **Wrap-Around (Cyclic) Adjacency:**
   - The K-map wraps around like a cylinder/torus: the **top row** is adjacent to the **bottom row**, the **leftmost column** is adjacent to the **rightmost column**, and all **four corners** are adjacent to each other.
4. **Largest Possible Groups:**
   - Always form the **largest possible valid groups** because a larger group eliminates more variables ($2^k$ cells eliminate $k$ variables).
5. **Minimum Number of Groups & Overlapping:**
   - Use the **minimum number of groups** needed to cover all `1`s (for SOP).
   - **Overlapping is allowed** if it helps form a larger group, but avoid **redundant groups** (where every cell is already covered by other groups).

---

### Q8. Write the Boolean expressions for $\text{Sum}$ and $C_{\text{out}}$ of a full adder.

**Answer:**

A **Full Adder** is a combinational circuit that adds three 1-bit binary inputs: two operand bits ($A$ and $B$) and a carry-in bit ($C_{\text{in}}$) from a previous stage, producing two outputs: **$\text{Sum}$** and **Carry-out ($C_{\text{out}}$)**.

**1. Boolean Expression for $\text{Sum}$:**
- $\text{Sum}$ is $1$ when an **odd number** of inputs ($1$ or $3$) are $1$:

$$
\text{Sum} = A \oplus B \oplus C_{\text{in}}
$$

*(Expanded SOP form: $\text{Sum} = A'B'C_{\text{in}} + A'BC_{\text{in}}' + AB'C_{\text{in}}' + ABC_{\text{in}}$)*

**2. Boolean Expression for $C_{\text{out}}$:**
- $C_{\text{out}}$ is $1$ when **at least two** of the three inputs are $1$:

$$
C_{\text{out}} = AB + BC_{\text{in}} + AC_{\text{in}}
$$

*(Equivalent form used when building from two half adders: $C_{\text{out}} = AB + C_{\text{in}}(A \oplus B)$)*

---

### Q9. Write the Boolean expression for a 2:1 MUX.

**Answer:**

**Overview:**
A **2:1 Multiplexer (MUX)** is a combinational data-selector circuit that has:
- **2 data inputs:** $I_0$ and $I_1$
- **1 select line:** $S$
- **1 output line:** $Y$

**Truth Table:**

| Select ($S$) | Output ($Y$) |
| :---: | :---: |
| $0$ | $I_0$ |
| $1$ | $I_1$ |

**Boolean Expression:**

$$
Y = S'I_0 + SI_1
$$

**Working:**
- When $S = 0$, $S' = 1$, so $Y = 1 \cdot I_0 + 0 \cdot I_1 = I_0$.
- When $S = 1$, $S' = 0$, so $Y = 0 \cdot I_0 + 1 \cdot I_1 = I_1$.

---

### Q10. Differentiate between an encoder and a decoder.

**Answer:**

Both encoders and decoders are combinational circuits that perform opposite code-conversion operations.

| Feature | Encoder | Decoder |
| :--- | :--- | :--- |
| **Primary Function** | Converts an active input line into a **coded binary output**. | Converts a **coded binary input** into a single active output line. |
| **Input / Output Ratio** | Maximum $2^n$ input lines and $n$ output lines (e.g., 4-to-2, 8-to-3). | $n$ input lines and maximum $2^n$ output lines (e.g., 2-to-4, 3-to-8). |
| **Basic Gate Used** | Implemented primarily using **OR gates**. | Implemented primarily using **AND gates** and **NOT gates**. |
| **Active Lines** | Only one input line is active at a time (in basic encoders). | Only one output line is active at a time for any input code. |
| **Applications** | Keyboard encoding, priority interrupt controllers, data compression. | Memory address decoding, CPU instruction decoding, 7-segment display drivers. |

---

### Q11. Differentiate between a latch and a flip-flop.

**Answer:**

Both latches and flip-flops are 1-bit bistable memory elements used in sequential circuits, but they differ in how and when they respond to inputs.

| Feature | Latch | Flip-Flop |
| :--- | :--- | :--- |
| **Triggering Mechanism** | **Level-triggered** (responds continuously whenever Enable/Clock is HIGH or LOW). | **Edge-triggered** (updates output strictly at the rising or falling edge of the clock). |
| **Clock Requirement** | Does **not** require a clock signal (asynchronous; uses an Enable pin). | Always requires a **clock signal** (synchronous). |
| **Hardware Complexity** | Simpler; built using fewer logic gates (e.g., 2 cross-coupled NOR/NAND gates). | More complex; typically built from two latches (Master-Slave) + edge detector. |
| **Speed & Power** | Slightly faster with lower power consumption. | Slightly slower due to setup/hold constraints, higher power. |
| **Noise / Glitch Sensitivity** | More sensitive to input glitches while enabled (transparent). | Highly immune to glitches between clock edges. |
| **Common Applications** | Asynchronous temporary buffers, low-power registers. | Synchronous CPUs, shift registers, counters, finite state machines. |

---

### Q12. Find the minimum number of flip-flops required for a MOD-6 counter and a MOD-20 counter.

**Answer:**

**Formula:**
A counter with $n$ flip-flops can represent a maximum of $2^n$ unique states. To design a **MOD-$N$ counter** (which counts $N$ distinct states), the minimum number of flip-flops $n$ must satisfy:

$$
2^n \ge N
$$

**1. For a MOD-6 Counter ($N = 6$):**
- Try $n = 2$: $2^2 = 4 < 6$ (Not sufficient)
- Try $n = 3$: $2^3 = 8 \ge 6$ (Sufficient)
- Therefore, a MOD-6 counter requires a minimum of **$3$ flip-flops**. *(It uses 6 states and skips 2 unused states.)*

**2. For a MOD-20 Counter ($N = 20$):**
- Try $n = 4$: $2^4 = 16 < 20$ (Not sufficient)
- Try $n = 5$: $2^5 = 32 \ge 20$ (Sufficient)
- Therefore, a MOD-20 counter requires a minimum of **$5$ flip-flops**. *(It uses 20 states and skips 12 unused states.)*

---

### Q13. Define state table and state diagram.

**Answer:**

In sequential circuit analysis and design, **state tables** and **state diagrams** are two equivalent ways to describe the behavior of a Finite State Machine (FSM).

**1. State Table:**
- A **state table** is a tabular representation of a sequential circuit that lists all possible **Present States**, **Inputs**, corresponding **Next States**, and **Outputs**.
- It is essentially the truth table of a sequential circuit and is used directly to derive flip-flop excitation equations and K-maps during hardware design.

**2. State Diagram:**
- A **state diagram** is a graphical (visual) representation of the exact same information contained in a state table.
- **Circles (Nodes)** represent the **states** of the circuit.
- **Directed Arrows (Arcs)** represent **state transitions** on each clock edge, labeled with the input (and output in Mealy machines).
- It makes the overall sequence and control flow easy for engineers to understand and verify.

---

### Q14. Write the state table of a MOD-4 counter.

**Answer:**

**Overview:**
A **MOD-4 counter** (2-bit binary up-counter) uses $2$ flip-flops ($Q_1$ as MSB, $Q_0$ as LSB) to cycle through $4$ unique states: $00 \rightarrow 01 \rightarrow 10 \rightarrow 11 \rightarrow 00$ on every clock pulse.

**State Table of a MOD-4 Counter:**

| Decimal Count | Present State ($Q_1 Q_0$) | Next State ($Q_1^+ Q_0^+$) |
| :---: | :---: | :---: |
| $0$ | $00$ | $01$ |
| $1$ | $01$ | $10$ |
| $2$ | $10$ | $11$ |
| $3$ | $11$ | $00$ |

**Behavior:**
- After reaching the maximum state `11` (decimal $3$), the next clock pulse automatically resets the counter back to `00` (decimal $0$).

---

### Q15. Differentiate between the Moore and Mealy models.

**Answer:**

Finite State Machines (FSMs) are classified into two standard models based on how their outputs are generated:

| Feature | Moore Machine | Mealy Machine |
| :--- | :--- | :--- |
| **Output Dependency** | Depends **only on the Present State**. | Depends on both the **Present State and Present Input**. |
| **Output Formula** | $Y(t) = g(S(t))$ | $Y(t) = g(S(t), X(t))$ |
| **State Diagram Notation** | Output is written **inside the state circle** (`State / Output`). | Output is written **on the transition arrow** (`Input / Output`). |
| **Number of States** | Generally requires **more states** for the same task. | Generally requires **fewer states** (more compact). |
| **Response Speed** | Output changes strictly on the clock edge (1 clock cycle slower). | Output responds **immediately** when the input changes. |
| **Glitch Resistance** | Safer and glitch-free (synchronous outputs). | Can produce temporary glitches if inputs change asynchronously. |

---
---

## Section B: 6-Mark Questions (15)

### Q1. Explain positional notation with examples for binary, octal and hexadecimal. Convert $101.101_2$ to decimal.

**Answer:**

#### 1. What is Positional Notation?
In a **positional number system**, the value of any digit depends on two factors:
1. The **face value** of the digit itself ($d_i$).
2. Its **position** relative to the radix point (which determines its **weight**, $r^i$, where $r$ is the base/radix).

For any number in base $r$ with $n$ integer digits and $m$ fractional digits, its decimal equivalent $N$ is given by:

$$
N = d_{n-1}r^{n-1} + \dots + d_1 r^1 + d_0 r^0 + d_{-1}r^{-1} + d_{-2}r^{-2} + \dots + d_{-m}r^{-m} = \sum_{i=-m}^{n-1} d_i \cdot r^i
$$

- Positions to the **left** of the radix point carry positive powers of $r$: $r^0, r^1, r^2, \dots$.
- Positions to the **right** of the radix point carry negative powers of $r$: $r^{-1}, r^{-2}, r^{-3}, \dots$.

#### 2. Examples of Positional Notation
1. **Binary System (Base $r = 2$, digits $0, 1$):**
   - Example: $(1101)_2$
   $$
   (1101)_2 = 1(2^3) + 1(2^2) + 0(2^1) + 1(2^0) = 8 + 4 + 0 + 1 = (13)_{10}
   $$
2. **Octal System (Base $r = 8$, digits $0\text{--}7$):**
   - Example: $(245)_8$
   $$
   (245)_8 = 2(8^2) + 4(8^1) + 5(8^0) = 2(64) + 4(8) + 5(1) = 128 + 32 + 5 = (165)_{10}
   $$
3. **Hexadecimal System (Base $r = 16$, digits $0\text{--}9, \text{A--F}$):**
   - Example: $(1\text{C})_{16}$ (where $\text{C} = 12$)
   $$
   (1\text{C})_{16} = 1(16^1) + 12(16^0) = 16 + 12 = (28)_{10}
   $$

#### 3. Conversion of $(101.101)_2$ to Decimal
Separate into integer part (`101`) and fractional part (`.101`):

| Digit | $1$ | $0$ | $1$ | `.` | $1$ | $0$ | $1$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Weight** | $2^2 = 4$ | $2^1 = 2$ | $2^0 = 1$ | | $2^{-1} = 0.5$ | $2^{-2} = 0.25$ | $2^{-3} = 0.125$ |
| **Product** | $4$ | $0$ | $1$ | | $0.5$ | $0$ | $0.125$ |

Summing all positional products:

$$
(101.101)_2 = 1(2^2) + 0(2^1) + 1(2^0) + 1(2^{-1}) + 0(2^{-2}) + 1(2^{-3})
$$

$$
= 4 + 0 + 1 + 0.5 + 0 + 0.125 = (5.625)_{10}
$$

**Final Answer:** $(101.101)_2 = (5.625)_{10}$.

---

### Q2. Convert $(725)_8$ to decimal and then to binary. Also convert $(3\text{AF})_{16}$ to decimal and then to binary.

**Answer:**

#### Part 1: Converting $(725)_8$

**A. $(725)_8$ to Decimal:**
Multiply each octal digit by its positional power of $8$:

$$
(725)_8 = (7 \times 8^2) + (2 \times 8^1) + (5 \times 8^0)
$$

$$
= (7 \times 64) + (2 \times 8) + (5 \times 1) = 448 + 16 + 5 = (469)_{10}
$$

**B. $(725)_8$ to Binary:**
Since $8 = 2^3$, replace each octal digit with its 3-bit binary equivalent:
- $7_8 = 111_2$
- $2_8 = 010_2$
- $5_8 = 101_2$

Combining the 3-bit groups:

$$
(725)_8 = (111010101)_2
$$

*(Check from decimal $469$: $256 + 128 + 64 + 16 + 4 + 1 = 469$ — Verified!)*

---

#### Part 2: Converting $(3\text{AF})_{16}$

**A. $(3\text{AF})_{16}$ to Decimal:**
Recall $\text{A} = 10$ and $\text{F} = 15$. Multiply each digit by its positional power of $16$:

$$
(3\text{AF})_{16} = (3 \times 16^2) + (10 \times 16^1) + (15 \times 16^0)
$$

$$
= (3 \times 256) + (10 \times 16) + (15 \times 1) = 768 + 160 + 15 = (943)_{10}
$$

**B. $(3\text{AF})_{16}$ to Binary:**
Since $16 = 2^4$, replace each hexadecimal digit with its 4-bit binary equivalent:
- $3_{16} = 0011_2$
- $\text{A}_{16} = 1010_2$
- $\text{F}_{16} = 1111_2$

Combining the 4-bit groups:

$$
(3\text{AF})_{16} = (001110101111)_2 = (1110101111)_2
$$

*(Check from decimal $943$: $512 + 256 + 128 + 32 + 8 + 4 + 2 + 1 = 943$ — Verified!)*

---

### Q3. Perform $10110 - 00111$ using 2's complement and verify the result in decimal. Then perform $0010 - 0111$ using 4-bit 2's complement and interpret the result.

**Answer:**

#### Rule for Subtraction Using 2's Complement
To compute $A - B$:
1. Find the **2's complement** of the subtrahend $B$.
2. Add it to $A$: $A + (\text{2's complement of } B)$.
3. **If a final carry of $1$ is generated:** Discard the carry; the remaining bits give the positive result.
4. **If no carry ($0$) is generated:** The result is **negative** and is already in 2's complement form.

---

#### Part 1: $10110 - 00111$ (5-bit)
- **Step 1 (2's complement of $B = 00111$):**
  - 1's complement of `00111` $= \text{11000}$
  - Add $1$: `11000` $+ 1 = \text{11001}$
- **Step 2 (Add to $A = 10110$):**

```text
  Carry:  1 1 1 0 0
            1 0 1 1 0
          + 1 1 0 0 1
          -----------
          1 0 1 1 1 1
          ^
          └── Final Carry = 1 (Discard)
```

- **Step 3 (Result):** Discarding the final carry gives **$(01111)_2$**.
- **Decimal Verification:**
  - $(10110)_2 = 16 + 4 + 2 = 22$
  - $(00111)_2 = 4 + 2 + 1 = 7$
  - $22 - 7 = 15$, and $(01111)_2 = 8 + 4 + 2 + 1 = 15$. **Verified!**

---

#### Part 2: $0010 - 0111$ (4-bit)
- **Step 1 (2's complement of $B = 0111$):**
  - 1's complement of `0111` $= \text{1000}$
  - Add $1$: `1000` $+ 1 = \text{1001}$
- **Step 2 (Add to $A = 0010$):**

```text
  Carry:  0 0 0 0
            0 0 1 0
          + 1 0 0 1
          ---------
          0 1 0 1 1
          ^
          └── Final Carry = 0 (No Carry -> Negative Result)
```

- **Step 3 (Interpretation):**
  - Because **no carry** is generated and the MSB is `1`, the result **`1011`** is a **negative number in 4-bit 2's complement form**.
  - To find its magnitude, take the 2's complement of `1011`:
    - 1's complement $= \text{0100}$; add $1 \implies \text{0101} = 5$.
  - Therefore, `1011` represents **$-5$**.
  - *Decimal Check:* $2 - 7 = -5$. **Verified!**

---

### Q4. State and verify both De Morgan's theorems using truth tables. Extend both theorems to three variables.

**Answer:**

#### 1. Statement of De Morgan's Theorems (2 Variables)
1. **First Theorem (Complement of a Product):**
   The complement of the product (AND) of two variables is equal to the sum (OR) of their individual complements:
   $$
   (A \cdot B)' = A' + B'
   $$
   *(Circuit Meaning: A NAND gate is equivalent to a bubbled-OR gate.)*

2. **Second Theorem (Complement of a Sum):**
   The complement of the sum (OR) of two variables is equal to the product (AND) of their individual complements:
   $$
   (A + B)' = A' \cdot B'
   $$
   *(Circuit Meaning: A NOR gate is equivalent to a bubbled-AND gate.)*

#### 2. Truth Table Verification

**Verification of Theorem 1: $(A \cdot B)' = A' + B'$**

| $A$ | $B$ | $A \cdot B$ | $(A \cdot B)'$ | $A'$ | $B'$ | $A' + B'$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | **$1$** | $1$ | $1$ | **$1$** |
| $0$ | $1$ | $0$ | **$1$** | $1$ | $0$ | **$1$** |
| $1$ | $0$ | $0$ | **$1$** | $0$ | $1$ | **$1$** |
| $1$ | $1$ | $1$ | **$0$** | $0$ | $0$ | **$0$** |

Columns $(A \cdot B)'$ and $A' + B'$ are identical for all input combinations. **Verified!**

**Verification of Theorem 2: $(A + B)' = A' \cdot B'$**

| $A$ | $B$ | $A + B$ | $(A + B)'$ | $A'$ | $B'$ | $A' \cdot B'$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | **$1$** | $1$ | $1$ | **$1$** |
| $0$ | $1$ | $1$ | **$0$** | $1$ | $0$ | **$0$** |
| $1$ | $0$ | $1$ | **$0$** | $0$ | $1$ | **$0$** |
| $1$ | $1$ | $1$ | **$0$** | $0$ | $0$ | **$0$** |

Columns $(A + B)'$ and $A' \cdot B'$ are identical for all input combinations. **Verified!**

#### 3. Extension to Three Variables ($A, B, C$)
De Morgan's laws generalize to any number of variables by "breaking the bar and changing the sign":
1. **First Theorem (3 variables):**
   $$
   (A \cdot B \cdot C)' = A' + B' + C'
   $$
2. **Second Theorem (3 variables):**
   $$
   (A + B + C)' = A' \cdot B' \cdot C'
   $$

---

### Q5. For $F(A,B,C) = \Sigma m(0,1,4,5,6,7)$, write the canonical SOP and canonical POS expressions, and simplify the function.

**Answer:**

#### 1. Truth Table of $F(A,B,C) = \Sigma m(0,1,4,5,6,7)$

| Row | $A$ | $B$ | $C$ | $F$ | Minterm / Maxterm |
| :---: | :---: | :---: | :---: | :---: | :--- |
| $0$ | $0$ | $0$ | $0$ | $1$ | $m_0 = A'B'C'$ |
| $1$ | $0$ | $0$ | $1$ | $1$ | $m_1 = A'B'C$ |
| $2$ | $0$ | $1$ | $0$ | $0$ | $M_2 = (A + B' + C)$ |
| $3$ | $0$ | $1$ | $1$ | $0$ | $M_3 = (A + B' + C')$ |
| $4$ | $1$ | $0$ | $0$ | $1$ | $m_4 = AB'C'$ |
| $5$ | $1$ | $0$ | $1$ | $1$ | $m_5 = AB'C$ |
| $6$ | $1$ | $1$ | $0$ | $1$ | $m_6 = ABC'$ |
| $7$ | $1$ | $1$ | $1$ | $1$ | $m_7 = ABC$ |

#### 2. Canonical SOP Expression
Sum (OR) all minterms where $F = 1$ (indices $0, 1, 4, 5, 6, 7$):

$$
F(A,B,C) = A'B'C' + A'B'C + AB'C' + AB'C + ABC' + ABC
$$

#### 3. Canonical POS Expression
The missing indices from $\{0\text{--}7\}$ where $F = 0$ are $2$ and $3$, so $F(A,B,C) = \Pi M(2, 3)$:

$$
F(A,B,C) = (A + B' + C)(A + B' + C')
$$

#### 4. Simplification (Using 3-Variable K-Map)

| $A \setminus BC$ | $00$ | $01$ | $11$ | $10$ |
| :---: | :---: | :---: | :---: | :---: |
| **$A = 0$** | **$1$** ($m_0$) | **$1$** ($m_1$) | $0$ ($m_3$) | $0$ ($m_2$) |
| **$A = 1$** | **$1$** ($m_4$) | **$1$** ($m_5$) | **$1$** ($m_7$) | **$1$** ($m_6$) |

- **Quad 1 ($m_0, m_1, m_4, m_5$):** Covers columns $00$ and $01$ across both rows. $A$ and $C$ change, while $B = 0$ remains constant $\implies$ **$B'$**.
- **Quad 2 ($m_4, m_5, m_7, m_6$):** Covers the entire bottom row ($A = 1$). $B$ and $C$ change, while $A = 1$ remains constant $\implies$ **$A$**.

**Simplified Expression:**

$$
F(A,B,C) = A + B'
$$

*(Algebraic Check from POS: $(A + B' + C)(A + B' + C') = (A + B') + C \cdot C' = A + B'$ — Verified!)*

---

### Q6. Implement AND, OR and NOT gates using only NAND gates. Draw the circuits.

**Answer:**

Because NAND is a universal gate ($Y = (A \cdot B)'$), all three basic gates can be built using only 2-input NAND gates.

#### 1. NOT Gate Using 1 NAND Gate
- **Method:** Connect both inputs of a single NAND gate together to input $A$.
- **Boolean Proof:**
  $$
  Y = (A \cdot A)' = A' \quad (\text{Idempotent Law})
  $$
- **Circuit Diagram:**
```text
        ┌──────┐
A ──┬──┤      │
    │  │ NAND ○─── Y = A'
    └──┤      │
        └──────┘
```

#### 2. AND Gate Using 2 NAND Gates
- **Method:** Pass $A$ and $B$ through the first NAND gate to get $(AB)'$, then invert that output using a second NAND gate wired as a NOT gate.
- **Boolean Proof:**
  $$
  Y = \big((A \cdot B)' \cdot (A \cdot B)'\big)' = \big((A \cdot B)'\big)' = A \cdot B \quad (\text{Involution Law})
  $$
- **Circuit Diagram:**
```text
        ┌──────┐            ┌──────┐
A ─────┤      │         ┌──┤      │
       │ NAND ○──(AB)'──┤  │ NAND ○─── Y = A · B
B ─────┤      │         └──┤      │
        └──────┘            └──────┘
```

#### 3. OR Gate Using 3 NAND Gates
- **Method:** Invert $A$ and $B$ separately using two NAND-NOT gates to obtain $A'$ and $B'$, then feed $A'$ and $B'$ into a third NAND gate.
- **Boolean Proof (De Morgan's Theorem):**
  $$
  Y = (A' \cdot B')' = (A')' + (B')' = A + B
  $$
- **Circuit Diagram:**
```text
        ┌──────┐
A ──┬──┤      │
    │  │ NAND ○─── A' ──┐
    └──┤      │         │   ┌──────┐
        └──────┘        ├──┤      │
                        │  │ NAND ○─── Y = A + B
        ┌──────┐        ├──┤      │
B ──┬──┤      │         │   └──────┘
    │  │ NAND ○─── B' ──┘
    └──┤      │
        └──────┘
```

---

### Q7. Simplify $F(A,B,C) = \Sigma m(3,5,6,7)$ using a K-map.

**Answer:**

#### 1. Minterm Binary Values
- $m_3 = 011_2 = A'BC$
- $m_5 = 101_2 = AB'C$
- $m_6 = 110_2 = ABC'$
- $m_7 = 111_2 = ABC$

#### 2. Plotting the 3-Variable K-Map
Place `1` in cells $3, 5, 6, 7$ and `0` in all other cells (using Gray code column order `00, 01, 11, 10`):

| $A \setminus BC$ | $00$ | $01$ | $11$ | $10$ |
| :---: | :---: | :---: | :---: | :---: |
| **$A = 0$** | $0$ ($m_0$) | $0$ ($m_1$) | **$1$** ($m_3$) | $0$ ($m_2$) |
| **$A = 1$** | $0$ ($m_4$) | **$1$** ($m_5$) | **$1$** ($m_7$) | **$1$** ($m_6$) |

#### 3. Forming Optimal Groups
No quad (group of 4) is possible because the four `1`s are not in a valid $2 \times 2$ or $1 \times 4$ rectangle. Instead, we form **three overlapping pairs** centered around $m_7$:

1. **Pair 1 ($m_3, m_7$ — vertical pair in column $BC = 11$):**
   - $A$ changes ($0 \rightarrow 1$) and is eliminated.
   - $B = 1$ and $C = 1$ remain constant $\implies$ **$BC$**.
2. **Pair 2 ($m_5, m_7$ — horizontal pair in row $A = 1$, columns $01, 11$):**
   - $B$ changes ($0 \rightarrow 1$) and is eliminated.
   - $A = 1$ and $C = 1$ remain constant $\implies$ **$AC$**.
3. **Pair 3 ($m_7, m_6$ — horizontal pair in row $A = 1$, columns $11, 10$):**
   - $C$ changes ($1 \rightarrow 0$) and is eliminated.
   - $A = 1$ and $B = 1$ remain constant $\implies$ **$AB$**.

#### 4. Final Simplified Expression
Combine all three product terms with OR ($+$):

$$
F(A,B,C) = AB + BC + AC
$$

*(Note: This is the exact Carry-out equation of a Full Adder / 3-input majority function!)*

---

### Q8. Explain the half adder with truth table, Boolean expressions and logic circuit. Explain how a full adder is built using two half adders and one OR gate.

**Answer:**

#### 1. Half Adder
A **Half Adder** is a combinational circuit that adds two 1-bit binary numbers ($A$ and $B$) and produces two outputs: **$\text{Sum}$ ($S$)** and **$\text{Carry}$ ($C$)**. It cannot accept a carry-in from a previous stage.

**Truth Table:**

| $A$ | $B$ | $\text{Sum}$ ($S$) | $\text{Carry}$ ($C$) |
| :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | $0$ |
| $0$ | $1$ | $1$ | $0$ |
| $1$ | $0$ | $1$ | $0$ |
| $1$ | $1$ | $0$ | $1$ |

**Boolean Expressions:**

$$
S = A \oplus B, \qquad C = A \cdot B
$$

**Logic Circuit:**
```text
A ──┬───[ XOR ]─── Sum (A ⊕ B)
    │    ▲
B ──┼────┘
    │
    └───[ AND ]─── Carry (A · B)
         ▲
A ───────┘
```

#### 2. Building a Full Adder Using Two Half Adders and One OR Gate
A **Full Adder** adds three bits ($A$, $B$, and $C_{\text{in}}$). Its equations are:

$$
\text{Sum} = (A \oplus B) \oplus C_{\text{in}}
$$

$$
C_{\text{out}} = AB + C_{\text{in}}(A \oplus B)
$$

**Step-by-Step Construction:**
1. **Half Adder 1 (HA1):** Takes inputs $A$ and $B$, producing partial sum $S_1 = A \oplus B$ and partial carry $C_1 = AB$.
2. **Half Adder 2 (HA2):** Takes $S_1$ and $C_{\text{in}}$ as inputs, producing the final **$\text{Sum} = S_1 \oplus C_{\text{in}} = A \oplus B \oplus C_{\text{in}}$** and second partial carry $C_2 = C_{\text{in}}(A \oplus B)$.
3. **OR Gate:** Combines $C_1$ and $C_2$ to produce the final **$C_{\text{out}} = C_1 + C_2 = AB + C_{\text{in}}(A \oplus B)$**.

**Block Diagram:**
```text
A ───┐┌───────────┐  S1  ┌───────────┐
     ├┤ Half      ├──────┤ Half      ├─── Sum
B ───┘│ Adder 1   │      │ Adder 2   │
      │   (HA1)   │  ┌───┤   (HA2)   │
      └─────┬─────┘  │   └─────┬─────┘
            │ C1     │         │ C2
            │     Cin┘         │
            └──────┐     ┌─────┘
                   ▼     ▼
                  [ OR Gate ] ─── Cout
```

---

### Q9. Explain the 4:1 MUX with truth table, Boolean expression and working. How can it be built using 2:1 MUXes?

**Answer:**

#### 1. Overview of a 4:1 Multiplexer
A **4:1 Multiplexer (MUX)** is a combinational data-selector circuit with:
- **4 data input lines:** $I_0, I_1, I_2, I_3$
- **2 select lines:** $S_1, S_0$ (since $2^2 = 4$)
- **1 output line:** $Y$

#### 2. Truth Table

| $S_1$ | $S_0$ | Selected Input ($Y$) |
| :---: | :---: | :---: |
| $0$ | $0$ | $I_0$ |
| $0$ | $1$ | $I_1$ |
| $1$ | $0$ | $I_2$ |
| $1$ | $1$ | $I_3$ |

#### 3. Boolean Expression

$$
Y = S_1'S_0'I_0 + S_1'S_0I_1 + S_1S_0'I_2 + S_1S_0I_3
$$

#### 4. Working Principle
- The 2-bit binary number on select lines $S_1S_0$ enables **exactly one** of the four 3-input AND gates while forcing the other three AND gates to output $0$.
- The OR gate passes the selected input directly to output $Y$. For example, if $S_1S_0 = 10$, only the third term $S_1S_0'I_2$ is active, so $Y = I_2$.

#### 5. Building a 4:1 MUX Using Three 2:1 MUXes
A 4:1 MUX can be constructed hierarchically using **three 2:1 MUXes** in two stages:
1. **Stage 1 (MUX 1):** Inputs $I_0, I_1$, select line $S_0$ $\rightarrow$ Output $A = S_0'I_0 + S_0I_1$.
2. **Stage 1 (MUX 2):** Inputs $I_2, I_3$, select line $S_0$ $\rightarrow$ Output $B = S_0'I_2 + S_0I_3$.
3. **Stage 2 (MUX 3):** Inputs $A, B$, select line $S_1$ $\rightarrow$ Final Output $Y = S_1'A + S_1B$.

```text
I0 ──┐┌─────────┐
     ├┤ 2:1 MUX ├── A ──┐
I1 ──┘│  (MUX1) │       │  ┌─────────┐
      └────┬────┘       ├──┤ 2:1 MUX ├─── Y
           │ S0         │  │  (MUX3) │
I2 ──┐┌────┴────┐       ├──┤         │
     ├┤ 2:1 MUX ├── B ──┘  └────┬────┘
I3 ──┘│  (MUX2) │               │
      └─────────┘               S1
```

---

### Q10. Explain the 4-to-2 encoder with truth table, Boolean expressions and logic circuit. Then explain the 2-to-4 decoder with truth table and Boolean expressions.

**Answer:**

#### Part 1: 4-to-2 Encoder
An **encoder** converts $2^n$ input lines into an $n$-bit binary code. A **4-to-2 encoder** has 4 inputs ($D_0, D_1, D_2, D_3$) and 2 outputs ($Y_1, Y_0$), assuming only one input is HIGH ($1$) at a time.

**Truth Table:**

| $D_3$ | $D_2$ | $D_1$ | $D_0$ | $Y_1$ | $Y_0$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | $1$ | $0$ | $0$ |
| $0$ | $0$ | $1$ | $0$ | $0$ | $1$ |
| $0$ | $1$ | $0$ | $0$ | $1$ | $0$ |
| $1$ | $0$ | $0$ | $0$ | $1$ | $1$ |

**Boolean Expressions:**
- $Y_1 = 1$ when $D_2 = 1$ or $D_3 = 1$:
  $$
  Y_1 = D_2 + D_3
  $$
- $Y_0 = 1$ when $D_1 = 1$ or $D_3 = 1$:
  $$
  Y_0 = D_1 + D_3
  $$

**Logic Circuit (2 OR Gates):**
```text
D2 ────┐
       ├─[ OR ]─── Y1
D3 ──┬─┘
     │
D1 ──┼─┐
     └─┴─[ OR ]─── Y0
(D0 is not connected; when D0=1, Y1=0 and Y0=0)
```

---

#### Part 2: 2-to-4 Decoder
A **decoder** performs the reverse operation: it takes a 2-bit binary input ($A_1, A_0$) and activates **exactly one** of its 4 output lines ($Y_0, Y_1, Y_2, Y_3$).

**Truth Table:**

| $A_1$ | $A_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | **$1$** | $0$ | $0$ | $0$ |
| $0$ | $1$ | $0$ | **$1$** | $0$ | $0$ |
| $1$ | $0$ | $0$ | $0$ | **$1$** | $0$ |
| $1$ | $1$ | $0$ | $0$ | $0$ | **$1$** |

**Boolean Expressions (Implemented with 2 NOT gates and 4 AND gates):**

$$
Y_0 = A_1'A_0', \qquad Y_1 = A_1'A_0, \qquad Y_2 = A_1A_0', \qquad Y_3 = A_1A_0
$$

---

### Q11. Explain SR, JK, D and T flip-flops with characteristic tables and characteristic equations.

**Answer:**

Flip-flops are edge-triggered 1-bit memory elements that update their state $Q(\text{next})$ (denoted $Q^+$) on an active clock edge.

#### 1. SR (Set-Reset) Flip-Flop
- **Operation:** $S$ sets $Q^+=1$, $R$ resets $Q^+=0$, $00$ holds state, and $11$ is **invalid/forbidden**.
- **Characteristic Table:**

| $S$ | $R$ | $Q^+$ | Operation |
| :---: | :---: | :---: | :--- |
| $0$ | $0$ | $Q$ | Hold (No Change) |
| $0$ | $1$ | $0$ | Reset |
| $1$ | $0$ | $1$ | Set |
| $1$ | $1$ | Invalid | Forbidden |

- **Characteristic Equation:** $Q^+ = S + R'Q$ (with constraint $SR = 0$).

#### 2. JK Flip-Flop
- **Operation:** Eliminates the SR invalid state by **toggling** ($Q^+ = Q'$) when $J = K = 1$.
- **Characteristic Table:**

| $J$ | $K$ | $Q^+$ | Operation |
| :---: | :---: | :---: | :--- |
| $0$ | $0$ | $Q$ | Hold |
| $0$ | $1$ | $0$ | Reset |
| $1$ | $0$ | $1$ | Set |
| $1$ | $1$ | $Q'$ | Toggle |

- **Characteristic Equation:** $Q^+ = JQ' + K'Q$.

#### 3. D (Data / Delay) Flip-Flop
- **Operation:** Single input $D$; transfers $D$ directly to $Q^+$ on the clock edge. Ideal for registers.
- **Characteristic Table:**

| $D$ | $Q^+$ | Operation |
| :---: | :---: | :--- |
| $0$ | $0$ | Reset / Store $0$ |
| $1$ | $1$ | Set / Store $1$ |

- **Characteristic Equation:** $Q^+ = D$.

#### 4. T (Toggle) Flip-Flop
- **Operation:** Obtained by tying $J = K = T$. Holds when $T = 0$ and toggles when $T = 1$. Ideal for counters.
- **Characteristic Table:**

| $T$ | $Q^+$ | Operation |
| :---: | :---: | :--- |
| $0$ | $Q$ | Hold |
| $1$ | $Q'$ | Toggle |

- **Characteristic Equation:** $Q^+ = T \oplus Q = TQ' + T'Q$.

---

### Q12. Explain the SISO, SIPO, PISO and PIPO shift registers with block diagrams. Explain the operations of a universal shift register.

**Answer:**

A **shift register** is a cascade of D flip-flops sharing a common clock, used to store and shift binary data.

#### 1. Four Types of Shift Registers

**A. SISO (Serial-In, Serial-Out):**
- Data enters 1 bit per clock pulse at the first FF and exits 1 bit per clock pulse from the last FF. Used for time delays.
```text
Serial In ──► [ FF0 ] ──► [ FF1 ] ──► [ FF2 ] ──► [ FF3 ] ──► Serial Out
```

**B. SIPO (Serial-In, Parallel-Out):**
- Data enters serially, and all bits are read simultaneously from the parallel outputs $Q_0\text{--}Q_3$. Used for serial-to-parallel conversion.
```text
Serial In ──► [ FF0 ] ──► [ FF1 ] ──► [ FF2 ] ──► [ FF3 ]
                 │           │           │           │
                 ▼           ▼           ▼           ▼
                Q0          Q1          Q2          Q3  (Parallel Out)
```

**C. PISO (Parallel-In, Serial-Out):**
- All bits are loaded simultaneously in 1 clock cycle, then shifted out serially 1 bit per clock pulse. Used for parallel-to-serial transmission.
```text
              D0          D1          D2          D3  (Parallel In)
               │           │           │           │
               ▼           ▼           ▼           ▼
            [ FF0 ] ──► [ FF1 ] ──► [ FF2 ] ──► [ FF3 ] ──► Serial Out
```

**D. PIPO (Parallel-In, Parallel-Out):**
- All bits are loaded and read simultaneously in a single clock cycle. Used for fast temporary CPU storage.
```text
              D0          D1          D2          D3  (Parallel In)
               ▼           ▼           ▼           ▼
            [ FF0 ]     [ FF1 ]     [ FF2 ]     [ FF3 ]
               ▼           ▼           ▼           ▼
              Q0          Q1          Q2          Q3  (Parallel Out)
```

#### 2. Universal Shift Register
A **Universal Shift Register** combines all four modes using a 4:1 MUX before each D flip-flop, controlled by two mode select lines ($S_1, S_0$):

| $S_1$ | $S_0$ | Operation Performed |
| :---: | :---: | :--- |
| $0$ | $0$ | **Hold (No Change)** — retains current stored data |
| $0$ | $1$ | **Shift Right** — shifts bits from left to right |
| $1$ | $0$ | **Shift Left** — shifts bits from right to left |
| $1$ | $1$ | **Parallel Load** — loads all $n$ bits simultaneously |

---

### Q13. Explain up, down and up/down counters with 3-bit count sequences. Find the number of flip-flops needed for MOD-5, MOD-12 and MOD-32 counters, and the output frequency of a 4-bit counter driven by a $32\text{ kHz}$ clock.

**Answer:**

#### 1. Up, Down, and Up/Down Counters
1. **Up Counter:** Increments its binary count by $1$ on each clock pulse.
   - *3-bit sequence:* $000 \rightarrow 001 \rightarrow 010 \rightarrow 011 \rightarrow 100 \rightarrow 101 \rightarrow 110 \rightarrow 111 \rightarrow 000$.
2. **Down Counter:** Decrements its binary count by $1$ on each clock pulse.
   - *3-bit sequence:* $111 \rightarrow 110 \rightarrow 101 \rightarrow 100 \rightarrow 011 \rightarrow 010 \rightarrow 001 \rightarrow 000 \rightarrow 111$.
3. **Up/Down Counter:** Contains a **mode control input ($M$)** that selects the counting direction dynamically:
   - When $M = 0$: Counts **Up** ($000 \rightarrow 001 \rightarrow \dots \rightarrow 111$).
   - When $M = 1$: Counts **Down** ($111 \rightarrow 110 \rightarrow \dots \rightarrow 000$).

#### 2. Number of Flip-Flops Required ($2^n \ge N$)
- **MOD-5 Counter ($N = 5$):**
  - $2^2 = 4 < 5$, $2^3 = 8 \ge 5 \implies$ **$3$ flip-flops**.
- **MOD-12 Counter ($N = 12$):**
  - $2^3 = 8 < 12$, $2^4 = 16 \ge 12 \implies$ **$4$ flip-flops**.
- **MOD-32 Counter ($N = 32$):**
  - $2^4 = 16 < 32$, $2^5 = 32 \ge 32 \implies$ **$5$ flip-flops**.

#### 3. Output Frequency of a 4-Bit Counter
An $n$-bit binary counter divides the input clock frequency by $2^n$:

$$
f_{\text{out}} = \frac{f_{\text{clk}}}{2^n}
$$

Given $n = 4$ and $f_{\text{clk}} = 32\text{ kHz}$:

$$
f_{\text{out}} = \frac{32\text{ kHz}}{2^4} = \frac{32\text{ kHz}}{16} = 2\text{ kHz}
$$

**Final Answer:** Output frequency $= 2\text{ kHz}$.

---

### Q14. Draw the state diagram for the state table below. Starting in state $A$, find the sequence of states and outputs for the input sequence $1, 1, 0, 1$.

| Present State | Input | Next State | Output |
| :---: | :---: | :---: | :---: |
| $A$ | $0$ | $A$ | $0$ |
| $A$ | $1$ | $B$ | $1$ |
| $B$ | $0$ | $A$ | $0$ |
| $B$ | $1$ | $B$ | $1$ |

**Answer:**

#### 1. Model Identification
Because the output depends on both the **Present State** and the **Input** (e.g., from state $A$, input $0 \rightarrow$ output $0$, while input $1 \rightarrow$ output $1$), this is a **Mealy Machine**. Transition arrows are labeled in the format **`Input / Output`**.

#### 2. State Diagram
- From **$A$**: self-loop `0 / 0`; arrow to $B$ labeled `1 / 1`.
- From **$B$**: self-loop `1 / 1`; arrow to $A$ labeled `0 / 0`.

```text
      0 / 0                     1 / 1
     ┌─────┐                   ┌─────┐
     ▼     │      1 / 1        ▼     │
   (  A  ) ────────────────► (  B  )
           ◄────────────────
                  0 / 0
```

#### 3. Step-by-Step Trace for Input Sequence `1, 1, 0, 1` (Starting at State $A$)

| Step | Present State | Input | Next State | Output |
| :---: | :---: | :---: | :---: | :---: |
| 1 | $A$ | $1$ | $B$ | **$1$** |
| 2 | $B$ | $1$ | $B$ | **$1$** |
| 3 | $B$ | $0$ | $A$ | **$0$** |
| 4 | $A$ | $1$ | $B$ | **$1$** |

#### 4. Final Result
- **State Sequence:** $A \rightarrow B \rightarrow B \rightarrow A \rightarrow B$
- **Output Sequence:** `1, 1, 0, 1`

---

### Q15. Explain the Moore and Mealy models of a finite state machine with output formulas and a comparison table.

**Answer:**

#### 1. Overview of Finite State Machines (FSMs)
A **Finite State Machine (FSM)** is a synchronous sequential circuit consisting of a finite number of states stored in flip-flops, next-state combinational logic, and output combinational logic. FSMs are modeled as either **Moore** or **Mealy** machines.

#### 2. Moore Machine
- **Definition:** A Moore machine is an FSM whose output depends **exclusively on the Present State** $S(t)$ and is completely independent of the current input $X(t)$.
- **Formulas:**
  - Next State: $S(t+1) = f(S(t), X(t))$
  - Output: $Y(t) = g(S(t))$
- **Block Structure:**
```text
Inputs ──► [ Next-State Logic ] ──► [ State Register ] ──► [ Output Logic ] ──► Outputs
                  ▲                         │
                  └─────────────────────────┘
```

#### 3. Mealy Machine
- **Definition:** A Mealy machine is an FSM whose output depends on **both the Present State** $S(t)$ **and the Present Input** $X(t)$.
- **Formulas:**
  - Next State: $S(t+1) = f(S(t), X(t))$
  - Output: $Y(t) = g(S(t), X(t))$
- **Block Structure:**
```text
Inputs ─┬─► [ Next-State Logic ] ──► [ State Register ] ──► [ Output Logic ] ──► Outputs
        │          ▲                         │                     ▲
        │          └─────────────────────────┘                     │
        └──────────────────────────────────────────────────────────┘
```

#### 4. Comprehensive Comparison Table

| Feature | Moore Machine | Mealy Machine |
| :--- | :--- | :--- |
| **Output Dependency** | Present State only. | Present State and Present Input. |
| **Output Formula** | $Y(t) = g(S(t))$ | $Y(t) = g(S(t), X(t))$ |
| **State Diagram Label** | Output inside state circle (`State / Output`). | Output on transition arrow (`Input / Output`). |
| **State Count** | Usually requires **more states**. | Usually requires **fewer states** (less flip-flop hardware). |
| **Response Time** | Slower by 1 clock cycle (changes only after clock edge). | Faster (responds immediately to input changes). |
| **Glitch Immunity** | High — outputs are synchronous and glitch-free. | Lower — asynchronous input glitches can pass to outputs. |
| **Best Use Case** | Traffic light controllers, safe synchronous systems. | Sequence detectors, compact high-speed controllers. |