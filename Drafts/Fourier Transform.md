---
date: 2026-12-12 18:44
updated: 2026-12-12 22:48
tags:
  - math/transforms
  - "#type/concept"
  - engineering/signals
aliases:
  - Fourier Analysis
---
# Fourier Transform
The Fourier Transform is a [[Continuous Time]] integral transform that takes a [[Time Domain]] function as an input and outputs a function which describes the original function in the [[Frequency Domain]].

## Formulation

Fourier Transform:
$$
F(\omega) = \int^\infty_{-\infty} f(t)e^{-i\omega t}dt
$$

Inverse Fourier Transform:
$$
f(t)=\frac{1}{2\pi}\int^\infty_{-\infty}F(t)e^{j\omega t}d\omega
$$

Where:
$F(\omega)$ -- frequency domain signal
$\omega$ -- frequency in rads/s
$j$ -- imaginary number

The resulting function $F(\omega)$ is a [[Complex Numbers|complex]]-valued function.

### Magnitude
The [[magnitude]] of the Fourier Transform at $\omega$ measures how much of that frequency in present in the input function.

$$
|F(\omega)| = \sqrt{Re(F(\omega))^2+Im(F(\omega))^2}
$$

### Phase
The phase of the complex number measures how much [[phase]] shift is present in that frequency found in the input function.
$$
\angle F(\omega) = \arctan(\frac{Im(F(\omega))}{Re(F(\omega))})
$$

## Intuition
The Fourier Transform is effectively taking advantage of [[Orthogonal Vectors]] with [[Euler's Formula|Euler's Complex Exponentials]]
$$

\begin{align*}
F(\omega) &= \int^\infty_{-\infty} f(t)e^{-i\omega t}dt\\
F(\omega) &= \int^{\infty}_{-\infty}f(t)[\cos(\omega t)-j\sin(\omega t)]dt
\end{align*}

$$

#TODO: How is the multiplication of the function with a complex value an inner product?

Related: [[Laplace Transform]], [[Discrete Fourier Transform]], [[Z Transform]]