---
class: "[[PHYS 218]]"
tags: [final, guide]
---
# PHYS 218 Final Guide: How to Do Every Problem Type
Class: [[PHYS 218]] · Practice: [[School/PHYS 218/Final Exam/Cram Problems|Final Cram Problems]], [[Exam 1-2 Problems|PHYS 218 Exam 1 & 2 Style Practice]] · Methods: [[Field Integrals|Final Exam Methods - Field Integrals]] · Chapters: [[Ch 14 Inductance]], [[Ch 15 AC Circuits]], [[Ch 16 EM Waves]]
**Final layout:**
- Problems 1–3: Ch 14–16.
- Problem 4: a continuum integral.
- Problem 5: a symmetry integral.
- Problem 6: circuits.
- Everything else comes from Exams 1–3 and the quizzes.

```mermaid
flowchart TD
F[Find a field] --> S{High symmetry? sphere, cylinder, plane, solenoid, toroid}
S -- yes --> G[Gauss for E, Ampère for B, Faraday loop for induced E]
S -- no --> I[Integrate the pieces: Coulomb for E, Biot–Savart for B, or V first then E = −dV/dx]
```

---
## A. Point charges and potential (Exam 1, P1)
- **Force:** $F=k|q_1q_2|/r^2$. Get the direction from a picture (like charges repel), then add the components.
- **Zero net force:**
  - For like charges, the point is between them.
  - For opposite charges, it is outside the pair, on the side of the smaller charge.
  - Set the magnitudes equal and take square roots.
- **Potential:** $V=\sum kq_i/r_i$, a scalar with signs. **$E=0$ does not mean $V=0$.**

## B. Gauss's law (Exam 1, P2; final problem 5)
**Steps:**
1. Identify the symmetry.
2. Choose the Gaussian surface.
3. Write $E\cdot$area $= Q_{enc}/\epsilon_0$.
4. Find $Q_{enc}$ in each region, integrating $\rho$ if it isn't uniform.
5. Check continuity at the boundaries.

![[phys_shell_EV.png]]
**Thick shell with uniform $\rho$:**
- $r<R_1$: $E=0$.
- $R_1<r<R_2$: $E=\frac{\rho(r^3-R_1^3)}{3\epsilon_0r^2}$.
- $r>R_2$: $E=\frac{\rho(R_2^3-R_1^3)}{3\epsilon_0r^2}$.
- $E$ is continuous everywhere because there is no surface charge.

**Nonuniform $\rho=\rho_0r/R$:** $Q_{enc}=\int\rho\,4\pi r^2dr=\pi\rho_0r^4/R$.

## C. Conductors (Exam 1, P3)
- $E=0$ inside the metal, and the conductor is an equipotential.
- A charge $q$ in the cavity induces $-q$ on the inner surface. The outer surface holds the net shell charge plus $q$.
- **V with a reference point:** integrate $-\int E\,dr$ outward from the reference, region by region. Make sure V is continuous at each boundary.

## D. Continuum integrals (Exam 1, P4; final problem 4)
**Recipe:**
1. Pick a piece $dq=\lambda dx$ (line), $\sigma\,2\pi r\,dr$ (disk ring) or $\lambda R\,d\theta$ (arc).
2. Write its distance to the field point.
3. Use symmetry to drop components that cancel.
4. Integrate.

Doing **V first** is often easier, since it's a scalar. Then $E=-dV/dx$.
- **Disk:** $V(x)=\frac{\sigma}{2\epsilon_0}(\sqrt{x^2+R^2}-|x|)$ and $E_x=\frac{\sigma}{2\epsilon_0}\big(1-\frac{x}{\sqrt{x^2+R^2}}\big)$.
- **Rod on its own axis:** $E=\frac{k\lambda L}{d(d+L)}$ and $V=k\lambda\ln\frac{d+L}d$.
- **Biot–Savart:** $d\vec B=\frac{\mu_0}{4\pi}\frac{Id\vec l\times\hat r}{r^2}$.
  - Loop on its axis: $\frac{\mu_0IR^2}{2(z^2+R^2)^{3/2}}$.
  - Arc at its center: $\frac{\mu_0I\theta}{4\pi R}$.
  - Radial leads contribute zero.

