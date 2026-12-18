# Digital Logic and Design — Complete Solved Question Bank

*(Contains all **85 Section A (3-Mark)** questions and all **48 Section B (6-Mark)** questions in a single file, formatted for exam writing with a 1-line gap between points.)*

# Section A: 3-Mark Questions (Q1–Q85)

### **Q1.** Define Digital Logic and Design.

**Answer:**

* **Digital Logic** is the branch of electronics and computer engineering that deals with binary values ($0$ and $1$) and logical operations performed on them using Boolean algebra.

* **Digital Design** is the process of planning, simplifying, and building digital circuits using logic gates, flip-flops, and integrated circuits to perform specific computational or control tasks.

* **Key Role:** Digital Logic and Design (DLD) forms the hardware foundation of all modern computers, smartphones, microcontrollers, and embedded systems.

* **Core Components:** It combines **combinational circuits** (adders, multiplexers, decoders) and **sequential circuits** (latches, flip-flops, counters, registers) to process and store information.

### **Q2.** Differentiate between analog and digital signals.

**Answer:**

| Feature | Analog Signal | Digital Signal | 
| ----- | ----- | ----- | 
| **Nature** | Continuous in time and amplitude; infinite intermediate values. | Discrete in time and amplitude; finite levels ($0$ and $1$). | 
| **Waveform** | Smooth, continuous sine or irregular wave. | Square wave (step-like transitions between LOW and HIGH). | 
| **Noise Immunity** | Easily distorted by electrical noise. | Highly immune to noise; easily regenerated. | 
| **Storage & Processing** | Difficult to store and process mathematically. | Easy to store in memory, compress, encrypt, and process. | 
| **Examples** | Human voice, sound waves, temperature. | Binary data, digital clocks, logic levels ($0\text{ V}$ / $5\text{ V}$). | 

### **Q3.** Why do digital systems use only 0 and 1?

**Answer:**

1. **Simple Hardware Implementation:** Transistors act as reliable two-state switches: **OFF** ($0$) and **ON** ($1$).

2. **High Noise Immunity:** Two wide voltage bands (e.g., $0\text{ V}$ and $5\text{ V}$) prevent minor electrical noise from corrupting data.

3. **Boolean Algebra Alignment:** Binary maps directly to **FALSE** ($0$) and **TRUE** ($1$), enabling mathematical circuit simplification.

4. **Reliable Storage & Transmission:** Two-state memory cells are cheaper, faster, and less error-prone than multi-level storage.

### **Q4.** What is a logic gate? Name the basic gates.

**Answer:**

* **Logic Gate:** The fundamental electronic building block of a digital circuit that takes one or more binary inputs ($0$ or $1$) and produces a single binary output according to a Boolean rule.

