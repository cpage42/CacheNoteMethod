---
class: "[[MATH 327]]"
week: 2-4
tags: [ first-order, final-review]
---
# W2–4: First-Order DEs
Class: [[MATH 327]] · Next: [[07 Second Order|Second Order]]

> [!abstract] Big picture
> A first-order DE $y' = f(t,y)$ gives the slope at every point. Two exact methods (**separable** and **integrating factor**), one picture (**direction fields and equilibria**), one numeric method (**Euler**), and one modeling template (**tank mixing**).

## Classification
- **Order** is the highest derivative. **Linear** means $y$ and its derivatives appear only to the first power, multiplied by functions of $t$: $y' + p(t)y = g(t)$.
- **Autonomous** means $y' = f(y)$, with no $t$ on the right-hand side.

## Separable equations
1. Write $\dfrac{dy}{h(y)} = g(t)\,dt$.
2. Integrate both sides and add **one** constant $C$.
3. Solve for $y$ if you can, then use the initial condition to find $C$.
4. **Do not lose equilibria:** if $h(y_0)=0$, then $y\equiv y_0$ is a solution that dividing by $h$ throws away.

*Example:* $y' = ty^2$, $y(0)=1$. Then $-1/y = t^2/2 + C$, and $C = -1$, so $y = \dfrac{2}{2-t^2}$.

## Integrating factor
For $y' + p(t)y = g(t)$:
$$\mu(t) = e^{\int p\,dt}, \qquad (\mu y)' = \mu g, \qquad y = \frac{1}{\mu}\Big(\int \mu g\,dt + C\Big)$$
- Put the equation in standard form first, so the coefficient of $y'$ is 1.
- *Example:* $y' + 2y = e^{t}$. Then $\mu = e^{2t}$, $(e^{2t}y)' = e^{3t}$, so $y = \tfrac13 e^{t} + Ce^{-2t}$.

## Direction fields and stability
- **Equilibria** are the solutions of $f(y)=0$.
- **Phase line:** mark where $f>0$ (arrows up) and $f<0$ (arrows down).
  - **Stable (sink):** arrows point toward the equilibrium.
  - **Unstable (source):** arrows point away.
  - **Semi-stable (node):** arrows point toward it on one side and away on the other.
- **Derivative test:** $f'(y^*)<0$ means stable and $f'(y^*)>0$ means unstable. If $f'(y^*)=0$, use the phase line.
- In a direction field, solution curves follow the slope marks and never cross. Equilibria are horizontal lines.

## Logistic model
- $P' = rP\left(1-\frac{P}{K}\right)$: $P=0$ is unstable and $P=K$ (the carrying capacity) is stable.
- Solution: $P = \dfrac{K}{1+Ae^{-rt}}$ with $A=\dfrac{K-P_0}{P_0}$. It is S-shaped, and growth is fastest at $P=K/2$.
- *Example:* $P'=0.4P(1-P/500)$, $P(0)=50$ gives $P=\dfrac{500}{1+9e^{-0.4t}}$, which reaches 250 at $t=\frac{\ln 9}{0.4}\approx5.5$.

## Bifurcations
- A **bifurcation value** $a^*$ is where the number or type of equilibria changes.
- Find it by solving $f = 0$ and $\partial f/\partial y = 0$ together.
- *Example:* $y' = y^2 + a$ has
  - no equilibria for $a>0$,
  - one (semi-stable) at $a=0$,
  - two for $a<0$: $y=-\sqrt{-a}$ is stable and $y=+\sqrt{-a}$ is unstable.
- **Bifurcation diagram:** plot the equilibria against $a$, solid for stable and dashed for unstable.

## Tank mixing
$$\frac{dQ}{dt} = (\text{rate in}) - (\text{rate out}) = c_{in}r_{in} - \frac{Q}{V(t)}\,r_{out}$$
- $Q$ is the amount of salt, $c$ is a concentration and $r$ is a flow rate. The volume is $V(t) = V_0 + (r_{in}-r_{out})t$.
- When the flows are equal, $V$ is constant and the equation is linear with constant coefficients, so use the integrating factor. The long-run amount is $Q\to c_{in}V$.
- Check units, e.g. (g/L)(L/min) = g/min.

## Euler's method
$$y_{n+1} = y_n + h\,f(t_n, y_n), \qquad t_{n+1} = t_n + h$$
- Make a table with columns $n$, $t_n$, $y_n$, $f(t_n,y_n)$ and $y_{n+1}$.
- The error is roughly proportional to $h$, so halving $h$ roughly halves the error.
- On a concave-up solution, Euler underestimates.

> [!tip] Exam checklist
> - Choose the method: separable or linear (or both).
> - Remember lost equilibria.
> - For mixing, put $V(t)$ in the outflow term.
> - Show the Euler table.
