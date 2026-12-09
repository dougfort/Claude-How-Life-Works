# Session notes: C3 recall + B3 chunk 1, ATP as currency and coupling

**Date:** 2026-12-09 · **Unit:** B3 ATP as currency; coupling reactions · **Status:** B3 ◐ (chunk 1 done)

Tags: **[consensus]** · **[research]** · **[Ball]** (none of Ball's positions came up in this chunk)

Also this session: **glossary v16 merged** (C3 part 2b terms), then **v17** (this chunk's terms). Fog agreed a **standing rule**: every tutoring thread merges its own new terms into the glossary at the end of its session, automatically.

---

## Recall (from C3 chunk 3 part 2b)

Droplet with protein P and RNA R; the cell doubles R.
- (a) P:R makeup changes? → **"i" yes** ✓
- (b) Dilute P must stay fixed? → **"ii" not necessarily** ✓

Both unaided. **C3 recall passed.**

---

## Prerequisite checks (B1)

1. ΔG for A → B is **positive**; which way does net change run? → **"i" A → B** ✗
   - Fog's reason: *"I think of the number line. Positive is left to right."*
   - Correction: ΔG is a **change in height**, not a velocity. Like ΔU for a ball on a hill: ΔU = U(end) − U(start) > 0 means the end is higher, so the ball rolls back. Reactions go toward lower G.
   - Count table (K = 10):

| | B per A | Q/K | ln(Q/K) | ΔG for A → B | What happens |
|---|---|---|---|---|---|
| Too few B | 1 | 1/10 | − | − | A → B |
| Equilibrium | 10 | 1 | 0 | 0 | no net change |
| Too many B | 1,000 | 100 | + | **+** | **B → A** |

   - One-step re-check (positive ΔG: A → B runs, or uphill so reverse runs) → **"ii"** ✓
2. ΔG of combined reactions adds → **"i" familiar** ✓

**Rule:** ΔG < 0 runs as written · ΔG > 0 runs in reverse · ΔG = 0 at equilibrium.

---

## B3 chunk 1 content

**Units and symbols:** kJ/mol = kilojoules per mole · ΔG°′ = standard ΔG at pH 7, all concentrations 1 molar · ATP/ADP = adenosine tri-/diphosphate · Pi = inorganic phosphate · NH3 = ammonia.

### 1. The problem [consensus]
glutamate + NH3 → glutamine, ΔG°′ ≈ **+14** kJ/mol: uphill, runs backward on its own.

### 2. Coupling: free energies add [consensus]
G is a state function, so for reactions forced to happen as one:

  ΔG_total = ΔG₁ + ΔG₂  ⇔  K_total = K₁ × K₂  (from ΔG° = −RT ln K)

```
 G (height, kJ/mol)
  +14 ┤        glutamine (alone: end is higher → runs backward)
      │       ╱
    0 ┤ glutamate + NH3 + ATP   (start)
      │       ╲
  −16 ┤        glutamine + ADP + Pi (coupled: +14 − 30 = −16,
      │                              end is lower → runs)
```

| Step | ΔG°′ (kJ/mol) | K, roughly |
|---|---|---|
| glutamate + NH3 → glutamine | +14 | 10^−2.5 |
| ATP → ADP + Pi | −30 | 10^+5 |
| **Combined** | **−16** | **10^+2.5** |

Each factor of 10 in K ≈ 6 kJ/mol. In cells, ATP hydrolysis is −50 to −60 kJ/mol (B1), worth 9–10 factors of 10.

### 3. The link must be physical [consensus]
Glutamine synthetase couples through a **shared intermediate**:
- glutamate + ATP → glutamyl phosphate + ADP
- glutamyl phosphate + NH3 → glutamine + Pi

ATP is spent only when glutamine is made. Motors and pumps couple mechanically instead. ATP hydrolyzed elsewhere does nothing for the uphill reaction.

### 4. Why ATP is the currency [consensus]
Phosphoryl-transfer ladder (ΔG°′ of removing the phosphate, kJ/mol): phosphoenolpyruvate −62 · 1,3-bisphosphoglycerate −49 · creatine phosphate −43 · **ATP −30** · glucose-6-phosphate −14 · glycerol-3-phosphate −9.
ATP sits mid-ladder: loaded by molecules above (from food breakdown), donates to molecules below.

**Myth:** no "high-energy bond." Breaking bonds costs energy; the −30 belongs to the whole reaction (product stabilization: charge repulsion, resonance, solvation), and in cells mostly to ATP being held far from equilibrium. [consensus that the phrase misleads]

---

## Checks

1. X → Y at +20, coupled via shared intermediate to ATP at −55; combined ΔG sign → **"i" negative** ✓
2. ATP hydrolyzed by a separate enzyme, no shared intermediate; does X → Y run? → **"ii" no** ✓
3. **Assembly** (two blanks, option pairs): "…ΔG values of reactions forced to happen together **add**, and the forcing requires **a physical link such as a shared intermediate**." ✓

All first time. Prerequisite (sign of ΔG) passed with correction.

---

## Terms added to glossary (v17, merged this session)

Coupled reaction (energy coupling) · Glutamine synthetase · High-energy bond (misnomer) · Phosphoryl-transfer potential · Shared (common) intermediate · ATP (updated: why currency).

---

## Next recall prompt

**Recall (B3 chunk 1).** In a cell, P → Q has ΔG = +25 kJ/mol. An enzyme couples it to ATP hydrolysis (−55 kJ/mol) through a shared intermediate.
(a) **Without** the coupling, which way does net change between P and Q run? *Answer shape:* (i) P → Q or (ii) Q → P.
(b) **With** the coupling, which way? *Answer shape:* (i) P → Q or (ii) Q → P.

<details>
<summary>Answer</summary>

(a) (ii) Q → P — positive ΔG means the end (Q) is higher, so net change runs in reverse. (b) (i) P → Q — combined ΔG = +25 − 55 = −30, negative, so the coupled reaction runs as written.

</details>

**Next:** B3 chunk 2 (proposed): how coupling sets ratios (one ATP shifts a ratio by ~10⁹–10¹⁰; spending two ATPs), mechanical coupling in pumps and motors, other carriers (GTP; NADH/NADPH as electron currency), and the cell's ATP budget.
