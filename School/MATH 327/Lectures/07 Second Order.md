---
class: "[[MATH 327]]"
week: 9-10
tags: [ second-order, oscillators, final-review]
---
# W9–10: Second-Order DEs and Oscillators
Class: [[MATH 327]] · Previous: [[01 First Order|First Order]] · Next: [[08 Laplace|Laplace]] · Related: [[02 Systems Intro|Systems Intro]]

> [!abstract] Big picture
> $ay'' + by' + cy = g(t)$. Solve the homogeneous part with the **characteristic equation**, add a **particular** solution for the forcing, and read the physics (damping, resonance, beats) off the roots.

## Homogeneous equations
Try $y=e^{rt}$, which gives the characteristic equation $ar^2+br+c=0$.

| Roots | General solution |
|---|---|
| Real, distinct $r_1\ne r_2$ | $c_1e^{r_1t}+c_2e^{r_2t}$ |
| Repeated $r$ | $(c_1+c_2t)e^{rt}$ |
| Complex $\alpha\pm i\beta$ | $e^{\alpha t}(c_1\cos\beta t+c_2\sin\beta t)$ |

- Two initial conditions, $y(0)$ and $y'(0)$, fix $c_1$ and $c_2$.
- **Link to systems:** set $x_1=y$ and $x_2=y'$. Then $\mathbf x' = \begin{pmatrix}0&1\\-c/a&-b/a\end{pmatrix}\mathbf x$, and the eigenvalues of that matrix are the same as the characteristic roots.

## Harmonic oscillator and damping
- **Undamped** ($b=0$): $y = A\cos(\omega_0 t-\phi)$, where $\omega_0=\sqrt{k/m}$ and the period is $T = 2\pi/\omega_0$.
- **Damped:** the discriminant $b^2-4mk$ decides the behaviour.
  - $<0$: **underdamped**. It oscillates with a decaying envelope $e^{-bt/2m}$ at quasi-frequency $\mu=\sqrt{4mk-b^2}/2m$.
  - $=0$: **critically damped**. It returns to equilibrium fastest without oscillating.
  - $>0$: **overdamped**. It decays slowly with no oscillation.
- Amplitude-phase form: $c_1\cos\omega t+c_2\sin\omega t = R\cos(\omega t-\delta)$, with $R=\sqrt{c_1^2+c_2^2}$ and $\tan\delta = c_2/c_1$ (check the quadrant).

## Forced oscillations and resonance
- General solution: $y = y_h + y_p$.
- **Undetermined coefficients:** guess the same form as the forcing.

| $g(t)$ | Guess $y_p$ |
|---|---|
| polynomial of degree $n$ | general polynomial of degree $n$ |
| $e^{kt}$ | $Ae^{kt}$ |
| $\cos\omega t$ or $\sin\omega t$ | $A\cos\omega t + B\sin\omega t$ |

  If the guess already solves the homogeneous equation, multiply it by $t$.
- **Resonance** (undamped, $\omega=\omega_0$): $y_p = \dfrac{F_0}{2m\omega_0}\,t\sin\omega_0 t$. It grows without bound.
- **Beats** (undamped, $\omega\approx\omega_0$, starting from rest):
$$y = \frac{2F_0}{m(\omega_0^2-\omega^2)}\sin\frac{(\omega_0-\omega)t}{2}\sin\frac{(\omega_0+\omega)t}{2}$$
  This is a slow envelope multiplying a fast oscillation.
- **With damping:** $y_h$ dies out (the **transient**) and $y_p$ is the **steady state**. The steady-state amplitude peaks near $\omega_0$.

## Coupled oscillators
- Two masses joined by springs give $M\mathbf x'' = -K\mathbf x$.
- Try $\mathbf x = \mathbf v\cos\omega t$. That gives $(K-\omega^2M)\mathbf v = 0$, so the $\omega^2$ are the eigenvalues of $M^{-1}K$.
- **Normal modes:** in-phase $\mathbf v=(1,1)$ is slow, and out-of-phase $\mathbf v=(1,-1)$ is fast.
- The general motion is a superposition of the two modes.

> [!tip] Exam checklist
> - Write the characteristic equation and identify which of the three cases you're in.
> - Fit the initial conditions after adding $y_p$, not before.
> - Watch for resonance, where the guess needs the extra factor of $t$.
