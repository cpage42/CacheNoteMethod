---
class: "[[MATH 327]]"
tags: [final, practice]
---
# MATH 327 Final Cram Problems
Class: [[MATH 327]] · Style matches [[Final Review]] · Notes: [[01 First Order|First Order]], [[07 Second Order|Second Order]], [[08 Laplace|Laplace]]
*Problems follow the order the course covered them. Every method from Weeks 1–14 appears at least once. No calculator. Use only the Laplace table and your one-page note sheet. Answers are in the collapsed boxes.*

## Part 1: First-order equations (Weeks 1–4)
**1.** (Weeks 1–3, logistic) $P' = 0.4P\big(1-\frac{P}{500}\big)$ with $P(0)=50$.
(a) Find and classify the equilibria.
(b) Solve.
(c) When does $P$ reach 250?
> [!success]- Answer
> (a) $P=0$ is unstable and $P=500$ is stable.
> (b) $P = \dfrac{500}{1+9e^{-0.4t}}$.
> (c) $9e^{-0.4t}=1$, so $t = \dfrac{\ln 9}{0.4}\approx 5.5$.

**2.** (Week 2, direction fields) Sketch the direction field of $y' = y - t$. Find the straight-line solution, and describe what happens to solutions above and below it.
> [!success]- Answer
> The slope is zero along $y=t$. Trying $y=t+b$ gives $1 = b$, so the straight-line solution is $y=t+1$. Solutions above it curve up to $+\infty$ and solutions below curve down to $-\infty$, so the line is an unstable "separatrix".

**3.** Solve $y' = 2t(1+y^2)$ with $y(0)=0$.
> [!success]- Answer
> Separate: $\arctan y = t^2 + C$. Then $C=0$, so $y = \tan(t^2)$.

**4.** For $y' = y(4-y) - h$: find the equilibria, classify them, and find the bifurcation value of $h$.
> [!success]- Answer
> The equilibria are $y = 2\pm\sqrt{4-h}$. The upper one is stable and the lower one is unstable. There is a bifurcation at $h=4$, where they merge into one semi-stable equilibrium. For $h>4$ there are none, and the population crashes.

**5.** Solve $ty' + 2y = t^2$ with $y(1)=1$.
> [!success]- Answer
> In standard form $y' + \frac2t y = t$, so $\mu = t^2$ and $(t^2y)' = t^3$. Then $t^2y = \frac{t^4}{4}+C$, and $C=\frac34$, so $y = \dfrac{t^2}{4}+\dfrac{3}{4t^2}$.

**6.** (Week 3, tank mixing) A 100 L tank holds 20 kg of salt. Brine with 0.5 kg/L flows in at 2 L/min, and the mixture drains at 2 L/min. Find $Q(t)$ and the long-run amount of salt.
> [!success]- Answer
> $Q' = 1 - \frac{Q}{50}$ with $Q(0)=20$. This is linear, so use the integrating factor $e^{t/50}$:
> $Q = 50-30e^{-t/50}$, which tends to **50 kg** ($= 0.5\text{ kg/L}\times100\text{ L}$).

**7.** Use Euler's method with $h=0.5$ on $y'=y+t$, $y(0)=1$, to estimate $y(1)$.
> [!success]- Answer
> $y_1 = 1+0.5(1+0)=1.5$ and $y_2 = 1.5+0.5(1.5+0.5)=2.5$, so $y(1)\approx2.5$.

**8.** Use an integrating factor:
- (a) $y'-3y=6$, $y(0)=0$
- (b) $y'+\frac{y}{t} = 3t$, $y(1)=2$
- (c) $y'+2ty = 4t$, $y(0)=0$
> [!success]- Answer
> (a) $\mu=e^{-3t}$, so $y = 2e^{3t}-2$.
> (b) $\mu=t$ and $(ty)'=3t^2$, so $y = t^2+\frac1t$.
> (c) $\mu=e^{t^2}$ and $(e^{t^2}y)'=4te^{t^2}$, so $y = 2-2e^{-t^2}$.


## Part 2: Systems (Weeks 5–8)
**9.** (Week 9, 2-tank) Tanks A and B each hold 100 L. Pure water enters A at 5 L/min, A drains into B at 5 L/min, and B drains at 5 L/min. A starts with 10 kg of salt and B with none.
(a) Write the system.
(b) Solve it.
> [!success]- Answer
> (a) $x' = -\frac{x}{20}$ and $y' = \frac{x}{20}-\frac{y}{20}$.
> (b) $x = 10e^{-t/20}$ and $y = \frac{t}{2}e^{-t/20}$. This is a repeated eigenvalue, $-\tfrac1{20}$.

