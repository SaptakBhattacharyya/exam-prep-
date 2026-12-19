# Digital Logic and Design: Solved MCQ Bank (With Explanations)

## Introduction to Digital Logic and Design

### Q1. Which of the following is an analog signal?

- a) Binary data
- b) Switch ON/OFF
- c) Sound wave
- d) Logic 1

**Answer:** **c) Sound wave**  
**Explanation:** An analog signal varies continuously over time and can take any value within a range (such as a sound wave). Binary data, ON/OFF switches, and Logic 1 are discrete digital signals.

---

## Number Systems and Conversions

### Q2. What is the base (radix) of the hexadecimal number system?

- a) 16
- b) 8
- c) 10
- d) 2

**Answer:** **a) 16**  
**Explanation:** The hexadecimal system uses 16 distinct symbols: digits `0`–`9` and letters `A`–`F` (representing decimal values 10–15), so its base (radix) is $16$.

### Q3. What is the base (radix) of the octal number system?

- a) 8
- b) 2
- c) 10
- d) 16

**Answer:** **a) 8**  
**Explanation:** The octal number system uses 8 digits (`0` through `7`), so its base (radix) is $8$.

### Q4. What is the range of a 4-bit unsigned binary number?

- a) 1 to 15
- b) 0 to 15
- c) 0 to 8
- d) 0 to 16

**Answer:** **b) 0 to 15**  
**Explanation:** For an $n$-bit unsigned binary number, the range is $0$ to $2^n - 1$. For $n = 4$, the range is $0$ to $2^4 - 1 = 15$ (`0000` to `1111`).

### Q5. $(255)_{10}$ in hexadecimal is:

- a) EF
- b) FF
- c) FE
- d) 1F

**Answer:** **b) FF**  
**Explanation:** Dividing $255$ by $16$ gives a quotient of $15$ (`F`) and a remainder of $15$ (`F`). Therefore, $(255)_{10} = (\text{FF})_{16}$.

### Q6. What is the binary equivalent of $(5)_8$?

- a) 100
- b) 101
- c) 110
- d) 111

**Answer:** **b) 101**  
**Explanation:** Each octal digit maps to a 3-bit binary number. Since $5 = 4 + 0 + 1 = 1 \times 2^2 + 0 \times 2^1 + 1 \times 2^0$, $(5)_8 = (101)_2$.

### Q7. What is the decimal equivalent of the binary number $(101101)_2$?

- a) 43
- b) 45
- c) 41
- d) 47

**Answer:** **b) 45**  
**Explanation:** Multiply each bit by its positional weight:  
$$1 \times 2^5 + 0 \times 2^4 + 1 \times 2^3 + 1 \times 2^2 + 0 \times 2^1 + 1 \times 2^0 = 32 + 0 + 8 + 4 + 0 + 1 = 45$$

### Q8. What is the binary equivalent of the decimal number 13?

- a) 1110
- b) 1101
- c) 1001
- d) 1011

**Answer:** **b) 1101**  
**Explanation:** Repeated division by 2: $13 \div 2 = 6\text{ R }1$, $6 \div 2 = 3\text{ R }0$, $3 \div 2 = 1\text{ R }1$, $1 \div 2 = 0\text{ R }1$. Reading remainders from bottom to top gives $(1101)_2$ ($8 + 4 + 0 + 1 = 13$).

### Q9. What is the decimal equivalent of the binary number $(1010)_2$?

- a) 8
- b) 12
- c) 10
- d) 14

**Answer:** **c) 10**  
**Explanation:** $1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 0 \times 2^0 = 8 + 0 + 2 + 0 = 10$.

### Q10. What is the octal equivalent of the binary number $(111010)_2$?

- a) 71
- b) 72
- c) 62
- d) 27

**Answer:** **b) 72**  
**Explanation:** Group the binary digits into sets of 3 from right to left: `111` `010`. Converting each group to octal gives $7$ and $2$, so $(111010)_2 = (72)_8$.

### Q11. Convert the binary number $(11110000)_2$ into hexadecimal.

- a) F0
- b) 0F
- c) E0
- d) FF

**Answer:** **a) F0**  
**Explanation:** Group into sets of 4 bits from right to left: `1111` `0000`. Since `1111` $= 15 = \text{F}$ and `0000` $= 0$, the result is $(\text{F0})_{16}$.

### Q12. Convert the hexadecimal number $(\text{A5})_{16}$ into binary.

- a) 01011010
- b) 10010101
- c) 10100110
- d) 10100101

**Answer:** **d) 10100101**  
**Explanation:** Convert each hex digit to its 4-bit binary equivalent: $\text{A} = 10 = \text{1010}$ and $5 = \text{0101}$. Combining them gives `10100101`.

### Q13. Convert $(1572)_8$ into hexadecimal.

