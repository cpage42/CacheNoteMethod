---
class: "[[PHYS 218]]"
tags: [final, practice-exam]
---
# PHYS 218 Final Cram Problems
Class: [[PHYS 218]] · Same structure as the real final (Notes for Final Exam): problems 1–3 on Ch 14–16, problem 4 a continuum integral, problem 5 a symmetry integral, problem 6 circuits. Methods: [[Field Integrals|Final Exam Methods - Field Integrals]]. $\mu_0 = 4\pi\times10^{-7}$ T·m/A and $c = 3.0\times10^8$ m/s.

## Problem 1: Inductance (Ch 14)
A solenoid has 500 turns, is 25.0 cm long and has a radius of 1.00 cm.
(a) Find its inductance.
(b) A different circuit has $L = 50$ mH and $R = 10\ \Omega$ in series with a 12 V battery, switched on at $t=0$. Find $\tau$, the current at $t = 5.0$ ms, the final current, and the final energy stored in the inductor.
> [!success]- Answer
> (a) $L = \mu_0N^2A/\ell = \mathbf{3.95\times10^{-4}}$ **H** (0.395 mH).
> (b)
> - $\tau = L/R = 5.0$ ms.
> - $I(5\text{ ms}) = 1.2(1-e^{-1}) = \mathbf{0.759}$ **A**.
> - $I_\infty = 1.2$ A.
> - $U = \frac12LI^2 = \mathbf{0.036}$ **J**.

## Problem 2: AC circuits (Ch 15)
A series RLC circuit has $R = 50\ \Omega$, $L = 0.20$ H and $C = 20\ \mu$F, driven at 120 V rms and 60 Hz.
(a) Find $X_L$, $X_C$ and $Z$.
(b) Find $I_{rms}$ and the phase angle. Does the current lead or lag?
(c) Find the average power.
(d) Find the resonant frequency.
> [!success]- Answer
> (a) $X_L = 75.4\ \Omega$, $X_C = 132.6\ \Omega$, $Z = \sqrt{50^2 + (-57.2)^2} = \mathbf{76.0}\ \Omega$.
> (b) $I_{rms} = 120/76.0 = \mathbf{1.58}$ **A**. $\phi = \tan^{-1}(-57.2/50) = -48.9°$, so the current **leads** (the circuit is capacitive).
> (c) $P = I_{rms}^2R = \mathbf{125}$ **W**.
> (d) $f_0 = \dfrac{1}{2\pi\sqrt{LC}} = \mathbf{79.6}$ **Hz**.

## Problem 3: EM waves (Ch 16)
A plane wave in vacuum has $E_0 = 300$ V/m. $\vec E$ points along $+\hat y$ and $\vec B$ along $+\hat z$.
(a) Find $B_0$.
(b) Find the direction of propagation.
(c) Find the intensity.
(d) Find the radiation pressure on a perfect absorber.
> [!success]- Answer
> (a) $B_0 = E_0/c = \mathbf{1.0}$ **μT**.
> (b) $\vec E\times\vec B \propto \hat y\times\hat z = \mathbf{+\hat x}$.
> (c) $I = \dfrac{E_0^2}{2\mu_0c} = \mathbf{119}$ **W/m²**.
> (d) $P = I/c = \mathbf{3.98\times10^{-7}}$ **Pa**.

## Problem 4: Continuum integration
(a) A rod with uniform charge density $\lambda$ lies on the $x$-axis from $0$ to $L$. Integrate to find $\vec E$ at $x=-d$ on the axis.
(b) A wire carrying current $I$ runs along a semicircle of radius $R$, with straight leads pointing radially in and out of the centre. Use Biot–Savart to find $B$ at the centre.
> [!success]- Answer
> (a) $dE = \dfrac{k\lambda\,dx}{(x+d)^2}$, all pointing in $-\hat x$ for $\lambda>0$. Then $E = k\lambda\displaystyle\int_0^L\frac{dx}{(x+d)^2} = k\lambda\Big(\frac1d-\frac1{d+L}\Big) = \frac{k\lambda L}{d(d+L)}$, pointing in **$-\hat x$**.
> Check: far away ($d\gg L$) this becomes $kQ/d^2$.
> (b) The radial leads give zero because $d\vec l\parallel\hat r$. The arc gives $\displaystyle\int\frac{\mu_0I\,dl}{4\pi R^2} = \frac{\mu_0 I(\pi R)}{4\pi R^2} = \mathbf{\frac{\mu_0I}{4R}}$, out of the page for counterclockwise current.