**10.** $\mathbf x' = \begin{pmatrix}1&2\\3&2\end{pmatrix}\mathbf x$ with $\mathbf x(0)=(3,2)$. Solve it and classify the origin.
> [!success]- Answer
> $\lambda=4$ with $v=(2,3)$, and $\lambda=-1$ with $v=(1,-1)$. Then $\mathbf x = e^{4t}(2,3)+e^{-t}(1,-1)$. The origin is a **saddle** (unstable).

**11.** Find the real general solution of $\mathbf x' = \begin{pmatrix}1&-4\\1&1\end{pmatrix}\mathbf x$ and classify the origin.
> [!success]- Answer
> $\lambda = 1\pm2i$, and for $1+2i$, $v=(2i,1)$. So
> $\mathbf x = c_1e^t(-2\sin2t,\ \cos2t) + c_2e^t(2\cos2t,\ \sin2t)$.
> The origin is a **spiral source** (unstable).

**12.** (Week 7, Romeo & Juliet) $R' = J$, $J' = -R$, with $R(0)=1$ and $J(0)=0$. Solve, classify the origin, and interpret.
> [!success]- Answer
> The eigenvalues are $\pm i$, so the origin is a **center**. The solution is $R=\cos t$, $J = -\sin t$: an endless cycle of love and hate that never settles.

**13.** Find the general solution of $\mathbf x' = \begin{pmatrix}3&1\\-1&1\end{pmatrix}\mathbf x$.
> [!success]- Answer
> $\lambda=2$ is repeated, with $v=(1,-1)$. Solve $(A-2I)w=v$ to get $w=(1,0)$. Then
> $\mathbf x = c_1e^{2t}(1,-1) + c_2e^{2t}\big[t(1,-1)+(1,0)\big]$. The origin is an improper node source.

**14.** (Week 8, nonhomogeneous system) $\mathbf x' = \begin{pmatrix}-1&0\\0&-2\end{pmatrix}\mathbf x + \begin{pmatrix}1\\2\end{pmatrix}$. Find the general solution and the long-term behavior.
> [!success]- Answer
> Solving $A\mathbf x_p = -\mathbf b$ gives the constant $\mathbf x_p = (1,1)$. Then $\mathbf x = c_1e^{-t}(1,0) + c_2e^{-2t}(0,1) + (1,1)$, and every solution tends to $(1,1)$.


## Part 3: Second-order equations and oscillators (Weeks 9–10)
**15.** (Weeks 9–10, second order) (a) Solve $y''+6y'+9y=0$ with $y(0)=2$ and $y'(0)=-1$, and name the damping. (b) For $x''+2x'+10x=0$, give the damping type and the quasi-frequency. (c) Write $y''+3y'+2y=0$ as a first-order system.
> [!success]- Answer
> (a) $r=-3$ is repeated, so $y = (2+5t)e^{-3t}$. This is **critically damped**.
> (b) $r = -1\pm3i$, so it is **underdamped** with quasi-frequency 3 rad/s.
> (c) With $x_1=y$ and $x_2=y'$: $\mathbf x' = \begin{pmatrix}0&1\\-2&-3\end{pmatrix}\mathbf x$.

**16.** (a) Find the form of $y_p$ for $y''-y'-2y = 4e^{2t}$, then find it. (b) What is $x_p$ for $x''+9x = 4\cos3t$?
> [!success]- Answer
> (a) $r=2$ is a root of the characteristic equation, so try $y_p = Ate^{2t}$. Then $A=\frac43$ and $y_p = \frac43te^{2t}$.
> (b) This is resonance: $x_p = \dfrac{4}{2\cdot3}\,t\sin3t = \dfrac23t\sin3t$.

**17.** Find $y_p$ by undetermined coefficients (guess and check):
- (a) $y''+y'-6y=12$
- (b) $y''+4y=8t^2$
- (c) $y''-3y'+2y=6e^{3t}$
- (d) $y''+y=2\sin t$
- (e) $y''+2y'+y=e^{-t}$
> [!success]- Answer
> (a) Guess a constant: $y_p=-2$.
> (b) Guess $At^2+Bt+C$: $y_p = 2t^2-1$.
> (c) Guess $Ae^{3t}$: $2A=6$, so $y_p=3e^{3t}$.
> (d) $\sin t$ already solves the homogeneous equation, so multiply by $t$: $y_p=-t\cos t$.
> (e) $r=-1$ is a double root, so multiply by $t^2$: $y_p=\frac12t^2e^{-t}$.

**18.** (Week 10, coupled oscillators) Two 1 kg masses are joined wall–spring–mass–spring–mass–spring–wall, and every spring has $k=1$. Write the system and find the normal-mode frequencies and their shapes.
> [!success]- Answer
> $x_1'' = -2x_1 + x_2$ and $x_2'' = x_1 - 2x_2$. The matrix $\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$ has eigenvalues $1$ and $3$, so:
> - $\omega=1$ is the in-phase mode, $(1,1)$
> - $\omega=\sqrt3$ is the out-of-phase mode, $(1,-1)$


