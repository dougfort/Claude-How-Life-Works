# Session notes: B4 recall + B5, ATP synthase and chemiosmosis

**Dates:** 2026-12-16 to 12-17 · **Unit:** B5 Chemiosmosis in depth · **Status:** B5 ☑ (unit complete, one chunk)

Tags: **[consensus]** · **[research]** · **[Ball]** (no Ball positions came up)

Glossary **v23 merged** this session (standing rule).

Pacing used throughout: one new named part per message, everyday picture first, "sure/guess" with every answer.

---

## Recall (from B4 chunk 2)

Staircase stopped by a drug (kitchen: dishwasher breaks). (a) first second, ATP synthase keeps going → **"i"** ✓; (b) minutes later, cycle has stopped (NAD⁺ out) → **"i"** ✓. Both **sure**. Fixes the B4 check 8 ✗.

---

## 1. Water mill (picture only)

Pump lifts water to a reservoir; the only way down is a wheel with 10 buckets per turn; 3 cams on the axle → 3 widgets per turn. Energy comes from the water's height; counts are fixed.

```
   reservoir (high)
        │ water
     ┌──○──┐   wheel: 10 buckets → 1 turn
     └──┼──┘
        │ axle
   [ press ]   3 cams → 3 widgets per turn
   pond (low)
```

**Check 1.** Buckets per widget: (i) ≈ 3.3 → **"i" sure** ✓

## 2. Mapping to the cell [consensus]

| Mill | Mitochondrion |
|---|---|
| pump | electron staircase (B4) |
| water | protons (H⁺) |
| reservoir | intermembrane space (many H⁺) |
| pond | matrix (few H⁺) |
| wheel + axle + press | ATP synthase |
| two parts snapped | ADP + phosphate → ATP |
| buckets per turn | protons per turn (c-ring size) |
| cams per turn | ATP per turn: always 3 |

Rotation seen directly: Noji et al. 1997 (fluorescent filament on the shaft). Ring size varies by species:

| Organism | H⁺ per turn | ATP per turn | H⁺ per ATP |
|---|---|---|---|
| yeast | 10 | 3 | ≈ 3.3 |
| human / cow | 8 | 3 | ≈ 2.7 |

**Check 2.** 24 protons each, which makes more ATP: (i) human (9 vs. ≈ 7) → **"i" sure** ✓

## 3. Proton-motive force [consensus]

Two stacked blocks that add: voltage (≈ 160 mV, outside positive) + concentration (≈ 0.7 pH × 60 mV ≈ 40 mV). Total ≈ 200 mV.

**Δp = Δψ + 60 mV × ΔpH** (both counted as pushes inward; the 60 is the C4 Nernst factor, RT ln10 / F at body temperature).

**Check 3.** Voltage block cancelled, ΔpH unchanged → (i) ≈ 40 mV → **"i" sure** ✓

## 4. Energy budget [consensus; efficiency debated, research]

Energy per proton = F × Δp = 96.5 × 0.2 ≈ 19 kJ/mol. Cost of ATP in the cell ≈ 50 kJ/mol (held far from equilibrium, B3).

| Push | per proton | × 2.7 | ATP cost |
|---|---|---|---|
| 200 mV | 19 | ≈ 51 | 50 |
| 150 mV | 14.5 | ≈ 39 | 50 |

Near the thermodynamic minimum proton count; exact efficiency debated because measured Δp and ATP cost vary.

**Check 4.** At 150 mV can it still make ATP? → **"ii" guess** ✓ (right, but a guess).
- Seesaw picture: protons' 39 vs. ATP's 50; each side pushes down by the energy it releases.
- **Check 4b.** Which side goes down → (ii) ATP side: ATP split, protons pumped out → **"ii" sure** ✓.
- Fog: "I said guess because I wasn't perfectly sure. I can't picture this kind of system very well."

**Reversibility [consensus].** ATP synthase runs backward as a proton pump when Δp is too low; some bacteria use this to keep a gradient. Mitochondria have a small inhibitor protein (IF1) that blocks the reverse run when the gradient collapses (e.g. no O₂).

## 5. The rotor: c-ring [consensus; exact rotation mechanism, research]

Picture: carousel set in an oily wall; passengers board from a high platform and step off onto a low one; a seat can pass through the oil only when occupied.

Cell: ring of 8 c-subunits (humans) in the membrane, each with one proton-binding site. An empty site is negatively charged and can't enter the oily membrane (Born energy, C4). Protons board from outside through one half-channel and step off into the matrix through another.

```
   view from above
              outside (many H⁺)
                   ↓ board
             ┌──── gate ────┐
          ●  ○              ●
        ●       c-ring        ●     ● = seat with a proton
          ●                 ●       ○ = empty seat
             ●    ●    ●
                   ↑ step off
              matrix (few H⁺)
```

