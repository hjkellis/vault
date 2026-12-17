---
date: 2026-12-13 19:07
updated: 2026-12-13 19:28
tags:
  - type/concept
  - engineering/signals
  - engineering/electrical
aliases:
---
# Phasors
A Phasor is a complex number that represents a sine wave with a defined amplitude $A$ and phase offset $\theta$, but a fixed frequency $\omega$.
## Formulation
The notation for a Phasor gives its amplitude and $A$ and phase offset $\theta$, in the form:
$$
A\angle\theta
$$
Multiplication and division of phasors is trivial:
$$

v_1 \cdot v_2 = A_1 \cdot A_2 \angle(\theta_1 + \theta_2) \\
v_1 /v_2 = A_1/A_2\angle(\theta_1-\theta_2)

$$
## Intuition
Phasors are analogous to the [[Euler's Formula|Euler Complex Exponential]] form $Ae^{i\omega t + \theta)}$.
$$
\begin{align*}
A\angle\theta &= Ae^{i(\omega t+\theta)} \\
&= A\cos(\omega t + \theta) + Ai\sin(\omega t + \theta)
\end{align*}
$$
Related: