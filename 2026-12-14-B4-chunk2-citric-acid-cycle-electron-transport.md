# Session notes: B4 recall + B4 chunk 2, citric acid cycle and electron transport chain

**Dates:** 2026-12-14 to 12-15 · **Unit:** B4 Glycolysis and respiration: overview · **Status:** B4 ☑ (unit complete)

Tags: **[consensus]** · **[research]** · **[Ball]** (no Ball positions came up)

Glossary **v22 merged** this session (standing rule).

---

## Recall (from B4 chunk 1)

Yeast in a sealed jar, no O₂. (a) Glycolysis keeps running only if the ethanol step works → **"i"** ✓. (b) ATP per glucose vs. with O₂ → **"ii" about the same** ✗.

- Count table (with O₂: 2 + 2 + ~26–28 = ~30–32; without: 2 + 0 + 0 = 2).
- One-step: the ethanol step makes (i) no ATP → **"i"** ✓.
- Fog's explanation: "I only grasped one form of glycolysis, running and yield seemed the same to me."
- Fix: one glycolysis, two branches afterwards.

```
                         ┌─ O₂ present ─► mitochondrion: cycle + inner membrane → ~28–30 more ATP
 glucose ─glycolysis─► 2 pyruvate + 2 NADH
           (2 ATP,       └─ no O₂ ──────► ethanol (yeast) or lactate (muscle): NAD⁺ back, 0 more ATP
          same either way)
```

- Re-check: switch to lower branch → (a) glycolysis's own ATP the same "i" ✓; (b) total far lower "ii" ✓.

---

## 1. Pyruvate → acetyl-CoA [consensus]

In the matrix, pyruvate dehydrogenase: pyruvate (3 C) → acetyl (2 C) on CoA + CO₂ + NADH. One-way, regulated. Twice per glucose.

## 2. Citric acid cycle [consensus]

```
                  acetyl-CoA (2 C) enters
                          │
                          ▼
     oxaloacetate (4 C) ──────► citrate (6 C)
            ▲                        │
       NADH │                        ▼
       malate (4 C)            isocitrate (6 C)
            ▲                        │  NADH, CO₂ out
            │                        ▼
      fumarate (4 C)          α-ketoglutarate (5 C)
            ▲                        │  NADH, CO₂ out
     FADH₂  │                        ▼
      succinate (4 C) ◄────── succinyl-CoA (4 C)
                       1 GTP → ATP
```

Per turn: 3 NADH, 1 FADH₂, 1 ATP, 2 CO₂; per glucose double that. Oxaloacetate is regenerated (catalyst for the loop); non-equilibrium steady state with flux around a loop (B1); uses no O₂ directly; hub for building molecules.

**Check 5.** Oxaloacetate after one turn: (ii) back again → **"ii"** ✓
**Check 6.** O₂ cut off; cycle (ii) stops once NAD⁺ is all NADH → **"ii"** ✓

## 3. Electron transport chain [consensus]

**First version (too much at once).** Complexes I–IV, Q, cytochrome c, membrane diagram, height table with proton counts, ~20 kJ/mol per proton, Sazanov [research]. Fog: "This is too complex for me. Please elaborate." Detail kept here for reference:

```
  INTERMEMBRANE SPACE  (more H⁺, + side)
        4 H⁺ ↑            4 H⁺ ↑              2 H⁺ ↑                    H⁺ ↓
  ════[ I ]════ Q ════[ III ]═══ cyt c ═══[ IV ]════════════[ ATP synthase ]════
        ↑         ↑                           ↓                       ↓
   NADH → NAD⁺  [ II ] ← FADH₂          ½ O₂ → H₂O              ADP + Pi → ATP
  MATRIX  (fewer H⁺, − side)
```

| Carrier | Height (kJ/mol per pair) | Step down | H⁺ pumped |
|---|---|---|---|
| NADH | 220 | 70 (complex I) | 4 |
| Q (FADH₂ enters) | 150 | 40 (complex III) | 4 |
| cytochrome c | 110 | 110 (complex IV) | 2 |
| water | 0 | | |