- a) $(\text{35A})_{16}$
- b) $(\text{37A})_{16}$
- c) $(\text{35C})_{16}$
- d) $(\text{3DA})_{16}$

**Answer:** **b) $(\text{37A})_{16}$**  
**Explanation:** First convert each octal digit to 3-bit binary:  
$1 = 001$, $5 = 101$, $7 = 111$, $2 = 010 \rightarrow \text{001101111010}_2$.  
Regroup into 4-bit chunks from the right: `0011` (`3`), `0111` (`7`), `1010` (`A`) $\rightarrow (\text{37A})_{16}$.

### Q14. What is the decimal equivalent of the hexadecimal number $(\text{1F})_{16}$?

- a) 32
- b) 16
- c) 15
- d) 31

**Answer:** **d) 31**  
**Explanation:** $1 \times 16^1 + 15 \times 16^0 = 16 + 15 = 31$.

### Q15. What is the hexadecimal equivalent of the decimal number 26?

- a) A1
- b) 2A
- c) 1B
- d) 1A

**Answer:** **d) 1A**  
**Explanation:** Dividing $26$ by $16$ gives quotient $1$ and remainder $10$ (`A`). Thus, $(26)_{10} = (\text{1A})_{16}$.

### Q16. Convert the binary number $(10101111)_2$ into hexadecimal.

- a) FA
- b) AF
- c) AE
- d) 5F

**Answer:** **b) AF**  
**Explanation:** Split into 4-bit groups: `1010` ($10 = \text{A}$) and `1111` ($15 = \text{F}$). The hexadecimal equivalent is $(\text{AF})_{16}$.

---

## Binary Arithmetic and Complements

### Q17. What is the 1's complement of the binary number `10110010`?

- a) 01001101
- b) 10110011
- c) 01001110
- d) 11001101

**Answer:** **a) 01001101**  
**Explanation:** The 1's complement is obtained by inverting every bit (`0` becomes `1` and `1` becomes `0`): `10110010` $\rightarrow$ `01001101`.

### Q18. What is the 8-bit 2's complement representation of $(-45)_{10}$?

- a) 11010011
- b) 11010010
- c) 10110011
- d) 11001101

**Answer:** **a) 11010011**  
**Explanation:**  
1. Write $+45$ in 8-bit binary: `00101101` ($32 + 8 + 4 + 1$).  
2. Take the 1's complement: `11010010`.  
3. Add $1$: `11010010` $+ 1 =$ `11010011`.

### Q19. What is the 4-bit 2's complement of $(0101)_2$?

- a) 1010
- b) 0101
- c) 1101
- d) 1011

**Answer:** **d) 1011**  
**Explanation:** 1's complement of `0101` is `1010`. Adding $1$ gives `1010` $+ 1 =$ `1011`.

### Q20. What is the result of adding the binary numbers $(101)_2$ and $(011)_2$?

- a) 1010
- b) 1000
- c) 0111
- d) 1100

**Answer:** **b) 1000**  
**Explanation:** $(101)_2 = 5$ and $(011)_2 = 3$. Their sum is $5 + 3 = 8 = (1000)_2$.

### Q21. What is the result of subtracting $(010)_2$ from $(110)_2$?

- a) 110
- b) 100
- c) 011
- d) 101

**Answer:** **b) 100**  
**Explanation:** $(110)_2 = 6$ and $(010)_2 = 2$. Subtracting gives $6 - 2 = 4 = (100)_2$.

### Q22. The 2's complement of `0011` is:

- a) 1100
- b) 1101
- c) 1110
- d) 0100

**Answer:** **b) 1101**  
**Explanation:** 1's complement of `0011` is `1100`. Adding $1$ gives `1101`.

### Q23. What is the result of subtracting $(0001)_2$ from $(1000)_2$?

- a) 0110
- b) 1111
- c) 1001
- d) 0111

**Answer:** **d) 0111**  
**Explanation:** $(1000)_2 = 8$ and $(0001)_2 = 1$. Subtracting gives $8 - 1 = 7 = (0111)_2$.

### Q24. What is the result of adding the binary numbers $(1101)_2$ and $(0011)_2$?

- a) 11111
- b) 10000
- c) 01111
- d) 10001

**Answer:** **b) 10000**  
**Explanation:** $(1101)_2 = 13$ and $(0011)_2 = 3$. Adding gives $13 + 3 = 16 = (10000)_2$.

### Q25. What is the 8-bit 2's complement of `00000001`?

- a) 11111111
- b) 00000000
- c) 11111110
- d) 10000000

**Answer:** **a) 11111111**  
**Explanation:** 1's complement of `00000001` is `11111110`. Adding $1$ yields `11111111` (which represents $-1$ in 8-bit signed 2's complement).

### Q26. In signed binary numbers, the sign bit is the:

