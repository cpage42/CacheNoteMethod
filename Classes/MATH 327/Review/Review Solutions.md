---
class: "[[MATH 327]]"
tags: [math327, exam, review, solutions]
---
Class: [[MATH 327]] · Problems: [[Exam 1 Review]] · [[Exam 2 Review]] · [[Final Review]]

# Review Solutions

> [!note] How these were checked
> Every closed-form answer was verified with sympy: the ODE, the initial conditions, and the eigen data. The numbers in the word problems were computed, not estimated. Where the Canvas page has a typo, the fix is flagged. Each item shows the key setup step, then the answer. Your written work still needs the full steps.

---

# Exam 1

## 1.1.1
| # | Model |
|---|---|
| 1 | $P' = 0.7P,\ P(0) = 30$ |
| 2 | $P' = 0.7P - 25,\ P(0) = 30$ |
| 3 | $P' = (0.4 - 0.02P)P,\ P(0) = 30$ |
| 4 | $L' = -\dfrac{2}{40}L = -\dfrac{L}{20},\ L(0) = 14$ |
| 5 | $V = 40 - t$, so $L' = -\dfrac{3L}{40 - t},\ L(0) = 14$ |
| 6 | $T' = -0.03T,\ T(0) = 15$ |
| 7 | $T' = (-0.18 + 0.02T)T,\ T(0) = 15$ |
| 8 | $P' = 0.11P - 2,\ P(0) = 25$ |
| 9 | $P' = (0.11 - 0.01P)P,\ P(0) = 5$ |
| 10 | $C' = (2)(400) - \dfrac{400}{10000}C = 800 - \dfrac{C}{25}$ (mg/hr), $C(0) = 0$ |
| 11 | $V = 10000 + 100t$, so $C' = 800 - \dfrac{300C}{10000 + 100t},\ C(0) = 0$ |
| 12 | $V = 10000 - 100t$, so $C' = 800 - \dfrac{500C}{10000 - 100t},\ C(0) = 0$ |
| 13 | $P' = 2\sin\!\left(\dfrac{\pi t}{6}\right)P,\ P(6) = 500$ (period 12 means $\omega = 2\pi/12$; $\cos$ is also acceptable) |

## 1.1.2 – 1.1.5 (match the slope field)
- **1.1.2: option 1, $y' = -\tfrac{1}{2}y$.** The rows are identical left to right (autonomous), arrows point toward $y = 0$ from both sides, and the slopes are gentle.
- **1.1.3: option 3, $y' = 2y(1 - y/8)$.** Flat rows at $y = 0$ and $y = 8$; arrows rise between them and fall above $8$.
- **1.1.4: option 2, $y' = \tfrac{1}{2}y - \sin t$.** On $y = 0$ the slope is $-\sin t$: flat at $t = 0$, up for $t < 0$, down for $t > 0$. (Option 4 would give slope $+1$ at the origin.)
- **1.1.5: option 4, $y' = -yt^2$.** Flat along $t = 0$ and $y = 0$; above the axis arrows point down on *both* sides of $t = 0$ (with $yt^3$ they would flip sign across $t = 0$).

## 1.1.6
Autonomous: **(a) and (d)**. Their rows don't change left to right. (b) and (c) change with $t$.

## 1.1.7
Equilibria at $y = 2,\ 0,\ -2$:
- $y = 2$ **unstable**: up above it, down below it
- $y = 0$ **semistable**: down on both sides, so it attracts from above and repels below
- $y = -2$ **stable**: down above it, up below it

## 1.1.8
Sketch only: follow the arrows through the marked point, matching the local slope and never crossing an equilibrium line. Check in a slope-field plotter.

## 1.1.9
| | separable | autonomous | linear | homogeneous |
|---|:-:|:-:|:-:|:-:|
| 1. $y' = e^{y^2}\sin t$ | ✓ | | | |
| 2. $y' = 6\ln(t)\,y$ | ✓ | | ✓ | ✓ |
| 3. $y' = y^3 - \cos(y+3)$ | ✓ | ✓ | | |
| 4. $t^2y' = 5ty + \frac{t^9}{t^3+5}$ | | | ✓ | |
| 5. $y' = te^{t-y} = te^t\cdot e^{-y}$ | ✓ | | | |

"Homogeneous" only applies to linear equations. Every autonomous equation is separable.

