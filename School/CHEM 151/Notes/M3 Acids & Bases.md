---
class: "[[CHEM 151]]"
module: 3
tags: [notes, acid-base, buffers, titrations]
---
# Acids, Bases, Buffers and Titrations (Module 3)
Class: [[CHEM 151]] · Previous: [[M2 Equilibrium|Equilibrium]] · Worked practice: [[Titrations (Worked)]] · Problems: [[School/CHEM 151/Final Exam/Cram Problems|Final Cram Problems]] #9–12, 23

![[chem_titration.png]]

## Definitions
- A **Brønsted acid** donates H⁺ and a **base** accepts it. Each pair differs by one H⁺: HA/A⁻, NH₄⁺/NH₃.
- $\text{pH} = -\log[\text{H}_3\text{O}^+]$, $\text{pOH} = -\log[\text{OH}^-]$, and pH + pOH = 14 at 25 °C.
- $K_aK_b = K_w = 1.0\times10^{-14}$. The stronger the acid, the weaker its conjugate base.
- **Strong acids** (dissociate 100%): HCl, HBr, HI, HNO₃, H₂SO₄ (first proton), HClO₄. **Strong bases:** group 1 hydroxides, and Ca/Sr/Ba(OH)₂.

## Calculating pH
| Type | Method | Example |
|---|---|---|
| Strong acid | [H⁺] = C | 0.025 M HCl gives pH 1.60 |
| Strong base | [OH⁻] = C × (number of OH) | 0.010 M Ba(OH)₂ gives [OH⁻] = 0.020, pH 12.30 |
| Weak acid | ICE table; $x\approx\sqrt{K_aC}$ (check $x/C<5\%$) | 0.10 M acetic acid gives pH 2.87 |
| Weak base | $x = [\text{OH}^-]\approx\sqrt{K_bC}$ | — |

**Percent ionization** is $x/C\times100$. It increases as the solution is diluted.

## Salts
- Spectator ions (Na⁺, K⁺, Cl⁻, NO₃⁻) are neutral.
- The conjugate base of a weak acid (F⁻, CH₃COO⁻) makes the solution **basic**. Use $K_b = K_w/K_a$.
- The conjugate acid of a weak base (NH₄⁺) makes it **acidic**. Use $K_a = K_w/K_b$.
- *Example:* 0.20 M NaF has $K_b = 1.47\times10^{-11}$, so $[\text{OH}^-] = 1.7\times10^{-6}$ and the pH is 8.23.

## Buffers
- A buffer is a weak acid plus its conjugate base in similar amounts. It resists pH change.
- **Henderson–Hasselbalch:** $\text{pH} = \text{p}K_a + \log\dfrac{[\text{A}^-]}{[\text{HA}]}$. You can use moles instead of molarities, since both are in the same volume.
- **Adding strong acid or base:**
  1. Do the stoichiometry in moles first. OH⁻ + HA → A⁻, and H⁺ + A⁻ → HA.
  2. Then apply Henderson–Hasselbalch.
- **Buffer capacity** is greatest when [A⁻] ≈ [HA], i.e. pH ≈ pKa.

## Titrations
**Strong acid with strong base:** the pH is 7 at equivalence.
**Weak acid with strong base:** the five checkpoints are
1. **0 mL:** weak-acid pH.
2. **Buffer region:** use Henderson–Hasselbalch.
3. **Half-equivalence:** pH = pKa. This is how you read $K_a$ off a curve.
4. **Equivalence:** only A⁻ remains, so find the pH from $K_b$ using the **total volume**. It comes out above 7.
5. **Past equivalence:** the excess OH⁻ ÷ total volume sets the pH.

**Equivalence volume:** $M_aV_a = M_bV_b$ (for 1:1 reactions).
**Indicators:** choose one whose color change (around its pKa) falls in the steep part of the curve. Phenolphthalein works for weak acid with strong base.

> [!warning] Traps
> - Using the initial volume at equivalence.
> - Using Henderson–Hasselbalch at equivalence, where there's no HA left.
> - Forgetting the 2 in Ba(OH)₂.
