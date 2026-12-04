---
class: "[[CHEM 151]]"
tags: [final, guide]
---
# CHEM 151 Final Guide: How to Do Every Problem Type
Class: [[CHEM 151]] · Practice: [[School/CHEM 151/Final Exam/Cram Problems|Final Cram Problems]] · Notes: [[M2 Equilibrium|Equilibrium]], [[M2 Equilibrium#ΔG, K and favorability (summary)|Equilibrium]], [[M4 Kinetics#Mechanisms|Kinetics]]
$R = 8.314$ J/mol·K $= 0.08206$ L·atm/mol·K. $F = 96485$ C/mol. $K_w = 10^{-14}$.

```mermaid
flowchart LR
T[Thermo: will it happen?] -->|ΔG° = −RT ln K| EQ[Equilibrium: how far?]
EQ -->|special case: H⁺ transfer| AB[Acid–base, buffers, titrations]
T -->|ΔG = −nFE| EC[Electrochemistry]
K[Kinetics: how fast?] -.->|"independent of ΔG"| T
```

---
## Module 1: Why things happen (thermo)
### 1.1 Calorimetry
- $q=mc\Delta T$ and $q_{rxn}=-q_{surr}$.
- $\Delta H_{rxn}=q_{rxn}/n$, in kJ/mol.
- *Example:* 50.0 g of water warms by 8.5 °C from 0.0250 mol of reaction. Then $q=1778$ J, so $\Delta H=-71.1$ kJ/mol.
- **Trap:** the sign. If the water warms, the reaction is exothermic and $\Delta H$ is negative.

### 1.2 Hess's law
Flip and scale the given equations until they add up to the target. Flipping changes the sign of $\Delta H$, and scaling multiplies it.
*Example:* $\Delta H_f(\text{CH}_4) = \Delta H_1 + 2\Delta H_2 - \Delta H_3 = -74.8$ kJ/mol.

### 1.3 Heating curves
- Within one phase, use $q=mc\Delta T$.
- At a phase change, use $q=n\Delta H_{fus}$ or $n\Delta H_{vap}$; the temperature stays constant.
- Add up the segments.
- *Example:* melting 10 g of ice and warming it to 25 °C takes 3.34 + 1.05 = 4.38 kJ.

### 1.4 Colligative properties
- $\Delta T_f = iK_fm$, $\Delta T_b = iK_bm$, $\pi = iMRT$.
- $m$ is mol solute per **kg solvent**; $M$ is mol per **L solution**.
- $i$ is 1 for molecules, 2 for NaCl, 3 for CaCl₂.

### 1.5 Entropy and free energy
- $\Delta S^\circ = \sum S^\circ_{prod} - \sum S^\circ_{react}$. More moles of gas means $\Delta S > 0$.
- $\Delta G = \Delta H - T\Delta S$, with consistent units (kJ vs J).
- The temperature where spontaneity flips is $T = \Delta H/\Delta S$.

| ΔH | ΔS | Spontaneous? |
|---|---|---|
| − | + | always |
| + | − | never |
| − | − | at low T |
| + | + | at high T |

---
## Module 2: Equilibrium
### 2.1 K, Q and Kp
- In K, the products go on top. Leave out pure solids and liquids.
- $K_p = K_c(RT)^{\Delta n_{gas}}$.
- **Q vs K:**
  - $Q<K$: the reaction goes forward, to the right.
  - $Q>K$: it goes in reverse, to the left.
  - $Q=K$: it is at equilibrium.

### 2.2 ICE tables
1. Write the balanced equation.
2. Fill in the I row.
3. Fill in the C row using the coefficients, $-x$ and $+2x$ etc.
4. Write E as I + C.
5. Substitute into K and solve.
   - Take a square root if both sides are perfect squares.
   - Use the small-x approximation if $K$ is small (then check it is under 5%).
   - Otherwise use the quadratic formula.

*Example:* H₂ + I₂ ⇌ 2HI with $K=49$ and 0.100 M of each reactant. $\frac{2x}{0.1-x}=7$, so $x=0.0778$.

### 2.3 Le Chatelier
- Adding a species shifts the reaction away from it.
- Decreasing the volume shifts it toward fewer moles of gas.
- Raising T shifts it in the endothermic direction, and **only temperature changes K**.

### 2.4 Linking to thermo
- $\Delta G^\circ = -RT\ln K$ and $\Delta G = \Delta G^\circ + RT\ln Q$.
- $K>1$ corresponds to $\Delta G^\circ<0$.

---
## Module 3: Acids, bases, buffers, titrations
![[chem_titration.png]]
### 3.1 pH calculations
| Situation | Method |
|---|---|
| Strong acid or base | [H⁺] = concentration × number of H (or OH) |
| Weak acid | $x=\sqrt{K_aC}$, then pH = −log x |
| Weak base | $x=\sqrt{K_bC}$ gives [OH⁻] |
| Salt | Identify the ion that is a conjugate of something weak, use $K_b=K_w/K_a$ |
| Buffer | Henderson–Hasselbalch: pH = pKa + log([A⁻]/[HA]) |

### 3.2 Salts
- Cation from a weak base (NH₄⁺) makes the solution acidic.
- Anion from a weak acid (F⁻, CH₃COO⁻) makes it basic.
- Ions from strong acids and bases (Na⁺, Cl⁻) are neutral.

### 3.3 Buffer + strong acid/base
1. Do the stoichiometry **in moles** first: added OH⁻ turns HA into A⁻.
2. Then use Henderson–Hasselbalch.

### 3.4 Titration points (weak acid with strong base)
1. **Start:** weak-acid pH.
2. **Before equivalence:** buffer, use Henderson–Hasselbalch.
3. **Half-equivalence:** pH = pKa.
4. **Equivalence:** only A⁻ is left, so calculate the pH with Kb (it is above 7). Remember to use the total volume.
5. **Past equivalence:** the excess OH⁻ sets the pH.

---
## Module 4: Electrochemistry and kinetics
### 4.1 Balancing redox in acid
1. Split into half-reactions.
2. Balance the atoms other than O and H.
3. Balance O with H₂O.
4. Balance H with H⁺.
5. Balance charge with e⁻.
6. Multiply so the electrons cancel, then add.

### 4.2 Galvanic cells
- $E^\circ_{cell} = E^\circ_{cathode}-E^\circ_{anode}$. The cathode is the half-reaction with the larger $E^\circ$ and is where reduction happens.
- **Anode | anode ion || cathode ion | cathode.**
- $\Delta G^\circ=-nFE^\circ$ and $\ln K = nFE^\circ/RT$.
- **Nernst:** $E=E^\circ-\frac{0.0592}{n}\log Q$.

### 4.3 Rate laws by initial rates
Compare two runs in which only one concentration changes.
- Rate ×2 when the concentration doubles: first order.
- Rate ×4: second order.
- Rate unchanged: zero order.
- Generally: $(\text{conc ratio})^m = \text{rate ratio}$.

Then $k = \text{rate}/(\ldots)$. **Units of $k$** for overall order $n$ are M$^{1-n}$s⁻¹.

### 4.4 Integrated rate laws
![[chem_rate_plots.png]]

| Order | Linear plot | Equation | $t_{1/2}$ |
|---|---|---|---|
| 0 | [A] vs t | [A] = [A]₀ − kt | [A]₀/2k |
| 1 | ln[A] vs t | ln[A] = ln[A]₀ − kt | 0.693/k (constant) |
| 2 | 1/[A] vs t | 1/[A] = 1/[A]₀ + kt | 1/(k[A]₀) |

### 4.5 Arrhenius and energy diagrams
![[chem_energy_diagram.png]]
- $\ln\frac{k_2}{k_1}=\frac{E_a}{R}\Big(\frac1{T_1}-\frac1{T_2}\Big)$.
- Alternatively, plot ln k against 1/T: the slope is $-E_a/R$.
- A catalyst lowers $E_a$ but leaves $\Delta H$ and K unchanged.

### 4.6 Mechanisms
- The **slow step** sets the rate law. Read it straight from the coefficients of that elementary step.
- An **intermediate** is made and then used up. A **catalyst** is used and then regenerated.
- The steps must add up to the overall reaction.