## 1.1.10
Method key: **S** = separable · **IF** = integrating factor $\mu = e^{-\int p\,dt}$ for $y' = p(t)y + g(t)$ · **UC** = homogeneous plus a guessed particular solution.

| # | Method | Solution |
|---|---|---|
| 1 | UC: $y_p = -\frac43 t + \frac{11}{9}$ | $y = -\dfrac{10}{9}e^{3t} - \dfrac{4}{3}t + \dfrac{11}{9}$ |
| 2 | S, partial fractions $\frac{1}{y(y-3)}$ | $y = \dfrac{6}{2 - e^{3t}}$ (blows up at $t = \frac{\ln 2}{3}$) |
| 3 | IF: $\mu = e^{-\cos t}$, $(ye^{-\cos t})' = 1$ | $y = \left(t + \dfrac{3}{e}\right)e^{\cos t}$ |
| 4 | S: $\int\frac{dy}{y} = \int\frac{x\,dx}{\sqrt{x^2-1}}$ | $y = 2e^{\sqrt{x^2-1}}$ |
| 5 | S: $y' = (y+1)\tan t$ | $y = -1 - \sec t$ |
| 6 | UC: $y_p = \frac15 e^{4t}$ | $y = \dfrac{1}{5}e^{4t} + \dfrac{4}{5}e^{-t}$ |
| 7 | IF: $\mu = t + 10$, $((t+10)y)' = 5t(t+10)$ | $y = \dfrac{5(t^3 + 15t^2 - 16)}{3(t+10)}$ |
| 8 | UC / S, equilibrium $\frac23$ | $y = \dfrac{2}{3} + \dfrac{4}{3}e^{6t}$ |
| 9 | UC: $y_p = \frac15\cos 2t + \frac1{10}\sin 2t$ | $y = \dfrac{1}{5}\cos 2t + \dfrac{1}{10}\sin 2t + \dfrac{4}{5}e^{-4t}$ |
| 10 | IF: $\mu = t^{-6}$, $(t^{-6}y)' = \sin t$ | $y = t^6\left(\dfrac{1}{\pi^6} - 1 - \cos t\right)$ |
| 11 | IF: $\mu = t^2$, $(t^2y)' = t^4$ | $y = \dfrac{t^3}{5} + \dfrac{4}{5t^2}$ |
| 12 | S: $\ln y = \frac13\ln(3t+1) + C$ | $y = 2(3t+1)^{1/3}$ |
| 13 | UC: $y_p = \frac13 e^{3t}$ | $y = \dfrac{5}{3}e^{6t} + \dfrac{1}{3}e^{3t}$ |
| 14 | S: $\frac{y^3}{3} = -\cos t + C$ | $y = (11 - 3\cos t)^{1/3}$ |
| 15 | S, partial fractions $\frac{1}{3y(y+4)}$ | $y = \dfrac{4e^{12t}}{3 - e^{12t}}$ (blows up at $t = \frac{\ln 3}{12}$) |
| 16 | IF: $\mu = (t+3)^5$, $((t+3)^5y)' = (t+3)^{10}$ | $y = \dfrac{(t+3)^6}{11} + \dfrac{10}{11(t+3)^5}$ |
| 17 | IF: $\mu = t^4$, $(t^4y)' = \cos 2t$ | $y = \dfrac{\pi^4 + \frac{1}{2}\sin 2t}{t^4}$ |
| 18 | UC: $y_p = 2t + 1$ | $y = 3e^{2t} + 2t + 1$ |

## 1.1.11
$y' = y(y-4)^2$. Equilibria: $y = 0$ and $y = 4$.

Sign of $f$: negative for $y < 0$, positive on $(0, 4)$, positive for $y > 4$.
- $y = 0$: **unstable** (source)
- $y = 4$: **semistable** (arrows go up on both sides)

## 1.1.12
![[sol-1.1.12.png]]

1. **$y' = ay^2 - 8y - 2$.** Bifurcations at $a = -8$ (discriminant $64 + 8a = 0$) and $a = 0$ (the equation drops a degree).
   - $a \le 0$: $y' < 0$ for every $y \ge 0$, so the **pikas die out**.
   - $a > 0$: there is a positive **unstable** threshold $y^* = \dfrac{8 + \sqrt{64+8a}}{2a}$. Above it the population explodes; below it the pikas die out. Larger $a$ lowers the threshold.