Direction: thermal jiggling + loading on the crowded side and unloading on the sparse side → net one-way rotation. Two half-channels: [consensus]. How jiggling becomes steady rotation (Brownian ratchet vs. power stroke details): [research]. (This fuller explanation was given after the assembly; see below.)

**Check 5.** No protons outside; can the seat enter the oil? → **"ii" sure** ✓

## 6. The head: binding change [consensus]

Picture: three presses bolted in a ring around a bent crank; each cycles open → loose → tight; each ⅓ turn every press advances one step; one turn → 3 widgets.

Cell: the head (F₁) holds three ATP-making sites, kept still by an arm anchored in the membrane. The bent axle (γ) changes each site's shape in turn. Boyer's binding-change model; Walker's structure 1994; Nobel 1997.

```
            [ O ]   open: ADP + Pi in, ATP out
           /     \
         /   ⟳    \
    [ T ] ──────── [ L ]
   tight: makes ATP   loose: holds ADP + Pi
   each ⅓ turn:  O → L → T → O
```

**Check 6.** After ⅓ turn the tight site is → (i) open, releasing ATP → **"i" sure** ✓

## 7. Where the energy goes [consensus]

Inside the tight site, ADP + Pi ⇌ ATP is near equilibrium (Boyer's oxygen-isotope exchange). The rotation's energy pays for opening the site to release ATP and take in fresh ADP. Link to B2: binding energy pays for chemistry.

| Step | Cost (kJ/mol) |
|---|---|
| join, inside tight site | ≈ 0 |
| release ATP into the cell | ≈ 50 |

**Check 7.** Energy mainly pays for → (ii) releasing ATP → **"ii" sure** ✓

## Assembly

"Protons turn the c-ring because (a) [1 wind on a sail / 2 seat enters oil only after a proton cancels its charge]; each turn makes 3 ATP because (b) [1 bent axle moves each of the three head sites through open, loose, tight / 2 c-ring has three seats]." → **"2, 1" guess** ✓, Fog: "the question is ambiguous to me."

- Fog's reason: couldn't parse "the bent axle **moves** each of the three head sites" (Claude's wording error: "moves" suggests the sites travel, but the head is held still and only their shape changes). Better: "the turning axle squeezes each of the three fixed sites in turn, changing its shape open → loose → tight."
- Claude also flagged that (a) option 2 explains why the ring can't turn without protons, not why it turns one way; added the load-on-one-side, unload-on-the-other explanation.

**Result:** recall ✓ ✓; checks ✓ ✓ ✓, ✓ (guess) → seesaw → ✓ (sure), ✓ ✓ ✓; assembly ✓ (guess, wording flaw). **B5 ☑.**

---

## Teaching lessons from this session

- The B4 pacing rules (one named part per message, picture first, sure/guess) worked: every check right, mostly "sure."
- **Energy comparisons** (is the push enough?) are where guessing returned. A seesaw picture (each side pushes down by the energy it releases) made it sure at once. Use the seesaw for any coupled-energy comparison.
- **Word choice in options:** "moves" for a shape change was ambiguous. When a part is fixed in place, say "changes the shape of," never "moves."
- **"Because" options** should give the full cause; a necessary condition alone (no protons → no turning) leaves the direction unexplained.

---

## Terms added to glossary (v23, merged this session)

New: Binding-change mechanism · c-ring · F₁ head (F₁ / F₀) · IF1 (inhibitory factor 1).
Updated: ATP synthase (stoichiometry, reversibility, rotation seen) · Proton gradient (proton-motive force) (Δp formula, energy per proton).

---

## Next recall prompt

**Recall (B5).** A mutant human ATP synthase has a c-ring with 10 seats instead of 8. The head is unchanged.
(a) ATP made per full turn: (i) still 3, or (ii) more than 3
(b) Protons needed per ATP: (i) fewer than before, or (ii) more than before

Answer shape: one roman numeral each, plus "sure" or "guess."

<details>
<summary>Answer</summary>

(a) (i) — the head's three sites set 3 ATP per turn, whatever the ring size. (b) (ii) — 10 ÷ 3 ≈ 3.3 protons per ATP instead of 8 ÷ 3 ≈ 2.7. (Bonus: with more protons per ATP, each proton needs less push: 50 ÷ 3.3 ≈ 15 kJ/mol, about 155 mV instead of about 195 mV for the human ring.)

</details>

**Next:** Fog's choice. Per the study plan, candidates are B6 (Lane: energy and the origin of complex cells) or C5 (compartments and the cytoskeleton).
