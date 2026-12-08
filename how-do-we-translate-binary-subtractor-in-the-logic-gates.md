# How do we translate binary subtractor in the logic gates

## 1. Two important types of binary subtractors

There are two important types:

1. **Half Subtractor** — subtracts one binary bit from another.
2. **Full Subtractor** — subtracts two bits and also accounts for a borrow coming from the previous column.

We start with the Half Subtractor and build up to the Full Subtractor.

## 2. Half Subtractor

A Half Subtractor has four signals:

- **Input A** — the number we are subtracting from.
- **Input B** — the number we are subtracting.
- **Output D** — the difference.
- **Output Borrow** — whether we need to borrow.

It performs:

\[
A-B
\]

For example:

\[
1_2-0_2=1_2
\]

The difference is 1, and no borrowing is needed.

## 3. Truth table

The truth table shows all possible input combinations:

| A | B | Difference (D) | Borrow |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

Notice:

- Difference is 1 when A and B are different.
- Borrow is 1 only when A is 0 and B is 1.

## 4. Translating the Half Subtractor into logic gates

The two outputs are produced by separate logic expressions.

### Difference — XOR gate

The XOR gate produces 1 when its two inputs are different:

\[
D=A\oplus B
\]

### Borrow — NOT and AND gates

First, invert A using a NOT gate. Then combine the result with B using an AND gate:

\[
Borrow=\overline{A}\land B
\]

Therefore, a Half Subtractor can be built using:

- One XOR gate for the Difference output.
- One NOT gate and one AND gate for the Borrow output.

## 5. Example: A = 0 and B = 1

Difference:

\[
D=0\oplus1=1
\]

Borrow:

\[
Borrow=\overline{0}\land1
\]

\[
Borrow=1\land1=1
\]

So the outputs are:

\[
\boxed{D=1,\quad Borrow=1}
\]

This matches the subtraction:

\[
0_2-1_2
\]

The result bit is 1, and a borrow is required.

## 6. Summary

| Output | Logic expression | Gate(s) |
|---|---|---|
| Difference | \(D=A\oplus B\) | XOR |
| Borrow | \(Borrow=\overline{A}\land B\) | NOT and AND |

A Half Subtractor handles two input bits. A Full Subtractor extends this idea by also accepting a borrow from the previous column.
