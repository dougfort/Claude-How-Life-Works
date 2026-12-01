# Session notes: Recalls + B1 chunk 2, how the cell holds reactions far from equilibrium

**Date:** 2026-11-30 · **Theme 0, Block B** · **Unit status after session:** B1 ☑ (complete)

---

## Recall 1 (B1 chunk 1): why heat unfolds a protein

*Prompt:* Folding releases heat (ΔH < 0) and cuts down the shapes the chain can take (ΔS < 0). *Shape:* fill in: "Because ΔG = ΔH − TΔS, and folding costs the chain ___, the −TΔS term grows with temperature until ΔG for folding turns ___."

- Fog: "costs the chain **energy** … turns **positive**."
- Second blank **✓**. First blank **✗**: folding *releases* energy (ΔH < 0), which favors folding. What it costs is **entropy** (arrangements).
- Why it matters: only one term is multiplied by T, so the cost has to sit there for heating to tip the balance.

```
  ΔG(folding) = ΔH  −  T·ΔS
                 │        │
                 │        └─ ΔS < 0 (fewer shapes), so −TΔS is positive:
                 │           a penalty, and it grows as T rises
                 │
                 └─ ΔH < 0 (heat released): favors folding,
                    roughly fixed as T rises

  low T:  the ΔH gain wins       → ΔG < 0 → folded
  high T: the −TΔS penalty wins  → ΔG > 0 → unfolded
```

- One-step check: which quantity is multiplied by temperature? → **"ΔS"** ✓
- **Passed with correction.**

---

## Recall 2 (B1 chunk 1): which way does a reaction run?

*Prompt:* For A ⇌ B, Q = [B]/[A], and ΔG = RT ln(Q/K). The cell holds Q/K = 1,000. *Shape:* the sign of ΔG for A → B, then the direction (forward / backward).

- Fog: "positive, forward." Sign **✓**, direction **✗**.
- A positive ΔG for A → B means that direction is uphill. The reverse, B → A, has negative ΔG and is the one that runs. Physically: too much B, so B converts back to A until Q falls to K.

```
   [B]/[A] on a log scale

   ──────●──────────────────────────────●──────────→
         K                             Q = 1,000 × K
     equilibrium                  where the cell is now
                                  (too much B)

              ←──────────────────────────
              the reaction runs this way: B → A
```

- One-step check: a positive ΔG for A → B means (i) A → B runs on its own, or (ii) it doesn't and B → A does? → **"ii"** ✓
- Fill-in "too much ___ … runs ___" → **"energy … on its own"**. Second half right in meaning. First blank ✗: it wanted a letter.
- Q and K are **concentration ratios**, not energies. Energy enters only through ΔG and RT:

```
   ΔG  =  RT  ·  ln( Q / K )
   └┬┘    └┬┘        └──┬──┘
  energy  energy    a pure number: the concentration ratio [B]/[A]
  (kJ/mol) scale    now, divided by its equilibrium value
```

- One-step check: Q is a ratio of what? → **"concentrations"** ✓
- Fill-in again → **"A, backward."** Backward ✓, letter ✗.
- Counting picture: Q = [B]/[A] = 1,000 B molecules / 1 A molecule. Big ratio = big top number = a lot of B.
- One-step check: very large Q means a lot of A or B? → **"B"** ✓
- **Passed with correction.** Chain: too much **B**, ΔG for A → B positive, reaction runs **backward**.

**Pattern from today's recalls:** twice, "energy" went into a blank that wanted something else (entropy; the letter B). Thermodynamics makes everything look like energy because G, H and TS share energy units. Keep separate: ΔH = heat; ΔS = count of arrangements; Q and K = concentration ratios; ΔG = where they all get converted into one energy number. Also: which species sits on top of Q needs checking.

---

## B1 chunk 2, part 1: ATP held far from equilibrium; steady state vs. equilibrium

**Unit key:** M = molar (moles per liter) · mM = millimolar (10⁻³ M) · µM = micromolar (10⁻⁶ M) · kJ/mol = kilojoules per mole · RT ≈ 2.6 kJ/mol at body temperature · one factor of 10 in Q/K ≈ 6 kJ/mol.