* **Three Basic Logic Gates:**

  1. **AND Gate (**$Y = A \cdot B$**):** Outputs $1$ only when **all** inputs are $1$.

  2. **OR Gate (**$Y = A + B$**):** Outputs $1$ when **at least one** input is $1$.

  3. **NOT Gate / Inverter (**$Y = A'$**):** Outputs the complement (opposite) of its single input.

### **Q5.** Define base (radix) of a number system. Give the base of binary, octal and hexadecimal.

**Answer:**

* **Base (Radix):** The total number of unique digits/symbols (including zero) used in a positional number system. In base $r$, valid digits range from $0$ to $r - 1$, and positions carry weights $r^0, r^1, r^2, \dots$.

* **Bases:**

  1. **Binary:** Base $= 2$ (Digits: $0, 1$).

  2. **Octal:** Base $= 8$ (Digits: $0\text{--}7$).

  3. **Hexadecimal:** Base $= 16$ (Digits: $0\text{--}9, \text{A--F}$).

### **Q6.** What is a nibble? What is a byte?

**Answer:**

* **Nibble:** A group of **4 bits** (half a byte). Represents $2^4 = 16$ values ($0\text{--}15$) and corresponds to **1 hexadecimal digit**.

* **Byte:** A group of **8 bits** (2 nibbles). Represents $2^8 = 256$ values ($0\text{--}255$) and is the standard unit of memory (stores 1 ASCII character).

### **Q7.** Convert $(25)_{10}$ to binary.

**Answer:**
Repeated division by $2$:

* $25 \div 2 = 12$, Remainder $= 1$ (LSB)

* $12 \div 2 = 6$, Remainder $= 0$

* $6 \div 2 = 3$, Remainder $= 0$

* $3 \div 2 = 1$, Remainder $= 1$

* $1 \div 2 = 0$, Remainder $= 1$ (MSB)

* Reading bottom to top: $(25)_{10} = (11001)_2$.

### **Q8.** Convert $(101101)_2$ to decimal.

**Answer:**

$$
(101101)_2 = 1(2^5) + 0(2^4) + 1(2^3) + 1(2^2) + 0(2^1) + 1(2^0) = 32 + 0 + 8 + 4 + 0 + 1 = (45)_{10}
$$

### **Q9.** Convert $(347)_8$ to decimal.

**Answer:**

$$
(347)_8 = 3(8^2) + 4(8^1) + 7(8^0) = 3(64) + 4(8) + 7(1) = 192 + 32 + 7 = (231)_{10}
$$

### **Q10.** Convert $(3\text{B})_{16}$ to decimal.

**Answer:**
Since $\text{B} = 11$:

$$
(3\text{B})_{16} = 3(16^1) + 11(16^0) = 48 + 11 = (59)_{10}
$$

### **Q11.** Convert $(10101111)_2$ to hexadecimal.

**Answer:**
Group into 4-bit nibbles from right to left: `1010` `1111`.

* $1010_2 = 10 = \text{A}_{16}$

* $1111_2 = 15 = \text{F}_{16}$

* **Final Answer:** $(10101111)_2 = (\text{AF})_{16}$.

### **Q12.** Convert $(57)_8$ to binary.

**Answer:**
Convert each octal digit to 3 binary bits:

* $5_8 = 101_2$, $7_8 = 111_2$

* **Final Answer:** $(57)_8 = (101111)_2$.

### **Q13.** Perform the binary addition $1011 + 0101$.

**Answer:**

```
Carry: 1 1 1 1
         1 0 1 1  (11)
     +   0 1 0 1  ( 5)
     -----------
       1 0 0 0 0  (16)

```

* **Final Answer:** $(10000)_2$.

### **Q14.** Find the 1's complement of `10110010`.

**Answer:**
Invert every bit ($0 \to 1$, $1 \to 0$):

* **Final Answer:** `01001101`.

### **Q15.** Find the 2's complement of `11001100`.

**Answer:**

1. 1's complement of `11001100` \$= \\text{`00110011`}\$.

2. Add $1$: `00110011` $+ 1 =$ **`00110100`**.

### **Q16.** State the formula for subtraction using 2's complement.

**Answer:**

$$
A - B = A + (\text{2's complement of } B)
$$

* If a **final carry (**$1$**)** is generated: discard the carry; the remaining bits are the positive answer.

* If **no carry (**$0$**)** is generated: the answer is negative and in 2's complement form (take 2's complement and add a $-$ sign for magnitude).

### **Q17.** Define minterm and maxterm.

**Answer:**

* **Minterm (**$m_i$**):** A product (AND) term containing every variable exactly once ($1 \to$ true, $0 \to$ complemented). Evaluates to $1$ for only one input row. Example: $m_1 = A'B$.

* **Maxterm (**$M_i$**):** A sum (OR) term containing every variable exactly once ($0 \to$ true, $1 \to$ complemented). Evaluates to $0$ for only one input row. Example: $M_1 = A + B'$.

### **Q18.** Write the canonical SOP for $F(A,B) = \Sigma m(0,3)$.

**Answer:**

* $m_0 (00) = A'B'$, $m_3 (11) = AB$.

* **Final Answer:** $F(A,B) = A'B' + AB$.

### **Q19.** Simplify $F = AB + AB'$.

**Answer:**

$$
F = A(B + B') \quad (\text{Distributive Law})
$$

$$
F = A \cdot 1 = A \quad (\text{Complement & Identity Laws})
$$

### **Q20.** State De Morgan's theorem for $(A + B + C)'$.

**Answer:**
The complement of a sum equals the product of the complements:

$$
(A + B + C)' = A' \cdot B' \cdot C'
$$

### **Q21.** Write the truth table of an XNOR gate.

**Answer:**
Expression: $Y = (A \oplus B)' = AB + A'B'$.

| $A$ | $B$ | $Y$ | 
| ----- | ----- | ----- | 
| $0$ | $0$ | $1$ | 
| $0$ | $1$ | $0$ | 
| $1$ | $0$ | $0$ | 
| $1$ | $1$ | $1$ | 

### **Q22.** Why are NAND and NOR called universal gates?

**Answer:**

* They are called **universal gates** because any basic gate (NOT, AND, OR) and therefore **any Boolean function** can be built using **only NAND gates** or **only NOR gates**.

* In IC manufacturing, using a single gate type reduces cost, simplifies layout, and improves switching speed.

### **Q23.** Implement a NOT gate using only a NOR gate.

**Answer:**
Connect both inputs of a 2-input NOR gate together to $A$:

$$
Y = (A + A)' = A'
$$

```
      ┌─────┐
A ──┬─┤     │
    │ │ NOR ○─── Y = A'
    └─┤     │
      └─────┘

```

### **Q24.** State the grouping rules for K-map cells (group sizes and adjacency).

**Answer:**

1. Group sizes must be powers of $2$: $1, 2, 4, 8, 16$.

2. Only horizontally or vertically adjacent cells can be grouped (**never diagonal**).

3. Wrap-around adjacency applies (top-to-bottom, left-to-right, and all four corners).

4. Always form the **largest possible groups** using the **minimum number of groups** (overlapping is allowed).

### **Q25.** Write the Boolean expression for a 2:1 MUX.

**Answer:**
For data inputs $I_0, I_1$ and select line $S$:

$$
Y = S'I_0 + SI_1
$$

### **Q26.** Write the Boolean expressions for a 1:2 DEMUX.

**Answer:**
For data input $D$, select line $S$, and outputs $Y_0, Y_1$:

$$
Y_0 = S'D, \qquad Y_1 = SD
$$

### **Q27.** Write the Boolean expressions for $Y_1$ and $Y_0$ of a 4-to-2 encoder.

**Answer:**
For inputs $D_0, D_1, D_2, D_3$:

$$
Y_1 = D_2 + D_3, \qquad Y_0 = D_1 + D_3
$$

### **Q28.** Differentiate between a latch and a flip-flop.

**Answer:**

| Feature | Latch | Flip-Flop | 
| ----- | ----- | ----- | 
| **Triggering** | Level-triggered (Enable HIGH/LOW). | Edge-triggered (Clock rising/falling edge). | 
| **Clock** | No clock required. | Requires a clock signal. | 
| **Complexity** | Fewer gates, faster. | More gates (two latches), synchronous. | 
| **Use** | Asynchronous temporary storage. | Registers, counters, synchronous CPUs. | 

### **Q29.** Calculate the output frequency of a 2-bit counter with a $1000\text{ Hz}$ clock.

**Answer:**

$$
f_{\text{out}} = \frac{f_{\text{clk}}}{2^n} = \frac{1000}{2^2} = \frac{1000}{4} = 250\text{ Hz}
$$

### **Q30.** What is logic in digital circuits? Explain with the example of a login that needs a correct password AND a correct OTP.

**Answer:**

* **Logic** is the set of binary decision-making rules (AND, OR, NOT) implemented in hardware to compute binary outputs from binary inputs.

* **Login Example:** Let $P = 1$ (valid password), $O = 1$ (valid OTP), and $L = P \cdot O$ (login allowed). The AND gate outputs $L = 1$ **only when** both $P = 1$ and $O = 1$.

### **Q31.** List any four areas of computer science for which DLD provides the foundation.

**Answer:**

1. Computer Architecture & Organization (CPUs, ALUs, caches).

2. Microprocessors & Embedded Systems / IoT.

3. VLSI, ASIC, and FPGA Chip Design (Verilog/VHDL).

4. Computer Memory & Storage Systems (RAM, ROM, registers).

### **Q32.** Find the decimal value of $(2\text{AF})_{16}$ using positional notation.

**Answer:**

$$
(2\text{AF})_{16} = 2(16^2) + 10(16^1) + 15(16^0) = 512 + 160 + 15 = (687)_{10}
$$

### **Q33.** Why does one octal digit correspond to 3 bits and one hexadecimal digit to 4 bits?

**Answer:**

* Octal has base $8 = 2^3$, so exactly **3 bits** represent all 8 digits ($000_2\text{--}111_2$).

* Hexadecimal has base $16 = 2^4$, so exactly **4 bits** represent all 16 digits ($0000_2\text{--}1111_2$).

### **Q34.** Give one use each of the binary, decimal and hexadecimal number systems.

**Answer:**

1. **Binary:** Internal data storage and processing in all digital computers.

2. **Decimal:** Everyday human arithmetic, currency, and displays.

3. **Hexadecimal:** Compact representation of memory addresses, MAC addresses, and CSS color codes (`#FF5733`).

### **Q35.** Convert $(72)_{10}$ to binary.

**Answer:**
$72 \div 2 = 36\text{ R }0$; $36 \div 2 = 18\text{ R }0$; $18 \div 2 = 9\text{ R }0$; $9 \div 2 = 4\text{ R }1$; $4 \div 2 = 2\text{ R }0$; $2 \div 2 = 1\text{ R }0$; $1 \div 2 = 0\text{ R }1$.

* **Final Answer:** $(72)_{10} = (1001000)_2$.

### **Q36.** Convert $(2\text{FA})_{16}$ to decimal.

**Answer:**

$$
(2\text{FA})_{16} = 2(256) + 15(16) + 10(1) = 512 + 240 + 10 = (762)_{10}
$$

### **Q37.** Convert $(110101101)_2$ to octal.

**Answer:**
Group in 3 bits from right: `110` `101` `101` $\implies$ $6, 5, 5$.

* **Final Answer:** $(655)_8$.

### **Q38.** Convert $(7\text{C})_{16}$ to binary.

**Answer:**
$7_{16} = 0111_2$, $\text{C}_{16} = 1100_2$.

* **Final Answer:** $(01111100)_2$.

### **Q39.** Convert $(526)_8$ to decimal.

**Answer:**

$$
(526)_8 = 5(64) + 2(8) + 6(1) = 320 + 16 + 6 = (342)_{10}
$$

### **Q40.** Convert $(\text{A}5)_{16}$ to octal.

**Answer:**

1. Hex to Binary: $\text{A}5_{16} = 1010\,0101_2$.

2. Group in 3 bits from right: `010` `100` `101` $\implies$ $(245)_8$.

### **Q41.** Perform the binary subtraction $1101 - 0101$.

**Answer:**

```
  1 1 0 1  (13)
- 0 1 0 1  ( 5)
---------
  1 0 0 0  ( 8)

```

* **Final Answer:** $(1000)_2$.

### **Q42.** Perform $1100_2 \div 10_2$ and verify the result in decimal.

**Answer:**

* $1100_2 \div 10_2 = 110_2$ (Remainder $0$).

* **Verification:** $12_{10} \div 2_{10} = 6_{10} = 110_2$.

### **Q43.** Perform the binary addition $11010 + 10101$.

**Answer:**

```
    1 1 0 1 0  (26)
  + 1 0 1 0 1  (21)
  -----------
  1 0 1 1 1 1  (47)

```

* **Final Answer:** $(101111)_2$.

### **Q44.** Find the 2's complement of `10101010`.

**Answer:**

1. 1's complement \$= \\text{`01010101`}\$.

2. Add $1$: **`01010110`**.

### **Q45.** State the identity, null, idempotent and complement laws of Boolean algebra.

**Answer:**

1. **Identity:** $A + 0 = A$, $A \cdot 1 = A$.

2. **Null:** $A + 1 = 1$, $A \cdot 0 = 0$.

3. **Idempotent:** $A + A = A$, $A \cdot A = A$.

4. **Complement:** $A + A' = 1$, $A \cdot A' = 0$.

### **Q46.** State the absorption laws and prove that $A + AB = A$.

**Answer:**

* **Absorption Laws:** $A + AB = A$ and $A(A + B) = A$.

* **Proof:** $A + AB = A(1 + B) = A \cdot 1 = A$.

### **Q47.** Verify $(AB)' = A' + B'$ using a truth table.

**Answer:**

| $A$ | $B$ | $AB$ | $(AB)'$ | $A'$ | $B'$ | $A'+B'$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | 
| $0$ | $1$ | $0$ | $1$ | $1$ | $0$ | $1$ | 
| $1$ | $0$ | $0$ | $1$ | $0$ | $1$ | $1$ | 
| $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | 

Columns $(AB)'$ and $A'+B'$ match identically. Verified!

### **Q48.** Evaluate $A'B + BC$ for $A = 1, B = 1, C = 0$.

**Answer:**

$$
A'B + BC = (0 \cdot 1) + (1 \cdot 0) = 0 + 0 = 0
$$

### **Q49.** Write the canonical POS expression for $F(A,B) = \Pi M(0,3)$.

**Answer:**

* $M_0 (00) = (A + B)$, $M_3 (11) = (A' + B')$.

* **Final Answer:** $F(A,B) = (A + B)(A' + B')$.

### **Q50.** Simplify $(A + B)(A + C)$ using the rule $(X + Y)(X + Z) = X + YZ$.

**Answer:**
With $X = A, Y = B, Z = C$: $(A + B)(A + C) = A + BC$.

### **Q51.** Write the canonical SOP expression for $F(A,B,C) = \Sigma m(1,4,7)$.

**Answer:**

$$
F(A,B,C) = A'B'C + AB'C' + ABC
$$

### **Q52.** Express $F(A,B,C) = \Sigma m(1,2,3,6,7)$ in $\Pi M$ form.

**Answer:**
Missing indices from $\{0\text{--}7\}$ are $0, 4, 5$:

$$
F(A,B,C) = \Pi M(0, 4, 5)
$$

### **Q53.** Write the Boolean expressions and truth tables of the NAND and NOR gates.

**Answer:**
NAND: $Y = (AB)'$; NOR: $Y = (A + B)'$.

| $A$ | $B$ | NAND | NOR | 
| ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $1$ | $1$ | 
| $0$ | $1$ | $1$ | $0$ | 
| $1$ | $0$ | $1$ | $0$ | 
| $1$ | $1$ | $0$ | $0$ | 

### **Q54.** Calculate $(0 + 0)'$ and $1 \oplus 1$.

**Answer:**

* $(0 + 0)' = 0' = 1$.

* $1 \oplus 1 = 0$.

### **Q55.** Implement a NOT gate using only a NAND gate.

**Answer:**
Tie both inputs of a NAND gate to $A$: $Y = (A \cdot A)' = A'$.

### **Q56.** Simplify $F(A,B) = \Sigma m(2,3)$ using a K-map.

**Answer:**
Grouping $m_2 (10)$ and $m_3 (11)$ in row $A = 1$ eliminates $B$: $F(A,B) = A$.

### **Q57.** Simplify $F(A,B,C,D) = \Sigma m(0,1,2,3)$ using a K-map.

**Answer:**
Cells $m_0, m_1, m_2, m_3$ form the entire top row ($AB = 00$), eliminating $C$ and $D$: $F = A'B'$.

### **Q58.** Draw the minterm positions of a 3-variable K-map. Why is Gray code order used?

**Answer:**

| $A \setminus BC$ | $00$ | $01$ | $11$ | $10$ | 
| ----- | ----- | ----- | ----- | ----- | 
| $0$ | $m_0$ | $m_1$ | $m_3$ | $m_2$ | 
| $1$ | $m_4$ | $m_5$ | $m_7$ | $m_6$ | 

* **Why Gray Code:** Adjacent columns differ by only **1 bit**, allowing adjacent cells to cancel the changing variable via $X + X' = 1$.

### **Q59.** Differentiate between a half adder and a full adder.

**Answer:**

* **Half Adder:** 2 inputs ($A, B$), 2 outputs ($\text{Sum}, \text{Carry}$), cannot add a carry-in ($C_{\text{in}}$).

* **Full Adder:** 3 inputs ($A, B, C_{\text{in}}$), 2 outputs ($\text{Sum}, C_{\text{out}}$), adds carry-in and can be cascaded for multi-bit addition.

### **Q60.** Write the Boolean expressions for $\text{Sum}$ and $C_{\text{out}}$ of a full adder.

**Answer:**

$$
\text{Sum} = A \oplus B \oplus C_{\text{in}}, \qquad C_{\text{out}} = AB + BC_{\text{in}} + AC_{\text{in}}
$$

### **Q61.** Write the truth table of a half subtractor.

**Answer:**
$D = A \oplus B$, $B_{\text{out}} = A'B$.

| $A$ | $B$ | $D$ | $B_{\text{out}}$ | 
| ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $0$ | 
| $0$ | $1$ | $1$ | $1$ | 
| $1$ | $0$ | $1$ | $0$ | 
| $1$ | $1$ | $0$ | $0$ | 

### **Q62.** Find the Difference and $B_{\text{out}}$ of a full subtractor when $A = 0, B = 1, B_{\text{in}} = 0$.

**Answer:**

* $D = 0 \oplus 1 \oplus 0 = 1$.

* $B_{\text{out}} = A'B + A'B_{\text{in}} + BB_{\text{in}} = (1)(1) + 0 + 0 = 1$.

### **Q63.** How many select lines are needed for a 16:1 MUX? State the general rule.

**Answer:**

* **Rule:** For $N = 2^n$ inputs, select lines $n = \log_2(N)$.

* For $N = 16$: $n = \log_2(16) =$ **4 select lines**.

### **Q64.** List the gates required to build a 2:1 MUX and a 1:2 DEMUX.

**Answer:**

* **2:1 MUX:** 1 NOT gate, 2 AND gates, 1 OR gate.

* **1:2 DEMUX:** 1 NOT gate, 2 AND gates.

### **Q65.** Give three applications each of multiplexers and demultiplexers.

**Answer:**

* **MUX:** Data routing, parallel-to-serial conversion, implementing Boolean functions.

* **DEMUX:** Serial-to-parallel conversion, memory chip selection, ALU output distribution.

### **Q66.** Differentiate between an encoder and a decoder.

**Answer:**

* **Encoder:** Converts $2^n$ inputs into an $n$-bit binary code (uses OR gates).

* **Decoder:** Converts an $n$-bit binary code into $2^n$ unique outputs (uses AND & NOT gates).

### **Q67.** Write the Boolean expressions for the outputs of a 2-to-4 decoder.

**Answer:**
$Y_0 = A_1'A_0'$, $Y_1 = A_1'A_0$, $Y_2 = A_1A_0'$, $Y_3 = A_1A_0$.

### **Q68.** A decoder has $n$ input lines. How many output lines can it have? How many outputs does a 4-input decoder have?

**Answer:**

* Maximum outputs $= 2^n$.

* For $n = 4$: $2^4 =$ **16 outputs**.

### **Q69.** List any three applications of encoders.

**Answer:**

1. Keyboard encoding (key press to ASCII/binary).

2. Priority interrupt handling in CPUs.

3. Reducing bus wire count during data transmission.

### **Q70.** Write the characteristic equations of the SR and JK flip-flops.

**Answer:**

* **SR:** $Q(\text{next}) = S + R'Q$ (with $SR = 0$).

* **JK:** $Q(\text{next}) = JQ' + K'Q$.

### **Q71.** What is an excitation table? How is it different from a characteristic table?

**Answer:**

* **Excitation Table:** Gives required **inputs** for a desired $Q \to Q(\text{next})$ transition (used for *circuit design*).

* **Characteristic Table:** Gives $Q(\text{next})$ from known **inputs** and $Q$ (used for *circuit analysis*).

### **Q72.** How is a T flip-flop obtained from a JK flip-flop?

**Answer:**
Connect $J$ and $K$ together as a single input $T$ ($J = K = T$). $T = 0$ holds state; $T = 1$ toggles state.

### **Q73.** What does $X$ (don't care) mean in an excitation table?

**Answer:**
$X$ means the input can be either $0$ or $1$ without changing the transition, allowing larger K-map groups and simpler circuits.

### **Q74.** Find the minimum number of flip-flops required for a MOD-6 counter and a MOD-20 counter.

**Answer:**
Using $2^n \ge N$:

* **MOD-6:** $2^3 = 8 \ge 6 \implies$ **3 flip-flops**.

* **MOD-20:** $2^5 = 32 \ge 20 \implies$ **5 flip-flops**.

### **Q75.** A 3-bit binary counter is driven by a $16\text{ kHz}$ clock. Find the output frequency.

**Answer:**

$$
f_{\text{out}} = \frac{16\text{ kHz}}{2^3} = \frac{16}{8} = 2\text{ kHz}
$$

### **Q76.** What is a universal shift register? List the four operations it can perform.

**Answer:**
A shift register controlled by 2 select lines that supports bidirectional shifting and parallel loading.
**4 Operations:** Hold (No Change), Shift Right, Shift Left, Parallel Load.

### **Q77.** Differentiate between an up counter and a down counter with a 3-bit example of each.

**Answer:**

* **Up Counter:** Increments count ($000 \to 001 \to 010 \to 011 \to 100 \to 101 \to 110 \to 111 \to 000$).

* **Down Counter:** Decrements count ($111 \to 110 \to 101 \to 100 \to 011 \to 010 \to 001 \to 000 \to 111$).

### **Q78.** Define state table and state diagram.

**Answer:**

* **State Table:** Tabular listing of Present State, Input, Next State, and Output.

* **State Diagram:** Graphical view using circles for states and labeled arrows for transitions.

### **Q79.** Write the state table of a MOD-4 counter.

**Answer:**

| Present State ($Q_1Q_0$) | Next State ($Q_1^+Q_0^+$) | 
| ----- | ----- | 
| $00$ | $01$ | 
| $01$ | $10$ | 
| $10$ | $11$ | 
| $11$ | $00$ | 

### **Q80.** In a state diagram, what does an arrow labelled $1$ from state $A$ to state $B$ mean?

**Answer:**
When in Present State $A$ and input $= 1$, the circuit transitions to Next State $B$ on the next clock edge.

### **Q81.** What is a finite state machine (FSM)? List its main elements.

**Answer:**
An FSM is a sequential model with a finite number of states transitioning based on inputs and a clock.
**Main Elements:** States, Inputs, Outputs, Next-State Logic, Output Logic, Clock/Reset.

### **Q82.** Differentiate between the Moore and Mealy models.

**Answer:**

* **Moore:** Output depends on **Present State only**; output written inside state circles; more states; synchronous.

* **Mealy:** Output depends on **Present State & Input**; output written on arrows; fewer states; faster response.

### **Q83.** What is a memory element? Why do sequential circuits need memory?

**Answer:**

* A **memory element** (latch/flip-flop) stores 1 bit ($0$ or $1$).

* Sequential circuits need memory because their outputs depend on both **present inputs and previous states**.

### **Q84.** What is a register? How many flip-flops are needed for an 8-bit register?

**Answer:**
A **register** is a group of flip-flops sharing a clock to store a multi-bit binary word. An 8-bit register requires **8 flip-flops**.

### **Q85.** Define specification in digital system design. Give an example.

**Answer:**

* **Specification** is the clear written description of a system's inputs, outputs, behavior, and timing before design begins.

* *Example:* "A 2-bit synchronous up-counter cycling $00 \to 01 \to 10 \to 11 \to 00$ on rising clock edges with an active-HIGH reset."

# Section B: 6-Mark Questions (Q1–Q48)

### **Q1.** Explain the relationship Logic Gates $\to$ Digital Circuits $\to$ ALU $\to$ CPU $\to$ Computer. Why is DLD important for computer organization?

**Answer:**

1. **Logic Gates:** Basic physical building blocks (AND, OR, NOT, NAND, NOR) made from transistors that perform 1-bit Boolean operations.

2. **Digital Circuits:** Combining gates creates **combinational circuits** (Adders, MUX, Decoders) and **sequential circuits** (Flip-Flops, Registers, Counters).

3. **ALU (Arithmetic Logic Unit):** Built by combining multi-bit Adders, Subtractors, Shifters, and Logic Gates to perform arithmetic ($+, -, \times$) and logical (AND, OR, compare) operations.

4. **CPU (Central Processing Unit):** Combines the **ALU**, **Control Unit (FSM)**, and **Registers** to fetch, decode, and execute machine instructions.

5. **Computer System:** Connects the CPU with Memory (RAM/ROM) and I/O devices via address, data, and control buses.

* **Why DLD Is Important for Computer Organization:**

  * Explains how software instructions execute physically on silicon hardware.

  * Helps optimize speed (clock cycles), power consumption, and chip area.

  * Provides the foundation for understanding memory decoding, pipelining, and buses.

### **Q2.** Explain positional notation with examples for binary, octal and hexadecimal. Convert $101.101_2$ to decimal.

**Answer:**

* **Positional Notation:** Every digit's value depends on both the **digit itself** and its **position** (weight $= r^i$, where $r$ is the base; integer positions have $i \ge 0$, fractional positions have $i < 0$):
  

  $$
  N = \sum d_i \cdot r^i
  $$

* **Examples:**

  * **Binary (**$r=2$**):** $(110)_2 = 1(2^2) + 1(2^1) + 0(2^0) = 6_{10}$.

  * **Octal (**$r=8$**):** $(25)_8 = 2(8^1) + 5(8^0) = 21_{10}$.

  * **Hexadecimal (**$r=16$**):** $(1\text{A})_{16} = 1(16^1) + 10(16^0) = 26_{10}$.

* **Conversion of** $101.101_2$ **to Decimal:**
  

  $$
  101.101_2 = 1(2^2) + 0(2^1) + 1(2^0) + 1(2^{-1}) + 0(2^{-2}) + 1(2^{-3})
  $$

  $$
  = 4 + 0 + 1 + 0.5 + 0 + 0.125 = (5.625)_{10}
  $$

### **Q3.** Convert $(300)_{10}$ to hexadecimal and $(125)_{10}$ to octal, showing all steps.

**Answer:**
**1.** $(300)_{10}$ **to Hexadecimal (Repeated Division by 16):**

* $300 \div 16 = 18$, Remainder $= 12 = \text{C}$ (LSD)

* $18 \div 16 = 1$, Remainder $= 2$

* $1 \div 16 = 0$, Remainder $= 1$ (MSD)

* Reading bottom to top: $(300)_{10} = (12\text{C})_{16}$.

* *Check:* $1(256) + 2(16) + 12(1) = 300$.

**2.** $(125)_{10}$ **to Octal (Repeated Division by 8):**

* $125 \div 8 = 15$, Remainder $= 5$ (LSD)

* $15 \div 8 = 1$, Remainder $= 7$

* $1 \div 8 = 0$, Remainder $= 1$ (MSD)

* Reading bottom to top: $(125)_{10} = (175)_8$.

* *Check:* $1(64) + 7(8) + 5(1) = 125$.

### **Q4.** Convert $(753)_8$ to hexadecimal using binary as the intermediate step. Also convert $(2\text{F})_{16}$ to octal.

**Answer:**
**1.** $(753)_8 \to \text{Binary} \to \text{Hexadecimal}$**:**

* Octal to 3-bit Binary: $7 = 111$, $5 = 101$, $3 = 011 \implies 111101011_2$.

* Group into 4 bits from right (pad left with 0s): `0001` `1110` `1011`.

* Convert to Hex: $0001 = 1$, $1110 = 14 = \text{E}$, $1011 = 11 = \text{B}$.

* **Result:** $(753)_8 = (1\text{EB})_{16}$.

**2.** $(2\text{F})_{16} \to \text{Binary} \to \text{Octal}$**:**

* Hex to 4-bit Binary: $2 = 0010$, $\text{F} = 1111 \implies 00101111_2$.

* Group into 3 bits from right: `000` `101` `111`.

* Convert to Octal: $000 = 0$, $101 = 5$, $111 = 7$.

* **Result:** $(2\text{F})_{16} = (57)_8$.

### **Q5.** Perform $1010 - 0011$ using 2's complement. Then perform $0011 - 0101$ and explain the result.

**Answer:**
**1.** $1010 - 0011$ **(**$10 - 3 = +7$**):**

* 2's complement of $0011$: 1's comp $= 1100$, $+1 = 1101$.

* Add to $1010$:

  ```
      1 0 1 0
    + 1 1 0 1
    ---------
    1 0 1 1 1  (Carry = 1 -> Discard carry)
  
  ```

* **Result:** $(0111)_2 = +7$.

**2.** $0011 - 0101$ **(**$3 - 5 = -2$**):**

* 2's complement of $0101$: 1's comp $= 1010$, $+1 = 1011$.

* Add to $0011$:

  ```
      0 0 1 1
    + 1 0 1 1
    ---------
    0 1 1 1 0  (Carry = 0 -> Result is NEGATIVE)
  
  ```

* **Explanation:** Because no final carry is generated, `1110` is negative and in 2's complement form. Taking its 2's complement gives `0010` ($2$), so `1110` represents $-2$.

### **Q6.** Explain why complements are used in digital arithmetic. Compare 1's and 2's complement with examples.

**Answer:**

* **Why Complements Are Used:** They allow subtraction ($A - B$) to be performed using **addition hardware** ($A + (-B)$). A CPU only needs an **adder circuit** instead of separate adder and subtractor circuits, saving hardware and cost.

| Feature | 1's Complement | 2's Complement | 
| ----- | ----- | ----- | 
| **How Formed** | Invert all bits ($0 \leftrightarrow 1$). | 1's complement $+ 1$. | 
| **Zero Representation** | Two zeros: `+0` (`0000`) and `-0` (`1111`). | **Unique zero**: `0000` only. | 
| **Subtraction Carry** | End-around carry must be **added back** to LSB. | Final carry is simply **discarded**. | 
| **4-bit Signed Range** | $-7$ to $+7$. | $-8$ to $+7$. | 
| **Example (of `0101`)** | `1010` | `1011` | 

### **Q7.** Differentiate between SOP and POS. Convert the truth table with $F = 1$ at rows $(0, 2)$ into both canonical SOP and POS for two variables.

**Answer:**

* **SOP (Sum of Products):** OR of AND terms (minterms, $F = 1$ rows). Example: $AB + A'B'$.

* **POS (Product of Sums):** AND of OR terms (maxterms, $F = 0$ rows). Example: $(A + B)(A' + B')$.

| Row | $A$ | $B$ | $F$ | Term | 
| ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $1$ | $m_0 = A'B'$ | 
| $1$ | $0$ | $1$ | $0$ | $M_1 = A + B'$ | 
| $2$ | $1$ | $0$ | $1$ | $m_2 = AB'$ | 
| $3$ | $1$ | $1$ | $0$ | $M_3 = A' + B'$ | 

* **Canonical SOP:** $F(A,B) = \Sigma m(0, 2) = A'B' + AB'$.

* **Canonical POS:** $F(A,B) = \Pi M(1, 3) = (A + B')(A' + B')$.

### **Q8.** Simplify using Boolean laws: (a) $AB + A'C + BC$ (b) $(A + B)(A + B')$ (c) $A(A + B) + AB$.

**Answer:**
**(a)** $AB + A'C + BC$**:**

$$
= AB + A'C + BC(A + A') \quad (\text{Complement Law})
$$

$$
= AB + A'C + ABC + A'BC = AB(1 + C) + A'C(1 + B) = AB + A'C \quad (\text{Consensus Theorem})
$$

**(b)** $(A + B)(A + B')$**:**

$$
= A + BB' \quad (\text{Distributive Law: } (X+Y)(X+Z) = X+YZ)
$$

$$
= A + 0 = A \quad (\text{Complement & Identity Laws})
$$

**(c)** $A(A + B) + AB$**:**

$$
= AA + AB + AB = A + AB \quad (\text{Idempotent Law})
$$

$$
= A(1 + B) = A \quad (\text{Absorption Law})
$$

### **Q9.** Find the canonical POS for $F(A,B,C) = \Pi M(0,2,6)$ and express the same function in $\Sigma m$ form.

**Answer:**

* **Maxterms (**$0 \to$ **true,** $1 \to$ **complemented):**

  * $M_0 (000) = (A + B + C)$

  * $M_2 (010) = (A + B' + C)$

  * $M_6 (110) = (A' + B' + C)$

* **Canonical POS:** $F(A,B,C) = (A + B + C)(A + B' + C)(A' + B' + C)$.

* $\Sigma m$ **Form:** Take all remaining indices from $\{0\text{--}7\}$:
  

  $$
  F(A,B,C) = \Sigma m(1, 3, 4, 5, 7)
  $$

### **Q10.** Explain all seven logic gates with Boolean expressions and truth tables.

**Answer:**

1. **NOT (**$Y = A'$**):** Inverts input ($0 \to 1, 1 \to 0$).

2. **AND (**$Y = AB$**):** $1$ only when both inputs are $1$.

3. **OR (**$Y = A + B$**):** $1$ when at least one input is $1$.

4. **NAND (**$Y = (AB)'$**):** Complement of AND; $0$ only when both inputs are $1$.

5. **NOR (**$Y = (A + B)'$**):** Complement of OR; $1$ only when both inputs are $0$.

6. **XOR (**$Y = A \oplus B$**):** $1$ when inputs are **different**.

7. **XNOR (**$Y = (A \oplus B)'$**):** $1$ when inputs are **equal**.

| $A$ | $B$ | AND | OR | NAND | NOR | XOR | XNOR | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $0$ | $1$ | 
| $0$ | $1$ | $0$ | $1$ | $1$ | $0$ | $1$ | $0$ | 
| $1$ | $0$ | $0$ | $1$ | $1$ | $0$ | $1$ | $0$ | 
| $1$ | $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $1$ | 

### **Q11.** Implement AND, OR and NOT gates using only NAND gates. Draw the circuits.

**Answer:**

1. **NOT (1 NAND gate):** Tie inputs together: $Y = (A \cdot A)' = A'$.

2. **AND (2 NAND gates):** Feed NAND output into a NAND-NOT: $Y = ((AB)')' = AB$.

3. **OR (3 NAND gates):** Invert $A$ and $B$ with 2 NAND-NOTs, then feed into a 3rd NAND: $Y = (A' \cdot B')' = A + B$ (De Morgan's Law).

```
NOT:  A ─┬─[NAND]─ A'
         └─┘

AND:  A ─[NAND]─┬─[NAND]─ AB
      B ─┘      └─┘

OR:   A ─┬─[NAND]─ A' ─┐
         └─┘           ├─[NAND]─ A+B
      B ─┬─[NAND]─ B' ─┘
         └─┘

```

### **Q12.** Implement AND, OR and NOT gates using only NOR gates. Draw the circuits.

**Answer:**

1. **NOT (1 NOR gate):** Tie inputs together: $Y = (A + A)' = A'$.

2. **OR (2 NOR gates):** Feed NOR output into a NOR-NOT: $Y = ((A + B)')' = A + B$.

3. **AND (3 NOR gates):** Invert $A$ and $B$ with 2 NOR-NOTs, then feed into a 3rd NOR: $Y = (A' + B')' = AB$ (De Morgan's Law).

```
NOT:  A ─┬─[NOR]─ A'
         └─┘

OR:   A ─[NOR]─┬─[NOR]─ A+B
      B ─┘     └─┘

AND:  A ─┬─[NOR]─ A' ─┐
         └─┘          ├─[NOR]─ AB
      B ─┬─[NOR]─ B' ─┘
         └─┘

```

### **Q13.** Simplify $F(A,B,C) = \Sigma m(3,5,6,7)$ using a K-map.

**Answer:**

| $A \setminus BC$ | $00$ | $01$ | $11$ | $10$ | 
| ----- | ----- | ----- | ----- | ----- | 
| $A=0$ | $0$ ($m_0$) | $0$ ($m_1$) | $1$ ($m_3$) | $0$ ($m_2$) | 
| $A=1$ | $0$ ($m_4$) | $1$ ($m_5$) | $1$ ($m_7$) | $1$ ($m_6$) | 

* **Pair 1 (**$m_3, m_7$**):** $BC$

* **Pair 2 (**$m_5, m_7$**):** $AC$

* **Pair 3 (**$m_7, m_6$**):** $AB$

* **Simplified Expression:** $F(A,B,C) = AB + BC + AC$.

### **Q14.** Simplify $F(A,B,C,D) = \Sigma m(0,1,2,3,8,9,10,11)$ using a 4-variable K-map.

**Answer:**

| $AB \setminus CD$ | $00$ | $01$ | $11$ | $10$ | 
| ----- | ----- | ----- | ----- | ----- | 
| $00$ | $1$ ($0$) | $1$ ($1$) | $1$ ($3$) | $1$ ($2$) | 
| $01$ | $0$ ($4$) | $0$ ($5$) | $0$ ($7$) | $0$ ($6$) | 
| $11$ | $0$ ($12$) | $0$ ($13$) | $0$ ($15$) | $0$ ($14$) | 
| $10$ | $1$ ($8$) | $1$ ($9$) | $1$ ($11$) | $1$ ($10$) | 

* Row $00$ and Row $10$ wrap around vertically to form an **octet (group of 8)**.

* Across all 4 columns, $C$ and $D$ cancel. Across rows $00$ and $10$, $A$ cancels while $B = 0$ ($B'$) remains constant.

* **Final Answer:** $F(A,B,C,D) = B'$.

### **Q15.** Explain the 4:1 MUX with truth table, Boolean expression and working. How can it be built using 2:1 MUXes?

**Answer:**

* **Working:** A 4:1 MUX selects one of 4 data inputs ($I_0, I_1, I_2, I_3$) using 2 select lines ($S_1, S_0$) and routes it to output $Y$.

| $S_1$ | $S_0$ | Output $Y$ | 
| ----- | ----- | ----- | 
| $0$ | $0$ | $I_0$ | 
| $0$ | $1$ | $I_1$ | 
| $1$ | $0$ | $I_2$ | 
| $1$ | $1$ | $I_3$ | 

* **Boolean Expression:** $Y = S_1'S_0'I_0 + S_1'S_0I_1 + S_1S_0'I_2 + S_1S_0I_3$.

* **Building 4:1 MUX Using Three 2:1 MUXes:**

  * **MUX 1** takes $I_0, I_1$ with select $S_0 \to$ output $A$.

  * **MUX 2** takes $I_2, I_3$ with select $S_0 \to$ output $B$.

  * **MUX 3** takes $A, B$ with select $S_1 \to$ final output $Y$.

### **Q16.** Explain the 1:4 DEMUX with truth table and Boolean expressions. Differentiate between a MUX and a DEMUX.

**Answer:**

* **1:4 DEMUX:** Routes 1 data input ($D$) to one of 4 outputs ($Y_0\text{--}Y_3$) based on 2 select lines ($S_1, S_0$).

* **Expressions:** $Y_0 = S_1'S_0'D$, $Y_1 = S_1'S_0D$, $Y_2 = S_1S_0'D$, $Y_3 = S_1S_0D$.

| $S_1$ | $S_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $D$ | $0$ | $0$ | $0$ | 
| $0$ | $1$ | $0$ | $D$ | $0$ | $0$ | 
| $1$ | $0$ | $0$ | $0$ | $D$ | $0$ | 
| $1$ | $1$ | $0$ | $0$ | $0$ | $D$ | 

* **MUX vs. DEMUX:** MUX is Many-to-1 (Data Selector, parallel-to-serial); DEMUX is 1-to-Many (Data Distributor, serial-to-parallel).

### **Q17.** Explain the 8-to-3 encoder with truth table and Boolean expressions. What problem occurs if more than one input is active?

**Answer:**

* **8-to-3 (Octal-to-Binary) Encoder:** Converts 8 active-HIGH inputs ($D_0\text{--}D_7$) into a 3-bit binary output ($Y_2Y_1Y_0$).

* **Expressions:**

  * $Y_2 = D_4 + D_5 + D_6 + D_7$

  * $Y_1 = D_2 + D_3 + D_6 + D_7$

  * $Y_0 = D_1 + D_3 + D_5 + D_7$

* **Truth Table:** $D_0=1 \to 000$, $D_1=1 \to 001$, $D_2=1 \to 010$, $D_3=1 \to 011$, $D_4=1 \to 100$, $D_5=1 \to 101$, $D_6=1 \to 110$, $D_7=1 \to 111$.

* **Problem with Multiple Active Inputs:** If two inputs are $1$ simultaneously (e.g., $D_2=1$ and $D_4=1$), the OR gates produce $Y_2Y_1Y_0 = 110$ (which represents $D_6$, an invalid/corrupted output). **Solution:** Use a **Priority Encoder**.

### **Q18.** Explain the 3-to-8 decoder with truth table and Boolean expressions. List its applications.

**Answer:**

* **3-to-8 Decoder:** Converts a 3-bit binary input ($A_2A_1A_0$) into 8 mutually exclusive outputs ($Y_0\text{--}Y_7$), where only one output is $1$ for each input code.

* **Expressions:** $Y_0 = A_2'A_1'A_0'$, $Y_1 = A_2'A_1'A_0$, $Y_2 = A_2'A_1A_0'$, $Y_3 = A_2'A_1A_0$, $Y_4 = A_2A_1'A_0'$, $Y_5 = A_2A_1'A_0$, $Y_6 = A_2A_1A_0'$, $Y_7 = A_2A_1A_0$.

* **Applications:** Memory address decoding, instruction decoding in CPUs, 7-segment display drivers, and implementing combinational functions with OR gates.

### **Q19.** Explain SR, JK, D and T flip-flops with characteristic tables and characteristic equations.

**Answer:**

1. **SR Flip-Flop:** $Q^+ = S + R'Q$ ($SR=0$). $00 \to$ Hold, $01 \to 0$ (Reset), $10 \to 1$ (Set), $11 \to$ Invalid.

2. **JK Flip-Flop:** $Q^+ = JQ' + K'Q$. $00 \to$ Hold, $01 \to 0$, $10 \to 1$, $11 \to Q'$ (Toggle — fixes SR invalid state).

3. **D (Data/Delay) Flip-Flop:** $Q^+ = D$. $D=0 \to 0$, $D=1 \to 1$ (stores 1 bit cleanly).

4. **T (Toggle) Flip-Flop:** $Q^+ = T \oplus Q$. $T=0 \to$ Hold ($Q$), $T=1 \to$ Toggle ($Q'$).

### **Q20.** Differentiate between asynchronous and synchronous counters. Explain MOD-N counters and find the number of flip-flops required for a MOD-10 counter. Name the four types of shift registers.

**Answer:**

* **Asynchronous (Ripple) vs. Synchronous Counters:**

  * *Asynchronous:* Only the first FF gets the clock; each subsequent FF is clocked by the previous FF's output. Simple hardware, but suffers from cumulative **propagation delay**.

  * *Synchronous:* **All FFs share a common clock** simultaneously. Faster, no ripple delay, requires extra combinational logic.

* **MOD-**$N$ **Counter:** A counter that cycles through $N$ distinct states ($0$ to $N-1$) before resetting. Requires $n$ flip-flops where $2^n \ge N$.

* **MOD-10 (Decade) Counter:** $2^3 = 8 < 10 \le 2^4 = 16 \implies$ **4 flip-flops**.

* **Four Types of Shift Registers:** 1. SISO, 2. SIPO, 3. PISO, 4. PIPO.

# Additional Section B: 6-Mark Questions (Q21–Q48)

### **Q21.** Explain the AND, OR and NOT gates with truth tables. Show how the AND operation decides whether to allow a login that needs both a correct password and a correct OTP.

**Answer:**

* **AND (**$Y = AB$**):** $1$ only if both $A=1$ and $B=1$.

* **OR (**$Y = A + B$**):** $1$ if $A=1$ or $B=1$ or both.

* **NOT (**$Y = A'$**):** Inverts input ($0 \to 1, 1 \to 0$).

* **Login Decision (**$L = P \cdot O$**):**

  * $P=0, O=0 \implies L=0$ (Denied)

  * $P=0, O=1 \implies L=0$ (Denied)

  * $P=1, O=0 \implies L=0$ (Denied)

  * $P=1, O=1 \implies L=1$ (**Allowed**)

### **Q22.** Compare the decimal, binary, octal and hexadecimal number systems by base, symbols and use. Find the number of combinations possible with 6 bits and 8 bits, and state the range of values 8 bits can represent.

**Answer:**

| System | Base | Symbols | Primary Use | 
| ----- | ----- | ----- | ----- | 
| Decimal | $10$ | $0\text{--}9$ | Human arithmetic & displays | 
| Binary | $2$ | $0, 1$ | Computer hardware & logic | 
| Octal | $8$ | $0\text{--}7$ | Compact 3-bit binary shorthand, Unix permissions | 
| Hexadecimal | $16$ | $0\text{--}9, \text{A--F}$ | Memory addresses, MAC addresses, CSS colors | 

* **6-bit combinations:** $2^6 = 64$.

* **8-bit combinations:** $2^8 = 256$.

* **8-bit unsigned range:** $0$ to $255$ ($0$ to $2^8 - 1$).

### **Q23.** Convert $1101.11_2$ and $110.011_2$ to decimal using positional notation, showing the weight of each position.

**Answer:**

1. $1101.11_2$**:**
   

   $$
   = 1(2^3) + 1(2^2) + 0(2^1) + 1(2^0) + 1(2^{-1}) + 1(2^{-2})
   $$

   $$
   = 8 + 4 + 0 + 1 + 0.5 + 0.25 = (13.75)_{10}
   $$

2. $110.011_2$**:**
   

   $$
   = 1(2^2) + 1(2^1) + 0(2^0) + 0(2^{-1}) + 1(2^{-2}) + 1(2^{-3})
   $$

   $$
   = 4 + 2 + 0 + 0 + 0.25 + 0.125 = (6.375)_{10}
   $$

### **Q24.** Convert $(725)_8$ to decimal and then to binary. Also convert $(3\text{AF})_{16}$ to decimal and then to binary.

**Answer:**

1. $(725)_8$**:**

   * Decimal: $7(64) + 2(8) + 5(1) = 448 + 16 + 5 = (469)_{10}$.

   * Binary (3-bit groups): $7=111, 2=010, 5=101 \implies (111010101)_2$.

2. $(3\text{AF})_{16}$**:**

   * Decimal: $3(256) + 10(16) + 15(1) = 768 + 160 + 15 = (943)_{10}$.

   * Binary (4-bit groups): $3=0011, \text{A}=1010, \text{F}=1111 \implies (001110101111)_2$.

### **Q25.** Convert $(1101011011)_2$ to hexadecimal and to octal. Also convert $(125)_8$ to hexadecimal using binary as the intermediate step.

**Answer:**

1. $(1101011011)_2$ **to Hex:** Group in 4s: `0011` `0101` `1011` $\implies$ $(35\text{B})_{16}$.

2. $(1101011011)_2$ **to Octal:** Group in 3s: `001` `101` `011` `011` $\implies$ $(1533)_8$.

3. $(125)_8$ **to Hex:**

   * Binary: $1=001, 2=010, 5=101 \implies 001010101_2$.

   * Group in 4s: `0101` `0101` $\implies$ $(55)_{16}$.

### **Q26.** Perform $10110 - 00111$ using 2's complement and verify the result in decimal. Then perform $0010 - 0111$ using 4-bit 2's complement and interpret the result.

**Answer:**

1. $10110 - 00111$ **(**$22 - 7 = 15$**):**

   * 2's comp of $00111 = 11000 + 1 = 11001$.

   * $10110 + 11001 = 1\,01111$. Discard carry $1 \implies$ $(01111)_2 = 15_{10}$ (Verified!).

2. $0010 - 0111$ **(**$2 - 7 = -5$**):**

   * 2's comp of $0111 = 1000 + 1 = 1001$.

   * $0010 + 1001 = 1011$ (Carry $= 0$).

   * **Interpretation:** No carry means negative in 2's complement. Taking 2's comp of `1011` gives `0101` ($5$), so `1011` $= -5$.

### **Q27.** Explain binary multiplication and division with examples. Perform $1011 \times 101$ and $1111 \div 11$.

**Answer:**

* **Binary Multiplication (**$1011 \times 101$**):** Shift and add partial products ($11 \times 5 = 55$):

  * $1011 \times 1 = 1011$

  * $1011 \times 0$ (shifted 1) $= 00000$

  * $1011 \times 1$ (shifted 2) $= 101100$

  * Sum: $1011 + 101100 =$ $(110111)_2$ ($55_{10}$).

* **Binary Division (**$1111 \div 11$**):** Repeated subtraction ($15 \div 3 = 5$):

  * $11$ goes into $11$ ($1$ time, rem $0$); bring down $1$ ($0$ times); bring down $1 \to 11$ ($1$ time, rem $0$).

  * **Quotient:** $(101)_2$, Remainder $= 0$.

### **Q28.** State and verify both De Morgan's theorems using truth tables. Extend both theorems to three variables.

**Answer:**

* **Theorem 1:** $(AB)' = A' + B'$

* **Theorem 2:** $(A + B)' = A'B'$

| $A$ | $B$ | $(AB)'$ | $A'+B'$ | $(A+B)'$ | $A'B'$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | 
| $0$ | $1$ | $1$ | $1$ | $0$ | $0$ | 
| $1$ | $0$ | $1$ | $1$ | $0$ | $0$ | 
| $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | 

* **Extension to 3 Variables:**

  1. $(ABC)' = A' + B' + C'$

  2. $(A + B + C)' = A'B'C'$

### **Q29.** Simplify the following, naming the Boolean law used at each step: (a) $AB + A'B$ (b) $A + AB + AC$ (c) $(A + B)' + (A + B)$.

**Answer:**

* **(a)** $AB + A'B = B(A + A')$ \[Distributive\] $= B \cdot 1$ \[Complement\] $= B$ \[Identity\].

* **(b)** $A + AB + AC = (A + AB) + AC = A + AC$ \[Absorption\] $= A$ \[Absorption\].

* **(c)** Let $X = A + B$. Then $X' + X = 1$ \[Complement Law\].

### **Q30.** For $F(A,B,C) = \Sigma m(0,1,4,5,6,7)$, write the canonical SOP and canonical POS expressions, and simplify the function.

**Answer:**

* **Canonical SOP:** $A'B'C' + A'B'C + AB'C' + AB'C + ABC' + ABC$.

* **Canonical POS:** Missing indices are $2, 3 \implies \Pi M(2,3) = (A + B' + C)(A + B' + C')$.

* **Simplification (via K-map or algebra):**

  * Grouping $m_{0,1,4,5}$ gives $B'$; grouping $m_{4,5,6,7}$ gives $A$.

  * **Simplified:** $F = A + B'$.

### **Q31.** For $F(A,B,C) = \Sigma m(0,2,5,7)$, write the canonical SOP expression, express the function in $\Pi M$ form and simplify it.

**Answer:**

* **Canonical SOP:** $A'B'C' + A'BC' + AB'C + ABC$.

* $\Pi M$ **Form:** $F(A,B,C) = \Pi M(1, 3, 4, 6)$.

* **Simplification:**
  

  $$
  F = A'C'(B' + B) + AC(B' + B) = A'C' + AC = (A \oplus C)'
  $$

### **Q32.** Draw the circuit for $F = (AB)' + (A \oplus B)$ using basic gates. Build its truth table and identify the single gate it is equivalent to.

**Answer:**

| $A$ | $B$ | $(AB)'$ | $A \oplus B$ | $F = (AB)' + (A \oplus B)$ | 
| ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $1$ | $0$ | $1$ | 
| $0$ | $1$ | $1$ | $1$ | $1$ | 
| $1$ | $0$ | $1$ | $1$ | $1$ | 
| $1$ | $1$ | $0$ | $0$ | $0$ | 

* **Equivalent Single Gate:** **NAND Gate** ($F = (AB)'$).

### **Q33.** Simplify using K-maps: (a) $F(A,B,C) = \Sigma m(0,2,4,6)$ (b) $F(A,B,C,D) = \Sigma m(0,1,4,5)$.

**Answer:**

* **(a)** Cells $m_0, m_2, m_4, m_6$ occupy columns $00$ and $10$ across both rows (wrap-around quad). $A$ and $B$ cancel; $C = 0$ stays $\implies$ $F = C'$.

* **(b)** Cells $m_0, m_1, m_4, m_5$ form a $2 \times 2$ quad in rows $00, 01$ and columns $00, 01$. $B$ and $D$ cancel $\implies$ $F = A'C'$.

### **Q34.** Simplify using K-maps: (a) $F(A,B,C,D) = \Sigma m(4,5,6,7)$ (b) $F(A,B,C,D) = \Sigma m(4,5,6,7,12,13,14,15)$ (c) $F(A,B) = \Pi M(0,2)$ using POS grouping.

**Answer:**

* **(a)** Entire row $AB = 01 \implies$ $F = A'B$.

* **(b)** Entire rows $01$ and $11$ (octet) $\implies$ $F = B$.

* **(c)** Place $0$s at $M_0 (00)$ and $M_2 (10)$ (column $B = 0$). Grouping these two $0$s cancels $A$ and leaves $F = B$.

### **Q35.** Explain the half adder with truth table, Boolean expressions and logic circuit. Explain how a full adder is built using two half adders and one OR gate.

**Answer:**

* **Half Adder:** Adds 2 bits $A, B$. $\text{Sum} = A \oplus B$ (XOR gate), $\text{Carry} = AB$ (AND gate).

* **Full Adder from 2 Half Adders + 1 OR Gate:**

  * **HA1** adds $A, B \to S_1 = A \oplus B$, $C_1 = AB$.

  * **HA2** adds $S_1, C_{\text{in}} \to \text{Sum} = A \oplus B \oplus C_{\text{in}}$, $C_2 = C_{\text{in}}(A \oplus B)$.

  * **OR Gate** combines $C_1 + C_2 = C_{\text{out}}$.

### **Q36.** Construct the truth table of a full adder and write the expressions $\text{Sum} = A \oplus B \oplus C_{\text{in}}$ and $C_{\text{out}} = AB + AC_{\text{in}} + BC_{\text{in}}$. Find $\text{Sum}$ and $C_{\text{out}}$ for $A = 1, B = 1, C_{\text{in}} = 0$.

**Answer:**

| $A$ | $B$ | $C_{\text{in}}$ | $\text{Sum}$ | $C_{\text{out}}$ | 
| ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $0$ | $0$ | 
| $0$ | $0$ | $1$ | $1$ | $0$ | 
| $0$ | $1$ | $0$ | $1$ | $0$ | 
| $0$ | $1$ | $1$ | $0$ | $1$ | 
| $1$ | $0$ | $0$ | $1$ | $0$ | 
| $1$ | $0$ | $1$ | $0$ | $1$ | 
| $1$ | $1$ | $0$ | $0$ | $1$ | 
| $1$ | $1$ | $1$ | $1$ | $1$ | 

* For $A=1, B=1, C_{\text{in}}=0$: $\text{Sum} = 0$**,** $C_{\text{out}} = 1$.

### **Q37.** Explain the full subtractor with truth table and Boolean expressions. Compare the half adder, full adder, half subtractor and full subtractor by inputs, outputs and operation.

**Answer:**

* **Full Subtractor:** Subtracts $B$ and $B_{\text{in}}$ from $A$.

  * $D = A \oplus B \oplus B_{\text{in}}$

  * $B_{\text{out}} = A'B + A'B_{\text{in}} + BB_{\text{in}}$

| Circuit | Inputs | Outputs | Operation | 
| ----- | ----- | ----- | ----- | 
| Half Adder | $A, B$ | $\text{Sum}, C$ | $A + B$ | 
| Full Adder | $A, B, C_{\text{in}}$ | $\text{Sum}, C_{\text{out}}$ | $A + B + C_{\text{in}}$ | 
| Half Subtractor | $A, B$ | $D, B_{\text{out}}$ | $A - B$ | 
| Full Subtractor | $A, B, B_{\text{in}}$ | $D, B_{\text{out}}$ | $A - B - B_{\text{in}}$ | 

### **Q38.** Explain the 2:1 MUX with truth table, Boolean expression and logic circuit using basic gates. Explain the 1:2 DEMUX in the same way.

**Answer:**

* **2:1 MUX:** $Y = S'I_0 + SI_1$. ($S=0 \to I_0$, $S=1 \to I_1$). Uses 1 NOT, 2 AND, 1 OR gate.

* **1:2 DEMUX:** $Y_0 = S'D$, $Y_1 = SD$. ($S=0 \to Y_0=D, Y_1=0$; $S=1 \to Y_0=0, Y_1=D$). Uses 1 NOT, 2 AND gates.

### **Q39.** Explain the 4-to-2 encoder with truth table, Boolean expressions and logic circuit. Then explain the 2-to-4 decoder with truth table and Boolean expressions.

**Answer:**

* **4-to-2 Encoder:** $Y_1 = D_2 + D_3$, $Y_0 = D_1 + D_3$ (2 OR gates). $D_0 \to 00, D_1 \to 01, D_2 \to 10, D_3 \to 11$.

* **2-to-4 Decoder:** $Y_0 = A_1'A_0'$, $Y_1 = A_1'A_0$, $Y_2 = A_1A_0'$, $Y_3 = A_1A_0$ (2 NOTs, 4 ANDs). $00 \to Y_0, 01 \to Y_1, 10 \to Y_2, 11 \to Y_3$.

### **Q40.** Write the excitation tables of the SR, JK, D and T flip-flops. Show that $D = Q(\text{next})$ and $T = Q \oplus Q(\text{next})$.

**Answer:**

| $Q$ | $Q(\text{next})$ | $S$ | $R$ | $J$ | $K$ | $D$ | $T$ | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| $0$ | $0$ | $0$ | $X$ | $0$ | $X$ | $0$ | $0$ | 
| $0$ | $1$ | $1$ | $0$ | $1$ | $X$ | $1$ | $1$ | 
| $1$ | $0$ | $0$ | $1$ | $X$ | $1$ | $0$ | $1$ | 
| $1$ | $1$ | $X$ | $0$ | $X$ | $0$ | $1$ | $0$ | 

* From the table, column $D$ is identical to $Q(\text{next})$, so $D = Q(\text{next})$.

* Column $T$ is $1$ only when $Q \neq Q(\text{next})$, which is the XOR definition: $T = Q \oplus Q(\text{next})$.

### **Q41.** Explain the NOR-based SR latch with its truth table and characteristic equation. Why is $S = R = 1$ forbidden, and how do the D and JK flip-flops avoid this problem?

**Answer:**

* **NOR SR Latch:** Cross-coupled NOR gates. $00 \to$ Hold, $01 \to$ Reset ($0$), $10 \to$ Set ($1$), $11 \to$ Forbidden ($Q = Q' = 0$). Equation: $Q^+ = S + R'Q$.

* **Why** $S=R=1$ **Is Forbidden:** Forces both $Q$ and $Q'$ to $0$ (violating complementary outputs) and causes an unpredictable **race condition** if both return to $0$ simultaneously.

* **How D & JK Avoid It:**

  * **D Flip-Flop:** Uses an inverter so $R = S' = D'$, making $S=R=1$ impossible.

  * **JK Flip-Flop:** Uses feedback from $Q$ and $Q'$ so $J=K=1$ cleanly **toggles** the state instead of becoming invalid.

### **Q42.** Explain the SISO, SIPO, PISO and PIPO shift registers with block diagrams. Explain the operations of a universal shift register.

**Answer:**

1. **SISO (Serial-In Serial-Out):** Data enters 1 bit at a time and exits 1 bit at a time (used for time delay).

2. **SIPO (Serial-In Parallel-Out):** Data enters serially, all bits read simultaneously (serial-to-parallel conversion).

3. **PISO (Parallel-In Serial-Out):** All bits loaded at once, shifted out 1 bit at a time (parallel-to-serial conversion).

4. **PIPO (Parallel-In Parallel-Out):** All bits loaded and read simultaneously in 1 clock cycle (fast data storage).

* **Universal Shift Register:** Controlled by $S_1S_0$: `00` Hold, `01` Shift Right, `10` Shift Left, `11` Parallel Load.

### **Q43.** Explain up, down and up/down counters with 3-bit count sequences. Find the number of flip-flops needed for MOD-5, MOD-12 and MOD-32 counters, and the output frequency of a 4-bit counter driven by a $32\text{ kHz}$ clock.

**Answer:**

* **Up Counter:** $000 \to 001 \to \dots \to 111 \to 000$.

* **Down Counter:** $111 \to 110 \to \dots \to 000 \to 111$.

* **Up/Down Counter:** Has a mode control input $M$ ($M=0 \to$ counts up; $M=1 \to$ counts down).

* **Flip-Flops Required (**$2^n \ge N$**):**

  * **MOD-5:** $2^3 = 8 \ge 5 \implies$ **3 FFs**.

  * **MOD-12:** $2^4 = 16 \ge 12 \implies$ **4 FFs**.

  * **MOD-32:** $2^5 = 32 \ge 32 \implies$ **5 FFs**.

* **Output Frequency (4-bit,** $32\text{ kHz}$**):** $f_{\text{out}} = 32\text{ kHz} / 2^4 = 32 / 16 =$ $2\text{ kHz}$.

### **Q44.** Draw the state diagram for the given state table. Starting in state $A$, find the sequence of states and outputs for the input sequence $1, 1, 0, 1$.

**Answer:**

* **State Diagram (Mealy Machine):**

  * Circle $A$: self-loop `0/0`; arrow to $B$ labeled `1/1`.

  * Circle $B$: self-loop `1/1`; arrow to $A$ labeled `0/0`.

* **Trace starting at** $A$ **for input `1, 1, 0, 1`:**

  1. Present $A$, Input `1` $\to$ Next $B$, Output **`1`**.

  2. Present $B$, Input `1` $\to$ Next $B$, Output **`1`**.

  3. Present $B$, Input `0` $\to$ Next $A$, Output **`0`**.

  4. Present $A$, Input `1` $\to$ Next $B$, Output **`1`**.

* **State Sequence:** $A \to B \to B \to A \to B$. **Output Sequence:** `1, 1, 0, 1`.

### **Q45.** Explain the relationship between state tables and state diagrams. Draw the state diagram and write the state table for a 3-bit up counter ($000 \to 001 \to \dots \to 111 \to 000$).

**Answer:**

* **Relationship:** Both represent the exact same sequential behavior—a **state diagram** is the visual graph (circles + arrows) used for understanding, while a **state table** is the tabular form used directly for deriving K-maps and flip-flop equations.

* **3-Bit Up Counter State Table:**

| Present State | Next State | 
| ----- | ----- | 
| `000` | `001` | 
| `001` | `010` | 
| `010` | `011` | 
| `011` | `100` | 
| `100` | `101` | 
| `101` | `110` | 
| `110` | `111` | 
| `111` | `000` | 

* **State Diagram:** 8 circles (`000` through `111`) arranged in a ring with directed arrows connecting each state to the next in sequence (`111` arrows back to `000`).

### **Q46.** Explain the Moore and Mealy models of a finite state machine with output formulas and a comparison table.

**Answer:**

* **Moore Machine:** Output depends **only on Present State**: $Y(t) = g(S(t))$.

* **Mealy Machine:** Output depends on **Present State and Present Input**: $Y(t) = g(S(t), X(t))$.

| Feature | Moore Machine | Mealy Machine | 
| ----- | ----- | ----- | 
| **Output Formula** | $Y = g(\text{State})$ | $Y = g(\text{State}, \text{Input})$ | 
| **Diagram Notation** | Output inside state circle. | Output on transition arrow (`in/out`). | 
| **States Needed** | More states. | Fewer states. | 
| **Speed & Glitches** | Safer (synchronous, no input glitches); 1 cycle slower. | Faster response; can glitch if input changes asynchronously. | 

### **Q47.** Explain the steps of the digital system design methodology from problem definition to implementation. Write the specification for a traffic light controller.

**Answer:**

* **Design Methodology Steps:**

  1. **Problem Definition & Specification:** Define inputs, outputs, and behavior.

  2. **State Diagram & State Table:** Model states and transitions.

  3. **State Minimization & Assignment:** Remove redundant states and assign binary codes.

  4. **Flip-Flop Selection & Excitation Table:** Choose D/JK/T flip-flops and map required inputs.

  5. **K-Map Simplification:** Derive minimal Boolean equations for inputs and outputs.

  6. **Logic Circuit Implementation & Testing:** Build, simulate, and verify timing.

* **Traffic Light Controller Specification:**

  * *Inputs:* Clock (`CLK`), Reset (`RST`), Pedestrian/Sensor (`S`).

  * *Outputs:* Red (`R`), Yellow (`Y`), Green (`G`).

  * *Behavior:* Cycles `Green (30s) -> Yellow (5s) -> Red (30s) -> Green`. On `RST = 1`, defaults immediately to `Red` for safety.

### **Q48.** Explain memory elements, flip-flops and registers. Describe the role of the clock signal and timing diagrams in sequential circuits.

**Answer:**

* **Memory Elements:** Bistable circuits capable of storing 1 bit ($0$ or $1$) to retain circuit history.

* **Flip-Flops:** Edge-triggered 1-bit memory elements (SR, JK, D, T) that update state strictly on clock edges.

* **Registers:** Groups of $n$ flip-flops sharing a common clock to store $n$-bit binary words inside CPUs.

* **Role of the Clock Signal:** A periodic square wave that synchronizes all flip-flops so state changes happen together at exact instants, preventing race conditions.

* **Role of Timing Diagrams:** Waveforms plotted against time showing the exact relationship between the clock, inputs, propagation delays, and outputs—essential for verifying setup/hold times and debugging hardware.