## E. Capacitors and resistors (Exam 2)
- **Capacitors:** in series, add $1/C$; in parallel, add $C$. In series the charge is the same; in parallel the voltage is the same. $U=\frac12CV^2$.
- **Resistance:** $R=\rho L/A$, $P=IV=V^2/R$.
- **Real battery:** $V_{term}=\varepsilon-Ir$.
- **Kirchhoff:**
  1. Label the currents.
  2. At each junction, current in = current out.
  3. Going around each loop, the voltage changes sum to zero:
     - resistor crossed in the current's direction: $-IR$
     - battery from − to +: $+\varepsilon$
  4. A negative answer just means the current flows the opposite way.
- **Ladders:** find the real nodes, then reduce from the far end.

## F. RC and RL circuits (problem 6 and Ch 14)
![[phys_RC_RL.png]]
- **RC:** $\tau=RC$.
  - Charging: $q=Q_f(1-e^{-t/\tau})$.
  - Discharging: $q=Q_0e^{-t/\tau}$.
  - In both cases $I=I_0e^{-t/\tau}$.
- **RL:** $\tau=L/R$, with $I=\frac{\varepsilon}R(1-e^{-t/\tau})$.
- At $t=0$ a capacitor acts like a wire and an inductor acts like a break. At $t\to\infty$ it's the reverse.

## G. Inductance (Ch 14)
- **Self-inductance:** $L=N\Phi/I$, and for a solenoid $L=\mu_0N^2A/\ell$.
- **Mutual inductance:** $M=\mu_0N_1N_2A/\ell$ and $\varepsilon_2=-M\,dI_1/dt$.
- **Energy:** $U=\frac12LI^2$ and $u=B^2/2\mu_0$.
- **LC circuit:** $\omega=1/\sqrt{LC}$; energy sloshes between $Q^2/2C$ and $\frac12LI^2$, so $I_{max}=Q_0\omega$.
- **RLC:** underdamped if $R^2<4L/C$, with $\omega'=\sqrt{1/LC-(R/2L)^2}$.

## H. AC circuits (Ch 15)
![[phys_phasors.gif]]
- **Reactances:** $X_L=\omega L$ and $X_C=1/\omega C$.
- **Impedance:** $Z=\sqrt{R^2+(X_L-X_C)^2}$ and $\tan\phi=\frac{X_L-X_C}R$.
- **Phase:** with $\phi>0$ the current lags (ELI); with $\phi<0$ it leads (ICE).
- **rms:** $V_{rms}=V_0/\sqrt2$, $P_{avg}=I_{rms}^2R=I_{rms}V_{rms}\cos\phi$.
- **Resonance:** $\omega_0=1/\sqrt{LC}$, where $Z=R$ and the current is at its maximum.
- **Transformer:** $V_s/V_p=N_s/N_p$ and $I_pV_p=I_sV_s$.
- *Example:* 50 Ω, 0.20 H, 20 μF at 60 Hz gives $Z=76$ Ω, $I=1.58$ A, $\phi=-49°$, and resonance at 79.6 Hz.

## I. EM waves (Ch 16)
![[phys_em_wave.gif]]
- $c=1/\sqrt{\mu_0\epsilon_0}$ and $E=cB$.
- The wave travels along $\vec E\times\vec B$, so for example $\hat y\times\hat z=\hat x$.
- **Intensity:** $I=\frac{E_0^2}{2\mu_0c}=\frac{cB_0^2}{2\mu_0}$, and $u_{avg}=\frac12\epsilon_0E_0^2$.
- **Radiation pressure:** $I/c$ when absorbed, $2I/c$ when reflected.
- **Displacement current:** $I_d=\epsilon_0\,d\Phi_E/dt$. Between capacitor plates, $B=\frac{\mu_0Ir}{2\pi R^2}$ inside the plate radius.
- **Wave equation:** see the EM waves derivation PDF in the Reading Room.

## J. Magnetism and induction (Exam 3 and quiz material)
- **Moving charge:** $F=qvB\sin\theta$, $r=mv/qB$.
- **Wire:** $F=ILB$.
- **Faraday:** $\varepsilon=-d\Phi_B/dt$. Motional emf is $BLv$.
- **Lenz:** the induced current opposes the change in flux.
- **Induced E-field in a solenoid:** $\frac r2\frac{dB}{dt}$ inside and $\frac{R^2}{2r}\frac{dB}{dt}$ outside.
- **Ampère:**
  - wire: $\mu_0I/2\pi r$
  - solenoid: $\mu_0nI$
  - toroid: $\mu_0NI/2\pi r$
  - thick wire with $J(r)$: integrate to get $I_{enc}$