- a) Least significant bit (LSB)
- b) Parity bit
- c) Middle bit
- d) Most significant bit (MSB)

**Answer:** **d) Most significant bit (MSB)**  
**Explanation:** In signed binary representations (sign-magnitude, 1's complement, and 2's complement), the leftmost bit (MSB) indicates the sign: `0` for positive and `1` for negative.

---

## Boolean Algebra

### Q27. According to Boolean algebra, $A + A'$ equals:

- a) $A$
- b) $A'$
- c) $0$
- d) $1$

**Answer:** **d) 1**  
**Explanation:** By the Complement Law, a variable OR'd with its complement is always $1$ (if $A=0$, $0+1=1$; if $A=1$, $1+0=1$).

### Q28. According to De Morgan's theorem, $(A \cdot B)'$ equals:

- a) $A' + B'$
- b) $A' \cdot B'$
- c) $A + B$
- d) $A \cdot B$

**Answer:** **a) $A' + B'$**  
**Explanation:** De Morgan's first theorem states that the complement of a product equals the sum of the complements: $(A \cdot B)' = A' + B'$.

### Q29. According to De Morgan's theorem, $(A + B)'$ equals:

- a) $A' + B'$
- b) $A' \cdot B'$
- c) $A \cdot B$
- d) $A + B$

**Answer:** **b) $A' \cdot B'$**  
**Explanation:** De Morgan's second theorem states that the complement of a sum equals the product of the complements: $(A + B)' = A' \cdot B'$.

### Q30. What is the dual of the Boolean expression $F = AB + C$?

- a) $(A' + B') \cdot C'$
- b) $(A + B) \cdot C$
- c) $A + BC'$
- d) $AB + C'$

**Answer:** **b) $(A + B) \cdot C$**  
**Explanation:** To find the dual of a Boolean expression, replace every AND ($\cdot$) with OR ($+$), every OR ($+$) with AND ($\cdot$), $0$ with $1$, and $1$ with $0$—without complementing variables. Thus, $(A \cdot B) + C$ becomes $(A + B) \cdot C$.

### Q31. Which Boolean expression is equal to $A + AB$?

- a) $A$
- b) $B$
- c) $A + B$
- d) $AB$

**Answer:** **a) $A$**  
**Explanation:** By the Absorption Law: $A + AB = A(1 + B) = A \cdot 1 = A$.

### Q32. According to Boolean algebra, $A \cdot 0$ equals:

- a) $A$
- b) $A'$
- c) $0$
- d) $1$

**Answer:** **c) 0**  
**Explanation:** By the Null (Dominance) Law, any variable AND'd with $0$ always evaluates to $0$.

### Q33. According to Boolean algebra, $(A')'$ equals:

- a) $A$
- b) $0$
- c) $1$
- d) $A'$

**Answer:** **a) $A$**  
**Explanation:** By the Involution (Double Negation) Law, complementing a variable twice returns the original variable $A$.

### Q34. Which law is represented by $A(B + C) = AB + AC$?

- a) Associative law
- b) Distributive law
- c) Commutative law
- d) Absorption law

**Answer:** **b) Distributive law**  
**Explanation:** The Distributive Law allows AND to distribute over OR: $A(B + C) = AB + AC$.

### Q35. What is the dual of the Boolean expression $F = A + B$?

- a) $A + B$
- b) $A' \cdot B'$
- c) $A \oplus B$
- d) $A \cdot B$

**Answer:** **d) $A \cdot B$**  
**Explanation:** Replacing the OR ($+$) operator with the AND ($\cdot$) operator gives the dual $A \cdot B$.

### Q36. What is the simplified form of $AB + AB'$?

- a) $AB$
- b) $B$
- c) $A$
- d) $A + B$

**Answer:** **c) $A$**  
**Explanation:** Factor out $A$: $AB + AB' = A(B + B') = A \cdot 1 = A$.

---

## Canonical Forms (SOP and POS)

### Q37. What does POS stand for in Boolean algebra?

- a) Product of Switches
- b) Product of Sums
- c) Sequence of Sums
- d) Sum of Products

**Answer:** **b) Product of Sums**  
**Explanation:** POS stands for **Product of Sums**, where sum (OR) terms are multiplied (AND'd) together.

### Q38. How many minterms are possible for a Boolean function of 3 variables?

- a) 9
- b) 8
- c) 6
- d) 3

**Answer:** **b) 8**  
**Explanation:** For $n$ variables, there are $2^n$ possible minterms. For $n = 3$, there are $2^3 = 8$ minterms ($m_0$ through $m_7$).

### Q39. Which minterm corresponds to $A = 1, B = 0, C = 1$ for three variables?

- a) $AB'C$
- b) $A'BC$
- c) $A'B'C$
- d) $ABC'$

