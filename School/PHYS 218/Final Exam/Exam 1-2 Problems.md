---
class: "[[PHYS 218]]"
tags: [final, practice, exam-1, exam-2]
---
# PHYS 218: Exam 1 and 2 Style Practice
Class: [[PHYS 218]] · Modeled on [[Exam 1 Corrections]] (point charges, Gauss with a thick shell, a conducting shell, and the disk potential) and [[Past Exams Key]] (capacitor networks, resistance, internal resistance, Kirchhoff, ladders, RC). Exam and quiz problems from these units are eligible for final problems 4–6. See also: [[School/PHYS 218/Final Exam/Cram Problems|Final Cram Problems]], [[Field Integrals|Final Exam Methods - Field Integrals]].
$k = 8.99\times10^9$ N·m²/C². Answers are collapsed.

---
## Set A: Exam 1 style (electrostatics)

### A1. Point charges on a line (Exam 1 Problem 1)
```tikz
\begin{document}
\begin{tikzpicture}[scale=1.3]
\draw[->] (-0.6,0) -- (7,0) node[right] {$x$ (m)};
\foreach \x in {0,1,...,6} \draw (\x,0.08) -- (\x,-0.08) node[below] {\x};
\fill[red] (0,0) circle (0.12) node[above=4pt] {$q_1=+4\,\mu$C};
\fill[blue] (3,0) circle (0.12) node[above=4pt] {$q_2=-1\,\mu$C};
\fill[black] (1,0) circle (0.08) node[above=4pt] {$q=+1\,\mu$C};
\end{tikzpicture}
\end{document}
```
(a) Find the force on $q$ (at $x=1$ m) from $q_1$, from $q_2$, and the net force.
(b) At what $x$ (not infinity) is the net force on a test charge zero?
(c) Find $V$ at that point, with $V\to0$ at infinity.
> [!success]- Answer
> (a) $F_1 = k(4\mu)(1\mu)/1^2 = 0.0360$ N toward $+x$ (repelled). $F_2 = k(1\mu)(1\mu)/2^2 = 0.00225$ N toward $+x$ (attracted to $q_2$). Net: **0.0382 N, +x**.
> (b) With opposite charges, the zero-force point is outside the pair, on the side of the smaller charge, so $x>3$. Setting $\frac{4}{x^2} = \frac{1}{(x-3)^2}$ gives $x = \mathbf{6}$ **m**.
> (c) $V = k\big(\frac{4\mu}{6} - \frac{1\mu}{3}\big) = \mathbf{3.0}$ **kV**. The **E-field** is zero there, but the **potential** is not. Your Exam 1 lost 5 points on exactly this distinction.

### A2. Thick insulating shell with uniform ρ (Exam 1 Problem 2)
```tikz
\begin{document}
\begin{tikzpicture}
\fill[orange!30] (0,0) circle (2); \fill[white] (0,0) circle (1);
\draw (0,0) circle (1) (0,0) circle (2);
\draw[->] (0,0) -- (1,0) node[midway,below] {$R_1$};
\draw[->] (0,0) -- (-1.414,1.414) node[midway,left] {$R_2$};
\node at (1.5,-0.2) {$\rho$};
\end{tikzpicture}
\end{document}
```
(a) Find $Q_{tot}$.
(b) Find $E(r)$ in all three regions.
(c) Is $E$ continuous at $R_1$ and at $R_2$?
(d) Sketch $E(r)$ and $V(r)$.
> [!success]- Answer
> (a) $Q = \frac43\pi\rho(R_2^3-R_1^3)$.
> (b)
> - $r<R_1$: $E=0$.
> - $R_1<r<R_2$: $E = \dfrac{\rho(r^3-R_1^3)}{3\epsilon_0r^2}$.
> - $r>R_2$: $E = \dfrac{\rho(R_2^3-R_1^3)}{3\epsilon_0r^2}$.
>
> (c) **Both are continuous.** There's no surface charge, so nothing makes $E$ jump.
> (d) $E$ is 0 out to $R_1$, rises to a peak at $R_2$, then falls as $1/r^2$. $V$ is flat for $r<R_1$, smoothly decreasing through the shell, and $kQ/r$ outside, with no kinks.

