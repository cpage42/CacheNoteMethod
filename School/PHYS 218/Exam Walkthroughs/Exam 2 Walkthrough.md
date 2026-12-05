---
class: "[[PHYS 218]]"
tags: [exam, walkthrough]
---
# Exam 2 Walkthrough: Circuits
Class: [[PHYS 218]] · Prev: [[Exam 1 Walkthrough]] · Next: [[Exam 3 Walkthrough]]
Originals: [exam](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_F26_Exam_2.pdf>) · [key](<file:///C:/Users/Cache/Documents/School/Fall 2026/PHYS 218/Exams/PHYS_218_F26_Exam_2_KEY.pdf>)

> [!summary] The rules this exam runs on
> - **Series:** same charge (capacitors) or same current (resistors).
> - **Parallel:** same voltage.
> - **Isolated conductors keep their charge**: charge redistributes, it doesn't disappear (P2).
> - **Kirchhoff:** loop rule (voltages sum to 0) and junction rule (current in = current out) (P4).
> - **RC limits:** at $t=0$ an uncharged capacitor acts like a wire; at $t\to\infty$ it acts like a break (P5).

---

## Problem 1: Spherical capacitor
![[PHYS218 E2 P1.png|260]]
Inner shell of radius $R_A$, outer shell of radius $R_B$, potential difference $\Delta V$.

### A. Capacitance
$$\Delta V=\frac{kQ}{R_A}-\frac{kQ}{R_B}\;\Rightarrow\; C=\frac{Q}{\Delta V}=\boxed{\frac{1}{k\left(\frac1{R_A}-\frac1{R_B}\right)}=\frac{R_AR_B}{k(R_B-R_A)}}$$
> [!question] Why
> - **Use the given $V=kQ/r$.** Between the shells, only the inner shell's charge changes $V$ with position. The outer shell adds a constant everywhere inside it, and that constant cancels in the difference.
> - **$Q$ cancels**, as it always does: capacitance depends only on geometry.

### B. Charge on the inner shell
$$Q=C\,\Delta V=\frac{\Delta V}{k\left(\frac1{R_A}-\frac1{R_B}\right)}$$
> [!question] Why
> The definition $C=Q/\Delta V$ rearranged.

### C. $R_B=2R_A$ vs $R_B=\infty$
$$Q_{2R_A}=\frac{2R_A\Delta V}{k},\quad Q_\infty=\frac{R_A\Delta V}{k}\quad\Rightarrow\quad \boxed{\frac{Q_{2R_A}}{Q_\infty}=2}$$
> [!question] Why
> - $\frac1{R_A}-\frac1{2R_A}=\frac1{2R_A}$, and $\frac1\infty=0$.
> - **Physically:** plates closer together means larger $C$, which means more charge at the same $\Delta V$.
> - $R_B\to\infty$ is just an isolated sphere: $C=R_A/k=4\pi\varepsilon_0R_A$. Worth remembering.

---

## Problem 2: Charge sharing between capacitors
![[PHYS218 E2 P2.png|320]]

**Step 1, switch left:** $C_1$ charges to $V_0$, so $Q_0=C_1V_0$.
**Step 2, switch right:** the battery is gone. $C_1$ and $C_2$ connect and share the charge.
$$V_f=\frac{Q_0}{C_1+C_2}=\frac{C_1V_0}{C_1+C_2}$$

| | Charge | Voltage |
|---|---|---|
| $C_1$ | $\dfrac{C_1^2V_0}{C_1+C_2}$ | $\dfrac{C_1V_0}{C_1+C_2}$ |
| $C_2$ | $\dfrac{C_1C_2V_0}{C_1+C_2}$ | $\dfrac{C_1V_0}{C_1+C_2}$ |

> [!question] Why
> - **Charge is conserved:** after the switch flips, the connected plates form an isolated conductor with no battery to add or remove charge. So $Q_1+Q_2=C_1V_0$.
> - **Same voltage:** the two capacitors end up connected plate-to-plate, which is parallel, so $V_1=V_2$.
> - Two equations, two unknowns: $Q_1+Q_2=Q_0$ and $Q_1/C_1=Q_2/C_2$.
> - **Check:** the charges add back up to $C_1V_0$. (Energy is *not* conserved here; some is lost to heat and radiation during the transfer.)

---

## Problem 3: Capacitor network (all equal $C$)
![[PHYS218 E2 P3.png|300]]
There are three branches, and **each sits across the full $V$**.

| Branch | Combination | $C_{branch}$ | Charges |
|---|---|---|---|
| Left | $C_1$–$C_2$ series | $C/2$ | $Q_1=Q_2=\tfrac12CV$ |
| Middle | $C_3$ alone | $C$ | $Q_3=CV$ |
| Right | $C_4$ in series with $(C_5\parallel C_6)$ | $\left(\frac1C+\frac1{2C}\right)^{-1}=\tfrac23C$ | $Q_4=\tfrac23CV$ |

Right branch, continued: $V_{56}=V-\dfrac{Q_4}{C}=\dfrac V3$, so $Q_5=Q_6=\tfrac13CV$.

> [!question] Why
> - **Spot the parallel branches first:** all three hang between the same top and bottom wires, so each gets the full $V$.
> - **Series means the same charge:** that's why $Q_1=Q_2$, and why $C_4$ carries the same total charge as the 5–6 pair.
> - **Parallel means the same voltage:** $C_5$ and $C_6$ split $V_{56}$ equally.
> - **Check:** $Q_5+Q_6=\tfrac23CV=Q_4$. ✓

---

## Problem 4: Kirchhoff's rules
![[PHYS218 E2 P4.png|300]]
$\mathcal E_1=12$ V, $\mathcal E_2=8$ V, $R_1=14\,\Omega$, $R_2=4\,\Omega$, $R_3=9\,\Omega$, and $i_2=1.0$ A to the left.

### A. Equations
Currents: $i_1$ right through $R_1$, $i_2$ left through $R_2$, $i_3$ up through $R_3$.
$$\text{Top: }0=\mathcal E_1-i_1R_1-i_2R_2\qquad\text{Bottom: }0=\mathcal E_2-i_3R_3-i_2R_2\qquad\text{Junction: }i_1+i_3=i_2$$
> [!question] Why
> - **Loop rule:** walk around a loop in the direction of the current. Each resistor is a drop of $-iR$. A battery crossed from $-$ to $+$ is a rise of $+\mathcal E$.
> - **Junction (right node):** $i_1$ and $i_3$ flow in, and $i_2$ flows out to the left.
> - **Pick a direction and commit.** If you guess a current's direction wrong, it just comes out negative.

### B. Solve
Each loop has only one unknown once you plug in $i_2$:
$$i_1=\frac{\mathcal E_1-i_2R_2}{R_1}=\frac{12-4}{14}\approx\boxed{0.57\text{ A, right}}\qquad i_3=\frac{\mathcal E_2-i_2R_2}{R_3}=\frac{8-4}{9}\approx\boxed{0.44\text{ A, up}}$$
> [!question] Why
> - **Fastest route:** each loop contains $i_2$, which is given, plus one unknown.
> - **Key's other route** (13/23 ≈ 0.565 A and 10/23 ≈ 0.435 A) subtracts the loops and uses the junction rule. It's the method to use if $i_2$ *isn't* given.
> - The two routes differ in the second decimal because $i_2=1.0$ A is rounded (solving all three equations gives $i_2\approx1.01$ A). Either answer earns full credit.
> - **Positive results** mean the guessed directions were right.

---

## Problem 5: RC circuit with a parallel pair
![[PHYS218 E2 P5.png|300]]
$R_2=R_3=R$. The capacitor starts uncharged and the switch closes at $t=0$.

### A. Half-charge time
$$\tau=R_{eq}C=\left(R_1+\tfrac R2\right)C,\qquad \tfrac12=1-e^{-t_{1/2}/\tau}\;\Rightarrow\;\boxed{t_{1/2}=\left(R_1+\tfrac R2\right)C\ln2}$$
> [!question] Why
> - **$R_{eq}$** is the resistance the capacitor "sees": $R_1$ in series with $R_2\parallel R_3=R/2$.
> - **Charging law:** $q=q_{max}(1-e^{-t/\tau})$. Half charged means $e^{-t/\tau}=\tfrac12$, so $t=\tau\ln2$.

### B. Table
Current: $i(t)=i_0e^{-t/\tau}$ with $i_0=\dfrac{V}{R_1+R/2}$. Then $V_1=iR_1$, $V_2=V_3=i\cdot\tfrac R2$, and $P_B=iV$.

| | $V_C$ | $V_1$ | $V_2=V_3$ | $P_B$ |
|---|---|---|---|---|
| $t=0$ | $0$ | $\dfrac{2VR_1}{2R_1+R}$ | $\dfrac{VR}{2R_1+R}$ | $\dfrac{2V^2}{2R_1+R}$ |
| $t_{1/2}$ | $\dfrac V2$ | $\dfrac{VR_1}{2R_1+R}$ | $\dfrac{VR}{2(2R_1+R)}$ | $\dfrac{V^2}{2R_1+R}$ |
| $t\to\infty$ | $V$ | $0$ | $0$ | $0$ |

> [!question] Why
> - **$t=0$:** an uncharged capacitor has no voltage across it, so it acts like a wire and the current is at its maximum.
> - **$t_{1/2}$:** the current decays the same way the charge fills, $e^{-t/\tau}=\tfrac12$, so every resistor voltage and the power are exactly half their $t=0$ values.
> - **$t\to\infty$:** the capacitor is full and acts like a break. No current flows, so the resistors drop nothing and the battery delivers no power. The capacitor holds all of $V$.
> - **Check each row with the loop rule:** $V_C+V_1+V_2=V$. At $t_{1/2}$: $\tfrac V2+\tfrac{V(2R_1+R)}{2(2R_1+R)}=V$. ✓
> - $V_2=V_3$ because they are in parallel.