**Answer:** **a) $AB'C$**  
**Explanation:** In a minterm, a variable with value $1$ is written uncomplemented and a variable with value $0$ is written complemented. Thus, $A=1, B=0, C=1 \rightarrow AB'C$.

### Q40. Which maxterm is $M_2$ for three variables $A$, $B$, and $C$?

- a) $A + B + C'$
- b) $A + B' + C$
- c) $A' + B + C'$
- d) $A' + B' + C$

**Answer:** **b) $A + B' + C$**  
**Explanation:** Decimal $2$ in 3-bit binary is `010` ($A=0, B=1, C=0$). In a maxterm, $0$ is uncomplemented and $1$ is complemented, giving $A + B' + C$.

### Q41. The canonical POS form is the product (AND) of:

- a) Maxterms
- b) K-map groups
- c) Don't-care terms
- d) Minterms

**Answer:** **a) Maxterms**  
**Explanation:** A canonical Product of Sums (POS) expression is formed by taking the logical AND (product) of all maxterms where the function output is $0$.

### Q42. The canonical SOP form is the sum (OR) of:

- a) Don't-care terms
- b) Maxterms
- c) Minterms
- d) K-map groups

**Answer:** **c) Minterms**  
**Explanation:** A canonical Sum of Products (SOP) expression is formed by taking the logical OR (sum) of all minterms where the function output is $1$.

### Q43. Which maxterm is equal to $0$ for $A = 0$ and $B = 1$?

- a) $A' + B$
- b) $A' + B'$
- c) $A + B$
- d) $A + B'$

**Answer:** **d) $A + B'$**  
**Explanation:** Substituting $A = 0$ and $B = 1$ into $A + B'$ gives $0 + 1' = 0 + 0 = 0$.

### Q44. Which of the following expressions is in Product of Sums (POS) form?

- a) $AB + C$
- b) $AB + AC$
- c) $A + BC$
- d) $(A + B)(A + C)$

**Answer:** **d) $(A + B)(A + C)$**  
**Explanation:** $(A + B)(A + C)$ is an AND (product) of two OR (sum) terms, which is the standard POS form.

### Q45. How many rows are there in a truth table for 4 input variables?

- a) 12
- b) 16
- c) 4
- d) 8

**Answer:** **b) 16**  
**Explanation:** A truth table for $n$ input variables has $2^n$ rows. For $n = 4$, $2^4 = 16$ rows.

---

## Logic Gates and Universal Gates

### Q46. Which gate produces output 1 only when all inputs are 1?

- a) AND
- b) OR
- c) NOR
- d) XOR

**Answer:** **a) AND**  
**Explanation:** An AND gate outputs $1$ if and only if every input is $1$; otherwise, it outputs $0$.

### Q47. Which input combination gives output 1 in a 2-input XOR gate?

- a) $A = 0, B = 0$
- b) $A = 1, B = 0$
- c) None of these
- d) $A = 1, B = 1$

**Answer:** **b) $A = 1, B = 0$**  
**Explanation:** A 2-input XOR gate outputs $1$ when its inputs are different ($0,1$ or $1,0$) and $0$ when they are the same.

### Q48. Which pair contains only universal gates?

- a) AND and OR
- b) XOR and XNOR
- c) NAND and NOR
- d) NOT and XOR

**Answer:** **c) NAND and NOR**  
**Explanation:** NAND and NOR are called universal gates because any Boolean function or basic logic gate (AND, OR, NOT) can be implemented using only NAND gates or only NOR gates.

### Q49. A NOR gate is equivalent to:

- a) An OR gate followed by a NOT gate
- b) An AND gate followed by a NOT gate
- c) Two NOT gates in series
- d) An XOR gate followed by a NOT gate

**Answer:** **a) An OR gate followed by a NOT gate**  
**Explanation:** NOR stands for NOT-OR, meaning its output is the inverted output of an OR gate: $(A + B)'$.

### Q50. Which gate gives output 0 only when all of its inputs are 0?

- a) NOR
- b) AND
- c) OR
- d) XNOR

**Answer:** **c) OR**  
**Explanation:** An OR gate outputs $1$ if any input is $1$, so its output is $0$ only when all inputs are $0$.

### Q51. What is the output of a 2-input NAND gate when $A = 1$ and $B = 1$?

- a) $B$
- b) $0$
- c) $1$
- d) $A$

**Answer:** **b) 0**  
**Explanation:** For a NAND gate, $Y = (A \cdot B)'$. When $A = 1$ and $B = 1$, $Y = (1 \cdot 1)' = 1' = 0$.

### Q52. Which of the following logic gates has only one input?

- a) NOT
- b) OR
- c) AND
- d) XOR

**Answer:** **a) NOT**  
**Explanation:** A NOT gate (inverter) is a unary gate with a single input and a single inverted output.

