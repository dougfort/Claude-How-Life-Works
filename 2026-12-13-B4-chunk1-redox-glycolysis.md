# Session notes: C4 recall + B4 chunk 1, redox, the respiration budget, glycolysis

**Date:** 2026-12-13 · **Unit:** B4 Glycolysis and respiration: overview · **Status:** B4 ◐ (chunk 1 done; chunk 2 next)

Tags: **[consensus]** · **[research]** · **[Ball]** (no Ball positions came up)

Glossary **v21 merged** this session (standing rule).

Units: kJ/mol = kilojoules per mole; V = volt; F ≈ 96.5 kJ/mol per volt (Faraday constant).

---

## Recall (from C4 chunk 2)

Na⁺/K⁺ pump blocked in a gut cell. (a) First few seconds, SGLT1 → **"i" continues** ✓; (b) after an hour, reachable glucose ratio → **"i" much lower** ✓. Both unaided. **This re-tests the C4 chunk 2 ✗ (slow builder vs. fast setter), now fixed.**

**Prerequisite:** "oxidation = losing electrons, reduction = gaining" → **(b) heard of but shaky**. Built from scratch below.

---

## 1. Redox: electrons moving downhill [consensus]

- Oxidation = losing electrons; reduction = gaining them; always paired.
- Electrons usually travel with a proton (as H), so oxidation often looks like removing hydrogens (dehydrogenases).
- Electron **height**: falls from a loose holder to a tight one; the drop is ΔG = −nFΔE (B3).

| Electrons held in | Height (kJ/mol per pair) |
|---|---|
| NADH | ≈ +220 |
| FADH₂ | ≈ +150 (rough) |
| Water, after O₂ takes them | 0 |

Glucose's C–H electrons start high (near NADH); oxygen holds tightest. Burning glucose = moving its electrons, a pair at a time, from carbon to oxygen. NAD⁺ is the bucket: NAD⁺ + 2 e⁻ + H⁺ → NADH.

## 2. The budget for one glucose [consensus]

  C₆H₁₂O₆ + 6 O₂ → 6 CO₂ + 6 H₂O,  ΔG°′ ≈ −2,870 kJ/mol