### 1. ATP hydrolysis as a reaction [textbook consensus]

ATP + water ⇌ ADP + Pi (ATP = adenosine triphosphate; ADP = adenosine diphosphate; Pi = inorganic phosphate).

General rule for Q: **products multiplied on top, reactants on the bottom.**

  Q = [ADP]·[Pi] / [ATP]

(Water is left out because its concentration barely changes. Each concentration is measured relative to 1 M, so Q is a pure number.)

### 2. Where the cell holds it [textbook consensus]

- Equilibrium: ΔG° ≈ −30 kJ/mol, so K ≈ 10⁵. At equilibrium, almost all ATP would have split.
- In cells: ATP a few mM, free ADP tens of µM, Pi a few mM → Q ≈ 10⁻⁵ to 10⁻⁴.
- **Q/K ≈ 10⁻¹⁰ to 10⁻⁹:** about 9–10 factors of 10 short of equilibrium, on the "too little product" side.
- ΔG = RT ln(Q/K) ≈ **−50 to −60 kJ/mol**, almost twice the standard value. Most of the push comes from where the concentrations sit.

```
   Q/K for ATP → ADP + Pi, log scale (each tick = factor of 10)

   10⁻¹⁰                                                1
     ●──┼──┼──┼──┼──┼──┼──┼──┼──┼───────────────────────●
     ↑                                                  ↑
   where the cell                                 equilibrium
   holds it                                       (ΔG = 0, no push)
   ΔG ≈ −55 kJ/mol

   ──────────────────────────────────→  left alone, Q climbs
                                         toward K and the push fades
```

### 3. Steady state is not equilibrium [textbook consensus]

```
   EQUILIBRIUM: closed tank                STEADY STATE: tank with tap and drain

     ┌──────────┐                            tap (respiration makes ATP)
     │          │                                 │  ↓↓↓
     │~~~~~~~~~~│  level steady because           ┌──────────┐
     │  water   │  nothing is flowing             │~~~~~~~~~~│  level steady because
     │          │  (every step balanced           │  water   │  inflow = outflow
     └──────────┘   in both directions)           └────┬─────┘
                                                       │ ↓↓↓
                                                  drain (the cell uses ATP)
```

- **Equilibrium:** detailed balance, no net flow, no work available.
- **Steady state:** constant net flow through the system. ATP made by respiration and used by everything at equal rates. A person makes and uses roughly their body weight in ATP per day.
- **Math:** a *non-equilibrium steady state*: d[ATP]/dt = (synthesis) − (use) = 0, but net flux J ≠ 0 through the cycle. Free energy is dissipated as heat at rate J × |ΔG|. At equilibrium J = 0 and ΔG = 0.

**Check (one step):** ATP production stops, use continues. Does Q/K (i) rise toward 1, ΔG shrinking toward zero, or (ii) stay near 10⁻¹⁰? → **"i"** ✓. ATP falls, ADP and Pi build up, Q climbs to K. Cyanide works this way: it blocks the last step of respiration, the tap closes, and cells run down within minutes.

**Assembly fill-in:** "A living cell holds ATP far from equilibrium as a **steady** state: ATP is made and used at equal rates, so its level stays constant while a net **flow** runs through the system." ✓

---

## B1 chunk 2, part 2: "life is far from equilibrium": what it says, what it buys, and Ball

### 1. The slogan [textbook consensus]

- A cell is a non-equilibrium steady state: free energy flows in (food, light), leaves as heat, and keeps reactions parked far from K. Flow stops → slide to equilibrium → death.
- Schrödinger, *What Is Life?* (1944): organisms "feed on negative entropy." Modern version: they take in **free energy** and export entropy as heat.
- **Necessary, not sufficient.** A candle flame, a hurricane, and heated oil forming convection cells are also steady states held far from equilibrium by a through-flow.

### 2. What it buys: accuracy [consensus; Hopfield 1974]

