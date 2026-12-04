---
class: "[[MATH 327]]"
week: 8
tags: [systems, eigenvalues, repeated]
---
# W8 Wednesday: Repeated Eigenvalues
Class: [[MATH 327]] · Previous: [[04 Complex Eigenvalues|Complex Eigenvalues]] · Next: [[06 Nonhomogeneous Systems|Nonhomogeneous Systems]] · Tool: [[Eigen Calculator]]

> [!abstract] Big picture
> When $\lambda$ is a double root with only **one** eigenvector $\mathbf v$, you need a second solution. It is $e^{\lambda t}(t\mathbf v+\mathbf w)$, where the **generalized eigenvector** $\mathbf w$ solves $(A-\lambda I)\mathbf w=\mathbf v$.

## The method
1. Solve $\det(A-\lambda I)=0$ and get a repeated $\lambda$.
2. Find one eigenvector $\mathbf v$ from $(A-\lambda I)\mathbf v=0$.
3. Solve $(A-\lambda I)\mathbf w=\mathbf v$. Any solution works.
4. $\mathbf x = c_1e^{\lambda t}\mathbf v + c_2e^{\lambda t}(t\mathbf v+\mathbf w)$.

## Example 1
$A=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$: the trace is 4 and the determinant is 4, so $(\lambda-2)^2=0$.
- $\mathbf v=(1,-1)$.
- $(A-2I)\mathbf w=\mathbf v$ gives $w_1+w_2=1$, so take $\mathbf w=(1,0)$.
- $\mathbf x = c_1e^{2t}(1,-1)+c_2e^{2t}\big[t(1,-1)+(1,0)\big]$.

## Example 2
$A=\begin{pmatrix}0&2\\-2&4\end{pmatrix}$ gives $\lambda=2$ with $\mathbf v=(1,1)$.
- $(A-2I)\mathbf w = (1,1)$ gives $-2w_1+2w_2=1$, so take $\mathbf w=(0,\tfrac12)$.
- $\mathbf x = c_1e^{2t}(1,1)+c_2e^{2t}\big[t(1,1)+(0,\tfrac12)\big]$.

## Phase plane: improper node
- All trajectories become tangent to the single eigenvector line near the origin.
- $\lambda<0$ makes it a sink and $\lambda>0$ a source.
- To find the direction of the twist, evaluate $A\mathbf x$ at a test point.

## What you should know
- How to recognize the case: the discriminant $(\operatorname{tr}A)^2-4\det A=0$.
- The generalized-eigenvector equation, and why you need $t\mathbf v$ (it's like $te^{rt}$ for a repeated root in second order).
