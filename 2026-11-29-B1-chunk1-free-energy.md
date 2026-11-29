# Session notes: Recalls (incl. Block A Q9) + B1 chunk 1, free energy as distance from equilibrium

**Date:** 2026-11-29 · **Theme 0, Block B** · **Unit status after session:** B1 ◐ (chunk 1 done; chunk 2 next) · Block A quiz key chain complete

---

## Recall 1 (C2 part 2b): why 90% on DNA

*Prompt:* In living *E. coli* the lac repressor spends about 90% of its search time on DNA, versus the 50% the simple model calls optimal. Give the reason suggested by the "slides past the operator" finding. *Shape:* "Because in search mode it often fails to ___ at the operator, extra time on DNA gives it more ___ over the operator before it leaves."

- Fog: "fails to **bind** … more **time** over the operator."
- First blank **✓**. More exactly: it fails to *switch into recognition mode*. In search mode it is already bound, just loosely.
- Second blank **half right.** "More time" suggests hovering on the operator. The finding is that it crosses the operator **several separate times**, and each pass is a new try.

```
 one stint on DNA (sliding back and forth):

 ═══════════════════[OPERATOR]═══════════════════
        ──────────────→ pass 1 (misses)
              ←─────────────── pass 2 (misses)
                 ──────────→ pass 3 (switches, binds)
```

- One-step check: a longer stint helps because it (i) sits on the operator longer each pass, or (ii) crosses it more times, more separate tries? → **"ii"** ✓

---

## Recall 2 (Block A quiz, Q9): before vs. after, and where the energy sits

Asked in parts, with the chain-tip diagram given first.

```
DNA POLYMERASE: energy arrives with each new unit

  growing DNA strand                  incoming nucleotide
  ...─C─G─A─[3′ end]          ←       base + P─P─P
            plain chemical                   └──┬──┘
            end, no stored                 triphosphate: the energy
            energy                         for the new bond, carried
                                           by the newcomer


RIBOSOME: energy sits on the growing chain

  growing protein                              incoming amino acid
  ...─Gly─Ala─Ser═[energy-rich link]═tRNA   ←   Leu─tRNA
                  └───────┬────────┘
                  the link joining the chain to its tRNA
                  (made earlier, with ATP, by the synthetase);
                  it is used up when the next bond forms
```

- **(a)** Which machine mainly corrects errors *after* the bond forms? → **"polymerase"** ✓
- **(b)** One step: if the ribosome cut the newest amino acid off just after the bond formed, could the shortened chain still grow? → **"no"** ✓ (the energy-rich link at the tip was used up)
- **Assembly fill-in:** "Polymerase can fix errors after the bond forms because its chain tip carries **no** stored energy; after a cut, the next incoming nucleotide brings its own. The ribosome has to check before the bond forms, because the energy for each new bond is stored on the **tip**, and cutting would throw it away." **✓**
- Links to earlier units: the ribosome's "before" check is A4's kinetic proofreading. Irreversible GTP hydrolysis separates two independent checks, giving error ≈ f₀².
- Research nuance [Zaher & Green 2009, *Nature*]: after a wrong amino acid goes in, later codon reading gets sloppier and the chain tends to be released early. So the ribosome abandons the chain instead of repairing it.
- **Q9 passed** (one-step parts, all first time, diagram first). **Block A quiz key chain complete:** Q1, Q4, Q5, Q8, Q9 all re-tested. The rest (Q2, Q3, Q6, Q7, Q10, Q11) stay in the file for review.

---

## B1 chunk 1: Free energy as distance from equilibrium

**Unit key:** T = absolute temperature in kelvin (K) · k_B = Boltzmann's constant · J = joule · kJ/mol = kilojoules per mole · mole = 6 × 10²³ molecules · R = gas constant (k_B scaled up to per mole) · M = molar (moles per liter) · nM = nanomolar (10⁻⁹ M). At body temperature (310 K), **RT ≈ 2.6 kJ/mol**.

### 0. G = H − TS from the ground up (added after Fog said it was new)

- **H, enthalpy, is basically energy.** H = E + PV. At constant pressure, ΔH is the heat a reaction gives off or takes in. In water the PV part is tiny. ΔH < 0 means heat is released.
- **S, entropy, counts arrangements.** S = k_B ln W, where W = number of microscopic arrangements consistent with what you see.
- **Why they combine:** the second law applies to system + heat bath. Heat q added at temperature T raises entropy by q/T (Clausius).

```
  ┌──────────────────────── heat bath at temperature T ───────────────────┐
  │                                                                       │
  │      ┌────────────┐   heat released, −ΔH                              │
  │      │   system   │ ──────────────────→  bath entropy rises by −ΔH/T  │
  │      │ (reaction) │                                                   │
  │      └────────────┘   system's own entropy changes by ΔS              │
  │                                                                       │
  └───────────────────────────────────────────────────────────────────────┘

   total entropy change = ΔS − ΔH/T        (must be > 0)
   multiply by −T:        ΔH − TΔS  <  0    ←  this combination is ΔG
```

