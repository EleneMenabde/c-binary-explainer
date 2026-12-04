# Binary Subtraction

## 1. The four basic rules

| Calculation | Result |
|---|---:|
| $0_2 - 0_2$ | $0_2$ |
| $1_2 - 0_2$ | $1_2$ |
| $1_2 - 1_2$ | $0_2$ |
| $0_2 - 1_2$ | Borrow |

## 2. What happens when we subtract 1 from 0?

In binary, when the current column is $0_2 - 1_2$, we borrow from the position to the left.

A borrow gives the current column $10_2$, which is equal to decimal 2.

Therefore:

$$
10_2 - 1_2 = 1_2
$$

The same idea can be checked in decimal:

$$
10_2 = 2_{10}, \qquad 1_2 = 1_{10}
$$

$$
2 - 1 = 1
$$

In decimal subtraction, borrowing from the next column gives 10 in the current column. In binary subtraction, borrowing gives $10_2$, which is 2 in decimal.

## 3. Example: $100_2 - 001_2$

Every binary position has a place value:

| Position | Power of 2 | Place value |
|---|---:|---:|
| Left | $2^2$ | 4 |
| Middle | $2^1$ | 2 |
| Right | $2^0$ | 1 |

So:

$$
100_2 = 4_{10}
$$

We want to calculate:

$$
100_2 - 001_2
$$

### Borrowing step by step

1. The rightmost column is $0_2 - 1_2$, so we need to borrow.
2. The middle column is also $0_2$, so we borrow from the leftmost $1_2$.
3. The leftmost $1_2$ becomes $0_2$, and the middle column receives $10_2$.
4. We then borrow from that middle column. It becomes $1_2$, and the rightmost column receives $10_2$.

The working digits are now:

$$
0\quad 1\quad 10
$$

Subtract each column:

- Right: $10_2 - 1_2 = 1_2$
- Middle: $1_2 - 0_2 = 1_2$
- Left: $0_2 - 0_2 = 0_2$

Therefore:

$$
\begin{array}{r}
  100_2\\
- 001_2\\
\hline
  011_2
\end{array}
$$

Check in decimal:

$$
4_{10} - 1_{10} = 3_{10}
$$

$$
011_2 = 3_{10}
$$

So the answer is correct:

$$
\boxed{100_2 - 001_2 = 011_2}
$$

## 4. Key idea to remember

Each binary position to the left is worth twice as much as the position immediately to its right. When we borrow one unit from the left-hand position, it becomes $10_2$ units in the current position.

- $1_2 = 1_{10}$
- $10_2 = 2_{10}$
- $100_2 = 4_{10}$
- $1000_2 = 8_{10}$