2. **$y' = y(y^2 - 4y + a)$.** Equilibria at $0$ and $2 \pm \sqrt{4-a}$. Bifurcations at $a = 0$ and $a = 4$.
   - $a > 4$: only $y = 0$, which is unstable, so any population grows without bound.
   - $0 < a < 4$: $0$ is unstable, $2 - \sqrt{4-a}$ is **stable**, and $2 + \sqrt{4-a}$ is unstable. Small populations settle at the lower level; above the upper level the population explodes.
   - $a < 0$: $0$ is **stable**, and $2 + \sqrt{4-a}$ is an unstable threshold. Below it the pikas die out; above it the population explodes.
3. **$y' = -ay^2 + 3y + 1$.** Bifurcations at $a = -\tfrac94$ (discriminant $9 + 4a = 0$) and $a = 0$.
   - $a > 0$: there is a positive **stable** equilibrium $\dfrac{3 + \sqrt{9+4a}}{2a}$. The pikas settle there, like a carrying capacity; it shrinks as $a$ grows.
   - $a \le 0$: no positive equilibrium, and $y' > 0$ for $y \ge 0$, so the population grows without bound.

## 1.1.13
1. $S' = (3)(4) - \dfrac{4}{40}S = 12 - \dfrac{S}{10}$, $S(0) = 0$. So $S = 120(1 - e^{-t/10})$ and $S(20) = 120(1 - e^{-2}) \approx$ **103.8 g**.
2. $V = 40 - t$, so $S' = 12 - \dfrac{5S}{40 - t}$. The integrating factor is $(40-t)^{-5}$, giving $S = 3(40 - t) - \dfrac{120}{40^5}(40-t)^5$. Then $S(20) = 60 - \dfrac{120}{32} =$ **56.25 g**.

## 1.1.14
Euler update: $y_{n+1} = y_n + h(2t_n - y_n)$.

1. $h = 1$: $3 \to 0 \to 2$, so $y(2) \approx$ **2**.
2. $h = \tfrac12$: $3 \to 1.5 \to 1.25 \to 1.625 \to 2.3125$, so $y(2) \approx$ **2.3125**.

Exact: $y = 2t - 2 + 5e^{-t}$, so $y(2) = 2 + 5e^{-2} \approx 2.677$. The smaller step is closer.

---

# Exam 2

## 1.3.1
Read the off-diagonal entries: the $y$ coefficient in $x'$ is the effect of $y$ on $x$, and the $x$ coefficient in $y'$ is the effect of $x$ on $y$.

| # | $y \to x$ | $x \to y$ | Label |
|---|---|---|---|
| 1 | $+3$ | $+4$ | **I** (help each other) |
| 2 | $-3$ | $+4$ | **III** (restaurant helps bar, bar hurts restaurant) |
| 3 | $+1$ | $+2$ | **I** |
| 4 | $+3$ | $-1$ | **IV** (bar helps restaurant, restaurant hurts bar) |
| 5 | $-2$ | $-1$ | **II** (compete) |

## 1.3.2
Signs $(-,+)$ or $(+,-)$ mean predator–prey; $(+,+)$ means cooperating; $(-,-)$ means competing.

1. **I** (y is the predator)
2. **I** (y is the predator)
3. **III**
4. **I** (x is the predator)
5. **II**

## 1.3.3
- **Math majors on their own** decline ($-0.1m$). More physics majors **increase** math majors ($+0.3p$), maybe through double majors and shared classes.
- **Math majors reduce physics majors** ($-0.1m$), maybe by pulling students away. Physics majors **grow on their own** ($+0.05p$).
- Physics helps math, math hurts physics: predator–prey shaped, with math as the predator.

## 1.3.4
- **Bikers grow on their own** ($+0.2b$) and are **reduced by horse riders** ($-0.2h$).
- **Horse riders grow on their own** ($+0.2h$) and are **reduced by bikers** ($-0.4b$), more strongly.
- So they **compete** for trails.

