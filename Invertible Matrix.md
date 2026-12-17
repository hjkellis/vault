---
date: 2026-12-14 20:54
updated: 2026-12-14 21:44
tags:
  - type/concept
  - math/linear-algebra
aliases:
  - Inverted Matrix
  - Inverse Matrix
  - Matrix Inversion
---
# Invertible Matrix
An invertible matrix is a square ($n\times n$) matrix that has a unique inverse matrix $A^{-1}$ such that $AA^{-1} = A^{-1}A = I$, where $I$ is an $n\times n$ identity matrix.

## Formulation
For a matrix $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, the inverse matrix is:
$$

A^{-1} = \frac{1}{ad-bc}
\begin{bmatrix}
d & -b \\
-c & a
\end{bmatrix}

$$

For a general $n\times n$ dimension matrix, this can be interpreted as:
$$
A^{-1} = \frac{1}{\det(A)}
\text{adj}(A)
$$

Where $\text{adj}(A)$, the adjugate matrix, is found by applying this checkerboard pattern to $A$ (expanded to whatever size matrix you need)
$$
\begin{bmatrix}
+&-&+\\ -&+&-\\
+&-&+\\
\end{bmatrix}
$$

Then taking the [[Transpose Matrix|Transpose]] of that matrix... so if we call $A$ after the checkerboard sign changes $C$, then the adjugate matrix would be:
$$
\text{adj}(A)= C^T\\
$$

> [!note]
>For a matrix to be invertible at least one of the following conditions must be true (if one holds they all hold):
>1. Non-zero [[Determinant]]: $\det(A) \neq 0$ thus, the matrix is [[Singular Matrix|Singular]]
>2. Matrix is [[Matrix Rank|Full Rank]] and has $n$ [[Matrix Pivots|Pivots]]:  this means the matrix can be reduced to the [[Identity Matrix]] via [[Row Operations]]
>3. Trivial null space: $A\vec{x}=0$ only has the solution where $\vec{x}$ is the zero vector ($\vec{x} = \vec{0}$)
>4. 0 is not an Eigenvalue of $A$
>5. [[Linearly Independent]] columns: If you take $A$'s [[Row Echelon Form]] and it has a pivot in every column.

## Intuition

Related: [[Determinant]]