### Q53. Which gate outputs 1 when its inputs are different?

- a) XNOR
- b) XOR
- c) NOR
- d) AND

**Answer:** **b) XOR**  
**Explanation:** The Exclusive-OR (XOR) gate acts as an inequality detector, outputting $1$ when the two inputs differ.

### Q54. Which gate is obtained by connecting a NOT gate at the output of an AND gate?

- a) NOR
- b) OR
- c) XNOR
- d) NAND

**Answer:** **d) NAND**  
**Explanation:** Connecting a NOT gate to the output of an AND gate produces NOT-AND, which is a NAND gate: $(A \cdot B)'$.

### Q55. Which gate produces output 1 only when all of its inputs are 0?

- a) XOR
- b) NOR
- c) OR
- d) AND

**Answer:** **b) NOR**  
**Explanation:** Since NOR is $(A + B)'$, the sum $A + B$ is $0$ only when all inputs are $0$, making the inverted output $1$.

### Q56. Which gate is known as the equality detector?

- a) XOR
- b) OR
- c) AND
- d) XNOR

**Answer:** **d) XNOR**  
**Explanation:** A 2-input XNOR gate outputs $1$ when both inputs are equal ($0,0$ or $1,1$) and $0$ when they differ.

---

## Karnaugh Maps

### Q57. The rows and columns of a K-map are labelled using which code?

- a) BCD code
- b) Binary code
- c) Gray code
- d) ASCII code

**Answer:** **c) Gray code**  
**Explanation:** K-maps use Gray code (`00, 01, 11, 10`) so that any two adjacent cells differ in only one variable, allowing algebraic elimination.

### Q58. $F(A,B) = \Sigma m(0,1)$. What is its simplified expression?

- a) $A'$
- b) $B$
- c) $B'$
- d) $A$

**Answer:** **a) $A'$**  
**Explanation:** $m_0 = A'B'$ and $m_1 = A'B$. Combining them gives $A'B' + A'B = A'(B' + B) = A'$.

### Q59. A Boolean function is given by $F(A,B,C) = \Sigma m(1,3,5,7)$. What is its simplified expression?

- a) $A$
- b) $B$
- c) $C$
- d) $C'$

**Answer:** **c) $C$**  
**Explanation:** The binary representations of $1, 3, 5, 7$ are `001`, `011`, `101`, `111`. Variables $A$ and $B$ change across the group, while $C$ remains $1$ in all four minterms, so $F = C$.

### Q60. How many cells are there in a K-map of 3 variables?

- a) 8
- b) 4
- c) 16
- d) 6

**Answer:** **a) 8**  
**Explanation:** An $n$-variable K-map has $2^n$ cells. For $n = 3$, there are $2^3 = 8$ cells.

### Q61. In a K-map, a group of 4 adjacent 1s (3 variables) eliminates how many variables?

- a) 1
- b) 3
- c) 2
- d) 4

**Answer:** **c) 2**  
**Explanation:** A group of $2^k$ cells eliminates $k$ variables. Since $4 = 2^2$, a group of 4 eliminates $2$ variables.

### Q62. A 4-variable K-map contains how many cells?

- a) 8
- b) 12
- c) 16
- d) 32

**Answer:** **c) 16**  
**Explanation:** For $n = 4$ variables, a K-map has $2^4 = 16$ cells (arranged as a $4 \times 4$ grid).

### Q63. In a K-map, a don't-care ($X$) cell can be treated as:

- a) It must be removed from the map
- b) Always 0
- c) Either 0 or 1, whichever helps simplification
- d) Always 1

**Answer:** **c) Either 0 or 1, whichever helps simplification**  
**Explanation:** Don't-care conditions represent input combinations that never occur or whose output doesn't matter, so they can be assigned $1$ or $0$ to form larger groups and simplify the expression further.

### Q64. Which group size is NOT allowed in a K-map?

- a) 8
- b) 2
- c) 3
- d) 4

**Answer:** **c) 3**  
**Explanation:** Valid K-map group sizes must be powers of 2 ($1, 2, 4, 8, 16, \dots$). A group of $3$ is not a power of 2 and is invalid.

### Q65. In a K-map, adjacent cells differ in:

- a) Exactly one variable
- b) All variables
- c) No variable
- d) Two variables

**Answer:** **a) Exactly one variable**  
**Explanation:** Because K-maps are ordered using Gray code, horizontally or vertically adjacent cells differ by exactly one bit (one variable).

### Q66. $F(A,B,C) = \Sigma m(0,1,2,3)$. What is its simplified expression?

- a) $C$
- b) $A$
- c) $B'$
- d) $A'$

