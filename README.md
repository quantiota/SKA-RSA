Using the two prime numbers from the RSA illustration, \\(p=431\\) and \\(q=73\\), throughout the README.

# SKA-RSA

**Structural Knowledge Discovery in the Hidden Rank-One Matrix of RSA**

## 1. Introduction

RSA cryptography relies on the computational difficulty of recovering two large prime numbers, p and q, from their product:

$$N = pq$$

However, integer multiplication can also be represented as the projection of a highly structured two-dimensional matrix onto a one-dimensional sequence of digits.

This matrix is not arbitrary. Its mathematical structure is entirely determined by the two original prime numbers.

The objective of this research project is to investigate whether **Structured Knowledge Accumulation (SKA)** can reveal information about this intrinsic structure by learning the resulting sequence of digits.

## 2. The Hidden Matrix of Integer Multiplication

Consider two small prime numbers for illustration:

$$p=431,\qquad q=73$$

Their decimal digit vectors are:

$$\mathbf{p}=(4,3,1)^T$$

$$\mathbf{q}=(7,3)^T$$

Their outer product defines a matrix:

$$M=\mathbf{p}\mathbf{q}^T$$

Each element of the matrix is defined by:

$$M\_{ij}=p_iq_j$$

| × | 7  | 3  |
| - | -- | -- |
| 4 | 28 | 12 |
| 3 | 21 | 9  |
| 1 | 7  | 3  |

The resulting matrix is:

$$M=\begin{pmatrix}28&12\21&9\7&3\end{pmatrix}$$

This matrix has several fundamental properties:

- Its rank is one.
- Its rows and columns are proportional.
- All its 2 × 2 minors vanish.
- Its elements are products of decimal digits.

The structure of the matrix exists independently of any learning process.

## 3. From Two Dimensions to One Dimension

The multiplication of two integers can be decomposed into three mathematical operations:

1. **Outer product:** construction of the rank-one matrix.
2. **Discrete convolution:** summation of its anti-diagonals.
3. **Decimal normalization:** propagation of decimal carries.

The anti-diagonal summation is defined by:

$$S_k=\sum\_{i+j=k}M\_{ij}$$

For our example:

| Anti-diagonal | Sum |
| ------------- | --- |
| 28            | 28  |
| 12 + 21       | 33  |
| 9 + 7         | 16  |
| 3             | 3   |

The resulting one-dimensional vector is:

$$\mathbf{S}=(28,33,16,3)$$

The decimal projection gives:

$$N=28\times10^3+33\times10^2+16\times10+3$$

Therefore:

$$\boxed{N=31463}$$

The explicit two-dimensional structure is transformed into a one-dimensional sequence of digits.

## 4. Recovering the Original Integers

When the greatest common divisor (GCD) of each generating digit vector is one, both original integers can be recovered directly from the complete matrix through row and column GCDs.

For prime numbers greater than nine, this condition is automatically satisfied.

Furthermore, the fundamental theorem of arithmetic guarantees the uniqueness of prime factorization.

Consequently, for standard two-prime RSA, once the order of the primes and the numerical base are fixed, the corresponding hidden matrix is unique.

This uniqueness does not imply that reconstructing the matrix from its decimal projection is computationally easy.

Section 5 should be replaced with the following:

## 5. Higher-Order Learning with SKA

Structured Knowledge Accumulation (SKA) allows learning to be performed at successive orders.

- **First-order learning:** learning the original sequence of digits.
- **Second-order learning:** learning the output of the first-order learning process.
- **Third-order learning:** learning the output of the second-order learning process.

The knowledge accumulated at each order becomes the input of the next learning process.

Higher-order learning is therefore not based on grouping successive digits or computing higher-order statistics. It is a succession of learning processes.

The research question is whether successive orders of learning can reveal the intrinsic mathematical structure underlying the observable sequence of digits.

The existence of the hidden rank-one matrix is mathematically established. Its observability through successive orders of SKA learning remains an open research question.

Clarify the order notationDefine each learning outputSeparate claim from hypothesis
## 6. Research Objective

Unlike many real-world learning problems, integer multiplication provides an underlying mathematical structure that is precisely defined.

Controlled experiments with synthetic integers and known generating factors provide a mathematical ground truth against which learning results can be evaluated.

The objective is to investigate the observability of this intrinsic structure through SKA.

This project does not assume that such a structure is accessible through learning, nor does it claim to have solved RSA factorization. It provides a framework for investigating the question experimentally.

Both primes, all six matrix elements, the four anti-diagonal sums and the final product of 31463 are mathematically correct and consistent with the RSA illustration.