---
class: "[[PHYS 218]]"
date: 2026-09-15
tags: [exam, walkthrough]
---
# Exam 1 Walkthrough: Electrostatics
Class: [[PHYS 218]] · Next: [[Exam 2 Walkthrough]] · Your graded work: [[Exam 1 Corrections]]
Originals: [exam](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_Exam_1.pdf>) · [key](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_Exam_1_solution.pdf>)

> [!summary] The four tools this exam tests
> 1. **Coulomb + superposition** for point charges (P1)
> 2. **Gauss's law** with a symmetric surface (P2, P3)
> 3. **Conductors**: $E=0$ inside the metal, so charge sits on surfaces (P3)
> 4. **Integrating $dV = k\,dq/r$** for a continuous distribution, then $E=-dV/dx$ (P4)

---

## Problem 1: Two negative point charges
![[PHYS218 E1 P1.png|420]]
$q_1=-4Q$ at the origin, $q_2=-Q$ at $x=d$, positive test charge $q$.

### (a) Forces on $q$ at $x=-a$
$$\vec F_1=\frac{4kqQ}{a^2}\,\hat\imath \qquad \vec F_2=\frac{kqQ}{(a+d)^2}\,\hat\imath \qquad \vec F_{net}=kqQ\left[\frac{4}{a^2}+\frac{1}{(a+d)^2}\right]\hat\imath$$

> [!question] Why
> - **Direction:** $q$ is positive and both charges are negative, so both pull $q$ toward them. Both are to the right of $q$, so both forces point $+\hat\imath$.
> - **Distances:** $q$ sits at $-a$, so it is $a$ from $q_1$ and $a+d$ from $q_2$. Using $d$ for the second distance is the classic mistake.
> - **Net:** same direction, so the magnitudes just add.
> - **Drawing:** $a\ll d$ and $q_1$ is 4× bigger, so draw $\vec F_1$ much longer than $\vec F_2$.

### (b)(i) Where is the net force zero?
$$\frac{4}{x_0^2}=\frac{1}{(d-x_0)^2}\;\Rightarrow\;\frac{d-x_0}{x_0}=\frac12\;\Rightarrow\;\boxed{x_0=\tfrac23 d}$$

> [!question] Why
> - **Only between the charges.** Left of $q_1$ both charges pull right; right of $q_2$ both pull left. Only between them do the two pulls point opposite ways and have a chance to cancel.
> - **Root choice:** taking the square root gives $\pm\frac12$. The $-\frac12$ root gives $x_0=2d$. There the magnitudes match, but both forces point left, so they add instead of cancelling. Reject it.
> - **Sanity check:** the zero point lands closer to the weaker charge ($2d/3$ is nearer $q_2$). It has to, because you need to be close to $-Q$ to match the pull of $-4Q$.

### (b)(ii) Potential at $x_0$
$$V=\frac{k(-4Q)}{2d/3}+\frac{k(-Q)}{d/3}=-\frac{6kQ}{d}-\frac{3kQ}{d}=\boxed{-\frac{9kQ}{d}}$$

> [!question] Why
> - **Potential is a scalar.** Add $kq_i/r_i$ with signs and no directions. Nothing cancels the way the forces did.
> - **$\vec F=0$ doesn't mean $V=0$.** Zero force means zero *slope* of $V$ (an extremum), not zero value. This is where the "wrong method for $V$" points came from.

---

## Problem 2: Uniformly charged spherical shell
![[PHYS218 E1 P2.png|260]]
Inner radius $R_1$, outer radius $R_2$, uniform $\rho$, empty inside.

### (a) Conductor or insulator?
**Insulator.**
> [!question] Why
> A uniform *volume* charge means the charges are held in place. In a conductor at equilibrium, charge runs to the surface and $E=0$ inside the metal. It can't sit spread through the volume.

### (b) Total charge
$$Q_{tot}=\rho\cdot\tfrac43\pi\left(R_2^3-R_1^3\right)$$
> [!question] Why
> Uniform density times the volume of the shell: the big ball minus the hole.