**Answer:** **d) $A'$**  
**Explanation:** Minterms $0, 1, 2, 3$ in binary are `000`, `001`, `010`, `011`. Both $B$ and $C$ take all combinations, while $A$ is always $0$, so the simplified expression is $A'$.

---

## Adders and Subtractors

### Q67. A full adder has inputs $A=1$, $B=1$, and $C_{\text{in}}=1$. What are its Sum and Carry outputs?

- a) $\text{Sum} = 0, \text{Carry} = 1$
- b) $\text{Sum} = 1, \text{Carry} = 0$
- c) $\text{Sum} = 1, \text{Carry} = 1$
- d) $\text{Sum} = 0, \text{Carry} = 0$

**Answer:** **c) $\text{Sum} = 1, \text{Carry} = 1$**  
**Explanation:** Adding $1 + 1 + 1 = 3 = (11)_2$, which gives $\text{Sum} = 1$ and $\text{Carry} = 1$.

### Q68. How many inputs and outputs does a full adder have?

- a) 3 inputs and 3 outputs
- b) 3 inputs and 2 outputs
- c) 2 inputs and 3 outputs
- d) 2 inputs and 2 outputs

**Answer:** **b) 3 inputs and 2 outputs**  
**Explanation:** A full adder has 3 inputs ($A$, $B$, and $C_{\text{in}}$) and 2 outputs ($\text{Sum}$ and $C_{\text{out}}$).

### Q69. Which combination of logic gates is required to implement a half adder?

- a) One AND gate and one OR gate
- b) One XOR gate and one AND gate
- c) One XOR gate and one NOR gate
- d) One NAND gate and one NOT gate

**Answer:** **b) One XOR gate and one AND gate**  
**Explanation:** A half adder computes $\text{Sum} = A \oplus B$ (using one XOR gate) and $\text{Carry} = A \cdot B$ (using one AND gate).

### Q70. Which expression represents the Sum output of a half adder?

- a) $A' \cdot B'$
- b) $A \cdot B$
- c) $A + B$
- d) $A \oplus B$

**Answer:** **d) $A \oplus B$**  
**Explanation:** The Sum bit of adding two binary digits $A$ and $B$ is $1$ when they differ and $0$ when they are the same, which is $A \oplus B$.

### Q71. A full adder has inputs $A = 0$, $B = 1$, and $C_{\text{in}} = 1$. What are its Sum and Carry outputs?

- a) $\text{Sum} = 0, \text{Carry} = 0$
- b) $\text{Sum} = 1, \text{Carry} = 1$
- c) $\text{Sum} = 0, \text{Carry} = 1$
- d) $\text{Sum} = 1, \text{Carry} = 0$

**Answer:** **c) $\text{Sum} = 0, \text{Carry} = 1$**  
**Explanation:** Adding $0 + 1 + 1 = 2 = (10)_2$, so $\text{Sum} = 0$ and $\text{Carry} = 1$.

### Q72. A full adder can be constructed using:

- a) 2 half adders and 1 OR gate
- b) 2 half adders and 1 AND gate
- c) 3 half adders
- d) 1 half adder and 1 XOR gate

**Answer:** **a) 2 half adders and 1 OR gate**  
**Explanation:** The first half adder adds $A$ and $B$; the second half adder adds that sum with $C_{\text{in}}$; and the OR gate combines the carry outputs of both half adders to produce $C_{\text{out}}$.

### Q73. Which expression represents the Carry output of a full adder?

- a) $A \oplus B \oplus C_{\text{in}}$
- b) $A \cdot B \cdot C_{\text{in}}$
- c) $A + B + C_{\text{in}}$
- d) $AB + AC_{\text{in}} + BC_{\text{in}}$

**Answer:** **d) $AB + AC_{\text{in}} + BC_{\text{in}}$**  
**Explanation:** A carry is generated whenever at least two of the three inputs ($A$, $B$, $C_{\text{in}}$) are $1$, which corresponds to $AB + AC_{\text{in}} + BC_{\text{in}}$.

### Q74. Which expression represents the Carry output of a half adder?

- a) $A \oplus B$
- b) $A + B$
- c) $A \cdot B$
- d) $A' \cdot B'$

**Answer:** **c) $A \cdot B$**  
**Explanation:** A carry of $1$ is produced in a half adder only when both $A = 1$ and $B = 1$, which is $A \cdot B$.

### Q75. A full adder has inputs $A = 1$, $B = 0$, and $C_{\text{in}} = 1$. What are its Sum and Carry outputs?

- a) $\text{Sum} = 0, \text{Carry} = 0$
- b) $\text{Sum} = 1, \text{Carry} = 1$
- c) $\text{Sum} = 1, \text{Carry} = 0$
- d) $\text{Sum} = 0, \text{Carry} = 1$