## 1.3.5
| # | Type | General solution | IVP $(x_0, y_0) = (-1, 3)$ | Long term from $(1, 0)$ |
|---|---|---|---|---|
| 1 | **sink** (node) | $c_1e^{-3t}\begin{bmatrix}1\\-1\end{bmatrix} + c_2e^{-4t}\begin{bmatrix}2\\-1\end{bmatrix}$ | $c_1 = -5,\ c_2 = 2$: $x = -5e^{-3t} + 4e^{-4t},\ y = 5e^{-3t} - 2e^{-4t}$ | goes to $(0,0)$, coming in along the slow direction $\begin{bmatrix}1\\-1\end{bmatrix}$ |
| 2 | **spiral source**, clockwise | $e^t\left(c_1\begin{bmatrix}5\cos t\\ -3\cos t - \sin t\end{bmatrix} + c_2\begin{bmatrix}5\sin t\\ \cos t - 3\sin t\end{bmatrix}\right)$ | $c_1 = -\frac15,\ c_2 = \frac{12}{5}$: $x = e^t(12\sin t - \cos t),\ y = e^t(3\cos t - 7\sin t)$ | spirals out to $\infty$ |
| 3 | **saddle** | $c_1e^{-7t}\begin{bmatrix}1\\-1\end{bmatrix} + c_2e^{t}\begin{bmatrix}2\\-1\end{bmatrix}$ | $c_1 = -5,\ c_2 = 2$: $x = -5e^{-7t} + 4e^t,\ y = 5e^{-7t} - 2e^t$ | $c_2 = 1 > 0$: goes out along $+\begin{bmatrix}2\\-1\end{bmatrix}$ |
| 4 | **center**, counterclockwise | $c_1\begin{bmatrix}2\cos 4t\\ -3\cos 4t + \sin 4t\end{bmatrix} + c_2\begin{bmatrix}2\sin 4t\\ -3\sin 4t - \cos 4t\end{bmatrix}$ | $c_1 = -\frac12,\ c_2 = -\frac32$: $x = -\cos 4t - 3\sin 4t,\ y = 3\cos 4t + 4\sin 4t$ | closed ellipse, period $\frac{\pi}{2}$ |
| 5 | **degenerate source** (repeated $\lambda$) | $c_1e^{6t}\begin{bmatrix}1\\-1\end{bmatrix} + c_2e^{6t}\left(t\begin{bmatrix}1\\-1\end{bmatrix} + \begin{bmatrix}1\\0\end{bmatrix}\right)$, with $\mathbf{w} = \begin{bmatrix}1\\0\end{bmatrix}$ from $(A - 6I)\mathbf{w} = \mathbf{v}$ | $c_1 = -3,\ c_2 = 2$: $x = (2t - 1)e^{6t},\ y = (3 - 2t)e^{6t}$ | goes out to $\infty$, eventually parallel to $\begin{bmatrix}1\\-1\end{bmatrix}$ |
| 6 | **saddle** | $c_1e^{-4t}\begin{bmatrix}1\\1\end{bmatrix} + c_2e^{2t}\begin{bmatrix}1\\2\end{bmatrix}$ | $c_1 = -5,\ c_2 = 4$: $x = -5e^{-4t} + 4e^{2t},\ y = -5e^{-4t} + 8e^{2t}$ | $c_2 = -1$: goes out along $-\begin{bmatrix}1\\2\end{bmatrix}$ |
| 7 | **source** (node) | $c_1e^{7t}\begin{bmatrix}1\\0\end{bmatrix} + c_2e^{9t}\begin{bmatrix}4\\1\end{bmatrix}$ | $c_1 = -13,\ c_2 = 3$: $x = -13e^{7t} + 12e^{9t},\ y = 3e^{9t}$ | starts on an eigenvector: straight out along the $x$-axis, $x = e^{7t}$ |

## 1.3.6
Homogeneous part for both: $c_1e^{4t}\begin{bmatrix}2\\3\end{bmatrix} + c_2e^{-t}\begin{bmatrix}1\\-1\end{bmatrix}$.

1. Guess $\begin{bmatrix}a_1t + b_1\\ a_2t + b_2\end{bmatrix}$, giving $\mathbf{x}_p = \begin{bmatrix}3t - \frac{11}{4}\\ -\frac52 t + \frac{23}{8}\end{bmatrix}$.
2. Guess $e^{3t}\begin{bmatrix}a\\b\end{bmatrix}$: $3a = a + 2b + 1$ and $3b = 3a + 2b - 2$, giving $\mathbf{x}_p = e^{3t}\begin{bmatrix}\frac34\\ \frac14\end{bmatrix}$.