### (c) $E(r)$ everywhere
Gauss: $E\cdot 4\pi r^2=\dfrac{Q_{enc}}{\varepsilon_0}$

| Region | $Q_{enc}$ | $E(r)$ |
|---|---|---|
| $r<R_1$ | $0$ | $0$ |
| $R_1<r<R_2$ | $\rho\,\tfrac43\pi(r^3-R_1^3)$ | $\dfrac{\rho}{3\varepsilon_0}\left(r-\dfrac{R_1^3}{r^2}\right)$ |
| $r>R_2$ | $Q_{tot}$ | $\dfrac{\rho\,(R_2^3-R_1^3)}{3\varepsilon_0 r^2}$ |

> [!question] Why
> - **Gauss works** because the charge is spherically symmetric. On a sphere of radius $r$, $E$ is radial and has the same magnitude everywhere, so $\oint \vec E\cdot d\vec A$ becomes $E\cdot4\pi r^2$.
> - **Middle region:** you only enclose the part of the shell *inside* $r$, which is the volume between $R_1$ and $r$.
> - **Outside:** it looks like a point charge $Q_{tot}$ at the center.

### (d) Continuity
At $R_1$: the middle formula gives $\frac{\rho}{3\varepsilon_0}(R_1-R_1)=0$, which matches the inside. **Continuous.**
At $R_2$: both formulas give $\frac{\rho(R_2^3-R_1^3)}{3\varepsilon_0R_2^2}$. **Continuous.**
> [!question] Why
> $E$ only jumps where there is a *surface* charge layer (jump $=\sigma/\varepsilon_0$). A volume charge has no infinitely thin layer, so $E$ changes smoothly.

### (e)–(f) Sketches
- **$E(r)$:** zero until $R_1$, rises to a peak at $R_2$, then falls as $1/r^2$.
- **$V(r)$:** goes as $1/r$ outside. It keeps rising more gently through the shell and is **flat** (a constant, its maximum) in the cavity.
> [!question] Why
> $E=-dV/dr$. Where $E=0$, $V$ is flat. Where $E$ is large, $V$ drops steeply. $V$ is always continuous.

---

## Problem 3: Conducting cylindrical shell with a line charge
![[PHYS218 E1 P3.png|360]]
Shell with $R_1, R_2$ and initial surface charge $\sigma$; wire $\lambda$ on the axis.

### (a) Inner surface
$$\sigma_{in}=-\frac{\lambda}{2\pi R_1}$$
> [!question] Why
> Draw a Gaussian cylinder *inside the metal* ($R_1<r<R_2$). $E=0$ there (conductor), so $Q_{enc}=0$. That forces $\sigma_{in}(2\pi R_1L)+\lambda L=0$: the inner surface exactly cancels the wire.

### (b) Outer surface
$$\sigma_{out}=\sigma+\frac{\lambda}{2\pi R_2}$$
> [!question] Why
> The shell's own charge is conserved: no charge is exchanged with the wire. The inner surface borrowed $-\lambda$ per length, so the outer surface gains $+\lambda$ per length on top of its original $\sigma$: $\sigma_{out}(2\pi R_2)=\sigma(2\pi R_2)+\lambda$.

### (c) $E(r)$
Gauss with a cylinder: $E\cdot 2\pi rL=Q_{enc}/\varepsilon_0$

| Region | $E(r)$ | Encloses |
|---|---|---|
| $r<R_1$ | $\dfrac{\lambda}{2\pi\varepsilon_0 r}$ | wire only |
| $R_1<r<R_2$ | $0$ | inside metal |
| $r>R_2$ | $\dfrac{\lambda+2\pi R_2\sigma}{2\pi\varepsilon_0 r}$ | wire + inner + outer |

> [!question] Why
> - **Units check** (where you lost points): $2\pi R_2\sigma$ is (m)(C/m²) = C/m, the same as $\lambda$, so they can be added. If your terms don't share units, something is wrong.
> - **Outside:** the shell's net charge per length plus the wire's, which is everything.

