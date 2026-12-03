---
class: "[[MATH 327]]"
tags: [math327, exam, review]
exam: 2026-11-06
---
Class: [[MATH 327]] · Previous: [[Exam 1 Review]] · Next: [[Final Review]] · Answers: [[Review Solutions#Exam 2]]

# 1.3 Midterm 2 Review

Midterm 2: **Friday, November 6**, in class. One page of notes (8.5″ × 11″, one side). No other technology or resources.

> [!info] Covers
> - interpreting coefficients in systems:
>   - how quantities affect each other (cooperation, competition, predator–prey)
>   - how quantities affect themselves
> - solving systems with eigenvalues and eigenvectors
> - sketching phase planes and predicting long-term behavior from the eigenvalues
> - non-homogeneous systems: guessing solutions and solving for the parameters
> - second-order DEs, solved by rewriting them as a system
> - non-homogeneous second-order DEs
> - modeling: species interactions, harmonic oscillators, multi-tank mixing, emotional states, and more

---

## Example 1.3.1 — Restaurant and bar
Let $x$ be the profits of a small restaurant and $y$ the profits of a bar across the street. Label each system with the right description:

- **I.** the two businesses help each other, creating a hip new destination
- **II.** the two businesses compete with each other for customers
- **III.** restaurant business is good for the bar, but bar business is bad for the restaurant
- **IV.** bar business is good for the restaurant, but restaurant business is bad for the bar

1. $\begin{aligned} x' &= 2x + 3y \\ y' &= 4x - 2y \end{aligned}$
2. $\begin{aligned} x' &= -2x - 3y \\ y' &= 4x - 5y \end{aligned}$
3. $\begin{aligned} x' &= x + y \\ y' &= 2x + 2y \end{aligned}$
4. $\begin{aligned} x' &= -2x + 3y \\ y' &= -x - 2y \end{aligned}$
5. $\begin{aligned} x' &= 2x - 2y \\ y' &= -x + 5y \end{aligned}$

## Example 1.3.2 — Two species
Each system models two species $x$ and $y$. Label each one:

- **I.** predator–prey
- **II.** species competing for resources
- **III.** species cooperating

1. $\begin{aligned} x' &= 0.2x - 0.3y \\ y' &= 0.4x - 0.2y \end{aligned}$
2. $\begin{aligned} x' &= -0.2x - 0.3y \\ y' &= 0.4x - 0.5y \end{aligned}$
3. $\begin{aligned} x' &= 0.1x + 0.1y \\ y' &= 0.2x + 0.2y \end{aligned}$
4. $\begin{aligned} x' &= -0.2x + 0.3y \\ y' &= -0.1x - 0.2y \end{aligned}$
5. $\begin{aligned} x' &= 0.2x - 0.2y \\ y' &= -0.1x + 0.5y \end{aligned}$

## Example 1.3.3 — Math and physics majors
We model the number of math majors $m$ and physics majors $p$. Explain in words how each affects itself and the other.
$$\begin{aligned} m' &= -0.1m + 0.3p \\ p' &= -0.1m + 0.05p \end{aligned}$$

## Example 1.3.4 — Bikers and horse riders
We model mountain bikers $b$ and horse riders $h$ on a trail system. Explain in words how each affects itself and the other.
$$\begin{aligned} b' &= 0.2b - 0.2h \\ h' &= -0.4b + 0.2h \end{aligned}$$

---

## Example 1.3.5 — Phase planes
For each system:
- Use the given eigenvalues and eigenvectors to sketch the phase plane. Include the eigenvector lines, directions, etc. You can check with technology, but you should be able to sketch it quickly and accurately by hand.
- Use your sketch to predict the long-term behavior of the IVP with $x(0)=1,\ y(0)=0$.
- Write down the general solution.
- Solve the IVP with $x(0) = -1,\ y(0) = 3$.

1. $\begin{aligned} x' &= -5x - 2y \\ y' &= x - 2y \end{aligned}$ $\qquad \lambda = -3,\ \mathbf{v} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}; \quad \lambda = -4,\ \mathbf{v} = \begin{bmatrix} 2 \\ -1 \end{bmatrix}$
2. $\begin{aligned} x' &= 4x + 5y \\ y' &= -2x - 2y \end{aligned}$ $\qquad \lambda = 1+i,\ \mathbf{v} = \begin{bmatrix} 5 \\ -3+i \end{bmatrix}; \quad \lambda = 1-i,\ \mathbf{v} = \begin{bmatrix} 5 \\ -3-i \end{bmatrix}$
3. $\begin{aligned} x' &= 9x + 16y \\ y' &= -8x - 15y \end{aligned}$ $\qquad \lambda = -7,\ \mathbf{v} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}; \quad \lambda = 1,\ \mathbf{v} = \begin{bmatrix} 2 \\ -1 \end{bmatrix}$
4. $\begin{aligned} x' &= -12x - 8y \\ y' &= 20x + 12y \end{aligned}$ $\qquad \lambda = 4i,\ \mathbf{v} = \begin{bmatrix} 2 \\ -3-i \end{bmatrix}; \quad \lambda = -4i,\ \mathbf{v} = \begin{bmatrix} 2 \\ -3+i \end{bmatrix}$
5. $\begin{aligned} x' &= 7x + y \\ y' &= -x + 5y \end{aligned}$ $\qquad \lambda = 6,\ \mathbf{v} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$ (repeated)
6. $\begin{aligned} x' &= -10x + 6y \\ y' &= -12x + 8y \end{aligned}$ $\qquad \lambda = -4,\ \mathbf{v} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}; \quad \lambda = 2,\ \mathbf{v} = \begin{bmatrix} 1 \\ 2 \end{bmatrix}$
7. $\begin{aligned} x' &= 7x + 8y \\ y' &= 9y \end{aligned}$ $\qquad \lambda = 9,\ \mathbf{v} = \begin{bmatrix} 4 \\ 1 \end{bmatrix}; \quad \lambda = 7,\ \mathbf{v} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$