### A3. Conducting shell around a point charge (Exam 1 Problem 3)
A charge $+q$ sits at the center of a conducting shell (inner radius $R_1$, outer radius $R_2$) that carries net charge $Q_s$.
(a) Find $\sigma_{in}$ and $\sigma_{out}$.
(b) Find $E(r)$ everywhere.
(c) Find $V(r)$ everywhere, taking $V=0$ at $r=R_1$.
> [!success]- Answer
> (a) $\sigma_{in} = \dfrac{-q}{4\pi R_1^2}$ and $\sigma_{out} = \dfrac{Q_s+q}{4\pi R_2^2}$.
> (b) $\dfrac{kq}{r^2}$ inside, $0$ in the conductor, $\dfrac{k(q+Q_s)}{r^2}$ outside.
> (c) Integrate inward from the reference point:
> - $r<R_1$: $V = kq\big(\frac1r - \frac1{R_1}\big)$.
> - $R_1\le r\le R_2$: $V = 0$, since the conductor is an equipotential.
> - $r>R_2$: $V = k(q+Q_s)\big(\frac1r-\frac1{R_2}\big)$.

### A4. Disk potential and field by integration (Exam 1 Problem 4: this was 6/25, so drill it)
```tikz
\begin{document}
\begin{tikzpicture}
\draw[->] (-0.5,0) -- (5,0) node[right] {$x$};
\fill[blue!20] (0,0) ellipse (0.4 and 1.6); \draw (0,0) ellipse (0.4 and 1.6);
\draw[dashed] (0,0) ellipse (0.2 and 0.9);
\draw[->] (0,0) -- (0.12,0.86) node[midway,left] {$r$};
\fill (3.5,0) circle (0.06) node[above] {$P$};
\draw[dotted] (0.1,0.88) -- (3.5,0) node[midway,above] {$\sqrt{x^2+r^2}$};
\node at (0,-1.9) {$\sigma$, radius $R$};
\end{tikzpicture}
\end{document}
```
(a) Find $dV$ from a ring of radius $r$ and width $dr$.
(b) Find $V(x)$ on the axis.
(c) Find $E(x)$.
(d) Sketch $V(x)$ and $E(x)$.
> [!success]- Answer
> (a) $dq = \sigma\,2\pi r\,dr$, so $dV = \dfrac{k\sigma\,2\pi r\,dr}{\sqrt{x^2+r^2}}$.
> (b) $V(x) = \dfrac{\sigma}{2\epsilon_0}\Big(\sqrt{x^2+R^2}-|x|\Big)$.
> (c) $E_x = -\dfrac{dV}{dx} = \dfrac{\sigma}{2\epsilon_0}\Big(1-\dfrac{x}{\sqrt{x^2+R^2}}\Big)$ for $x>0$, pointing away from the disk.
> (d) $V$ is a peak at $x=0$ and is symmetric. $E_x$ is odd in $x$: it jumps from $-\frac{\sigma}{2\epsilon_0}$ to $+\frac{\sigma}{2\epsilon_0}$ across the disk and decays as $1/x^2$ far away.
> Check: for $x\gg R$, $V\to kQ/x$.

### A5. Quick variants (do 2)
- (a) Rod of length $L$ and density $\lambda$ on the $x$-axis from $0$ to $L$: find $V$ at $x=-d$.
- (b) Ring of charge $Q$ and radius $R$: find $V$ and $E$ on the axis, and show $E = -dV/dz$.
- (c) A thin conducting sphere with charge $Q$ inside a concentric thin shell with charge $-2Q$: find $E$ in all regions.
> [!success]- Answer
> (a) $V = k\lambda\ln\dfrac{d+L}{d}$.
> (b) $V = \dfrac{kQ}{\sqrt{z^2+R^2}}$ and $E_z = \dfrac{kQz}{(z^2+R^2)^{3/2}}$.
> (c) $0$ inside the inner sphere, $kQ/r^2$ outward between them, and $kQ/r^2$ **inward** outside (net charge $-Q$).

---
## Set B: Exam 2 style (capacitors, resistance, circuits)