### (d) Sketch
$1/r$ decay, then zero inside the metal, then a jump up at $R_2$ followed by another $1/r$ decay.

### (e) $V(r)$ with $V(R_2)=0$
$$r>R_2:\ V=-\frac{\lambda+2\pi R_2\sigma}{2\pi\varepsilon_0}\ln\frac{r}{R_2}\qquad R_1<r<R_2:\ V=0\qquad r<R_1:\ V=-\frac{\lambda}{2\pi\varepsilon_0}\ln\frac{r}{R_1}$$
> [!question] Why
> - **Why $V(R_2)=0$ instead of $V(\infty)=0$:** an infinite line charge makes $\ln r$ blow up at infinity, so you have to pick a finite reference.
> - **Method:** in each region, $V=-\int E\,dr+C$, then fix $C$ so $V$ is continuous at the boundaries.
> - **Metal:** a conductor is an equipotential, and it touches $R_2$, so it's 0 throughout.
> - **Signs:** inside, $r<R_1$ makes $\ln(r/R_1)<0$, so $V>0$ (climbing toward the positive wire). Outside, $V<0$.

### (f) Sketch
Rises steeply toward the wire inside $R_1$, flat at 0 across the metal, then decreases (goes negative) outside $R_2$.

---

## Problem 4: Uniformly charged disk
![[PHYS218 E1 P4.png|300]]
Radius $R_0$, density $\sigma$, point $P$ on the axis at distance $x$.

### (a) Contribution of a patch
$$dV=\frac{k\,dq}{h},\qquad h=\sqrt{x^2+r^2}$$
> [!question] Why
> $h$ is the distance *from the patch to $P$*, not $x$. This is the wrong-distance mistake that cost the most points on this problem.

### (b) $V(x)$
$dq=\sigma\,dA=\sigma\,r\,dr\,d\phi$
$$V=k\sigma\int_0^{2\pi}\!d\phi\int_0^{R_0}\frac{r\,dr}{\sqrt{x^2+r^2}}=\boxed{2\pi k\sigma\left[\sqrt{x^2+R_0^2}-|x|\right]}$$
> [!question] Why
> - **Polar area element** because the disk is round: $dA=r\,dr\,d\phi$.
> - **Substitution:** $u=x^2+r^2$, $du=2r\,dr$, which turns the integral into $\int u^{-1/2}du/2$.
> - **$|x|$:** the lower limit gives $\sqrt{x^2}=|x|$, not $x$, and $V$ must be symmetric on both sides of the disk.
> - **Sanity check:** for $x\gg R_0$, $V\to kQ/x$ with $Q=\sigma\pi R_0^2$. It looks like a point charge from far away.

### (c) $E(x)$
$$E_x=-\frac{dV}{dx}=\begin{cases}2\pi k\sigma\left[1-\dfrac{x}{\sqrt{x^2+R_0^2}}\right] & x>0\\[2ex]-2\pi k\sigma\left[1+\dfrac{x}{\sqrt{x^2+R_0^2}}\right] & x<0\end{cases}$$
> [!question] Why
> - **Only $E_x$:** by symmetry, the sideways parts from opposite patches cancel on the axis.
> - **Two cases** because $\frac{d|x|}{dx}=\pm1$.
> - **Checks:** as $x\to0^+$, $E\to2\pi k\sigma=\sigma/2\varepsilon_0$, the infinite-plane result, since up close the disk looks infinite. Far away, $E\to kQ/x^2$.

### (d) Sketches
- **$V(x)$:** symmetric, peaked with a cusp at $x=0$, decaying on both sides.
- **$E_x(x)$:** odd. It's $+\sigma/2\varepsilon_0$ just right of the disk and $-\sigma/2\varepsilon_0$ just left, then decays to 0 both ways.
> [!question] Why
> $E_x$ is minus the slope of $V$. The cusp in $V$ is the jump in $E$, and that jump of $\sigma/\varepsilon_0$ is the surface-charge signature again.
