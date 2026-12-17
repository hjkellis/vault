---
date: 2026-12-12 18:44
updated: 2026-12-13 19:29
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
\end{align*}
$$

In effect, we are representing frequencies as vectors using [[Euler's Formula]]

The Fourier Transform is then taking the [[Inner Product]] (hence the conjugate $e^{-iwt}$) of the input function and every frequency. If you imaging the Complex Exponentials as vectors, we can see that the higher the similarity is the higher the inner product will be, whereas if they are [[Orthogonal | Orthogonality]] the inner product will be zero, and if they are opposite directions value will become negative.

Related: [[Laplace Transform]], [[Discrete Fourier Transform]], [[Z Transform]]