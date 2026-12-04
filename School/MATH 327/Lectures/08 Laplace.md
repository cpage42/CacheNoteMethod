---
class: "[[MATH 327]]"
week: 12-14
tags: [ laplace, heaviside, dirac, convolution, final-review]
---
# W12–14: Laplace Transforms
Class: [[MATH 327]] · Previous: [[07 Second Order|Second Order]] · Table: the Laplace Transform Reference PDF (Documents\Library\Reference). On the exam you are given the table.

> [!abstract] Big picture
> $\mathcal L$ turns derivatives into multiplication by $s$, so an IVP becomes algebra. Solve for $Y$, break it into table entries with partial fractions or by completing the square, then invert. Steps $u_c$ handle switched forcing, $\delta$ handles impulses, and convolution handles a general forcing $g$.

## Definition
$$\mathcal L\{f\} = F(s) = \int_0^\infty e^{-st}f(t)\,dt$$
- *From the definition:* $\mathcal L\{e^{at}\} = \dfrac{1}{s-a}$ for $s>a$. If the function is piecewise, split the integral at the break points.

## Rules
- **Derivatives:**
  - $\mathcal L\{y'\} = sY - y(0)$
  - $\mathcal L\{y''\} = s^2Y - sy(0) - y'(0)$
- **First shift:** $\mathcal L\{e^{at}f\} = F(s-a)$
- **Second shift:** $\mathcal L\{u_c(t)f(t-c)\} = e^{-cs}F(s)$
- **Multiplying by $t$:** $\mathcal L\{tf\} = -F'(s)$

## Solving an IVP (the standard steps)
1. Transform both sides and substitute the initial conditions.
2. Collect terms: $Y(s)\,(\text{char. poly}) = (\text{IC terms}) + G(s)$.
3. Solve for $Y$ and split it with partial fractions.
   - Distinct linear factors: use cover-up.
   - Irreducible quadratic: complete the square, $(s+a)^2+b^2$, and use $\dfrac{s+a}{(s+a)^2+b^2}\to e^{-at}\cos bt$ and $\dfrac{b}{(s+a)^2+b^2}\to e^{-at}\sin bt$.
4. Invert term by term.

## Heaviside (step) functions
- $u_c(t) = 0$ for $t<c$ and $1$ for $t\ge c$, with $\mathcal L\{u_c\} = e^{-cs}/s$.
- **Writing a piecewise function:** "turn on" a piece at $a$ and "turn it off" at $b$ with $f(t)\,[u_a(t)-u_b(t)]$.
- **Transforming $u_c(t)g(t)$:** rewrite $g(t)$ as a function of $(t-c)$ first. Then $\mathcal L = e^{-cs}\mathcal L\{g(t+c)\}$.
- **Inverting $e^{-cs}H(s)$:** find $h=\mathcal L^{-1}H$ first, then the answer is $u_c(t)\,h(t-c)$.

## Dirac delta (impulse)
- $\int \delta(t-c)f(t)\,dt = f(c)$ and $\mathcal L\{\delta(t-c)\} = e^{-cs}$.
- An impulse of size $I$ at $t=c$ is the term $I\delta(t-c)$. It causes a jump of $I/m$ in velocity and no jump in position.
- *Example:* $y''+y = \delta(t-\pi)$, $y(0)=y'(0)=0$. Then $Y = \dfrac{e^{-\pi s}}{s^2+1}$, so $y = u_\pi(t)\sin(t-\pi) = -u_\pi(t)\sin t$.

## Convolution
$$(f*g)(t) = \int_0^t f(\tau)g(t-\tau)\,d\tau, \qquad \mathcal L\{f*g\} = F(s)G(s)$$
- The order doesn't matter: $f*g = g*f$.
- **Use 1:** invert a product $F(s)G(s)$ without partial fractions.
- **Use 2:** for a general forcing in $ay''+by'+cy=g(t)$ with zero initial conditions, the solution is $y = h*g$, where $h = \mathcal L^{-1}\{1/(as^2+bs+c)\}$ is the **impulse response**.
- *Example:* $\mathcal L^{-1}\Big\{\dfrac{1}{s^2(s^2+1)}\Big\} = t*\sin t = \int_0^t \tau\sin(t-\tau)\,d\tau = t-\sin t$.

> [!tip] Exam checklist
> - Substitute the initial conditions immediately.
> - Shift the function before you transform it.
> - Invert $H$ before you apply the shift $e^{-cs}$.
> - Check that $y(0)$ matches.
