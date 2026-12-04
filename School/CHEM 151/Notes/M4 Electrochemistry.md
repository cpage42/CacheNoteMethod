---
class: "[[CHEM 151]]"
module: 4
tags: [notes, electrochemistry, redox, nernst]
---
# Electrochemistry (Module 4)
Class: [[CHEM 151]] · Related: [[M4 Kinetics#Mechanisms|Kinetics]] · Problems: [[School/CHEM 151/Final Exam/Cram Problems|Final Cram Problems]] #13–14, 25

## Redox basics
- **Oxidation is loss** of electrons (the oxidation number goes up). **Reduction is gain** (the number goes down). Mnemonic: OIL RIG.
- The **oxidizing agent** is the species that gets reduced; the **reducing agent** gets oxidized.
- **Oxidation numbers:**
  - Elements: 0.
  - O is −2 (except in peroxides, where it is −1).
  - H is +1 with nonmetals.
  - Everything sums to the species' overall charge.

## Balancing in acid (half-reaction method)
1. Split into half-reactions.
2. Balance the atoms other than O and H.
3. Add H₂O to balance O.
4. Add H⁺ to balance H.
5. Add e⁻ to balance charge.
6. Scale so the electrons are equal in both halves, then add and cancel.

**In base:** add OH⁻ to both sides to neutralize the H⁺ into water.
*Example:* MnO₄⁻ + 5Fe²⁺ + 8H⁺ → Mn²⁺ + 5Fe³⁺ + 4H₂O, with $n=5$.

## Galvanic (voltaic) cells
- **Anode:** oxidation. It is the (−) electrode in a galvanic cell and loses mass.
- **Cathode:** reduction. It is the (+) electrode and gains mass (metal plates out).
- Electrons flow anode → cathode through the wire. Ions in the salt bridge flow to keep each side neutral: anions toward the anode.
- **Cell notation:** anode | anode solution || cathode solution | cathode. *Example:* Zn(s) | Zn²⁺ || Cu²⁺ | Cu(s).
- $E^\circ_{cell} = E^\circ_{cathode} - E^\circ_{anode}$, using reduction potentials **without** flipping signs or multiplying by coefficients. If $E^\circ>0$, the cell is spontaneous.
- **Activity series:** a metal with a more negative $E^\circ$ is more easily oxidized. Mg, Zn and Fe react with acid to release H₂; Cu does not.

## Thermodynamics and concentration
- $\Delta G^\circ = -nFE^\circ$, with $F = 96{,}485$ C/mol.
- $E^\circ = \dfrac{RT}{nF}\ln K$, so $\ln K = \dfrac{nFE^\circ}{RT}$.
- **Nernst equation:** $E = E^\circ - \dfrac{0.0592}{n}\log Q$ at 25 °C.
  - Lowering a product or raising a reactant raises $E$.
  - At equilibrium, $E=0$.
- *Example:* Zn/Ag⁺ has $E^\circ = 1.56$ V. With [Ag⁺] = 0.010 M, $Q = 10^4$ and $E = 1.44$ V.

| Sign of E° | ΔG° | K |
|---|---|---|
| + | − | > 1 (products favored) |
| − | + | < 1 (reactants favored) |
| 0 | 0 | = 1 |

> [!tip] Lab link
> In the Electrochemistry lab (Wk 11), adding NaOH precipitated Cu(OH)₂. That lowered [Cu²⁺], raised $Q$, and dropped the cell voltage, which is exactly what the Nernst equation predicts.
