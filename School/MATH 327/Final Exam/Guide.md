---
class: "[[MATH 327]]"
tags: [final, guide]
---
# MATH 327 Final Guide: How to Do Every Problem Type
Class: [[MATH 327]] · Practice: [[School/MATH 327/Final Exam/Cram Problems|Final Cram Problems]] · Deeper notes: [[01 First Order|First Order]], [[07 Second Order|Second Order]], [[08 Laplace|Laplace]], [[03 Phase Planes|Phase Planes]], [[04 Complex Eigenvalues|Complex Eigenvalues]], [[06 Nonhomogeneous Systems|Nonhomogeneous Systems]]
Each section gives **when to use it**, the **steps**, a **worked example** and **traps**. The sections follow the order of the course.

## 0. Which method? (start here)
```mermaid
flowchart TD
A[Read the problem] --> B{Asks you to set up or model only?}
B -- yes --> M[Section 6: rate in − rate out, add u_c or δ terms]
B -- no --> C{One equation or a system?}
C -- system --> S[Section 3: eigenvalues of A]
C -- one --> D{Order?}
D -- first --> E{Can you write it as g of t times h of y?}
E -- yes --> SEP[1.1 Separable]
E -- no --> F{Is it y' + p y = g?}
F -- yes --> IF[1.2 Integrating factor]
F -- no --> AUT[1.3 Autonomous: phase line, or 1.5 Euler]
D -- second --> G{Steps, impulses or 'use Laplace'?}
G -- yes --> LAP[Section 5: Laplace]
G -- no --> CH[Section 4: characteristic equation, then guess y_p]
```

---
## 1. First-order equations
### 1.1 Separable: $y' = g(t)h(y)$
**Steps:**
1. Divide by $h(y)$ and multiply by $dt$.
2. Integrate both sides and add one constant $C$.
3. Solve for $y$.
4. Use the initial condition to find $C$.
5. **Check for equilibria** where $h(y)=0$. Dividing by $h(y)$ loses them.

**Example:** $y' = ty^2$, $y(0)=1$. Then $\int y^{-2}dy=\int t\,dt$ gives $-\frac1y = \frac{t^2}2 + C$. At $t=0$, $C=-1$, so $y = \dfrac{2}{2-t^2}$. The equilibrium $y\equiv0$ is lost by dividing.
**Traps:**
- Adding $C$ on both sides.
- Forgetting to write the equilibrium solutions.

### 1.2 Linear and integrating factor: $y' + p(t)y = g(t)$
**Steps:**
1. Put the equation in standard form, so the coefficient of $y'$ is 1.
2. Compute $\mu = e^{\int p\,dt}$.
3. Write $(\mu y)' = \mu g$.
4. Integrate and divide by $\mu$.

**Example:** $ty'+2y=t^2$, $y(1)=1$. Standard form is $y'+\frac2ty=t$, so $\mu=t^2$. Then $(t^2y)'=t^3$, so $t^2y=\frac{t^4}4+C$. The initial condition gives $C=\frac34$, so $y=\frac{t^2}4+\frac{3}{4t^2}$.
**Trap:** forgetting the $+C$ *before* dividing by $\mu$.

### 1.3 Autonomous equations: equilibria, phase lines, slope fields
![[math_slope_field.png]]
**Steps:**
1. Find the equilibria by solving $f(y)=0$.
2. Test the sign of $f$ between them.
3. Draw arrows on a phase line: up where $f>0$, down where $f<0$.
4. Classify:
   - **stable**: arrows point in
   - **unstable**: arrows point out
   - **semi-stable**: one side in, one side out
   - Shortcut: $f'(y^*)<0$ means stable.

**Sketching a slope field:** draw short segments with slope $f(t,y)$ on a grid. Where $f=0$ the segments are horizontal (these are the isoclines). Solution curves follow the segments and never cross.

### 1.4 Logistic equations and bifurcations
- **Logistic:** $P' = rP(1-P/K)$. It has $P=0$ (unstable) and $P=K$ (stable). The solution is $P = \dfrac{K}{1+Ae^{-rt}}$ with $A = \frac{K-P_0}{P_0}$.
- **Bifurcation** in $y'=f(y;a)$: solve $f=0$ and $f_y=0$ together.
  - *Example:* $y'=y(4-y)-h$ has equilibria $2\pm\sqrt{4-h}$, which merge at **$h=4$**.
  - Sketch the equilibria against $h$: a solid line for stable, dashed for unstable.

### 1.5 Tank mixing (setup, then solve as linear)
$$Q' = (\text{conc}_{in})(\text{rate}_{in}) - \frac{Q}{V(t)}(\text{rate}_{out}),\qquad V(t)=V_0+(r_{in}-r_{out})t$$
**Example:** 100 L of water holding 20 kg of salt. Brine at 0.5 kg/L flows in at 2 L/min and drains at 2 L/min. Then $Q'=1-\frac{Q}{50}$, so $Q = 50-30e^{-t/50}$ and $Q\to50$ kg.
**Traps:**
- Using $V_0$ when the volume changes.
- Mixing units (g vs kg, L vs mL).