---

## Example 1.3.6 — Non-homogeneous systems
The matrix $\begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix}$ has $\lambda = 4,\ \mathbf{v} = \begin{bmatrix} 2 \\ 3 \end{bmatrix}$ and $\lambda = -1,\ \mathbf{v} = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$. Find the general solution to each:

1. $\begin{aligned} x' &= x + 2y + 2t \\ y' &= 3x + 2y - 4t \end{aligned}$
2. $\begin{aligned} x' &= x + 2y + e^{3t} \\ y' &= 3x + 2y - 2e^{3t} \end{aligned}$

## Example 1.3.7 — Non-homogeneous systems (complex)
The matrix $\begin{bmatrix} 4 & -49 \\ 1 & 4 \end{bmatrix}$ has $\lambda = 4-7i,\ \mathbf{v} = \begin{bmatrix} 7 \\ i \end{bmatrix}$ and $\lambda = 4+7i,\ \mathbf{v} = \begin{bmatrix} 7 \\ -i \end{bmatrix}$. Find the general solution to each:

1. $\begin{aligned} x' &= 4x - 49y + 3 \\ y' &= x + 4y + 1 \end{aligned}$
2. $\begin{aligned} x' &= 4x - 49y + e^{2t} \\ y' &= x + 4y \end{aligned}$

## Example 1.3.8
Find the general solution to $y'' + 4y' - 5y = 3e^{2t}$.

## Example 1.3.9
Find the general solution to $y'' - 6y' + 25y = 5t + 2$.

## Example 1.3.10
Find the general solution to $y'' + 4y' - 12y = 3e^{2t}$.

## Example 1.3.11
Find the general solution to $y'' + 6y' + 24y = 3\sin(2t)$.

## Example 1.3.12
Find the general solution to $y'' - y' + \tfrac{1}{4}y = 3e^{2t}$.

## Example 1.3.13
Find the solution of $y'' - 6y' + 13y = e^{2t}$ with $y(0) = -1,\ y'(0) = 0$.

## Example 1.3.14
Find the solution of $y'' - y' - 2y = e^{2t}$ with $y(0) = 1,\ y'(0) = 1$.

---

## Example 1.3.15 — Two tanks
Two tanks are connected as shown.

![[e2-1.3.15.png|480]]

The water coming into Tank 1 contains $1\text{ g/L}$ of dye, and the water coming into Tank 2 contains $3\text{ g/L}$.

1. Write down a system of differential equations for the amount of dye in each tank.
2. Your matrix should have $\lambda = -\tfrac{1}{200},\ \mathbf{v} = \begin{bmatrix} 3 \\ 2 \end{bmatrix}$ and $\lambda = -\tfrac{1}{4},\ \mathbf{v} = \begin{bmatrix} -1 \\ 2 \end{bmatrix}$. Find the general solution.
3. How much dye do you expect in each tank as $t \to \infty$?

> [!warning] Typo on Canvas
> The first eigenvalue is actually $\lambda = -\tfrac{1}{20}$. See [[Review Solutions#1.3.15]].

## Example 1.3.16 — Critical damping
An unforced oscillating spring has mass $m = 1$ and damping $c = 3$. The spring constant varies: $k = \alpha$ for an unknown parameter $\alpha$. Find the value of $\alpha$ that gives a critically damped system. Explain the oscillator's behavior at this value, and for $\alpha$ above and below it.

## Example 1.3.17 — Critical damping, two ways
An unforced spring has mass $m = \tfrac{1}{2}$.

1. Set the damping to $b = 5$ and vary the spring constant, $k = \alpha$. Find the $\alpha$ that gives critical damping, and explain the behavior at, above, and below this value.
2. Now set the spring constant to $k = 3$ and vary the damping, $b = \alpha$. Find the $\alpha$ that gives critical damping, and explain the behavior at, above, and below this value.

## Example 1.3.18 — Coupled oscillators
Find the general solution to the coupled oscillator problem below.

![[e2-1.3.18.png|480]]

Your matrix should have:
$$\lambda = -1.8i,\ \mathbf{v} = \begin{bmatrix} -i \\ -1.8 \\ 0.28i \\ 0.504 \end{bmatrix} \qquad \lambda = -1.8i,\ \mathbf{v} = \begin{bmatrix} -i \\ -1.8 \\ 0.28i \\ 0.504 \end{bmatrix}$$
$$\lambda = -1.1i,\ \mathbf{v} = \begin{bmatrix} 1 \\ -1.1i \\ 1.78 \\ -1.959i \end{bmatrix} \qquad \lambda = 1.1i,\ \mathbf{v} = \begin{bmatrix} 1 \\ 1.1i \\ 1.78 \\ 1.959i \end{bmatrix}$$

> [!warning] As written on Canvas
> The $1.8i$ pair is listed twice as $-1.8i$. It should be $\pm 1.8i$, with conjugate eigenvectors.