**Answer:** **d) $\text{Sum} = 0, \text{Carry} = 1$**  
**Explanation:** Adding $1 + 0 + 1 = 2 = (10)_2$, giving $\text{Sum} = 0$ and $\text{Carry} = 1$.

---

## Multiplexers and Demultiplexers

### Q76. How many select lines does an 8:1 MUX have?

- a) 2
- b) 3
- c) 4
- d) 8

**Answer:** **b) 3**  
**Explanation:** An $N:1$ MUX requires $\log_2(N)$ select lines. For $N = 8$, $\log_2(8) = 3$ select lines.

### Q77. A multiplexer is also called a:

- a) Data distributor
- b) Data selector
- c) Encoder
- d) Decoder

**Answer:** **b) Data selector**  
**Explanation:** A multiplexer selects one of many input lines and routes it to a single output line based on select lines, hence it is called a **data selector**. (A demultiplexer is a data distributor.)

### Q78. How many select lines does a 1:4 DEMUX have?

- a) 1
- b) 2
- c) 3
- d) 4

**Answer:** **b) 2**  
**Explanation:** A $1:N$ DEMUX requires $\log_2(N)$ select lines. For $N = 4$, $\log_2(4) = 2$ select lines.

### Q79. How many 2:1 MUXes are needed to build a 4:1 MUX?

- a) 2
- b) 3
- c) 4
- d) 5

**Answer:** **b) 3**  
**Explanation:** Two 2:1 MUXes in the first stage reduce 4 inputs to 2, and one 2:1 MUX in the second stage selects between those 2 outputs, totaling $2 + 1 = 3$ MUXes.

### Q80. In a 4:1 MUX, if $S_1S_0 = 10$, the output is:

- a) $I_0$
- b) $I_1$
- c) $I_2$
- d) $I_3$

**Answer:** **c) $I_2$**  
**Explanation:** The binary select input $(10)_2$ equals decimal $2$, so input line $I_2$ is routed to the output.

---

## Encoders and Decoders

### Q81. In a 3-to-8 decoder, if $A_2A_1A_0 = 101$, which output is active?

- a) $Y_3$
- b) $Y_4$
- c) $Y_5$
- d) $Y_6$

**Answer:** **c) $Y_5$**  
**Explanation:** The binary input $(101)_2$ equals decimal $5$, which activates output line $Y_5$.

### Q82. In a 2-to-4 decoder, if $A_1A_0 = 10$, which output is active?

- a) $Y_0$
- b) $Y_1$
- c) $Y_2$
- d) $Y_3$

**Answer:** **c) $Y_2$**  
**Explanation:** The binary input $(10)_2$ equals decimal $2$, which activates output line $Y_2$.

### Q83. In an 8-to-3 encoder, if $D_6 = 1$, the output $Y_2Y_1Y_0$ is:

- a) `011`
- b) `101`
- c) `110`
- d) `111`

**Answer:** **c) `110`**  
**Explanation:** An encoder outputs the binary code of the active input index. For $D_6 = 1$, decimal $6$ in 3-bit binary is `110`.

### Q84. Encoders and decoders are:

- a) Sequential circuits
- b) Combinational circuits
- c) Memory elements
- d) Counters

**Answer:** **b) Combinational circuits**  
**Explanation:** Their outputs depend solely on their present inputs, with no memory elements or feedback loops.

---

## Latches and Flip-Flops

### Q85. When $J = K = 1$, a JK flip-flop:

- a) Resets
- b) Sets
- c) Toggles
- d) Enters an invalid state

**Answer:** **c) Toggles**  
**Explanation:** Unlike an SR flip-flop where $S=R=1$ is invalid, a JK flip-flop eliminates the invalid state by toggling its output ($Q_{\text{next}} = Q'$) when $J = K = 1$.

### Q86. The characteristic equation of a T flip-flop is:

- a) $Q(\text{next}) = T$
- b) $Q(\text{next}) = T \oplus Q$
- c) $Q(\text{next}) = TQ$
- d) $Q(\text{next}) = T + Q$

**Answer:** **b) $Q(\text{next}) = T \oplus Q$**  
**Explanation:** When $T = 0$, the output holds ($Q_{\text{next}} = Q$); when $T = 1$, it toggles ($Q_{\text{next}} = Q'$). This behavior is expressed by $Q(\text{next}) = T'Q + TQ' = T \oplus Q$.

### Q87. Which condition is forbidden in a NOR-based SR latch?

- a) $S=0, R=0$
- b) $S=0, R=1$
- c) $S=1, R=0$
- d) $S=1, R=1$

**Answer:** **d) $S=1, R=1$**  
**Explanation:** Setting both $S=1$ and $R=1$ in a NOR-based SR latch forces both $Q$ and $Q'$ to $0$ simultaneously, violating the rule that $Q$ and $Q'$ must be complements.

### Q88. The output of a sequential circuit depends on:

