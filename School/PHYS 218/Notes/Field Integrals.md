---
class: "[[PHYS 218]]"
tags: [final, methods, coulomb, biot-savart, gauss, ampere, faraday]
---
# Final Exam Methods: Field Integrals
Class: [[PHYS 218]] · Used by final problems 4 and 5 (see Finals Study Checklist) · Related: [[Ch 05 Charges and Fields]], [[Ch 06 Gauss's Law]], [[Ch 12 Magnetic Fields]], [[Ch 13 Induction]]

> [!abstract] Two toolkits
> **No symmetry: integrate the pieces.** Coulomb for $\vec E$, Biot–Savart for $\vec B$.
> **High symmetry: use a law that collapses the integral.** Gauss for $\vec E$, Ampère for $\vec B$, Faraday for an induced $\vec E$.

## Problem 4: Continuum integration
**The recipe, for both fields:**
1. Draw the source. Pick a small piece of it, say $dq$ or $I\,d\vec l$, and its position.
2. Write $\vec r$ (from the piece to the field point) and its length $r$.
3. Write the field of the piece:
$$d\vec E = \frac{1}{4\pi\epsilon_0}\frac{dq}{r^2}\hat r \qquad\qquad d\vec B = \frac{\mu_0}{4\pi}\frac{I\,d\vec l\times\hat r}{r^2}$$
4. **Symmetry first:** decide which components cancel before you integrate, and keep only those that survive.
5. Write $dq$ in terms of the coordinate: $\lambda\,dx$ (line), $\lambda R\,d\theta$ (arc or ring), or $\sigma\,2\pi r'\,dr'$ (disk). Then integrate with the correct limits.

**Standard results:**

| Source | Field | Result |
|---|---|---|
| Ring of charge $Q$, radius $R$, on axis at $z$ | $E_z$ | $\dfrac{1}{4\pi\epsilon_0}\dfrac{Qz}{(z^2+R^2)^{3/2}}$ |
| Finite line, perpendicular distance $y$, symmetric half-length $L$ | $E_y$ | $\dfrac{1}{4\pi\epsilon_0}\dfrac{2\lambda L}{y\sqrt{y^2+L^2}}$ |
| Infinite line | $E$ | $\dfrac{\lambda}{2\pi\epsilon_0 r}$ |
| Disk with charge density $\sigma$, on axis at $z$ | $E_z$ | $\dfrac{\sigma}{2\epsilon_0}\Big(1-\dfrac{z}{\sqrt{z^2+R^2}}\Big)$ |
| Current loop on axis | $B_z$ | $\dfrac{\mu_0 I R^2}{2(z^2+R^2)^{3/2}}$, which is $\dfrac{\mu_0 I}{2R}$ at the centre |
| Arc of angle $\theta$, at its centre | $B$ | $\dfrac{\mu_0 I\theta}{4\pi R}$ |
| Finite straight wire | $B$ | $\dfrac{\mu_0 I}{4\pi y}(\sin\theta_2-\sin\theta_1)$; the infinite wire gives $\dfrac{\mu_0 I}{2\pi y}$ |

**Useful integrals:**
$$\int\frac{dx}{(x^2+a^2)^{3/2}} = \frac{x}{a^2\sqrt{x^2+a^2}} \qquad \int\frac{x\,dx}{(x^2+a^2)^{3/2}} = -\frac{1}{\sqrt{x^2+a^2}}$$

**Sanity checks:**
- Far away, the result should look like a point charge, $kQ/r^2$.
- Check the units.
- Components you said would cancel must come out as zero.

## Problem 5: Symmetry integration
**The recipe:**
1. Identify the symmetry: spherical, cylindrical or planar.
2. Choose a Gaussian surface (or Amperian loop) on which the field is **constant in size and parallel or perpendicular to the surface**.
3. Evaluate the left side: $E\cdot(\text{area})$ or $B\cdot(\text{length})$.
4. Find the enclosed charge or current, **integrating if the density varies**: $Q_{enc} = \int\rho\,dV$ or $I_{enc} = \int \vec J\cdot d\vec A$.
5. Do the inside and outside regions separately, and check that they agree at the boundary.

**Gauss:** $\oint\vec E\cdot d\vec A = Q_{enc}/\epsilon_0$
- Sphere: $E\,4\pi r^2$
- Cylinder of length $L$: $E\,2\pi rL$
- Plane with a pillbox: $E\,2A$, giving $E=\sigma/2\epsilon_0$
- With nonuniform $\rho(r)$: $Q_{enc} = \int_0^r \rho(r')\,4\pi r'^2\,dr'$ for a sphere, or $\int_0^r\rho\,2\pi r'L\,dr'$ for a cylinder.

**Ampère:** $\oint\vec B\cdot d\vec l = \mu_0 I_{enc}$
- Wire: $B\,2\pi r$
- Thick wire with $J(r)$: $I_{enc} = \int_0^r J(r')\,2\pi r'\,dr'$
- Solenoid: $B = \mu_0 nI$ inside and $0$ outside
- Toroid: $B = \mu_0NI/2\pi r$

**Faraday for an induced $\vec E$:** $\oint\vec E\cdot d\vec l = -\dfrac{d\Phi_B}{dt}$. Inside a long solenoid with $dB/dt$, use a circular loop of radius $r$:
- **Inside** ($r<R$): $E\,2\pi r = \pi r^2\dfrac{dB}{dt}$, so $E = \dfrac{r}{2}\dfrac{dB}{dt}$.
- **Outside** ($r>R$): $E = \dfrac{R^2}{2r}\dfrac{dB}{dt}$.
- **Direction:** Lenz's law; the induced current opposes the change in flux.

> [!tip] Common point losses
> - Not stating why the field is constant on the surface.
> - Forgetting to integrate a nonuniform density.
> - Missing the region where the answer changes form (inside versus outside).
