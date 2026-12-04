---
class: "[[MATH 327]]"
tags: [math327, exam, review]
exam: 2026-09-25
---
Class: [[MATH 327]] · Next: [[Exam 2 Review]] · [[Final Review]] · Answers: [[Review Solutions#Exam 1]]

# 1.1 Midterm 1 Review

Midterm 1: **Friday, September 25**, in class. One page of notes (8.5″ × 11″, one side). No other technology or resources.

> [!info] Covers
> - solving separable DEs and initial value problems
> - direction fields
> - equilibria and phase lines for autonomous DEs
> - bifurcations of autonomous models
> - linear DEs: homogeneous solution + guessed particular solution
> - linear DEs: integrating factor
> - modeling with DEs and initial values:
>   - populations with immigration or harvesting
>   - other exponential models (money, sprinting)
>   - logistic models with a changing growth rate
>   - tank and drug mixing
>
> Show all steps for full credit.

---

## Example 1.1.1 — Modeling
For each scenario, write a differential equation and initial value.

1. A population of mice starts at $30$ (thousands) and grows at $70\%$ per year.
2. A population of mice starts at $30$ (thousands). It grows at $70\%$ per year, but owls eat $25$ thousand mice each year.
3. A population of mice starts at $30$ (thousands). The growth rate changes linearly with the population: when the population is very small it grows by $40\%$ per year, and the rate drops by $2\%$ for each additional thousand mice.
4. A lake with total volume $40$ (thousand liters) is contaminated by a spill and starts with $14\text{ kg}$ of lead. Fresh water enters at $2$ thousand L/min and flows out at the same rate.
5. Same lake: volume $40$ (thousand L), $14\text{ kg}$ of lead. Fresh water enters at $2$ thousand L/min and flows out at $3$ thousand L/min.
6. A population of endangered sea turtles decreases at $3\%$ per year. It starts at $15$.
7. A population of sea turtles changes at a rate that increases linearly with the population: when very small it shrinks by $18\%$, and the rate increases by $2\%$ for each additional turtle. It starts at $15$.
8. A city's population grows at $11\%$ per year, but $2$ thousand people leave for other cities each year. It starts at $25$ thousand.
9. A city's population grows at $11\%$ per year when small, but the rate drops by $1\%$ for each additional thousand people. It starts at $5$ thousand.
10. A pool begins with $10{,}000\text{ L}$ of fresh water. Water with chlorine at $2\text{ mg/L}$ is pumped in at $400\text{ L/hr}$, and water is removed at the same rate.
11. Same pool and inflow ($10{,}000$ L, $2$ mg/L at $400$ L/hr); water is removed at $300\text{ L/hr}$.
12. Same pool and inflow; water is removed at $500\text{ L/hr}$.
13. A shop's change in profits is the product of its profits and a sinusoidal function with amplitude $2$ and period $12$ months. They start in July (month $6$) with profits of \$500.

---

## Example 1.1.2 — Match the slope field
![[e1-1.1.2.png|360]]

1. $\dfrac{dy}{dt} = -\dfrac{1}{2}y$
2. $\dfrac{dy}{dt} = \cos(y)$
3. $\dfrac{dy}{dt} = \dfrac{1}{2}y$
4. $\dfrac{dy}{dt} = e^{-t/2}$

## Example 1.1.3 — Match the slope field
![[e1-1.1.3.png|360]]

1. $\dfrac{dy}{dt} = 2y^2 - y + 2$
2. $\dfrac{dy}{dt} = y(2-y)$
3. $\dfrac{dy}{dt} = 2y\left(1 - \dfrac{y}{8}\right)$
4. $\dfrac{dy}{dt} = 4y - \cos(t)$

## Example 1.1.4 — Match the slope field
![[e1-1.1.4.png|360]]

1. $\dfrac{dy}{dt} = 2y\left(1 - \dfrac{y}{8}\right)$
2. $\dfrac{dy}{dt} = \dfrac{1}{2}y - \sin(t)$
3. $\dfrac{dy}{dt} = -yt$
4. $\dfrac{dy}{dt} = \dfrac{1}{2}y + \cos(t)$

## Example 1.1.5 — Match the slope field
![[e1-1.1.5.png|360]]

1. $\dfrac{dy}{dt} = 4y\left(1 - \dfrac{y}{99}\right)$
2. $\dfrac{dy}{dt} = \dfrac{1}{2}y - e^{t^2}$
3. $\dfrac{dy}{dt} = yt^3$
4. $\dfrac{dy}{dt} = -yt^2$

## Example 1.1.6 — Autonomous?
Which of these slope fields correspond to autonomous differential equations?

| (a) | (b) | (c) | (d) |
|---|---|---|---|
| ![[e1-1.1.6a.png\|200]] | ![[e1-1.1.6b.png\|200]] | ![[e1-1.1.6c.png\|200]] | ![[e1-1.1.6d.png\|200]] |

## Example 1.1.7 — Equilibria from a slope field
Using the slope field, identify the equilibrium solutions and classify each as stable, semistable, or unstable.

![[e1-1.1.7.png|360]]

## Example 1.1.8 — Sketch solutions
For each slope field, draw the solution through the given point.

![[e1-1.1.8a.png|320]] ![[e1-1.1.8b.png|320]]

## Example 1.1.9 — Classify
Circle all that apply: **separable · autonomous · linear · homogeneous**. You do not have to solve.

1. $y' = e^{y^2}\sin(t)$
2. $y' = 6\ln(t)\,y$
3. $y' = y^3 - \cos(y+3)$
4. $t^2 y' = 5ty + \dfrac{t^9}{t^3+5}$
5. $y' = te^{t-y}$

---

## Example 1.1.10 — Solve the IVP
Show all steps.

1. $y' = 3y + 4t - 5, \quad y(0) = \tfrac{1}{9}$
2. $y' = y^2 - 3y, \quad y(0) = 6$
$$
\begin{align}
 & \int\frac{1}{y^{2}-3y}dy=\int dt \\
 & \frac{1}{y(y-3)}=\frac{A}{y}+\frac{B}{y-3} \\
 & 1=A(y-3)+By \\
 & 1=Ay-3A+By \\
 & 1=-3A \\
 & A=-\frac{1}{3} \\
 & 0=A+B \\
 & B=\frac{1}{3} \\
 & \therefore \frac{1}{y(y-3)}=-\frac{1}{3} \times\frac{1}{y}+\frac{1}{3}\times \frac{1}{y-3} \\
 & -\frac{1}{3}\ln(y)+\frac{1}{3}\ln(y-3)=t+C \\
 & \ln\left(\frac{y-3}{y} \right)=3t+C \\
 & 1-\frac{3}{y}=Ce^{3t} \\
 & (1-Ce^{3t})^{-1}=\frac{y}{3} \\
 & y=\frac{3}{1-Ce^{3t}} \\
 & \text{w/ init cond }y_{0}=6\text{:} \\
 & 6=\frac{3}{1-C} \\
 & \frac{1}{6}=\frac{1-C}{3} \\
 & \frac{1}{2}=1-C \\
 & C=\frac{1}{2} \\
 & \therefore y=\frac{3}{1-\frac{1}{2}e^{3t}}
\end{align}
$$
1. $y' = -y\sin(t) + e^{\cos(t)}, \quad y(0) = 3$
2. $y' = \dfrac{xy}{\sqrt{x^2-1}}, \quad y(1) = 2$
3. $y' = y\tan(t) + \tan(t), \quad y(0) = -2$
4. $y' = -y + e^{4t}, \quad y(0) = 1$
5. $y' = 5t - \dfrac{y}{10+t}, \quad y(1) = 0$
6. $y' = 6y - 4, \quad y(0) = 2$
7. $y' = -4y + \cos(2t), \quad y(0) = 1$
8. $y' = \dfrac{6y}{t} + t^6\sin(t), \quad y(\pi) = 1$
9. $y' = -\dfrac{2y}{t} + t^2, \quad y(1) = 1$
10. $y' = \dfrac{y}{3t+1}, \quad y(0) = 2$
11. $y' = 6y - e^{3t}, \quad y(0) = 2$
12. $y' = \dfrac{\sin(t)}{y^2}, \quad y(0) = 2$
13. $y' = 3y^2 + 12y, \quad y(0) = 2$
14. $y' = -\dfrac{5y}{t+3} + (t+3)^5, \quad y(-2) = 1$
15. $y' = -\dfrac{4y}{t} + \dfrac{\cos(2t)}{t^4}, \quad y(\pi) = 1$
16. $y' = 2y - 4t, \quad y(0) = 4$

## Example 1.1.11 — Phase line
Find the equilibrium solutions and draw a phase line for
$$y' = y(y-4)^2.$$

## Example 1.1.12 — Bifurcations (pikas)
A population of pikas (in 1000s) is modeled by a DE with a parameter $a$ that depends on the climate. For each, find the bifurcation values, sketch the bifurcation diagram, and explain what it means for the pikas.

1. $y' = ay^2 - 8y - 2$
2. $y' = y^3 - 4y^2 + ay$
3. $y' = -ay^2 + 3y + 1$

## Example 1.1.13 — Tank
A tank starts with $40\text{ L}$ of pure water.

1. Water with $3\text{ g/L}$ of salt flows in at $4\text{ L/min}$, and water flows out at $4\text{ L/min}$. Find the amount of salt after $20$ minutes.
2. Water with $3\text{ g/L}$ flows in at $4\text{ L/min}$, and water flows out at $5\text{ L/min}$. Find the amount of salt after $20$ minutes.

## Example 1.1.14 — Euler's method
Consider $y' = 2t - y$ with $y(0) = 3$.

1. Use Euler's method with step size $h = 1$ to approximate $y(2)$.
2. Use Euler's method with step size $h = \tfrac{1}{2}$ to approximate $y(2)$.