## 1.3.7
From $e^{(4+7i)t}\begin{bmatrix}7\\-i\end{bmatrix}$, the homogeneous part is
$$e^{4t}\left(c_1\begin{bmatrix}7\cos 7t\\ \sin 7t\end{bmatrix} + c_2\begin{bmatrix}7\sin 7t\\ -\cos 7t\end{bmatrix}\right)$$

1. Constant guess: $\mathbf{x}_p = \begin{bmatrix}-\frac{61}{65}\\ -\frac{1}{65}\end{bmatrix}$.
2. Guess $e^{2t}\begin{bmatrix}a\\b\end{bmatrix}$: $a = -2b$ and $53b = 1$, giving $\mathbf{x}_p = e^{2t}\begin{bmatrix}-\frac{2}{53}\\ \frac{1}{53}\end{bmatrix}$.

## 1.3.8 – 1.3.14
| # | Characteristic roots | $y_p$ | Solution |
|---|---|---|---|
| 1.3.8 | $1,\ -5$ | $\frac37 e^{2t}$ | $y = c_1e^{t} + c_2e^{-5t} + \frac37 e^{2t}$ |
| 1.3.9 | $3 \pm 4i$ | $\frac{t}{5} + \frac{16}{125}$ | $y = e^{3t}(c_1\cos 4t + c_2\sin 4t) + \frac{t}{5} + \frac{16}{125}$ |
| 1.3.10 | $2,\ -6$ (resonant) | $\frac38 te^{2t}$ | $y = c_1e^{2t} + c_2e^{-6t} + \frac38 te^{2t}$ |
| 1.3.11 | $-3 \pm \sqrt{15}\,i$ | $\frac{15\sin 2t - 9\cos 2t}{136}$ | $y = e^{-3t}(c_1\cos\sqrt{15}t + c_2\sin\sqrt{15}t) + \frac{15\sin 2t - 9\cos 2t}{136}$ |
| 1.3.12 | $\frac12$ (repeated) | $\frac43 e^{2t}$ | $y = (c_1 + c_2t)e^{t/2} + \frac43 e^{2t}$ |
| 1.3.13 | $3 \pm 2i$ | $\frac15 e^{2t}$ | $y = e^{3t}\left(-\frac65\cos 2t + \frac85\sin 2t\right) + \frac15 e^{2t}$ |
| 1.3.14 | $2,\ -1$ (resonant) | $\frac13 te^{2t}$ | $y = \frac59 e^{2t} + \frac49 e^{-t} + \frac13 te^{2t}$ |

## 1.3.15
Flows from the diagram:
- into Tank 1: $1.5$ L/min at $1$ g/L
- into Tank 2: $1$ L/min at $3$ g/L
- Tank 1 → Tank 2: $3$ L/min
- Tank 2 → Tank 1: $1.5$ L/min
- drain: $2.5$ L/min

The volumes stay constant at 30 L and 20 L.
$$\begin{aligned} x_1' &= 1.5 - \tfrac{3}{30}x_1 + \tfrac{1.5}{20}x_2 = 1.5 - \tfrac{1}{10}x_1 + \tfrac{3}{40}x_2 \\ x_2' &= 3 + \tfrac{3}{30}x_1 - \tfrac{4}{20}x_2 = 3 + \tfrac{1}{10}x_1 - \tfrac{1}{5}x_2 \end{aligned}$$

> [!warning] Typo
> $A = \begin{bmatrix}-\frac{1}{10} & \frac{3}{40}\\ \frac{1}{10} & -\frac15\end{bmatrix}$ has $\operatorname{tr} = -0.3$ and $\det = 0.0125$, so $\lambda = -\frac{1}{20}$ and $-\frac14$. The Canvas page says $-\frac{1}{200}$, but the eigenvectors $\begin{bmatrix}3\\2\end{bmatrix}$ and $\begin{bmatrix}-1\\2\end{bmatrix}$ are correct.

Equilibrium (set both derivatives to 0): $x_1 = 42,\ x_2 = 36$.
$$\mathbf{x} = c_1e^{-t/20}\begin{bmatrix}3\\2\end{bmatrix} + c_2e^{-t/4}\begin{bmatrix}-1\\2\end{bmatrix} + \begin{bmatrix}42\\36\end{bmatrix}$$
As $t \to \infty$: **42 g in Tank 1** (1.4 g/L) and **36 g in Tank 2** (1.8 g/L).