## Part 4: Laplace transforms (Weeks 12–14)
**19.** Use the **definition** to find $\mathcal L\{f\}$ for (a) $f(t)=3e^{-2t}$ and (b) $f(t)=2$ for $0\le t<3$, $0$ for $t\ge3$.
> [!success]- Answer
> (a) $\dfrac{3}{s+2}$ for $s>-2$. (b) $\displaystyle\int_0^3 2e^{-st}dt = \frac{2}{s}\big(1-e^{-3s}\big)$.

**20.** Write $f(t)=\begin{cases}t & 0\le t<2\\ 4 & 2\le t<5\\ 0 & t\ge5\end{cases}$ with Heaviside functions, then find $\mathcal L\{f\}$.
> [!success]- Answer
> $f = t + (4-t)u_2(t) - 4u_5(t)$. Since $4-t = 2-(t-2)$:
> $F(s) = \dfrac1{s^2} + e^{-2s}\Big(\dfrac2s-\dfrac1{s^2}\Big) - \dfrac{4e^{-5s}}{s}$.

**21.** Sketch $f(t) = e^{t}[u(t-1)-u(t-3)] + 2u(t-4)$.
> [!success]- Answer
> The function is $0$ until $t=1$. From $t=1$ to $3$ it follows $e^t$, rising from $e$ to $e^3$. It drops to $0$ at $t=3$ and jumps to $2$ at $t=4$ and stays there.

**22.** $y''+2y'+5y=0$, with $y(0)=1$ and $y'(0)=3$. (Complete the square.)
> [!success]- Answer
> $Y = \dfrac{s+5}{(s+1)^2+4} = \dfrac{s+1}{(s+1)^2+4} + 2\cdot\dfrac{2}{(s+1)^2+4}$, so
> $y = e^{-t}(\cos2t + 2\sin2t)$.

**23.** $y''+4y = 8u_2(t)$, with $y(0)=y'(0)=0$.
> [!success]- Answer
> $Y = \dfrac{8e^{-2s}}{s(s^2+4)}$. Partial fractions give $\dfrac{8}{s(s^2+4)} = \dfrac2s - \dfrac{2s}{s^2+4}$, so
> $y = u_2(t)\big[2-2\cos(2(t-2))\big]$.

**24.** (Week 13, "Tank Interrupted") Salt enters at 3 kg/min until $t=5$, then stops. The outflow gives $-Q/10$, so $Q' = -\frac{Q}{10} + 3[1-u_5(t)]$ with $Q(0)=0$. Solve with Laplace transforms.
> [!success]- Answer
> $Q(s) = \dfrac{3(1-e^{-5s})}{s(s+0.1)}$, and $\dfrac{3}{s(s+0.1)} = \dfrac{30}{s}-\dfrac{30}{s+0.1}$. So
> $Q = 30(1-e^{-t/10}) - u_5(t)\,30\big(1-e^{-(t-5)/10}\big)$.

**25.** $y''+3y'+2y = \delta(t-1)$, with $y(0)=y'(0)=0$.
> [!success]- Answer
> $Y = e^{-s}\Big(\dfrac1{s+1}-\dfrac1{s+2}\Big)$, so $y = u_1(t)\big[e^{-(t-1)} - e^{-2(t-1)}\big]$.

**26.** (Week 14, "Sudden Change") A population grows as $P'=0.1P$ with $P(0)=100$, and at $t=3$, 50 individuals suddenly arrive. Model and solve it.
> [!success]- Answer
> $P' = 0.1P + 50\,\delta(t-3)$, so $P = 100e^{0.1t} + 50\,u_3(t)\,e^{0.1(t-3)}$.

**27.** Use convolution to find $\mathcal L^{-1}\Big\{\dfrac{1}{s(s^2+1)}\Big\}$.
> [!success]- Answer
> $1 * \sin t = \displaystyle\int_0^t \sin\tau\,d\tau = 1-\cos t$.


## Part 5: Modeling, set up only (Final Review style)
**28.** A 100 L tank starts with 10 kg of salt. Brine at 0.2 kg/L flows in at 4 L/min and the well-mixed solution drains at 4 L/min. At $t=15$ min, 5 kg of salt is dumped in all at once.
> [!success]- Answer
> $Q' = 0.8 - \dfrac{4}{100}Q + 5\,\delta(t-15)$ with $Q(0)=10$.

**29.** A mass of 2 kg on a spring with $k=10$ and damping $c=4$ starts 1 m from equilibrium at rest. A constant 6 N force switches on at $t=4$ s and stays on.
> [!success]- Answer
> $2x''+4x'+10x = 6u_4(t)$ with $x(0)=1$ and $x'(0)=0$.

**30.** A population of 2000 grows 8% per year. Starting in year 5, 100 per year are removed continuously.
> [!success]- Answer
> $P' = 0.08P - 100\,u_5(t)$ with $P(0)=2000$.