- 6 carbons to CO₂ = 24 electrons = 12 pairs → **10 NADH + 2 FADH₂**; 10 × 220 + 2 × 150 ≈ 2,500 (rough; the rest goes in direct ATP-making steps).
- Yield **~30–32 ATP** (older books 36–38; revised after proton counts per ATP were measured, Hinkle 2005).
- At ~55 kJ/mol per ATP, roughly half to two-thirds captured (Claude's estimate).

## 3. Three stages, two places [consensus]

```
 ┌──────────────────────── cell ────────────────────────────┐
 │ CYTOSOL                                                  │
 │   glucose (6 C) ──glycolysis──► 2 pyruvate (3 C each)    │
 │                  +2 ATP, +2 NADH        │                │
 │                                         │ carried in     │
 │   ┌──────────── MITOCHONDRION ──────────▼─────────────┐  │
 │   │ matrix:  pyruvate → acetyl-CoA + CO₂   (+2 NADH)   │  │
 │   │          citric acid cycle → CO₂                   │  │
 │   │          (+2 ATP, +6 NADH, +2 FADH₂)               │  │
 │   │ inner membrane: electron transport chain           │  │
 │   │   NADH, FADH₂ ──► O₂ → H₂O, pumping H⁺ out         │  │
 │   │   ATP synthase: H⁺ flow back in → ~26–28 ATP (B5)  │  │
 │   └────────────────────────────────────────────────────┘  │
 └──────────────────────────────────────────────────────────┘
```

| Stage | Where | ATP made directly | Carriers loaded |
|---|---|---|---|
| Glycolysis | cytosol | 2 | 2 NADH |
| Pyruvate → acetyl-CoA | matrix | 0 | 2 NADH |
| Citric acid cycle | matrix | 2 | 6 NADH, 2 FADH₂ |
| Electron transport + ATP synthase | inner membrane | ~26–28 | empties them all |

**Check 1.** NAD⁺ → NADH: NAD⁺ is (i) oxidized or (ii) reduced → **"ii"** ✓
**Check 2.** Most ATP made (i) directly in glycolysis and the cycle or (ii) at the inner membrane → **"ii"** ✓

## 4. Glycolysis, step by step [consensus]

ΔG values are rough in-cell figures (red blood cells), kJ/mol.

```
 glucose            C-C-C-C-C-C
   │ ① hexokinase:  ATP → ADP            ΔG ≈ −34  ONE-WAY   (the C4 sink)
 glucose-6-P        C-C-C-C-C-C-P
   │ ② rearrange                         ≈ 0
 fructose-6-P
   │ ③ PFK-1:       ATP → ADP            ΔG ≈ −22  ONE-WAY   main control point
 fructose-1,6-bisP  P-C-C-C-C-C-C-P
   │ ④ split in two  ⑤ TIM makes both halves the same  (B2's "perfect" enzyme)
 ══════════ everything below happens twice ═══════════════════════════
 3-carbon sugar-P   C-C-C-P
   │ ⑥ GAPDH: OXIDIZE. NAD⁺ → NADH, add a phosphate from solution   ≈ 0
 1,3-bisphosphoglycerate   P-C-C-C-P
   │ ⑦ hand one P to ADP → ATP           ≈ 0
   │ ⑧ ⑨ rearrange and remove water     ≈ 0
 PEP                C-C-C-P
   │ ⑩ pyruvate kinase: P to ADP → ATP   ΔG ≈ −17  ONE-WAY
 pyruvate           C-C-C
```

Ledger: −2 ATP (① ③) + 4 ATP (⑦ ⑩ × 2) = **net +2 ATP, +2 NADH**.

1. **Invest, then collect.** Phosphates first trap glucose and set up a symmetric split.
2. **Step ⑥ is B3's coupling trick.** Oxidation energy is used to attach a phosphate; 1,3-bisphosphoglycerate (−49) and PEP (−62) sit above ATP (−30) on the phosphoryl-transfer ladder, so they hand phosphate to ADP downhill: **substrate-level phosphorylation**.
3. **One-way steps are the valves.** Near-equilibrium steps pass along whatever flow they get; one-way steps can set it. PFK-1: ATP slows it, AMP speeds it (negative feedback; Theme 3 will treat it as a dynamical system).

## 5. No oxygen: fermentation [consensus]

Small NAD⁺ pool, reused constantly; step ⑥ needs NAD⁺ every time. Without O₂: NADH's electrons go to pyruvate → lactate (muscle) or ethanol + CO₂ (yeast). No energy gained; only regenerates NAD⁺.

| Situation | Empty buckets (NAD⁺) | Step ⑥ |
|---|---|---|
| Buckets being emptied (by O₂, or by making lactate) | always available | keeps running |
| Nothing empties them | all used up and become NADH | stops |

**[research]** Warburg effect: many cancer cells ferment even with O₂; why is debated (carbon building blocks; faster ATP rate at lower yield).

**Check 3.** No O₂, lactate step blocked → glycolysis (i) keeps running or (ii) stops once NAD⁺ is used up → **"ii"** ✓
**Check 4.** Most effective control at (i) a near-equilibrium step or (ii) a one-way step → **"ii"** ✓

**Assembly.** "Glycolysis makes its ATP by **(a)** ___ [1 proton gradient / 2 phosphate from a molecule higher on the ladder]. Without oxygen, it keeps running only if something **(b)** ___ [1 supplies extra ATP / 2 turns NADH back into NAD⁺]." → **"2, 2"** ✓

**Result:** recall ✓ ✓; checks ✓ ✓ ✓ ✓; assembly ✓, all first time. Chunk 1 passed cleanly.

---

## Terms added to glossary (v21, merged this session)

New: Cellular respiration · FAD / FADH₂ · Fermentation · Hexokinase · Oxidation and reduction (redox) · PFK-1 · Pyruvate · Substrate-level phosphorylation · Warburg effect.
Updated: Glycolysis (steps, ledger, control).

---

## Next recall prompt

**Recall (B4 chunk 1).** Yeast in a sealed jar has used up all the oxygen.
(a) Glycolysis keeps running only if: (i) the step that turns pyruvate into ethanol keeps working, or (ii) extra ATP is supplied
(b) ATP made per glucose, compared with when oxygen was present: (i) far fewer, or (ii) about the same

<details>
<summary>Answer</summary>

(a) (i) — making ethanol hands NADH's electrons to a pyruvate product, regenerating NAD⁺ for step 6. (b) (i) far fewer — 2 per glucose (glycolysis only) instead of ~30–32.

</details>

**Next:** B4 chunk 2 (pyruvate → acetyl-CoA, the citric acid cycle as an electron stripper, the electron transport chain as a staircase of carriers pumping protons), then B5 chemiosmosis (ATP synthase; use the tank-and-tap picture for the proton gradient).