- a) Present input only
- b) Present input and previous state
- c) Previous state only
- d) Clock only

**Answer:** **b) Present input and previous state**  
**Explanation:** Sequential circuits contain memory elements (latches/flip-flops), so their outputs depend on both current inputs and past states.

### Q89. A latch is:

- a) Edge-triggered
- b) Level-triggered
- c) Not affected by its inputs
- d) A combinational circuit

**Answer:** **b) Level-triggered**  
**Explanation:** Latches are transparent (level-triggered), meaning their output responds continuously whenever the enable/clock signal is at an active level, whereas flip-flops are edge-triggered.

### Q90. In the JK excitation table, for the transition $Q = 0 \rightarrow Q(\text{next}) = 1$, the inputs $J$ and $K$ are:

- a) $1, X$
- b) $0, X$
- c) $X, 1$
- d) $X, 0$

**Answer:** **a) $1, X$**  
**Explanation:** To transition from $0$ to $1$, the flip-flop can either **Set** ($J=1, K=0$) or **Toggle** ($J=1, K=1$). Since $J$ must be $1$ and $K$ can be either $0$ or $1$, the required input is $J = 1, K = X$.

### Q91. The characteristic equation of a D flip-flop is:

- a) $Q(\text{next}) = D$
- b) $Q(\text{next}) = D'$
- c) $Q(\text{next}) = D \oplus Q$
- d) $Q(\text{next}) = DQ$

**Answer:** **a) $Q(\text{next}) = D$**  
**Explanation:** A D (Data/Delay) flip-flop transfers the input $D$ directly to the output $Q$ on the active clock edge, so $Q(\text{next}) = D$.

---

## Counters and Shift Registers

### Q92. The minimum number of flip-flops needed for a MOD-10 counter is:

- a) 3
- b) 4
- c) 5
- d) 10

**Answer:** **b) 4**  
**Explanation:** The number of flip-flops $n$ must satisfy $2^n \ge \text{MOD}$. Since $2^3 = 8 < 10 \le 2^4 = 16$, a minimum of $4$ flip-flops is required.

### Q93. An asynchronous counter is also called a:

- a) Ring counter
- b) Ripple counter
- c) Decade counter
- d) Up counter

**Answer:** **b) Ripple counter**  
**Explanation:** In an asynchronous counter, the clock pulse is applied only to the first flip-flop, and each subsequent flip-flop is clocked by the output of the previous one—causing the trigger to "ripple" through the stages.

### Q94. A decade counter is a:

- a) MOD-8 counter
- b) MOD-10 counter
- c) MOD-12 counter
- d) MOD-16 counter

**Answer:** **b) MOD-10 counter**  
**Explanation:** A decade counter counts through 10 unique states (typically `0000` through `1001`, i.e., 0 to 9) before resetting to 0, making it a MOD-10 counter.

### Q95. Which shift register accepts data one bit at a time and gives all bits at once?

- a) SISO
- b) SIPO
- c) PISO
- d) PIPO

**Answer:** **b) SIPO**  
**Explanation:** **SIPO** stands for **Serial-In, Parallel-Out**: bits are shifted in serially (one per clock pulse) and read out simultaneously in parallel from all flip-flop outputs.

---

## State Diagrams and Finite State Machines

### Q96. In a state diagram, a circle represents a:

- a) Transition
- b) State
- c) Input
- d) Output

**Answer:** **b) State**  
**Explanation:** In a state diagram, circles (nodes) represent the states of the sequential circuit, while directed arrows represent transitions between states.

### Q97. In a Moore machine, the output depends on:

- a) Present input only
- b) Present state only
- c) Present state and input
- d) Next state only

**Answer:** **b) Present state only**  
**Explanation:** A Moore machine's outputs are determined solely by its current state (and are written inside the state circles).

### Q98. In a Mealy machine state diagram, the output is shown on the:

- a) States
- b) Transitions
- c) Clock
- d) Registers

**Answer:** **b) Transitions**  
**Explanation:** Because a Mealy machine's output depends on both the present state and the present input, the output is labeled on the transition arrows in the format `input / output`.

### Q99. A 4-bit register is made of:

- a) 2 flip-flops
- b) 4 flip-flops
- c) 8 flip-flops
- d) 16 flip-flops

**Answer:** **b) 4 flip-flops**  
**Explanation:** Each flip-flop stores 1 bit of binary data, so a 4-bit register requires 4 flip-flops.

### Q100. A timing diagram shows:

- a) Signal changes with respect to time
- b) The number of gates used
- c) Only the truth table
- d) Only the next states

**Answer:** **a) Signal changes with respect to time**  
**Explanation:** A timing diagram plots digital waveforms (such as clock, inputs, and outputs) along a horizontal time axis to illustrate how signals change and interact over time.