## 1.3.16
$y'' + 3y' + \alpha y = 0$. Critical damping when $c^2 = 4mk$: $9 = 4\alpha$, so $\alpha = \frac94$.
- $\alpha = \frac94$: returns to rest as fast as possible without oscillating.
- $\alpha < \frac94$: **overdamped**, slow return with no oscillation.
- $\alpha > \frac94$: **underdamped**, decaying oscillations.

## 1.3.17
1. $25 = 4\cdot\frac12\cdot\alpha$, so $\alpha = 12.5$. Overdamped for $\alpha < 12.5$, underdamped for $\alpha > 12.5$.
2. $\alpha^2 = 4\cdot\frac12\cdot 3 = 6$, so $\alpha = \sqrt6$. Underdamped for $\alpha < \sqrt6$ (it oscillates), overdamped for $\alpha > \sqrt6$.

## 1.3.18
From the diagram:
$$\begin{aligned} x_1'' &= -3x_1 + x_2 \\ 2x_2'' &= x_1 - 3x_2 \end{aligned}$$
Normal-mode frequencies: $\omega^2$ solves $\mu^2 + 4.5\mu + 4 = 0$, so $\omega \approx 1.10$ and $1.81$. That matches the given $\pm1.1i$ and $\pm1.8i$. The Canvas page lists $-1.8i$ twice; it should be $\pm1.8i$.

The mode shapes come from the $x_1$ and $x_2$ entries of the eigenvectors:
$$\begin{aligned} x_1 &= a_1\cos 1.1t + b_1\sin 1.1t + a_2\cos 1.8t + b_2\sin 1.8t \\ x_2 &= 1.78\,(a_1\cos 1.1t + b_1\sin 1.1t) - 0.28\,(a_2\cos 1.8t + b_2\sin 1.8t) \end{aligned}$$
- **Slow mode** ($\omega = 1.1$): the masses move **in phase**.
- **Fast mode** ($\omega = 1.8$): they move **opposite** each other.

---

# Final

## 2.1.1
1. $\displaystyle \int_0^\infty 7e^{-st}\,dt = \left[-\frac{7}{s}e^{-st}\right]_0^\infty = \frac{7}{s} \quad (s > 0)$
2. $\displaystyle \int_0^\infty (t+2)e^{-st}\,dt$. By parts with $u = t+2,\ dv = e^{-st}dt$: $\displaystyle \left[-\frac{t+2}{s}e^{-st}\right]_0^\infty + \frac1s\int_0^\infty e^{-st}\,dt = \frac{2}{s} + \frac{1}{s^2}$
3. $\displaystyle \int_0^\infty e^{-6t}e^{-st}\,dt = \int_0^\infty e^{-(s+6)t}\,dt = \frac{1}{s+6} \quad (s > -6)$

## 2.1.2
![[sol-2.1.2.png]]

1. $e^t$ switched on only for $1 \le t < 2$: it jumps up to $e$, curves up to $e^2 \approx 7.4$, then drops back to 0.
2. A parabola $t^2$ from 0 to 4 on $[0, 2)$, a jump down to 2, a line falling to 0 at $t = 4$, then 0.
3. A staircase: 0, then $3$ from $t = -2$, then $5$ from $t = 1$, then $8$ from $t = 3$.

## 2.1.3
1. $f = 3[u(t) - u(t-1)] + t^2[u(t-1) - u(t-10)] + 7e^t\,u(t-10)$
2. Three ramps of slope $\frac52$ (rising from 0 to 5) on $[0,2)$, $[4,6)$, $[8,10)$, with zero in between:
   $$f = \tfrac52 t\,[u(t) - u(t-2)] + \tfrac52(t-4)[u(t-4) - u(t-6)] + \tfrac52(t-8)[u(t-8) - u(t-10)]$$
3. Zero until $\pi$, then $2 - \cos t$ (it passes through $(\pi, 3)$, dips to 1 at $2\pi$ and $4\pi$, and returns to $(5\pi, 3)$), then constant 3:
   $$f = (2 - \cos t)[u(t-\pi) - u(t-5\pi)] + 3u(t-5\pi)$$

