# Session notes: glossary v12 merge, B2 recall + B2 chunk 2 part 2, Michaelis–Menten

**Date:** 2026-12-04 · **Unit:** B2 Enzymes and catalysis · **Status:** B2 ☑

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Housekeeping

Glossary v12 merged at Fog's request (Ch. 9 terms, B2 chunk 1, B2 chunk 2 part 1): 20 new entries, 6 updated, units for h, ‡, bit/nat.

## Recall (from B2 chunk 2 part 1)

S bound by 25 kJ/mol, ‡ by 25 kJ/mol → **"ii" unchanged** ✓ unaided.

---

## B2 chunk 2 part 2 content

**Symbols:** E = free enzyme · S = substrate · ES = enzyme–substrate complex · P = product · [X] = concentration · µM = micromolar (10⁻⁶ mol/L) · v = speed (product per second, as a concentration) · E_T = total enzyme · M⁻¹s⁻¹ = per molar per second.

### 1. Scheme and derivation [consensus]

```
           k_on              k_cat
   E + S  ⇌  ES  ───────►  E + P
           k_off
```

- d[ES]/dt = k_on[E][S] − (k_off + k_cat)[ES] ≈ 0 (quasi-steady state, Briggs & Haldane 1925; timescale separation, ES the fast variable).
- K_M ≡ (k_off + k_cat)/k_on = [E][S]/[ES].
- [E] = E_T − [ES] → **v = k_cat[ES] = V_max[S]/(K_M + [S])**, V_max = k_cat·E_T.
- [S]/(K_M + [S]) = A2's occupancy θ with K_M in place of K_d: fraction of enzyme busy.
- K_M = substrate concentration at half-maximal speed. K_M ≈ K_d when k_cat ≪ k_off.
- Caveat: assumes substrate ≫ enzyme; in cells this sometimes fails.

### 2. Saturation (K_M = 10 µM)

```
 speed (% of V_max)
 100 ┤                                     · · · · · · · · ·  ceiling = V_max
  91 ┤                          ●  [S] = 100 µM (10 × K_M)
  75 ┤              ●  [S] = 30 µM (3 × K_M)
  50 ┤       ●  [S] = 10 µM (= K_M)
  25 ┤   ●  [S] = 3.3 µM
     ┼───┴───┴──────┴──────────┴────────────────►  [S]
```

- High [S]: every enzyme busy; limited by k_cat.
- Low [S]: v ≈ (k_cat/K_M)·E_T·[S], proportional to [S].

### 3. k_cat/K_M and the diffusion ceiling [consensus]

**k_cat/K_M = k_on × k_cat/(k_off + k_cat)** = (binding encounters) × (probability a bound S is converted rather than released; same competing-rates form as ψ in A3).

- ≤ k_on ≤ Smoluchowski limit ~10⁸–10⁹ M⁻¹s⁻¹ (C2).
- **Catalytic perfection** (Albery & Knowles 1976): k_cat ≫ k_off, so k_cat/K_M ≈ k_on, limited only by diffusion. Examples: triosephosphate isomerase, carbonic anhydrase, fumarase (~10⁸); superoxide dismutase (~10⁹, electrostatic steering).
- Median enzyme ~10⁵ (Bar-Even et al. 2011); weak selection once "fast enough" [research].
- **Specificity constant:** competing substrates are converted in the ratio (k_cat/K_M)₁[S₁] : (k_cat/K_M)₂[S₂].
- Partly answers the C2 open thread (why real k_on sits below the ceiling): orientation and small reactive patches cost speed; electrostatic steering wins some back.

```
 k_cat/K_M  (per molar per second, log scale)

  10⁹ ┤ ═══════════ diffusion ceiling (Smoluchowski, C2) ═══════════
      │   ● superoxide dismutase (~10⁹: charges steer substrate in)
  10⁸ ┤   ● triosephosphate isomerase, carbonic anhydrase, fumarase
      │
  10⁶ ┤
  10⁵ ┤   ● median enzyme (Bar-Even et al. 2011)
      │
```

---

## Checks

1. **(one step)** [S] = 100 × K_M, double [S] → **"ii" barely changes** ✓
2. **(one step)** [S] = K_M/100, double [S] → **"i" roughly doubles** ✓
3. **(one step)** k_cat ≫ k_off; can raising k_cat push k_cat/K_M much higher? → **"ii" no** ✓
4. **(assembly, two blanks with option pairs)** "…plentiful, limited by **k_cat**… can never exceed the **binding** rate set by diffusion." ✓ in shape

All first time. B2 complete.

---

## Terms for glossary (pending v13 merge)

- **Michaelis constant (K_M)**: (k_off + k_cat)/k_on; the substrate concentration giving half-maximal speed. ≈ K_d when k_cat ≪ k_off. [consensus]
- **Michaelis–Menten kinetics** (update existing entry): derivation via quasi-steady state; v = V_max[S]/(K_M + [S]) as occupancy × E_T × k_cat; saturation; caveat substrate ≫ enzyme. [consensus]
- **Quasi-steady-state approximation**: setting a fast intermediate's time derivative to zero because it equilibrates much faster than the slow variables change (Briggs & Haldane 1925). A timescale separation. [consensus]
- **k_cat/K_M (specificity constant)**: k_on × probability of conversion rather than release; the low-substrate rate constant; sets preference between competing substrates; capped by diffusion. Median ~10⁵ M⁻¹s⁻¹. [consensus]
- **Catalytic perfection**: k_cat/K_M at the diffusion limit (~10⁸–10⁹ M⁻¹s⁻¹), because almost every binding ends in product (Albery & Knowles 1976). [consensus]
- **Electrostatic steering**: charged surface patches that guide a substrate toward the active site, raising k_on toward or beyond the naive diffusion estimate (e.g. superoxide dismutase). [consensus]

---

## Next recall prompt

**Recall (B2 chunk 2 part 2).** Substrate concentration equals K_M. *Answer shape:* one number: what percentage of V_max is the enzyme running at?

<details>
<summary>Answer</summary>

50%. K_M is by definition the substrate concentration at which half the enzyme is busy: [S]/(K_M + [S]) = 1/2.

</details>

**Next unit step:** per the interleave order, C3 Crowding (what the inside of a cell is really like), which picks up deferred threads: why cytoplasm slows protein diffusion 4–13×, and how other DNA-bound proteins obstruct sliding. Alternative held in reserve: the B1 extension on information thermodynamics (Szilárd engine worked through, proofreading as erasure), slotted "after B2 or with the agency theme."
