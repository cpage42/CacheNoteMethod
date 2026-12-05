---
class: "[[PHYS 218]]"
tags: [exam, walkthrough]
---
# Exam 3 Walkthrough: Magnetic Fields
Class: [[PHYS 218]] · Prev: [[Exam 2 Walkthrough]]
Originals: [exam](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_Exam_3.pdf>) · [key](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_Exam_3_KEY.pdf>)

> [!summary] The tools this exam tests
> - **Force on a moving charge:** $\vec F=q\vec v\times\vec B$, giving circular motion with $r=\frac{mv}{qB}$ (P1)
> - **Long straight wire:** $B=\frac{\mu_0I}{2\pi r}$, plus the right-hand rule and vector addition (P2)
> - **Biot–Savart** with symmetry cancellation (P3)
> - **Faraday:** flux through a non-uniform field, then $\mathcal E=-d\Phi/dt$ (P4)
> - **Ampère** with a partially enclosed current (P5)

---

## Problem 1: Mass spectrometer
![[PHYS218 E3 P1.png|300]]
$m=3.2\times10^{-26}$ kg, charge $+e$, $B=0.5$ T, $L=0.5$ m.

### A. Direction of $\vec B$
**Out of the page.**
> [!question] Why
> The ion enters moving up ($+\hat y$) and has to curve right toward the detector, so the force at the entrance points $+\hat x$. You need $\hat y\times\vec B=+\hat x$, and $\hat y\times\hat z=\hat x$, so $\vec B=+\hat z$ (out of the page). The charge is positive, so no sign flip.

### B. Accelerating voltage
$$qV=\tfrac12mv^2,\qquad R=\frac{mv}{qB}=\frac{\sqrt{2mqV}}{qB},\qquad R=\frac L2$$
$$\boxed{V=\frac{qB^2L^2}{8m}}=\frac{(1.6\times10^{-19})(0.5)^2(0.5)^2}{8(3.2\times10^{-26})}\approx\boxed{39\text{ kV}}$$
> [!question] Why
> - **Energy:** the potential gives the ion its kinetic energy, $K=qV$.
> - **Radius:** the magnetic force is the centripetal force, $qvB=mv^2/R$.
> - **$R=L/2$:** the path is a half circle, so $L$ is the *diameter*. Using $R=L$ is the trap here.
> - **Speed stays fixed inside the field:** the magnetic force is always perpendicular to $\vec v$, so it does no work.

---

## Problem 2: Four wires at the corners of a square
![[PHYS218 E3 P2.png|260]]
$L=0.10$ m and $I=1.0$ A. Wires 1 and 2 (right side) carry current into the page; wires 3 and 4 (left side) carry current out.

### A. Field at $P$ from each wire

| Wire 1 | Wire 2 | Wire 3 | Wire 4 |
|---|---|---|---|
| ↖ | ↗ | ↖ | ↗ |

> [!question] Why
> - **Right-hand rule:** point your thumb along the current and your fingers curl along $\vec B$. Into the page gives clockwise circles; out of the page gives counterclockwise.
> - **$\vec B$ is tangent to the circle**, so it's perpendicular to the line from the wire to $P$.
> - **Example, wire 1** (top right, into the page): $P$ is down-left of it. Going clockwise at that spot points up-left, ↖.
> - Every wire is the same distance from $P$, so all four arrows are the same length.

### B. Total field
$$r=\frac{L}{\sqrt2},\quad B_{one}=\frac{\mu_0I}{2\pi r},\quad B_{tot}=4\cdot\frac{B_{one}}{\sqrt2}=\boxed{\frac{2\mu_0I}{\pi L}}=\frac{2(4\pi\times10^{-7})(1)}{\pi(0.1)}=\boxed{8\ \mu\text{T, up}}$$
> [!question] Why
> - **$r$** is half the diagonal of the square.
> - **Horizontal parts cancel:** two arrows lean left and two lean right with equal size.
> - **Vertical parts add:** all four point up, and each is $B_{one}\cos45°=B_{one}/\sqrt2$.
> - **Up** means toward wires 4 and 1, the top of the square.

---

## Problem 3: Field on the axis of a current loop (Biot–Savart)
![[PHYS218 E3 P3.png|360]]
$R=0.5$ m, $I=10$ A, $x=1.5$ m.

**Setup:**
$$d\vec B=\frac{\mu_0}{4\pi}\frac{I\,d\vec l\times\hat r}{r^2},\qquad r^2=R^2+x^2,\qquad |d\vec l\times\hat r|=dl$$

