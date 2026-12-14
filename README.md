# SKA-RSA

**Structural Knowledge Discovery in the Hidden Rank-One Matrix of RSA**

## 1. Introduction

In standard two-prime RSA, two distinct prime numbers $p$ and $q$ define a modulus:

$$
N=pq.
$$

The modulus is public, whereas its prime factors are private. The security of RSA is closely related to the computational difficulty of integer factorization for sufficiently large, properly generated moduli.

This project considers integer multiplication from a different mathematical perspective. Instead of viewing multiplication only as an operation on two integers, we express it as a succession of transformations:

1. Two digit vectors generate a rank-one matrix through their outer product.
2. The matrix is projected onto a one-dimensional vector through discrete convolution.
3. Decimal carry propagation converts this vector into the digit sequence of the product.

The matrix is not an arbitrary collection of numbers. Its elements satisfy relationships imposed by the outer product. These relationships exist before the projection and independently of any learning process.

The objective of **Structured Knowledge Accumulation (SKA)** in this project is to investigate the observability of this intrinsic mathematical structure through learning. Integer multiplication provides a controlled mathematical setting in which the generating structure is known exactly, even when it is not supplied to the learner.

## 2. From Two Prime Numbers to a Rank-One Matrix

Consider two small prime numbers:

$$
p=431,\qquad q=73.
$$

Their product is:

$$
N=431\times73=31463.
$$

The decimal representations of $p$ and $q$ define two column vectors:

$$
\mathbf{p}=\begin{pmatrix}4\\3\\1\end{pmatrix},\qquad
\mathbf{q}=\begin{pmatrix}7\\3\end{pmatrix}.
$$

Their outer product is:

$$
M=\mathbf{p}\mathbf{q}^{T}.
$$

Every element is the product of one digit of $p$ and one digit of $q$:

$$
M_{ij}=p_iq_j.
$$

For this example:

| $p_i$ / $q_j$ | 7 | 3 |
|---:|---:|---:|
| 4 | 28 | 12 |
| 3 | 21 | 9 |
| 1 | 7 | 3 |

Hence:

$$
M=\begin{pmatrix}
28&12\\
21&9\\
7&3
\end{pmatrix}.
$$

### 2.1. Intrinsic structure of the matrix

For two positive integers containing $m$ and $n$ decimal digits, the outer product is an $m\times n$ matrix. Although it contains $mn$ entries, all of them are determined by the two generating digit vectors, containing $m+n$ digits in total.

The matrix has the following properties:

- Its rank is exactly one.
- Its row space and column space are each one-dimensional.
- All its $2\times2$ minors vanish.
- Each element is an integer between 0 and 81.

For example, the determinant of the submatrix formed by the first two rows is:

$$
\begin{vmatrix}28&12\\21&9\end{vmatrix}
=28\times9-12\times21=0.
$$

The same property holds for every $2\times2$ minor because the matrix is an outer product. The rank-one property is a consequence of multiplication itself and is not a property exclusive to prime numbers.

## 3. From the Matrix to the Decimal Product

### 3.1. Positional representation

Using zero-based indices counted from the most significant digit, two positive integers can be written as:

$$
p=\sum_{i=0}^{m-1}p_i10^{m-1-i},\qquad
q=\sum_{j=0}^{n-1}q_j10^{n-1-j}.
$$

Expanding their product gives:

$$
N=\sum_{i=0}^{m-1}\sum_{j=0}^{n-1}M_{ij}10^{m+n-2-i-j}.
$$

All matrix entries with the same value of $i+j$ have the same decimal weight. This explains why multiplication sums the anti-diagonals of the matrix rather than its rows or columns.

### 3.2. Anti-diagonal projection

Define the one-dimensional convolution vector $\mathbf{S}$ by:

$$
S_k=\sum_{i+j=k}M_{ij},\qquad 0\leq k\leq m+n-2.
$$

The vector contains $m+n-1$ components. In our example:

| $k$ | Matrix entries | $S_k$ | Decimal weight |
|---:|---|---:|---:|
| 0 | 28 | 28 | 1000 |
| 1 | 12 + 21 | 33 | 100 |
| 2 | 9 + 7 | 16 | 10 |
| 3 | 3 | 3 | 1 |

Therefore:

$$
\mathbf{S}=(28,33,16,3).
$$

This is the discrete convolution of the two digit vectors. It is not yet a decimal digit sequence because its components may exceed nine.

### 3.3. Decimal carry propagation

To obtain the decimal digits, carry propagation proceeds from the least significant component toward the most significant component.

| Component | Value including incoming carry | Output digit | Outgoing carry |
|---|---:|---:|---:|
| $S_3$ | 3 | 3 | 0 |
| $S_2$ | 16 | 6 | 1 |
| $S_1$ | 34 | 4 | 3 |
| $S_0$ | 31 | 1 | 3 |
| Final carry | 3 | 3 | 0 |

Reading the output digits in their normal order gives:

$$
N=31463.
$$

Equivalently:

$$
N=28\times10^3+33\times10^2+16\times10+3.
$$