## Problem 5: Symmetry integration
(a) A solid sphere of radius $R$ has charge density $\rho = \rho_0 r/R$. Find $E$ inside and outside.
(b) A long wire of radius $R$ has current density $J = J_0r/R$. Find $B$ inside and outside.
(c) A solenoid of radius 5.0 cm has $dB/dt = 0.40$ T/s. Find the induced $E$ at $r = 2.0$ cm and at $r = 10$ cm.
> [!success]- Answer
> (a) $Q_{enc} = \displaystyle\int_0^r\frac{\rho_0r'}{R}4\pi r'^2dr' = \frac{\pi\rho_0r^4}{R}$.
> - Inside: $E = \dfrac{\rho_0r^2}{4\epsilon_0R}$.
> - Outside: $E = \dfrac{\rho_0R^3}{4\epsilon_0r^2}$.
> - Both give $\rho_0R/4\epsilon_0$ at $r=R$, so they match.
> (b) $I_{enc} = \displaystyle\int_0^r\frac{J_0r'}{R}2\pi r'dr' = \frac{2\pi J_0r^3}{3R}$.
> - Inside: $B = \dfrac{\mu_0J_0r^2}{3R}$.
> - Outside: $B = \dfrac{\mu_0J_0R^2}{3r}$.
> (c)
> - Inside: $E = \frac r2\frac{dB}{dt} = \mathbf{4.0\times10^{-3}}$ **V/m**.
> - Outside: $E = \frac{R^2}{2r}\frac{dB}{dt} = \mathbf{5.0\times10^{-3}}$ **V/m**.

## Problem 6: Circuits
(a) An RC circuit has $R = 200$ kΩ, $C = 10\ \mu$F and a 9.0 V battery, and the capacitor starts uncharged. Find $\tau$, $I(0)$, the final charge, $q(t)$, and the time to reach 90% charge.
(b) Two batteries share a node at the top and at the bottom. The left branch is $\varepsilon_1 = 12$ V in series with $R_1 = 2\ \Omega$, the right branch is $\varepsilon_2 = 6$ V in series with $R_2 = 4\ \Omega$, and the middle branch is $R_3 = 6\ \Omega$. Both batteries have their $+$ terminal toward the top node. Find all three currents.
> [!success]- Answer
> (a) $\tau = RC = 2.0$ s, $I_0 = \varepsilon/R = 45$ μA, $Q_f = C\varepsilon = 90$ μC, and $q = 90(1-e^{-t/2})$ μC. It reaches 90% at $t = \tau\ln10 = \mathbf{4.6}$ **s**.
> (b) Take $I_1$ and $I_2$ upward through the batteries, so $I_3 = I_1+I_2$ flows down through $R_3$. The loop equations are $12 - 2I_1 - 6I_3 = 0$ and $6 - 4I_2 - 6I_3 = 0$. They give
> - $I_1 = \mathbf{1.91}$ **A**
> - $I_2 = \mathbf{-0.55}$ **A**, which means it actually flows *down* through the 6 V battery
> - $I_3 = \mathbf{1.36}$ **A**

## Coverage fill-ins (every remaining eligible topic)
**7.** (Mutual inductance, Ch 14) A 200-turn coil is wound over a 1000-turn solenoid ($A = 2.0$ cm², length 0.50 m). Find $M$ and the emf in the coil when the solenoid current changes at 50 A/s.
> [!success]- Answer
> $M = \mu_0N_1N_2A/\ell = \mathbf{1.0\times10^{-4}}$ **H**. The emf is $M\,dI/dt = \mathbf{5.0}$ **mV**.

**8.** (LC and RLC, Ch 14) $L = 10$ mH and $C = 1.0\ \mu$F, with the capacitor starting at $Q_0 = 5.0\ \mu$C.
(a) Find $\omega$, $f$, $I_{max}$ and $U$.
(b) Add $R = 20\ \Omega$. Is it underdamped? Find $\omega'$.
> [!success]- Answer
> (a) $\omega = 1/\sqrt{LC} = 1.0\times10^4$ rad/s and $f = 1.59$ kHz. $I_{max} = Q_0\omega = 0.050$ A and $U = Q_0^2/2C = 12.5\ \mu$J.
> (b) $R^2 = 400 < 4L/C = 40{,}000$, so yes. $\omega' = \sqrt{1/LC - (R/2L)^2} = 9950$ rad/s.

**9.** (Transformer, Ch 15) A transformer has 500 primary turns at 120 V rms and 25 secondary turns. Find $V_s$, and $I_p$ when $I_s = 2.0$ A (ideal transformer).
> [!success]- Answer
> $V_s = 120(25/500) = 6.0$ V. $I_p = I_s(N_s/N_p) = 0.10$ A. Power is conserved.

**10.** (Displacement current, Ch 16) A capacitor with circular plates of radius 5.0 cm charges with $I = 2.0$ A. Find $B$ between the plates at $r = 2.0$ cm and at $r = 10$ cm.
> [!success]- Answer
> Ampère–Maxwell with $I_d$ enclosed in proportion to area: inside, $B = \dfrac{\mu_0 I r}{2\pi R^2} = \mathbf{3.2}$ **μT**. Outside the plates, $B = \dfrac{\mu_0I}{2\pi r} = \mathbf{4.0}$ **μT**.

**11.** (More symmetry problems)
(a) A toroid has $N = 500$ turns and $I = 2.0$ A. Find $B$ at $r = 10$ cm.
(b) Find $B$ inside a solenoid with $n = 2000$ /m and $I = 1.5$ A.
(c) Find $E$ at 0.10 m from a line charge of 5.0 nC/m.
(d) Find $E$ near a nonconducting sheet with $\sigma = 2.0\ \mu$C/m².
> [!success]- Answer
> (a) 2.0 mT. (b) 3.77 mT. (c) $2k\lambda/r = 899$ N/C. (d) $\sigma/2\epsilon_0 = 1.13\times10^5$ N/C.

**12.** (Biot–Savart, on axis) A loop with $I = 3.0$ A and $R = 5.0$ cm: find $B$ on the axis at $z = 5.0$ cm.
> [!success]- Answer
> $B = \dfrac{\mu_0IR^2}{2(z^2+R^2)^{3/2}} = \mathbf{13}$ **μT**.

**13.** (Exam 3 material: magnetic force and Faraday)
(a) Find the radius of a proton's circular path at $2.0\times10^6$ m/s in 0.50 T.
(b) A 0.50 m rod slides at 4.0 m/s on rails in 0.30 T, with $R = 2.0\ \Omega$. Find the emf, the current and the force needed to keep it moving.
> [!success]- Answer
> (a) $r = mv/qB = 4.2$ cm.
> (b) $\varepsilon = BLv = 0.60$ V, $I = 0.30$ A, and $F = ILB = 0.045$ N. By Lenz's law, the induced current opposes the motion.