### B1. Capacitor network (F1/S5 style)
```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\draw (0,3) to[battery1, l_=$12$ V] (0,0);
\draw (0,3) -- (2.5,3) to[C, l=$C_1{=}4\,\mu$F] (2.5,1.5) to[C, l=$C_2{=}12\,\mu$F] (2.5,0) -- (0,0);
\draw (2.5,3) -- (5,3) to[C, l=$C_3{=}5\,\mu$F] (5,0) -- (2.5,0);
\end{circuitikz}
\end{document}
```
Find $C_{eq}$, the charge on and voltage across each capacitor, and the total energy.
> [!success]- Answer
> - $C_{12} = 3\ \mu$F, so $C_{eq} = 8\ \mu$F.
> - $Q_1=Q_2 = 36\ \mu$C, with $V_1 = 9$ V and $V_2 = 3$ V.
> - $Q_3 = 60\ \mu$C.
> - $U = \frac12(8\mu)(12^2) = 576\ \mu$J.

### B2. Energy ratio, parallel vs series (F2)
Two identical capacitors are connected to the same battery, first in parallel and then in series. Find $U_{par}/U_{ser}$.
> [!success]- Answer
> $C_{par}=2C$ and $C_{ser}=C/2$, so the ratio is **4**.

### B3. Resistance from power (F3)
A 1500 W hair dryer runs on 120 V. Find $R$ and $I$, and the length of nichrome wire ($\rho = 1.1\times10^{-6}\ \Omega$·m, diameter 0.50 mm) needed.
> [!success]- Answer
> $R = V^2/P = 9.6\ \Omega$ and $I = 12.5$ A. $L = RA/\rho = \mathbf{1.71}$ **m**.

### B4. Internal resistance (S1)
A battery has an emf of 12.0 V, and its terminal voltage drops to 11.4 V when it delivers 3.0 A. Find $r$ and the load resistance.
> [!success]- Answer
> $r = 0.6/3.0 = 0.20\ \Omega$ and $R = 11.4/3.0 = 3.8\ \Omega$.

### B5. Two batteries, three branches (F4/S3)
```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\draw (0,0) to[battery1, l=$\varepsilon_1{=}9$ V] (0,3) to[R, l=$R_1{=}1\,\Omega$] (3,3);
\draw (3,3) to[R, l=$R_3{=}3\,\Omega$] (3,0);
\draw (6,0) to[battery1, l_=$\varepsilon_2{=}3$ V] (6,3) to[R, l_=$R_2{=}2\,\Omega$] (3,3);
\draw (0,0) -- (6,0);
\end{circuitikz}
\end{document}
```
Both $+$ terminals point toward the top node. Find all three currents.
> [!success]- Answer
> Take $I_3 = I_1+I_2$ down through $R_3$. The loops give $9 = 4I_1 + 3I_2$ and $3 = 3I_1 + 5I_2$, so
> - $I_1 = \mathbf{3.27}$ **A**
> - $I_2 = \mathbf{-1.36}$ **A**, so it actually flows backward through the 3 V battery
> - $I_3 = \mathbf{1.91}$ **A**
>
> Check: $9 - 3.27 - 3(1.91) = 0$.

### B6. Ladder network (S4/F5)
```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\draw (0,2) node[left]{A} to[R, l=$6\,\Omega$] (3,2) to[R, l=$6\,\Omega$] (6,2) to[R, l=$6\,\Omega$] (6,0) -- (0,0) node[left]{B};
\draw (3,2) to[R, l=$6\,\Omega$] (3,0);
\end{circuitikz}
\end{document}
```
Find $R_{AB}$.
> [!success]- Answer
> The right-hand branch is $6+6 = 12\ \Omega$, which is in parallel with the middle $6\ \Omega$ to give $4\ \Omega$. Adding the first $6\ \Omega$ gives $R_{AB} = \mathbf{10\ \Omega}$. Find the real nodes first.

### B7. RC discharge with a meter (Exam 2 Problem 4 style)
A 50 μF capacitor charged to 20 V discharges through 40 kΩ. Find $\tau$, $I(0)$, $V(3\text{ s})$, the time to reach half the voltage, and the total energy dissipated.
> [!success]- Answer
> - $\tau = 2.0$ s.
> - $I_0 = 0.50$ mA.
> - $V(3) = 20e^{-1.5} = 4.46$ V.
> - $t_{1/2} = \tau\ln2 = 1.39$ s.
> - $E = \frac12CV^2 = 0.010$ J.

---
### How to use
1. Do Set A first. Exam 1 problems 1(b)(ii) and 4 were your biggest point losses.
2. Then redo the real Exam 1 and Exam 2 cold, and compare with this set.
