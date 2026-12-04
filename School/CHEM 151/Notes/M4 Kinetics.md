---
class: "[[CHEM 151]]"
module: 4
tags: [notes, kinetics, rate-laws, arrhenius]
---
# Kinetics (Module 4)
Class: [[CHEM 151]] · Mechanisms: [[M4 Kinetics#Mechanisms|Kinetics]] · Lab: [[Wk 12-13 - Kinetics]] · Problems: [[School/CHEM 151/Final Exam/Cram Problems|Final Cram Problems]] #15–18, 24

## Rates and rate laws
- **Rate** $= -\dfrac{1}{a}\dfrac{\Delta[\text{A}]}{\Delta t} = \dfrac{1}{c}\dfrac{\Delta[\text{C}]}{\Delta t}$ for $a$A → $c$C.
- **Rate law:** rate $= k[\text{A}]^m[\text{B}]^n$. The orders $m$ and $n$ are found **by experiment**, not from the coefficients, except for an elementary step.
- **Overall order** is $m+n$. The **units of $k$** are M$^{1-\text{order}}$ s⁻¹.

## Method of initial rates
1. Pick two runs in which only [A] changes.
2. $(\text{conc ratio})^m = \text{rate ratio}$. A ratio of 2 means first order, 4 means second order, 1 means zero order.
3. Repeat for B.
4. Plug one run into the rate law to get $k$, with its units.

*Example:* doubling A quadruples the rate and doubling B doubles it, so rate $= k[\text{A}]^2[\text{B}]$ and $k = 2.0$ M⁻²s⁻¹.

## Integrated rate laws
![[chem_rate_plots.png]]

| Order | Equation | Linear plot | Slope | $t_{1/2}$ |
|---|---|---|---|---|
| 0 | $[A]=[A]_0-kt$ | [A] vs t | −k | $[A]_0/2k$ |
| 1 | $\ln[A]=\ln[A]_0-kt$ | ln[A] vs t | −k | $0.693/k$ |
| 2 | $1/[A]=1/[A]_0+kt$ | 1/[A] vs t | +k | $1/(k[A]_0)$ |

- **First order:** the half-life is constant. After $n$ half-lives, $(1/2)^n$ remains, so 12.5% left means 3 half-lives.

## Temperature and the Arrhenius equation
![[chem_energy_diagram.png]]
- $k = Ae^{-E_a/RT}$, or $\ln k = -\dfrac{E_a}{R}\cdot\dfrac1T + \ln A$. A plot of ln k vs 1/T has slope $-E_a/R$.
- **Two-point form:** $\ln\dfrac{k_2}{k_1} = \dfrac{E_a}{R}\Big(\dfrac1{T_1}-\dfrac1{T_2}\Big)$. Use R = 8.314 and kelvin.
- *Example:* if $k$ doubles from 300 to 310 K, $E_a = 53.6$ kJ/mol.
- **Collision theory:** a reaction needs enough energy ($\ge E_a$) and the right orientation. Higher $T$ gives an exponentially larger fraction of molecules above $E_a$.
- **Catalysts** provide a path with a lower $E_a$. They speed up both directions and change neither $\Delta H$ nor $K$.

## Measuring rates in the lab
In the H₂O₂ kinetics lab, rate = slope of P vs t (atm/min), and $k$ came from the method of initial rates. See [[Wk 12-13 - Kinetics]].

> [!warning] Traps
> - Taking the orders from the coefficients.
> - Leaving T in °C in the Arrhenius equation.
> - Using the wrong half-life formula for the order.

## Mechanisms
An overall reaction usually happens through several **elementary steps**. The **slowest step (rate-determining step)** sets the rate law. For an elementary step, you *can* read the orders straight from its coefficients.

**Example:** NO₂ + CO → NO + CO₂, from initial-rates data:

| Exp. | [NO₂] | [CO] | Initial rate |
|---|---|---|---|
| 1 | 0.1 | 0.1 | 0.0021 |
| 2 | 0.1 | 0.2 | 0.0021 |
| 3 | 0.2 | 0.1 | 0.0082 |
| 4 | 0.2 | 0.2 | 0.0082 |

- Doubling [CO] doesn't change the rate, so the reaction is zero order in CO.
- Doubling [NO₂] multiplies the rate by 4, so it is second order in NO₂.
- **Rate = k[NO₂]²**

**The mechanism that explains it:**
1. NO₂ + NO₂ → NO₃ + NO (slow)
2. NO₃ + CO → NO₂ + CO₂ (fast)

- The two steps add up to the overall reaction.
- NO₃ is an **intermediate**: it is made in step 1 and used up in step 2.
- The slow step contains no CO, so adding more CO can't speed the reaction up.

**Molecularity** is the number of molecules in an elementary step:
- unimolecular: 1
- bimolecular: 2
- termolecular: 3 (rare)

Real reactions can have many steps. 2H₂ + O₂ → 2H₂O involves at least ten.
