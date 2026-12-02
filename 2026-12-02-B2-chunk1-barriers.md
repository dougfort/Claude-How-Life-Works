# Session notes: B1 recalls + B2 chunk 1, barriers and what a catalyst changes

**Date:** 2026-12-02 (several sittings) · **Unit:** B2 Enzymes and catalysis · **Status:** B2 ◐ (chunk 1 done)

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Recalls (from B1)

**Recall 1 (re-test of Q orientation and direction).** A ⇌ B, Q = [B]/[A], Q/K = 1/1,000. Asked in two one-step parts.
- (a) Which species is in excess? → **"A"** ✓
- (b) Which direction does it run? → **"forward"** ✓

Both unaided. The ratio-orientation slip from 30 November did not recur.

**Recall 2 (steady state vs. equilibrium).** Fill-in → **"equal," "flow"** ✓ unaided, in shape.

---

## Prerequisite check

Asked whether the Arrhenius/Kramers barrier-rate law was familiar → **"heard of it but rusty."** Rebuilt from the Boltzmann factor (following the 29 November rule: name prerequisites before introducing a formalism).

---

## B2 chunk 1 content

**Symbols:** k_B = Boltzmann's constant · T = temperature (kelvin) · R = gas constant (per-mole k_B; RT ≈ 2.5 kJ/mol at body temperature) · h = Planck's constant · ‡ = transition state · ΔG‡ = barrier height (free energy).

### 1. Transition state [consensus]
Going from A to B passes through a high-energy arrangement (bonds half-broken, half-formed): the transition state ‡, the top of the hill.

```
 free
 energy            ‡             ‡  = top of the hill, no enzyme
   ▲              / \
   │             /   \
   │            /  ‡' \          ‡' = top of the hill, with enzyme
   │           /  / \  \
   │   A ─────'--'   '--'──.
   │                        '──── B
   └──────────────────────────────────► reaction progress

   forward climb  (A → B):  from A up to the peak
   backward climb (B → A):  from B up to the peak  (B lower → taller climb)
   ΔG for A → B:            A down to B — the same with or without enzyme
```

### 2. Rate law [consensus]
Rate = (tries per second) × (fraction of tries reaching the top).
- Fraction at top = Boltzmann factor e^(−ΔG‡/RT).
- Tries per second ≈ k_BT/h ≈ 6 × 10¹² per second (Eyring, transition-state theory, 1935).
- **k = (k_BT/h) · e^(−ΔG‡/RT).** Arrhenius = the empirical form; Kramers adds solvent friction (smaller prefactor, same exponential).
- **~5.7 kJ/mol of barrier ↔ factor of 10 in rate**: the same exchange rate as B1's ~6 kJ/mol per factor of 10, because both come from the Boltzmann factor.

### 3. Size of enzyme effects [consensus]
Wolfenden: orotidine 5′-monophosphate (OMP) decarboxylation, uncatalyzed half-life ~78 million years; with its enzyme, milliseconds → ~10¹⁷ speed-up ≈ 17 × 5.7 ≈ 97 kJ/mol of barrier removed.

### 4. What a catalyst can't change [consensus]
The enzyme lowers the peak only; A and B stay where they are.
- ΔG unchanged → direction unchanged.
- One peak, crossed by both directions → both climbs shrink by the same amount → both rates speed up by the same factor → K = k_forward/k_backward unchanged.
- **ΔG sets the direction; the enzyme sets the speed.**

Worked numbers (made-up, round):

```
 kJ/mol
   80 ── ‡   peak, no enzyme
   46 ── ‡'  peak, with enzyme  (dropped by 34 ≈ 6 factors of 10)
    0 ── A
  −20 ── B

                      no enzyme   with enzyme   change
 forward  A → peak      80           46         34 shorter
 backward B → peak     100           66         34 shorter
```

Because the rate goes as e^(−climb/RT), what matters is the **absolute** drop in the climb, not the fractional drop.

---

## Checks

**1.** Enzyme speeds A → B a millionfold; what about B → A? (i) same millionfold, (ii) less, (iii) not at all → **"iii"** ✗. Correct: (i). Claude's guess (not confirmed by Fog): "reverse reaction faster" read as "reaction now runs backward." Separated **net direction** (unchanged, set by ΔG) from **reverse rate** (×10⁶).

**2 (one step).** Going from B back to A, which peak is climbed? (i) same, (ii) different → **"i"** ✓

**3 (one step).** Peak drops 34 kJ/mol; how much shorter is the backward climb? (i) 34, (ii) less than 34, (iii) none → **"ii"** ✗. Correct: (i). Number ladder given. Claude's guess (not confirmed): thinking in fractions (34/100 vs. 34/80).

**4 (one step).** In e^(−climb/RT), what sets the speed-up? (i) absolute drop, (ii) fraction removed → **"i"** ✓

**5 (assembly fill-in).** "…both climbs shrink by the **same** amount… K **stays the same**." ✓ in shape.

Chunk 1 passed with correction.

---

## Terms for glossary (add to the pending v12 merge)

- **Transition state (‡)** — The highest-free-energy arrangement on the path from reactant to product (bonds half-broken, half-formed); the top of the barrier. [consensus]
- **Activation barrier (ΔG‡, E_a)** — Free-energy height of the transition state above the starting state. Rate falls as e^(−ΔG‡/RT); ~5.7 kJ/mol per factor of 10. [consensus]
- **Eyring equation** — k = (k_BT/h) e^(−ΔG‡/RT); the transition-state-theory rate, with prefactor ≈ 6 × 10¹² per second at room temperature. [consensus]
- **Arrhenius law** — Empirical rate law k = A e^(−E_a/RT). [consensus]
- **Kramers rate** — Barrier-crossing rate for a particle in a viscous medium; friction lowers the prefactor, the exponential is unchanged. [consensus]
- **Catalyst** — Lowers the barrier without changing the start and end states; speeds forward and backward rates by the same factor, so K and ΔG are unchanged. [consensus]
- **Rate enhancement** — Catalyzed rate ÷ uncatalyzed rate; up to ~10¹⁷ (OMP decarboxylase, Wolfenden). [consensus]

---

## Next recall prompt

**Recall (B2 chunk 1).** An enzyme speeds A → B a thousandfold. *Answer shape:* one choice: what happens to the rate of B → A? (i) also a thousandfold faster, (ii) faster by less, (iii) unchanged.

<details>
<summary>Answer</summary>

(i). The enzyme lowers the single peak both directions cross, so both climbs shrink by the same amount and both rates rise by the same factor. K, and so the direction, is unchanged.

</details>

**Next unit step:** B2 chunk 2: how enzymes lower the barrier (Pauling: bind the transition state more tightly than the substrate), then Michaelis–Menten kinetics. Prerequisite already in hand: simple rate equations (C1).