## 2.1.4
| # | Model |
|---|---|
| 1 | $P' = 0.1P - 100\,\delta(t-10),\ P(0) = 1000$ |
| 2 | $P' = 0.1P - 50\,u(t-10),\ P(0) = 1000$ |
| 3 | $P' = (0.05 - 0.0002P)P + 400\,\delta(t-5),\ P(0) = 5000$ |
| 4 | $P' = (0.05 - 0.0002P)P + 100[u(t-5) - u(t-10)],\ P(0) = 5000$ |
| 5 | $S' = -\frac{2}{50}S + 7\,\delta(t-6),\ S(0) = 5$ |
| 6 | $V = 50 + 0.5t$, so $S' = 0.6[1 - u(t-10)] - \dfrac{1.5S}{50 + 0.5t},\ S(0) = 5$ |
| 7, 8 | $3x'' + 2x' + 7x = 21\,\delta(t-3),\ x(0) = 5,\ x'(0) = 0$ |
| 9 | $3x'' + 2x' + 7x = (\cos 3t + t)[u(t-2) - u(t-5)],\ x(0) = 5,\ x'(0) = 0$ |

**10.** Flows from the diagram:
- in: 6 gal/min into $T_1$
- $T_1 \to T_2$: 8 gal/min
- $T_2 \to T_1$: 2 gal/min
- out: 6 gal/min from $T_2$

The volumes stay at 30 gal and 20 gal.
$$\begin{aligned} x_1' &= 6\left(\tfrac14 + \tfrac14 u(t-5)\right) + \tfrac{2}{20}x_2 - \tfrac{8}{30}x_1, & x_1(0) &= 1 \\ x_2' &= \tfrac{8}{30}x_1 - \tfrac{8}{20}x_2 + 6\,\delta(t-7), & x_2(0) &= 4 \end{aligned}$$

**11.** As drawn:
- in: 10 L/h into $T_1$
- $T_2 \to T_1$: 10 L/h
- $T_1 \to T_2$: 15 L/h
- out: 10 L/h from $T_2$

So $V_1 = 200 + 5t$ and $V_2 = 75 - 5t$. The volumes change; double-check the arrows on the real diagram.
$$\begin{aligned} x_1' &= 3\,u(t-8) + \frac{10x_2}{75 - 5t} - \frac{15x_1}{200 + 5t}, & x_1(0) &= 3 \\ x_2' &= \frac{15x_1}{200 + 5t} - \frac{20x_2}{75 - 5t}, & x_2(0) &= 5 \end{aligned}$$

**12.** Forces: $5x_1'' = -3x_1 + 2(x_2 - x_1)$ and $7x_2'' = -2(x_2 - x_1) + 13\,\delta(t-5)$. With $\mathbf{X} = (x_1, x_1', x_2, x_2')$:
$$\mathbf{X}' = \begin{bmatrix} 0 & 1 & 0 & 0 \\ -1 & 0 & \frac25 & 0 \\ 0 & 0 & 0 & 1 \\ \frac27 & 0 & -\frac27 & 0 \end{bmatrix}\mathbf{X} + \begin{bmatrix} 0 \\ 0 \\ 0 \\ \frac{13}{7}\delta(t-5) \end{bmatrix}, \qquad \mathbf{X}(0) = \begin{bmatrix} 3 \\ 0 \\ 0 \\ 0 \end{bmatrix}$$

## 2.1.5
| # | $Y(s)$ | $y(t)$ |
|---|---|---|
| 1 | $\dfrac{-1 + \frac{2}{s^2} + \frac{3}{s}}{s - 3}$ | $\frac29 e^{3t} - \frac23 t - \frac{11}{9}$ |
| 2 | $\dfrac{5 + \frac{1}{s-7}}{s+2}$ | $\frac19 e^{7t} + \frac{44}{9}e^{-2t}$ |
| 3 | $\dfrac{2 + \frac{1}{s^2+1} + e^{-4s}}{s-1}$ | $\frac52 e^t - \frac12(\sin t + \cos t) + e^{t-4}u(t-4)$ |
| 4 | $\dfrac{4}{s} + \dfrac{\mathcal{L}\{t[u(t-3) - u(t-5)]\}}{s}$ | $\begin{cases} 4 & t < 3 \\ \frac{t^2 - 1}{2} & 3 \le t < 5 \\ 12 & t \ge 5 \end{cases}$ |
| 5 | $\dfrac{3s + 6 + \frac{9}{s^2}}{s^2 - 1}$ | $9e^t - 6e^{-t} - 9t$ |
| 6 | $\dfrac{s + \frac{2s}{s^2+1}}{s^2+4}$ | $\frac23\cos t + \frac13\cos 2t$ |
| 7 | $\dfrac{s + 1 + 2e^{-3s}}{s^2+1}$ | $\cos t + \sin t + 2\sin(t-3)\,u(t-3)$ |