10 H⁺ per NADH, 6 per FADH₂ (~2.5 vs. ~1.5 ATP). ~20 kJ/mol stored per proton, ~200 of 220 (Claude's estimate). [research] complex I coupling mechanism.

**Stripped-down version (landed).** Three steps, no names:
1. Electrons fall down a staircase (220 → 150 → 110 → 0), ending on oxygen.
2. Each step down drives a pump pushing H⁺ out across the inner membrane (B3 coupling).
3. H⁺ flows back through ATP synthase, making ATP (B5).

```
  NADH      ▇▇▇▇  220
               ↓  step 1  → pumps protons
            ▇▇▇   150
               ↓  step 2  → pumps protons
            ▇▇    110
               ↓  step 3  → pumps protons
  water     ▁      0
```

Tank picture: staircase = pump, proton gradient = water level, ATP synthase = tap.

**Check 7.** Staircase poisoned; first second, ATP synthase (i) keeps making ATP from the existing gradient → **"i"** ✓ (first time; the C4 slow-builder pattern, missed twice there).
**Check 8.** Staircase stopped; mitochondrial NADH (i) builds up → **"ii" stays empty** ✗.
- Bucket table (cycle fills, still running; staircase empties, stopped) → one-step "which still runs" → **"i"** ✓, but Fog: "I cannot picture this in my mind. I can usually only guess at what the answer is."
- Kitchen analog: 10 plates; dishwasher breaks; minute table (clean 9 → 6 → 3 → 0; kitchen stops at minute 3). Kitchen check "ii, ran out of clean plates" **sure** ✓.
- Mapping table: clean plate = NAD⁺, dirty plate = NADH, kitchen = cycle, dishwasher = staircase, breakdown = cyanide.
- Cell check: cycle stops because (ii) out of NAD⁺ → **"ii" sure** ✓.
- Planning question: guessing is (a) mostly in this unit, not across sessions.

**Assembly.** "Staircase makes ATP **(a)** [1 directly / 2 by pumping protons that flow back through ATP synthase]; if it stops, the cycle stops because **(b)** [1 NADH piles up, NAD⁺ runs out / 2 cycle uses O₂]." → **"2, 1" sure** ✓.

**Result:** recall ✓/✗ → fixed; checks ✓ ✓ ✓, ✗ → kitchen analog → ✓ ✓ (sure); assembly ✓ (sure). Passed with correction. **B4 ☑.**

---

## Teaching lessons from this session

- **Running vs. yield:** "glycolysis keeps running" was read as "same ATP output." Separate the first stage from the total; the branch diagram fixed it.
- **Too many new named parts in one message** (four complexes, two mobile carriers, a membrane diagram, a numbers table) → "too complex." Three plain steps with no names landed at once.
- **Guessing:** Fog said they were guessing in this unit. Ask for "sure" or "guess" with every check answer from now on.
- **Everyday analog first** for each new process (kitchen and plates for carrier pools; tank and tap for gradients), then a mapping table, then the cell question.

---

## Terms added to glossary (v22, merged this session)

New: Acetyl-CoA · Citric acid cycle · Cyanide · Cytochrome c · Oxaloacetate · Ubiquinone (Q).
Updated: Electron transport chain (staircase, proton counts).

---

## Next recall prompt

**Recall (B4 chunk 2).** A drug stops the electron staircase in a liver cell's mitochondria. (Kitchen picture: the dishwasher breaks.)
(a) In the first second, ATP synthase: (i) keeps making ATP from the protons already pumped out, or (ii) stops at once
(b) A few minutes later, the citric acid cycle: (i) has stopped, because NAD⁺ has run out, or (ii) keeps running, because it doesn't use oxygen

Answer shape: one roman numeral each, plus "sure" or "guess."

<details>
<summary>Answer</summary>

(a) (i) — the tap runs on the water already in the tank. (b) (i) — the dishwasher is broken, dirty plates (NADH) pile up, and the kitchen (cycle) runs out of clean plates (NAD⁺).

</details>

**Next:** B5 chemiosmosis (ATP synthase as a rotary motor; proton-motive force). Open with an everyday picture (water wheel or turnstile) before the cell version, and keep each message to one new part.
