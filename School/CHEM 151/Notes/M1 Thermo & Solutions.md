---
class: "[[CHEM 151]]"
module: 1
tags: [notes, thermochemistry, entropy, colligative]
---
# Thermochemistry, Phases and Solutions (Module 1)
Class: [[CHEM 151]] · Next: [[M2 Equilibrium|Equilibrium]] · Problems: [[School/CHEM 151/Final Exam/Cram Problems|Final Cram Problems]] #1–4, 19–21

> [!abstract] Big picture
> Energy flows as heat $q$. Enthalpy ($\Delta H$) tracks heat at constant pressure, entropy ($\Delta S$) tracks how spread out energy and matter are, and Gibbs energy ($\Delta G$) combines the two to say whether a process is spontaneous.

## Heat and calorimetry
- $q = mc\Delta T$, where $c_{water} = 4.184$ J/g·°C.
- **Sign convention:** $q>0$ means the system absorbs heat (endothermic); $q<0$ means it releases heat (exothermic).
- **Calorimetry:** $q_{rxn} = -q_{solution}$ (coffee-cup) or $-C_{cal}\Delta T$ (bomb).
- Then $\Delta H_{rxn} = q_{rxn}/n$, in kJ/mol.
- *Example:* 0.0250 mol of reaction warms 50.0 g of water by 8.5 °C. Then $q_{water} = 1778$ J, so $\Delta H = -71.1$ kJ/mol.

## Hess's law and enthalpies of formation
- $\Delta H$ is a state function, so reactions can be added.
  - Flipping a reaction flips the sign of $\Delta H$.
  - Multiplying a reaction by $n$ multiplies $\Delta H$ by $n$.
- **From formation values:** $\Delta H^\circ_{rxn} = \sum n\Delta H^\circ_f(\text{prod}) - \sum n\Delta H^\circ_f(\text{react})$.
- $\Delta H^\circ_f$ is 0 for elements in their standard states (O₂(g), C(graphite), etc.).

## Phases and heating curves
- **Sloped segments** of a heating curve: $q = mc\Delta T$, using the $c$ for that phase.
- **Flat segments:** $q = n\Delta H_{fus}$ or $n\Delta H_{vap}$. All the energy goes into changing phase, so the temperature stays constant.
- $\Delta H_{vap} > \Delta H_{fus}$, because all the intermolecular forces must be broken to vaporize.
- Stronger intermolecular forces mean a higher boiling point and a lower vapor pressure. The force strengths run H-bonding > dipole–dipole > dispersion, and dispersion grows with molar mass.

## Solutions and colligative properties
- These depend only on the **number** of dissolved particles.
- $\Delta T_f = iK_fm$ and $\Delta T_b = iK_bm$, with molality $m$ = mol solute / kg solvent.
- Osmotic pressure: $\pi = iMRT$, with molarity $M$ and $R=0.08206$.
- **van't Hoff factor $i$:** 1 for nonelectrolytes (sugar), 2 for NaCl, 3 for CaCl₂. Real values come out slightly smaller because of ion pairing.
- *Example:* 10.0 g of NaCl in 250 g of water gives $m = 0.684$ and $\Delta T_f = 2(1.86)(0.684) = 2.55$ °C.

## Entropy and Gibbs energy
- $S$ increases with: solid → liquid → gas, more moles of gas, dissolving, higher $T$, and larger or more complex molecules.
- $\Delta S^\circ_{rxn} = \sum nS^\circ(\text{prod}) - \sum nS^\circ(\text{react})$, in J/K.
- $\Delta S_{univ} = \Delta S_{sys} + \Delta S_{surr}$ with $\Delta S_{surr} = -\Delta H_{sys}/T$. A process is spontaneous if $\Delta S_{univ}>0$.
- $\Delta G = \Delta H - T\Delta S$. Convert $\Delta S$ to kJ.
- $\Delta G < 0$ means spontaneous. The crossover temperature is $T = \Delta H/\Delta S$.

| ΔH | ΔS | Result |
|---|---|---|
| − | + | spontaneous at all T |
| + | − | never spontaneous |
| − | − | spontaneous below $T=\Delta H/\Delta S$ |
| + | + | spontaneous above $T=\Delta H/\Delta S$ |

> [!warning] Traps
> - Mixing J and kJ.
> - Forgetting the coefficients in $\Delta S^\circ$.
> - Calling a reaction "spontaneous" when it actually means "fast". Kinetics, not thermodynamics, decides the speed.
