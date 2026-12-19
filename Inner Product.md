---
date: 2026-12-13 13:43
updated: 2026-12-18 18:39
tags:
  - type/concept
  - math/geometry
  - math/linear-algebra
aliases:
---
# Inner Product
An inner product is an operation between two vectors that results in a scalar output, often denoted as $\langle \vec{x}, \vec{y} \rangle$. In [[Euclidean Space]]  the inner product is the [[Dot Product]].

Inner products allow for the formal definition of intuitive geometric definitions.
## Formulation
An inner product on a vector space must satisfy three conditions:
1. **[[Linear Combination|Linearity]]**:
	1. Homogeneity: $a\langle \vec{x} \rangle = \langle a\vec{x} \rangle$
	2. Superposition: $\langle \vec{x} + \vec{y} \rangle = \langle \vec{x} \rangle + \langle \vec{y} \rangle$
2. **Symmetry**:
	1. In real space: $\langle \vec{x}, \vec{y} \rangle = \langle \vec{y}, \vec{x} \rangle$
	2. In complex space: $\langle \vec{x}, \vec{y} \rangle = \overline{\langle \vec{y}, \vec{x} \rangle}$
3. **Positive-definiteness**:
   Taking the inner product of a vector with itself returns a non-negative and real value, and it only returns zero for the zero vector:
   $$
   \langle \vec{x}, \vec{x} \rangle \ge 0 \\
   \langle \vec{x}, \vec{x} \rangle \ge 0 \iff \vec{x} = 0
   $$
## Euclidean Space
In [[Euclidean Space]] the inner product operation is the [[Dot Product]]. For a 3D vector space:
$$
\langle\vec{x},\vec{y}\rangle := \vec{x}\cdot\vec{y}
$$

Where the dot product is:
$$
\begin{align*}

\vec{x}\cdot\vec{y}&=x_1y_1 + x_2y_2 + x_3y_3 \\
\vec{x}\cdot\vec{y}&=|\vec{x}||\vec{y}|\cos(\theta)
\end{align*}
$$
## Complex Vector Space
In [[Complex Vector Space]] the inner product generalizes the dot product while taking the complex conjugate so that the vector still obeys the positive-definiteness rule and stays a real non-negative number.
$$
\langle\vec{x}, \vec{y}\rangle:= \sum^n_{k=1}x_k\overline{y_k}
$$

Related: [[Dot Product]]