- At equilibrium, right and wrong occupy a site in proportion to their Boltzmann factors: error floor **f₀ = e^(−ΔΔG/RT)** (ΔΔG = right-vs-wrong binding-energy difference).
- **At equilibrium, adding steps can't beat f₀.** Every step is balanced forward and backward (detailed balance), so it adds no new discrimination.
- Kinetic proofreading reaches f₀² only with an **irreversible step** between two checks. On the ribosome that is GTP hydrolysis (GTP = guanosine triphosphate), which works only because the cell holds GTP far from equilibrium. Accuracy is paid for in dissipated free energy.

```
   AT EQUILIBRIUM                       FAR FROM EQUILIBRIUM

   binding ⇄ check ⇄ accept             binding ⇄ check₁ ──GTP→ADP──→ check₂ → accept
   every step reversible and                              (one-way step:
   balanced                                                no going back)
   error ≥ f₀                           error ≈ f₀ × f₀ = f₀²
   costs nothing                        costs one GTP per check
```

### 3. Research frontier [active research, disputed]

- Does thermodynamics *explain* life or only constrain it? Ball's 2017 *Quanta* article ("How Life (and Death) Spring From Disorder") describes the debate. The best-known proposal is Jeremy England's "dissipation-driven adaptation": lifelike organization as a consequence of driven systems absorbing and dissipating energy.
- Not consensus. Critics: dissipating a lot of energy is generic (flames do it) and doesn't pick out biology's specific organized structures.

### 4. Ball's move [his interpretation]

- Ball defines agency as the capacity to make goal-directed changes to oneself and one's environment, and argues organisms have it. Being far from equilibrium is the physical precondition: an agent needs free energy to spend.
- **Claude's assessment:** sound as far as it goes, but it's only a necessary condition (a flame meets it). What separates an agent from a flame has to be something extra, such as using information to steer where the free energy goes. That needs later biology (signaling networks, Theme 3), not thermodynamics alone.
- **Book lookup (open):** not yet confirmed how much the book itself says about thermodynamics. Agency material is concentrated in Chapter 9, "Agency." Candidate terms: equilibrium, Schrödinger, negative entropy, free energy, dissipation, England, semantic information. Plain-words idea: "living things must use an energy flow to keep themselves going, and that's what makes them able to act." He may touch it only briefly.

**Check (one step):** does being far from equilibrium, by itself, distinguish living from non-living? → **"no"** ✓

**Check (one step):** with every step reversible and balanced, can adding more check steps push error below f₀? → **"no"** ✓

**Assembly fill-in:** "Kinetic proofreading beats the equilibrium error floor only because it uses an **irreversible** step, such as GTP hydrolysis, and that works only because the cell holds GTP far from **equilibrium**." ✓

**B1 ☑.**

---

## Terms introduced (now in glossary v11)

steady state (non-equilibrium steady state) · negative entropy (Schrödinger) · dissipation-driven adaptation · agency [Ball] · ADP / Pi (in ATP entry) · multi-species mass-action ratio (added to "Mass-action ratio") · equilibrium accuracy floor (added to "Kinetic proofreading") · ATP in-cell numbers (updated "ATP")

---

## Next recall prompts

**Recall 1 (re-test of Q orientation and direction).** For A ⇌ B, Q = [B]/[A]. The cell holds Q at **1,000 times below** K (Q/K = 1/1,000). *Answer shape:* two words: which there is too much of (**A** or **B**), then which way the reaction runs (**forward** or **backward**).

<details>
<summary>Answer</summary>

"A, forward." A small Q = [B]/[A] means the bottom number is large relative to the top: too much A (too little B). ΔG for A → B = RT ln(1/1,000) is negative (about −18 kJ/mol), so A → B runs forward.

</details>

**Recall 2 (B1 chunk 2, steady state vs. equilibrium).** A cell's ATP level and a closed flask at equilibrium both have unchanging concentrations. *Answer shape:* fill in: "In the flask, concentrations stay constant because every step runs forward and backward at ___ rates; in the cell, they stay constant because ATP is made and used at equal rates, with a net ___ running through."

<details>
<summary>Answer</summary>

"equal"; "flow" (or "flux"). Equilibrium = detailed balance, no net flow, ΔG = 0. Steady state = net flux J ≠ 0 through the cycle, ΔG ≈ −55 kJ/mol held by the flow.

</details>

**Next unit step:** B2: Enzymes and catalysis (barriers, transition states, Michaelis–Menten).
