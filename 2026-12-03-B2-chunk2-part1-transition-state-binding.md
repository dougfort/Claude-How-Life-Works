# Session notes: B2 recall + B2 chunk 2 part 1, transition-state binding

**Date:** 2026-12-03 · **Unit:** B2 Enzymes and catalysis · **Status:** B2 ◐ (chunk 1 done; chunk 2 part 1 done; part 2 Michaelis–Menten next)

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Recall (from B2 chunk 1)

An enzyme speeds A → B a thousandfold; what happens to B → A? (i) also a thousandfold, (ii) by less, (iii) unchanged → **"i"** ✓ unaided. The rate-vs.-direction slip from 2 December did not recur.

---

## B2 chunk 2 part 1 content

**Units and symbols:** kJ/mol = kilojoules per mole · S = substrate · ‡ = transition state · E = enzyme · ES = enzyme–substrate complex · E‡ = enzyme holding the transition state · K_S, K_T = dissociation constants for S and ‡ (concentration at half occupancy; smaller = tighter) · k_cat = catalyzed rate constant · k_uncat = uncatalyzed rate constant.

### 1. Binding the substrate alone does nothing [consensus]
Binding releases free energy and lowers whatever is bound. If S and ‡ are bound equally well, both drop by the same amount and the climb is unchanged (same "absolute climb" rule as chunk 1).

```
 kJ/mol      no enzyme       enzyme binds S and ‡       enzyme binds ‡ MORE
                             equally (by 20 each)       (S by 20, ‡ by 54)

   80 ──     ‡
   60 ──                     E‡
   26 ──                                                E‡
    0 ──     S
  −20 ──                     ES                         ES

 climb:      80              80  (no change)            46  (34 shorter)
```

### 2. Pauling's transition-state binding (1946–48) [consensus]
The pocket fits ‡ better than S. Extra binding of ‡ over S = how much the climb shrinks.

Thermodynamic cycle: **k_cat / k_uncat ≈ K_S / K_T**. The speed-up equals how many times more tightly ‡ is held than S.

OMP decarboxylase: 10¹⁷ speed-up → K_T ≈ 10⁻²⁴ molar (Wolfenden), a "virtual" affinity because ‡ lasts ~10⁻¹³ seconds.

### 3. Evidence: transition-state analogs [consensus]
Stable mimics of ‡ often bind 10³–10⁶× more tightly than substrate. Drug design: oseltamivir (Tamiflu) was designed as a transition-state analog for influenza neuraminidase.

### 4. How the pocket does it [active research]
Warshel: electrostatic preorganization (the enzyme's charges are pre-arranged for ‡'s charge pattern, so no solvent reorganization is needed) is the main factor. Claims that protein dynamics actively drive barrier crossing are disputed. Revisit.

### 5. Ground-state trap [consensus]
If S is bound more tightly than ‡ (S by 30, ‡ by 20), the climb grows (80 → 90, ~6× slower than uncatalyzed). Enzymes aren't selected for maximal substrate affinity.

---

## Checks

1. **(one step)** S by 30, ‡ by 30 → climb? → **"ii" unchanged** ✓
2. **(one step)** S by 30, ‡ by 20 → climb? → **"iii" longer by 10** ✓
3. **(assembly, two blanks with option pairs)** "…binds the **transition state** more tightly than the substrate. The speed-up is set by the **difference** in binding strength…" ✓ in shape

All first time. Number ladder given *before* the checks (per the 2 December rule for energy landscapes) → no errors.

---

## Terms for glossary (add to the pending v12 merge)

- **Transition-state binding (Pauling)**: Enzymes speed reactions by binding the transition state more tightly than the substrate; rate enhancement ≈ K_S/K_T. [consensus]
- **Transition-state analog**: Stable molecule shaped like a reaction's transition state; binds the enzyme very tightly; used as inhibitors and drugs (e.g. oseltamivir). [consensus]
- **k_cat**: Rate constant for the catalyzed chemical step (turnovers per second per enzyme with substrate bound). [consensus]
- **Ground-state trap**: Binding the substrate more tightly than the transition state lengthens the climb and slows the reaction. [consensus]
- **Electrostatic preorganization**: Warshel's account of how enzymes stabilize ‡: charges already arranged to match it. [active research]

---

## Next recall prompt

**Recall (B2 chunk 2 part 1).** An enzyme binds S by 25 kJ/mol and the transition state by 25 kJ/mol. *Answer shape:* one choice: the reaction is (i) faster, (ii) unchanged, (iii) slower.

<details>
<summary>Answer</summary>

(ii). Both ends of the climb drop by 25, so the climb is unchanged. Speed-up needs *extra* binding of the transition state over the substrate.

</details>

**Next unit step:** B2 chunk 2 part 2, Michaelis–Menten kinetics (E + S ⇌ ES → E + P, saturation, K_M and k_cat/K_M). Prerequisite in hand: simple rate equations (C1), occupancy θ = [S]/([S] + K) (A2).