### 1.6 Euler's method
Use $y_{n+1}=y_n+h\,f(t_n,y_n)$ and fill in a table:

| n | $t_n$ | $y_n$ | $f(t_n,y_n)$ | $y_{n+1}$ |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1.5 |
| 1 | 0.5 | 1.5 | 2 | 2.5 |

(for $y'=y+t$, $h=0.5$). Euler **underestimates** when the solution is concave up.

---
## 2. Turning things into systems
- A **second-order equation becomes a system** by setting $x_1=y$ and $x_2=y'$: $\begin{pmatrix}0&1\\-c/a&-b/a\end{pmatrix}$.
- **Two tanks:** write one equation per tank. The outflow of A is the inflow of B. *Example:* $x'=-\frac{x}{20}$ and $y'=\frac{x}{20}-\frac{y}{20}$.
- **Romeo & Juliet or the two shops:** each rate depends linearly on both quantities, so read the coefficients straight off the story.

---
## 3. Linear systems $\mathbf x'=A\mathbf x$
**Universal steps:**
1. Solve $\det(A-\lambda I)=\lambda^2-(\operatorname{tr}A)\lambda+\det A=0$.
2. Find the eigenvectors.
3. Write the general solution.
4. Apply the initial condition.
5. Classify the origin.

![[math_phase_portraits.png]]

| Eigenvalues | Solution | Picture |
|---|---|---|
| Real, opposite signs | $c_1e^{\lambda_1t}\mathbf v_1+c_2e^{\lambda_2t}\mathbf v_2$ | saddle |
| Real, same sign | same | node (sink if negative, source if positive) |
| $\alpha\pm i\beta$ | Re and Im of $e^{\lambda t}\mathbf v$ | spiral (center if $\alpha=0$) |
| Repeated $\lambda$, one eigenvector | $c_1e^{\lambda t}\mathbf v + c_2e^{\lambda t}(t\mathbf v+\mathbf w)$ with $(A-\lambda I)\mathbf w=\mathbf v$ | improper node |

**3a. Real eigenvalues, example.** $A=\begin{pmatrix}1&2\\3&2\end{pmatrix}$ gives $\lambda=4$ with $(2,3)$ and $\lambda=-1$ with $(1,-1)$. With $\mathbf x(0)=(3,2)$, $c_1=c_2=1$. This is a saddle.
**3b. Complex eigenvalues, example.** $A=\begin{pmatrix}1&-4\\1&1\end{pmatrix}$ gives $\lambda=1+2i$ and $\mathbf v=(2i,1)$. Expand
$e^{t}(\cos2t+i\sin2t)(2i,1)$.
- Real part: $e^t(-2\sin2t,\cos2t)$.
- Imaginary part: $e^t(2\cos2t,\sin2t)$.
- These are two real solutions, and the origin is a spiral source.
- **Direction of rotation:** compute $\mathbf x'$ at $(1,0)$. Here it is $(1,1)$, so the rotation is counterclockwise.

**3c. Repeated eigenvalues, example.** $A=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$ gives $\lambda=2$ with $\mathbf v=(1,-1)$. Solving $(A-2I)\mathbf w=\mathbf v$ gives $\mathbf w=(1,0)$.
**3d. Nonhomogeneous $\mathbf x'=A\mathbf x+\mathbf b$.**
- If $\mathbf b$ is constant, the particular solution is the equilibrium $\mathbf x_p=-A^{-1}\mathbf b$.
- If $\mathbf b(t)$ varies, use undetermined coefficients with vector unknowns, or decompose along the eigenvectors.
- The general solution is $\mathbf x_h+\mathbf x_p$.
- **Trap:** applying the initial condition to $\mathbf x_h$ alone.

---
## 4. Second-order equations and oscillators
### 4.1 Homogeneous: $ay''+by'+cy=0$
Solve $ar^2+br+c=0$:
- distinct roots: $c_1e^{r_1t}+c_2e^{r_2t}$
- repeated root: $(c_1+c_2t)e^{rt}$
- complex roots $\alpha\pm i\beta$: $e^{\alpha t}(c_1\cos\beta t+c_2\sin\beta t)$

### 4.2 Damping ($my''+cy'+ky=0$)
![[math_damping.png]]
![[math_damped_spring.gif]]
- The sign of $c^2-4mk$ decides the case: negative is underdamped, zero is critically damped, positive is overdamped.
- Underdamped motion has quasi-frequency $\mu=\sqrt{4mk-c^2}/2m$.

### 4.3 Undetermined coefficients (guess and check)
1. Find $y_h$ first.
2. Guess the same *form* as the forcing $g$:

| $g(t)$ | Guess |
|---|---|
| constant or polynomial | polynomial of the same degree |
| $e^{kt}$ | $Ae^{kt}$ |
| $\cos\omega t$ or $\sin\omega t$ | $A\cos\omega t+B\sin\omega t$ |

3. If the guess overlaps $y_h$, **multiply by $t$** (or by $t^2$ for a double root).
4. Substitute and match coefficients.
5. Apply the initial conditions to $y_h+y_p$.

**Example:** $y''+y=2\sin t$. The forcing overlaps $y_h$, so guess $t(A\cos t+B\sin t)$. This gives $y_p=-t\cos t$.

### 4.4 Forced oscillations: resonance and beats
![[math_resonance_beats.png]]
- **Resonance** ($\omega=\omega_0$, no damping): $y_p=\frac{F_0}{2m\omega_0}t\sin\omega_0t$, which grows without bound.
- **Beats** ($\omega\approx\omega_0$): $\frac{2F_0}{m(\omega_0^2-\omega^2)}\sin\frac{(\omega_0-\omega)t}2\sin\frac{(\omega_0+\omega)t}2$.
- **With damping:** the transient dies out and the steady state remains.

### 4.5 Coupled oscillators
1. Write $M\mathbf x''=-K\mathbf x$.
2. The normal-mode frequencies are $\omega^2$ = the eigenvalues of $M^{-1}K$.
3. The eigenvectors are the mode shapes, in phase $(1,1)$ and out of phase $(1,-1)$.

*Example:* in a wall–m–m–wall chain with all springs $k=1$, $\omega=1$ and $\omega=\sqrt3$.

---
## 5. Laplace transforms
### 5.1 From the definition
Write $\int_0^\infty e^{-st}f(t)\,dt$. Split it at any break points, integrate (by parts if needed), and take the limit at infinity, which requires $s>$ something.
*Example:* for $f=2$ on $[0,3)$ and $0$ afterwards, $\frac2s(1-e^{-3s})$.

### 5.2 Solving an IVP
1. Transform, using $\mathcal L\{y'\}=sY-y_0$ and $\mathcal L\{y''\}=s^2Y-sy_0-y_0'$.
2. Isolate $Y$.
3. Use partial fractions, or complete the square $(s+a)^2+b^2$.
4. Invert with the table.

*Example:* $y''+2y'+5y=0$ with $y(0)=1$, $y'(0)=3$. Then $Y=\frac{s+5}{(s+1)^2+4}$, so $y=e^{-t}(\cos2t+2\sin2t)$.

### 5.3 Heaviside: writing, transforming, solving
![[math_heaviside_delta.png]]
- **Writing a piecewise function:** use $\text{piece}\cdot[u_a-u_b]$ for each interval and add them up.
- **Transforming $u_c(t)g(t)$:** rewrite $g$ in powers of $(t-c)$ first, then multiply by $e^{-cs}$.
- **Inverting $e^{-cs}H(s)$:** invert $H$ to get $h$, then the answer is $u_c(t)h(t-c)$.
- *Example:* $y''+4y=8u_2$ with zero initial conditions gives $y=u_2(t)[2-2\cos2(t-2)]$.
- **"Tank Interrupted":** the forcing is $3[1-u_5(t)]$.

### 5.4 Dirac delta (sudden kick, sudden dump)
- $\mathcal L\{\delta(t-c)\}=e^{-cs}$.
- It makes $y'$ jump. In a first-order model it makes $Q$ jump, e.g. "7 kg dumped at $t=6$" gives $+7\delta(t-6)$.
- *Example:* $P'=0.1P+50\delta(t-3)$ gives $P=100e^{0.1t}+50u_3e^{0.1(t-3)}$.

### 5.5 Convolution
- $\mathcal L^{-1}\{FG\}=\int_0^tf(\tau)g(t-\tau)d\tau$.
- With zero initial conditions, $y=h*g$, where $h=\mathcal L^{-1}\{1/p(s)\}$ is the impulse response.
- *Example:* $1*\sin t=1-\cos t$.

---
## 6. Modeling (the "don't solve" questions)
| Story phrase | Term in the equation |
|---|---|
| "grows by r% per year" | $+0.01r\,P$ |
| "rate drops linearly with P" | $(a-bP)P$ (logistic) |
| "N removed per year starting at year c" | $-N\,u_c(t)$ |
| "suddenly X added/removed at t=c" | $\pm X\,\delta(t-c)$ |
| "sharp kick of magnitude I" | $+I\,\delta(t-c)$ on the right of $my''+\dots$ |
| "force f(t) applied from a to b" | $f(t)[u_a-u_b]$ |
| "concentration changes at t=c" | $c_1r + (c_2-c_1)r\,u_c(t)$ in the inflow |

Always write the **initial values** as well.