## 2.1.6
$3y'' + 9y' + 6y = F(t)$, so the transfer function is $\dfrac{1}{3(s+1)(s+2)}$.

The free response from $y(0) = 2,\ y'(0) = 0$ is $y_h = 4e^{-t} - 2e^{-2t}$. The unit-step response for a step of height 7 is
$$g(\tau) = \tfrac76\left(1 - 2e^{-\tau} + e^{-2\tau}\right)$$

1. $x = 4e^{-t} - 2e^{-2t} + g(t-10)\,u(t-10)$
2. $x = 4e^{-t} - 2e^{-2t} + g(t-5)\,u(t-5) - g(t-10)\,u(t-10)$
3. $x = 4e^{-t} - 2e^{-2t} + \left[\tfrac32(t-7) + \tfrac{33}{4} - 18e^{-(t-7)} + \tfrac{39}{4}e^{-2(t-7)}\right]u(t-7)$

   Write $9t = 9(t-7) + 63$ before shifting.

## 2.1.7
1. $G = 5e^{-0.03t}$
2. $G = \begin{cases} 5e^{-0.03t} & 0 \le t < 5 \\ 5e^{-0.03t} + 2e^{-0.03(t-5)} & t \ge 5 \end{cases}$
3. $G = \begin{cases} 5e^{-0.03t} & 0 \le t < 5 \\ 5e^{-0.03t} + \frac{50}{3}\left(1 - e^{-0.03(t-5)}\right) & 5 \le t < 10 \\ 5e^{-0.03t} + \frac{50}{3}\left(e^{-0.03(t-10)} - e^{-0.03(t-5)}\right) & t \ge 10 \end{cases}$

## 2.1.8
Model: $P' = 0.02P$, $P(0) = 3000$, target $P(12) = 2000$.

1. $P' = 0.02P - \alpha[\delta(t) + \delta(t-6)]$. Then
   $$P(12) = (3000 - \alpha)e^{0.24} - \alpha e^{0.12} = 2000 \;\Rightarrow\; \alpha = \frac{3000e^{0.24} - 2000}{e^{0.24} + e^{0.12}} \approx 756.1$$
   Total distributed: $2\alpha \approx$ **1512 fish**.
2. $P' = 0.02P - \beta[u(t) - u(t-3) + u(t-6) - u(t-9)]$. Then
   $$P(12) = 3000e^{0.24} - 50\beta\left[(e^{0.24} - e^{0.18}) + (e^{0.12} - e^{0.06})\right] = 2000 \;\Rightarrow\; \beta \approx 259.7 \text{ fish/month}$$
   Total distributed: $6\beta \approx$ **1558 fish**.

Spreading the removal out costs about 46 more fish, because fish removed later had a chance to grow first.

## 2.1.9
Time $t$ is in hours after 9 am; the lifts close at $t = 7$. With no snow added, $50e^{-0.7} \approx 24.8$ cm would be left.

1. $S' = -0.1S + 5\delta(t-1) + 5\delta(t-3)$, $S(0) = 50$:
   $$S = 50e^{-0.1t} + 5e^{-0.1(t-1)}u(t-1) + 5e^{-0.1(t-3)}u(t-3)$$
   $S(7) \approx$ **30.9 cm**.
2. Need $50e^{-0.7} + A(e^{-0.6} + e^{-0.4}) = 40$, so $A \approx$ **12.4 cm per dump**.
3. $S' = -0.1S + 10[u(t-1) - u(t-1.5) + u(t-3) - u(t-3.5)]$. Each half-hour run adds $100(1 - e^{-0.05})$ at its end, then decays. $S(7) \approx$ **31.1 cm**.
4. Same setup with rate $R$: $R \approx$ **24.3 cm/hr**.
