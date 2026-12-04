---
class: "[[MATH 327]]"
tags: [math327, exam, review, laplace]
exam: 2026-12-07
---
Class: [[MATH 327]] · Earlier reviews: [[Exam 1 Review]] · [[Exam 2 Review]] · Answers: [[Review Solutions#Final]]

# 2.1 Final Review

Final exam: **Monday, December 7, 12:00–2:00 PM, Jones 140**. Covers the whole course:
- setting up models
- interpreting differential equations
- graphical analysis (phase lines and phase planes)
- solving DEs with the appropriate technique
- applications

> [!info] Allowed
> - one standard (8.5″ × 11″) page of notes, one side
> - our Laplace transform table (copies provided)
>
> Nothing else.

Look again at the review problems from [[Exam 1 Review|Exam 1]] and [[Exam 2 Review|Exam 2]]. The problems below cover the material since then.

---

## Example 2.1.1 — Laplace from the definition
Use the definition of the Laplace transform (the one with the integral) to calculate each transform. You can check your answer against the table, but show every step.
$$\mathcal{L}\{f(t)\} = \int_0^\infty e^{-st} f(t)\, dt$$

1. $f(t) = 7$
2. $g(t) = t + 2$
3. $h(t) = e^{-6t}$

## Example 2.1.2 — Sketch
Sketch the graph of each function.

1. $f(t) = e^{t}\,[u(t-1) - u(t-2)]$
2. $f(t) = t^2\,[u(t) - u(t-2)] + (-t+4)\,[u(t-2) - u(t-4)]$
3. $f(t) = 3u(t+2) + 2u(t-1) + 3u(t-3)$

## Example 2.1.3 — Write with Heaviside functions
1. $f(t) = \begin{cases} 3 & t < 1 \\ t^2 & 1 \le t < 10 \\ 7e^{t} & t \ge 10 \end{cases}$
2. ![[fin-2.1.3b.png|380]]
3. ![[fin-2.1.3c.png|380]]

---

## Example 2.1.4 — Modeling (do not solve)
For each scenario, write a differential equation and initial value. **Do not solve.**

1. A population of deer starts at $1000$ and grows by $10\%$ per year. Suddenly, in year $10$, $100$ deer are culled by hunters.
2. A population starts at $1000$ and grows by $10\%$ per year. In year $10$, a new hunting program begins that allows $50$ deer per year to be hunted.
3. A town of $5000$ grows at a rate that changes linearly with the population: it starts at $5\%$ per year, and the rate drops by $0.02\%$ for each additional person. In year $5$, a new immigration policy brings $400$ new people to town all at once.
4. A town of $5000$ grows at a rate that changes linearly with the population: it starts at $5\%$ per year, and the rate drops by $0.02\%$ for each additional person. In year $5$, a new immigration policy allows an additional $100$ people to immigrate each year. The policy lasts $5$ years and then ends.
5. A $50\text{ L}$ tank of water begins with $5\text{ kg}$ of salt. Pure water enters at $2\text{ L/hr}$, and water drains at the same rate. At $t = 6$, $7\text{ kg}$ of salt is dumped into the tank.
6. A $50\text{ L}$ tank of water begins with $5\text{ kg}$ of salt. Water enters at $2\text{ L/hr}$ and drains at $1.5\text{ L/hr}$. The incoming water has a salt concentration of $0.3\text{ kg/L}$ until $t = 10$, when it switches to pure water.
7. A spring has mass $m = 3\text{ kg}$, spring constant $k = 7$, and damping coefficient $c = 2$. It starts stretched to a displacement of $5\text{ m}$ and is released. At $t = 3$ it gets a sharp kick of magnitude $21\text{ N·s}$.
8. A spring has mass $m = 3\text{ kg}$, spring constant $k = 7$, and damping coefficient $c = 2$. It starts stretched to a displacement of $5\text{ m}$ and is released. At $t = 3$ it gets a sharp kick of magnitude $21\text{ N·s}$. *(As written on Canvas, this is identical to #7.)*
9. A spring has mass $m = 3\text{ kg}$, spring constant $k = 7$, and damping coefficient $c = 2$. It starts stretched to a displacement of $5\text{ m}$ and is released. At $t = 2$ the spring is subjected to the force $f(t) = \cos(3t) + t$. The force is turned off at $t = 5$.
10. Two tanks are connected as shown.
    ![[fin-2.1.4-10.png|420]]
    Tank 1 starts with $30$ gallons of water and $1$ lb of dye. Tank 2 starts with $20$ gallons of water and $4$ lb of dye. The water entering Tank 1 from outside starts at $\tfrac{1}{4}$ lb/gal of dye and switches to $\tfrac{1}{2}$ lb/gal at $t = 5$. At $t = 7$, $6$ lb of dye is added to Tank 2 all at once.
11. Two tanks are connected as shown.
    ![[fin-2.1.4-11.png|420]]
    Tank 1 starts with $200\text{ L}$ of water and $3\text{ kg}$ of salt. Tank 2 starts with $75\text{ L}$ of water and $5\text{ kg}$ of salt. The water entering Tank 1 from outside starts as pure water and switches to $0.3\text{ kg/L}$ of salt at $t = 8$.
12. Two masses are connected by springs as shown.
    ![[fin-2.1.4-12.png|420]]
    Suppose $m_1 = 5,\ m_2 = 7,\ k_1 = 3,\ k_2 = 2$. The system starts with the first mass displaced to $3\text{ m}$ and released. At $t = 5$, the right mass $m_2$ is struck with a force of $13\text{ N}$. Write the problem in matrix form (it will have a $4 \times 4$ matrix).

---

## Example 2.1.5 — Solve with Laplace transforms
Solve each initial value problem with a Laplace transform. Show all steps. You may use a table for transforms and inverse transforms.

1. $y' = 3y + 2t + 3, \quad y(0) = -1$
2. $y' = -2y + e^{7t}, \quad y(0) = 5$
3. $y' = y + \sin(t) + \delta(t-4), \quad y(0) = 2$
4. $y' = t\,[u(t-3) - u(t-5)], \quad y(0) = 4$
5. $y'' - y = 9t, \quad y(0) = 3,\ y'(0) = 6$
6. $y'' = 2\cos t - 4y, \quad y(0) = 1,\ y'(0) = 0$
7. $y'' + y = 2\delta(t-3), \quad y(0) = 1,\ y'(0) = 1$

## Example 2.1.6 — Forced spring–mass system
A spring–mass system has $m = 3$, $c = 9$, and $k = 6$. At $t = 0$, $y(0) = 2$ and $y'(0) = 0$. For each forcing function, solve the IVP for the position function $x(t)$.

1. $F(t) = \begin{cases} 0 & t < 10 \\ 7 & t \ge 10 \end{cases}$
2. $F(t) = \begin{cases} 0 & t < 5 \\ 7 & 5 \le t < 10 \\ 0 & t \ge 10 \end{cases}$
3. $F(t) = \begin{cases} 0 & t < 7 \\ 9t & t \ge 7 \end{cases}$

## Example 2.1.7 — GDP
An economic model predicts the GDP of a small country from $t = 0$ in 2020. The GDP at $t = 0$ is \$5 billion. Find a formula for the GDP. Write it as a function or piecewise function (no Heaviside or Dirac functions).

1. The GDP shrinks by $3\%$ per year.
2. The GDP shrinks by $3\%$ per year, but at the start of 2025 a \$2 billion stimulus package is injected into the economy.
3. The GDP shrinks by $3\%$ per year, but at the start of 2025 a new program begins that puts in \$$\tfrac{1}{2}$ billion per year. It lasts five years and ends in 2030.

## Example 2.1.8 — Fish hatchery
A fish hatchery starts the year with $3000$ fish, and the population grows by $2\%$ each month. We want the population reduced to $2000$ at the end of the year (12 months later). We choose one of these management strategies:

1. At $t = 0$ and $t = 6$ (the beginning of January and July), we remove $\alpha$ fish from the hatchery and distribute them to local lakes.
2. At $t = 0$ and $t = 6$, we begin removing fish at a constant rate of $\beta$ per month. Each removal lasts three months and then ends.

Calculate the values of $\alpha$ and $\beta$ required. Use them to calculate the total number of fish distributed under each strategy.

## Example 2.1.9 — Snow at Purgatory
The lifts at Purgatory open at 9 am ($t = 0$) and close at 4 pm. A certain run starts with $50\text{ cm}$ of snow. During the day, skiers compact the snow, so the snow depth decreases by $10\%$ each hour.

1. Purgatory has a snow-maker that can instantly dump $5\text{ cm}$ of snow on the run. They run it at 10 am and again at 12 pm. Write a differential equation that models this. Solve it and find how much snow is left when the lifts close.
2. That isn't enough for safe skiing: the run needs at least $40\text{ cm}$ of snow to cover all the rocks. How much snow does the machine need to produce to keep conditions safe at the end of the day?
3. A snow-maker can make snow quickly, but not instantly. More realistically, assume it produces snow at $10\text{ cm/hour}$. Purgatory runs it for half an hour starting at 10 am and at 12 pm. Solve the equation and find how much snow is left when the lifts close.
4. What rate would the machine need to keep conditions safe at 4 pm?
