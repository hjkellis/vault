---
date: 2026-12-12 18:51
updated: 2026-12-19 16:52
tags:
  - type/concept
  - math/linear-algebra
  - math/complex-numbers
aliases:
  - Eigenvalue
  - Eigenvector
---
# Eigenvalues and Eigenvectors

## Formulation
The Eigenvalue equation:
$$
\begin{align*}
A\vec{v} &= \lambda\vec{v} \\
(A-\lambda I)\vec{v} &= 0
\end{align*}
$$
Note, that this equation is trivial when $\vec{v} = 0$. Thus our eigenvalue $\lambda$ must satisfy the "characteristic equation" (given when the [[Characteristic Polynomial]] is equal to zero):
$$
\det(A-I\lambda) = 0
$$
Where:
$A$ -- an $n \times n$ matrix, for which we would like to find the eigenvalues/eigenvectors
$\vec{v}$ -- a $n$ dimensional vector (the eigenvector)
$\lambda$ -- a scalar value (the eigenvalue)

## Intuition
#TODO: need to understand the eigen value equation and its implications

Related: [[Determinant]], [[Trace]]