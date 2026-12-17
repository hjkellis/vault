---
date: 2026-12-13 20:13
updated: 2026-12-15 19:44
tags:
  - type/concept
  - math/linear-algebra
aliases:
---
# Determinant
The determinant is a single scalar number calculated from a square matrix that tells you how whether a matrix is invertible and how much a [[Linearity|linear transformation]] scales area/volume.

## Formulation
For a $2\times2$ matrix $A$:
$$
\begin{align*}

\det(A) &=
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix} \\

&= ad-bc

\end{align*}
$$

For a $3\times3$ matrix $A$
$$
\begin{align*}

\det(A) &=
\begin{bmatrix}
a & b & c \\
d & e & f \\
g & h & i
\end{bmatrix} \\

&= a
\begin{bmatrix}
e & f \\
h & i
\end{bmatrix}
 - b
\begin{bmatrix}
d & f \\
g & i
\end{bmatrix}
+ c
\begin{bmatrix}
d & e \\
g & h
\end{bmatrix} \\

&= a(ei-fh) - b(di-fg) + c(dh-eg)

\end{align*}
$$

This pattern continues for larger matrices.

> [!note]
> The determinant can also be the can also be found by taking the product of the matrix's [[Eigenvalues and Eigenvectors|Eigenvalues]]: 
> $$
> \det(A) = \lambda_1\lambda_2...\lambda_n
> $$

## Invertibility
The determinant of a matrix can be used to check if a matrix is [[Invertible Matrix|invertible]] by checking if $\det(A) \neq 0$.

## Scale
The determinant can also be used used to represent the signed volume [[Scale Factor]]. The [[Absolute Value]] $|\det(A)|$ tells you how much the space stretches or shrinks and the sign tells you if it flips.
## Intuition

Related: