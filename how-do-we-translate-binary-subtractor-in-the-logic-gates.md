# How to Build a Binary Subtractor Using Logic Gates

## 1. Two types of binary subtractors

There are two important types:

1. **Half Subtractor** — subtracts one binary bit from another.
2. **Full Subtractor** — subtracts two bits and also accounts for a borrow coming from the previous column.

We will start with the Half Subtractor and then build up to the Full Subtractor.

## 2. Half Subtractor

A Half Subtractor has two inputs and two outputs:

- **Input A** — the number we are subtracting from.
- **Input B** — the number we are subtracting.
- **Difference (D)** — the result bit.
- **Borrow** — indicates whether the calculation needs to borrow from the next higher position.

It performs:

$$
A - B
$$

For example:

$$
1_2 - 0_2 = 1_2
$$

The difference is 1, and no borrowing is needed.

## 3. Truth table

The truth table shows all possible combinations of the two inputs:

| Input A | Input B | Difference (D) | Borrow |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

**What can we notice?**

- The Difference is 1 when A and B are different.
- Borrow is 1 only when A is 0 and B is 1.

## 4. Building the Half Subtractor with logic gates

The two outputs are calculated separately.

### A. Difference — XOR gate

An XOR gate outputs 1 when its two inputs are different.

The Boolean expression is:

$$
D = A \oplus B
$$

### B. Borrow — NOT and AND gates

To calculate Borrow:

1. Send input A through a **NOT gate**. This changes A to its opposite value.
2. Send the NOT output and input B into an **AND gate**.

The Boolean expression is:

$$
Borrow = \overline{A} \land B
$$

Therefore, the Half Subtractor uses:

- One XOR gate to calculate the Difference.
- One NOT gate and one AND gate to calculate Borrow.

## 5. Worked example: A = 0, B = 1

We want to subtract:

$$
0_2 - 1_2
$$

**Step 1 — Calculate the Difference**

Using the XOR expression:

$$
D = A \oplus B
$$

Substitute A = 0 and B = 1:

$$
D = 0 \oplus 1 = 1
$$

**Step 2 — Calculate Borrow**

Using the Borrow expression:

$$
Borrow = \overline{A} \land B
$$

Substitute A = 0 and B = 1:

$$
Borrow = \overline{0} \land 1
$$

The NOT gate changes 0 into 1:

$$
Borrow = 1 \land 1 = 1
$$

**Final outputs:**

$$
\boxed{D = 1, \qquad Borrow = 1}
$$

The result bit is 1, and a borrow is required.

## 6. Summary

The Half Subtractor has two outputs:

**Difference**

$$
D = A \oplus B
$$

Gate used: **XOR**

**Borrow**

$$
Borrow = \overline{A} \land B
$$

Gates used: **NOT and AND**

A Half Subtractor handles two input bits. A Full Subtractor extends this idea by also accepting a borrow from the previous column.