- **G is a bookkeeping device.** It folds the bath's entropy into terms you compute from the system alone. "G goes down" ⇔ "total entropy goes up."
- Two ways to be favorable: lower energy (ΔH < 0) or more arrangements (ΔS > 0). **T sets the exchange rate.** At high T, the system's own entropy term dominates.
- **Link to the Boltzmann factor:** a macrostate made of W microstates of energy E has probability ∝ W e^(−E/k_BT) = e^(S/k_B) e^(−E/k_BT) = **e^(−G/k_BT)**. G is what goes in the Boltzmann factor for a group of states.
- **Folding (A5) as the example:** folded has lower energy (ΔH < 0) but fewer chain arrangements (ΔS < 0). The two nearly cancel, which gives marginal stability. (The hydrophobic effect complicates this, since much of it is water's entropy.)

**Check (one step):** simplified folding picture, ΔH < 0 and ΔS < 0. As T rises, −TΔS grows. At high enough T, does folding (i) stay favorable, or (ii) become unfavorable, so the protein unfolds? → **"ii"** ✓ (heat denaturation: why egg white turns solid and opaque when cooked)

### 1. Why free energy [textbook consensus]

ΔS_total = ΔS_system − ΔH/T = −ΔG/T. A process is spontaneous only if **ΔG < 0**.

### 2. ΔG depends on concentrations [textbook consensus]

For A ⇌ B: **ΔG = ΔG° + RT ln Q**, with **Q = [B]/[A]** (the mass-action ratio). ΔG° is the value at the 1 M reference. At equilibrium ΔG = 0 and Q = K, so K = e^(−ΔG°/RT). Substituting:

  **ΔG = RT ln(Q/K)**

ΔG is the distance from equilibrium on a log scale: **about 6 kJ/mol per factor of 10** at body temperature (RT ln 10 ≈ 5.9).

```
   ΔG (for A → B)
    +│                          ╱
     │   Q > K: too much B    ╱    reaction runs backward (B → A)
     │                      ╱
   0 ┼────────────────────●──────────── ln Q
     │                  ╱  ↑
     │                ╱    Q = K: equilibrium, ΔG = 0
     │   Q < K:     ╱
    −│   too little B: reaction runs forward (A → B)
                     slope = RT
```

The sign of ΔG doesn't fix a reaction as "downhill." It says which side of equilibrium the reaction is on *now*.

**Check (one step):** the cell holds [B]/[A] at 100 times below K (Q/K = 1/100). Is ΔG for A → B (i) negative, (ii) zero, (iii) positive? → **"i"** ✓ (about −12 kJ/mol). If the cell keeps supplying A and removing B, the ratio stays there and the reaction never stops running. That leads into chunk 2.

### 3. K_d is the same idea [consensus]

ΔG°_bind = RT ln(K_d / 1 M). A 1 nM binder sits 9 factors of 10 below the reference, about −53 kJ/mol. The log scale is why K_d values span many orders of magnitude while binding energies stay at tens of kJ/mol.

### 4. Equilibrium is not "nothing happening" [consensus]

At equilibrium, forward and backward rates are equal for **every individual step** (detailed balance). A living cell also has steady concentrations, but it isn't balanced step by step. Matter and energy flow through it. (Chunk 2.)

**Assembly fill-in:** "ΔG = RT ln(Q/K) measures how far a reaction currently is from **equilibrium**, and its sign tells you which **direction** the reaction will run." **✓**

---

## Terms introduced (now in glossary v10)

enthalpy (H) · entropy (S) · Gibbs free energy (G) · second law of thermodynamics · heat bath · standard free energy change (ΔG°) · mass-action ratio (Q) · equilibrium constant (K) · equilibrium · detailed balance · heat denaturation (added to "Denaturation") · binding free energy (added to "Dissociation constant")

---

## Next recall prompts

**Recall 1 (B1 chunk 1, G = H − TS).** Why does a protein unfold when heated? *Answer shape:* fill in: "Because ΔG = ΔH − TΔS, and folding costs the chain ___, the −TΔS term grows with temperature until ΔG for folding turns ___."

<details>
<summary>Answer</summary>

"entropy" (arrangements); "positive." Folding lowers energy (ΔH < 0) but loses chain arrangements (ΔS < 0). The penalty −TΔS is proportional to T, so above some temperature it outweighs ΔH and the unfolded state wins.

</details>

**Recall 2 (B1 chunk 1, ΔG = RT ln(Q/K)).** A reaction A ⇌ B sits with [B]/[A] **1,000 times above** its equilibrium value. *Answer shape:* two words: the sign of ΔG for A → B (positive / negative), then which way the reaction runs (forward / backward).

<details>
<summary>Answer</summary>

"positive, backward." Q/K = 1,000, so ln(Q/K) > 0 and ΔG for A → B is positive (about +18 kJ/mol, three factors of 10). There's too much B, so the reaction runs B → A.

</details>

**Next unit step:** B1 chunk 2: how the cell holds reactions far from equilibrium (ATP held ~10 orders of magnitude from its equilibrium ratio), steady state vs. equilibrium, and Ball on "life is far from equilibrium."