### 3.4. The complete transformation

The complete forward transformation can now be summarized without relying on any external figure:

```text
Two digit vectors         Rank-one matrix       Convolution vector       Decimal sequence
(4,3,1), (7,3)     --->    [28  12]       --->   (28,33,16,3)      --->   (3,1,4,6,3)
                           [21   9]
                           [ 7   3]
                   Outer product        Anti-diagonal summation   Carry propagation
```

The distinction between the last two stages is important. Anti-diagonal summation aggregates multiple matrix entries into a single component. Carry propagation then modifies the positional representation of these components. The final digit sequence does not display the original matrix entries explicitly.

## 4. Recovering the Original Integers from a Complete Matrix

The complete outer-product matrix contains more explicit structural information than its decimal projection.

For our example, the greatest common divisors (GCDs) of its rows are:

$$
\begin{aligned}
\gcd(28,12)&=4,\\
\gcd(21,9)&=3,\\
\gcd(7,3)&=1.
\end{aligned}
$$

The GCDs of its columns are:

$$
\begin{aligned}
\gcd(28,21,7)&=7,\\
\gcd(12,9,3)&=3.
\end{aligned}
$$

These are precisely the original digit vectors. Consequently, the complete matrix yields $p=431$ and $q=73$.

### 4.1. Why the GCD property holds

For nonnegative integer digit vectors, the row and column GCDs satisfy:

$$
\gcd_j(M_{ij})=p_i\gcd(\mathbf{q}),
$$

$$
\gcd_i(M_{ij})=q_j\gcd(\mathbf{p}).
$$

When both generating digit vectors have GCD one, the row and column GCDs recover the original digits exactly.

Every decimal prime number greater than nine has a digit GCD of one. If all its digits shared a divisor $g>1$, its decimal positional expansion would also be divisible by $g$. Since $g$ is at most nine, this would contradict primality.

These statements concern the recovery of the original integers **from a complete matrix**. They do not constitute a method for obtaining that matrix from the product alone.

## 5. Existence and Uniqueness of the Hidden Structure

The fundamental theorem of arithmetic guarantees that a positive integer greater than one has a unique prime factorization up to the order of its prime factors.

For standard two-prime RSA, the pair of prime factors of $N$ is therefore unique up to exchange. Exchanging the factors transposes their outer-product matrix. Once the ordering of the primes and the numerical base are fixed, and leading zeros are excluded, the matrix is uniquely determined.

Three distinct properties must be separated:

| Property | Meaning |
|---|---|
| Existence | The generating prime factors define a rank-one matrix. |
| Uniqueness | The prime factorization fixes that matrix for a specified base and ordering. |
| Observability | Whether a learning process can reveal meaningful aspects of the structure from the digit sequence. |

The first two properties are established mathematics. The third is the research question of this project.

Although the matrix representation makes the generating structure explicit, it does not change the established computational difficulty of integer factorization. Uniqueness is not evidence that an efficient reconstruction method exists.

## 6. The SKA Research Perspective

SKA is a forward-only learning framework based on the accumulation of knowledge through successive observations. In the case of integer sequences, the observation index plays the role of time; the digits do not need to be associated with physical timestamps.

The central distinction is between the **mathematical structure of the source** and the **representation produced by learning**. The first is defined by the multiplication. The second emerges from the observations presented to the learner.

This project investigates whether these two can be related in controlled experiments. It does not assume that a learned pattern necessarily corresponds to the generating matrix.

### 6.1. First-order and successive orders of learning

A learning order in SKA is defined by the origin of the input to the learning process, not by the number of digits grouped together.

At the first order, the input is derived from the original sequence. At the second order, the input is derived from the first-order learning output. At the third order, it is derived from the second-order learning output.

```text
Original observations
        |
        v
First-order SKA learning
        |
        v
First-order learning output
        |
        v
Second-order SKA learning
        |
        v
Second-order learning output
        |
        v
Third-order SKA learning
        |
        v
Third-order learning output
```

The learning order must not be confused with the order of a statistical moment or with the length of a group of consecutive digits. For instance, an alphabet of ten digits permits one hundred ordered pairs of digits. This is a property of the observation alphabet, not a definition of second-order SKA learning.

Existing SKA projects demonstrate how successive orders can be constructed from preceding learning results. The concrete representation transferred between learning orders for the present integer-sequence project remains to be specified and experimentally justified. It is not assumed to be identical to representations used in other application domains.

## 7. Research Scope and Scientific Status

The mathematical development above provides a known generating structure and an observable sequence. Small synthetic integer products with publicly specified factors provide ground truth for educational and exploratory research.

It is important to distinguish a visible pattern in a learning representation from evidence that the pattern corresponds to an underlying mathematical property. The presence of rank-one structure before multiplication does not prove that the structure can be identified through learning after decimal carry propagation.

The project is at the research-formulation stage. No successful matrix reconstruction from an RSA modulus, factorization algorithm, or improvement over established factorization methods is claimed. The objective is to investigate the relationship between mathematical construction and learned representations on controlled synthetic examples.