**Work:** split $d\vec B$ into a part along the axis and a part perpendicular to it.
$$B=\oint\frac{\mu_0I\,dl}{4\pi r^2}\cdot\underbrace{\frac{R}{\sqrt{R^2+x^2}}}_{\cos\phi}=\frac{\mu_0I}{4\pi}\frac{2\pi R\cdot R}{(R^2+x^2)^{3/2}}$$
$$\boxed{\vec B=\frac{\mu_0IR^2}{2(R^2+x^2)^{3/2}}\,\hat\imath}\approx\boxed{0.40\ \mu\text{T, along }+x\text{ (toward }P)}$$
> [!question] Why
> - **$d\vec l\perp\vec r$** for every element on a loop viewed from its axis, so the cross product is just $dl$.
> - **Perpendicular parts cancel:** the element on the opposite side of the loop produces an equal and opposite perpendicular component, so only the axial component survives the integral.
> - **Everything except $dl$ is constant** around the loop: $r$ and $\cos\phi$ are the same for every element. The integral of $dl$ is just $2\pi R$.
> - **Direction:** curl your fingers with the current (out at the top, in at the bottom) and your thumb points toward $P$.
> - **Check:** at $x=0$ this reduces to $\mu_0I/2R$, the field at the center of a loop.

---

## Problem 4: Power line and pickup coil (Faraday)
![[PHYS218 E3 P4.png|320]]
$f=60$ Hz, $I_0=1000$ A, $d=10$ m, $N=10$, $h=5$ m, $\ell=8$ m.

### A. $B(r,t)$
$$B=\frac{\mu_0I_0\sin(2\pi ft)}{2\pi r},\qquad \frac{\mu_0I_0}{2\pi}=2\times10^{-4}\ \text{T·m}$$
> [!question] Why
> It's a long straight wire; the current is the only thing that changes with time.

### B. Flux
$$\Phi_B=N\int_0^{\ell}\!dx\int_{d-h}^{d}\frac{\mu_0I(t)}{2\pi r}dr=\boxed{\frac{\mu_0N\ell}{2\pi}\ln\!\left(\frac{d}{d-h}\right)I_0\sin(2\pi ft)}$$
$$\Phi_{max}=(10)(2\times10^{-4})(8)\ln2\approx1.11\times10^{-2}\ \text{Wb}$$
> [!question] Why
> - **You can't use $BA$:** $B$ changes across the coil (it's stronger near the line), so you slice the coil into horizontal strips of area $\ell\,dr$ and integrate.
> - **Limits:** the coil runs from $r=d-h=5$ m (its top) to $r=d=10$ m (the ground).
> - **$\vec B\parallel d\vec A$:** the field circles the line, and the coil hangs in the vertical plane that contains the line, so the field passes straight through it.
> - **Multiply by $N$** because every turn links the same flux.

### C. Peak EMF
$$\mathcal E=-\frac{d\Phi_B}{dt}=-\frac{\mu_0N\ell}{2\pi}\ln\!\left(\frac{d}{d-h}\right)I_0(2\pi f)\cos(2\pi ft)$$
$$\boxed{\mathcal E_0=\mu_0N\ell f I_0\ln\!\left(\frac{d}{d-h}\right)}=2\pi f\,\Phi_{max}\approx\boxed{4.2\text{ V}}$$
> [!question] Why
> Only $I(t)$ depends on time. Differentiating $\sin$ brings out a factor of $2\pi f$, and the peak is where $|\cos|=1$.

---

## Problem 5: Thick cylindrical shell (Ampère)
![[PHYS218 E3 P5.png|240]]
$r_1=5$ cm, $r_2=10$ cm, $i=10$ A into the page, spread uniformly over the cross-section.

**Ampère** on a circle of radius $r$: $B\cdot2\pi r=\mu_0I_{enc}$

| Point | $I_{enc}$ | $B$ |
|---|---|---|
| A: $2.5$ cm (in the hole) | $0$ | $0$ |
| B: $7.5$ cm (in the metal) | $i\,\dfrac{r^2-r_1^2}{r_2^2-r_1^2}$ | $\dfrac{\mu_0i}{2\pi x_b}\dfrac{x_b^2-r_1^2}{r_2^2-r_1^2}\approx\boxed{11.1\ \mu\text{T, down}}$ |
| C: $20$ cm (outside) | $i$ | $\dfrac{\mu_0i}{2\pi x_c}=\boxed{10\ \mu\text{T, down}}$ |

> [!question] Why
> - **Ampère works** because of cylindrical symmetry: on a concentric circle, $B$ is tangent to the circle and has the same magnitude all the way around.
> - **A:** a loop inside the hole encloses no current, so $B=0$. It's the magnetic version of $E=0$ inside a charged shell.
> - **B:** the current is spread uniformly over the *area*, so $I_{enc}$ is the fraction of the ring's area inside $r$. Use areas, not radii.
> - **C:** all the current is enclosed, so it looks like a single wire.
> - **Direction:** current into the page gives a clockwise field. At a point to the *right* of the axis, clockwise points **down**.
> - **Why C is smaller than B:** outside the shell nothing more gets enclosed, so $B$ just falls off as $1/r$.
