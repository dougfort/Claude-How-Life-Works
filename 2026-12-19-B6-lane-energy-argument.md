# Session 2026-12-19 — B5 recall + B6: Lane's energy argument and its critics

Theme 0, Block B (Energy). One chunk, five parts, one new named part per message, everyday picture first, "sure"/"guess" with every answer.

Tags: **[consensus]** textbook · **[research]** active, unsettled · **[Ball]** Ball's position

---

## Recall (B5)

10-seat c-ring, head unchanged: (a) ATP per turn, (b) protons per ATP.

- Fog: "i, ii guess. Since there are 3 slots in the head it shouldn't matter how many seats there are, but this sounds like a trick question." ✓ ✓
- Feedback: reasoning for (a) exactly right; 10 ÷ 3 ≈ 3.3 vs. 8 ÷ 3 ≈ 2.7 H⁺ per ATP. Not a trick; could have said "sure."

---

## Part 1 — The puzzle and LECA [consensus]

*Picture:* 2 billion years of endlessly varied bicycles; then one car appears, and every car descends from that one prototype; no half-cars.

| Picture | Cell |
|---|---|
| Bicycles | Prokaryotes: chemically diverse, structurally simple |
| The car | Eukaryotic cell |
| The prototype | LECA |
| No half-cars | No living intermediates |

- **LECA** (last eukaryotic common ancestor), ~1.5–2 billion years ago, already had nucleus, mitochondria, internal membranes, meiosis.
- **Archezoa** story: mitochondria-less eukaryotes (*Giardia* etc.) once thought primitive; all turned out to have lost mitochondria (*Monocercomonoides* 2016 has none, but descends from ancestors that did).
- Lane's question [research]: why only once?

**Check 1** (new eukaryote without mitochondria: never had vs. lost) → "ii sure" ✓

## Part 2 — The surface limit

*Picture:* factory with generators only on the outer walls; double the width → walls ×4, floor space ×8, power per machine halves.

Math (sphere of radius r; σ = ATP per membrane area, ρ = ATP use per volume):

```
supply  P = σ · 4πr²
demand  D = ρ · (4/3)πr³
P / D   = 3σ / (ρ r)      ∝ 1/r
```

```
  bacterium                      eukaryote
 ┌──────────────┐           ┌──────────────────────────┐
 │▓ pumps line  ▓│           │   ◯  ◯     ◯   nucleus   │
 │▓ the outer   ▓│           │ ◯    ◯  ◯     ( ⬤ )  ◯   │
 │▓ wall only   ▓│           │   ◯    ◯   ◯    ◯     ◯  │
 └──────────────┘           └──────────────────────────┘
                              ◯ = mitochondria
```

Geometry [consensus]; that it actually limited bacteria [research, Lane].

**Check 2** (double r, σ and ρ fixed → supply per volume?) → "iii sure" ✓ (halves)

## Part 3 — Genes near the membrane: CoRR

*Picture:* generator in every room; head-office manuals too far away; each room keeps a thin local manual and workshop for its own generator.

- Why not just fold the bacterial membrane inward? Lane: each pumping patch also needs local genes.
- **CoRR** (John Allen): local genes let each membrane make replacement parts and adjust the chain's balance quickly (imbalance → electron leak → reactive oxygen).
- Mitochondria keep a tiny genome [consensus]: human 37 genes, 13 proteins. Why [research]: CoRR vs. "too oily to import"; not exclusive.

**Check 3** (which proteins should mtDNA make if CoRR is right?) → "i, sure" ✓ (all 13 are core chain / ATP synthase parts). Caveat given: also the oiliest, so the fact fits the import hypothesis too.

## Part 4 — Energy per gene (Lane & Martin, *Nature* 2010) [research]

*Picture:* Chain A keeps a full library in every shop; Chain B gives each shop one thin manual and keeps a single central library → income per central manual soars as Chain B grows.

```
energy per gene = total ATP supply / (genes × genome copies)
```

- Big bacterium: supply ∝ area, genome copies ∝ area → ratio flat. *Epulopiscium* carries tens of thousands of genome copies under its membrane.
- Eukaryote: supply ∝ volume, one nuclear genome (two copies) → ratio grows with size.
- Lane & Martin's estimate: 4–5 orders of magnitude more energy per gene; surplus paid for complexity.

**Check 4** (giant bacterium: energy per genome copy vs. small one) → "i sure" ✓ (about the same)

## Part 5 — The critics: allometric scaling

*Picture:* auditor plots every shop's income against floor area on one chart; a jump between chains would support the layout story; one smooth line says size alone explains it.

- **Allometric scaling:** C = a·Vᵇ, log C = log a + b log V. Lane predicts a step at the divide.
- Lynch & Marinov (*PNAS* 2015; *eLife* 2017) [research]:
  - Growth C ≈ 27·V^0.97, upkeep C ≈ 0.39·V^0.88, one continuous line, slopes ≈ 1; no discontinuity.
  - ATP synthase fills ~1% of typical bacterial membrane → σ far from ceiling; mitochondrial outer surface ≈ plasma membrane area (≤ ~5×).
  - Proportional gene cost falls with cell size regardless of mitochondria; "at best a zero-sum game." Lynch favours non-adaptive (drift) explanations of genome growth.
- Ongoing: Gerlitz, Martin et al. 2018 data challenge; Lynch & Marinov 2018 reply; Martin 2025 preprint says their cost model overestimates amino-acid costs up to ~200×.
- **Claude's assessment:** Lane's internal logic is sound; the "4–5 orders of magnitude" headline is the weak point (compares very different sizes; 1% occupancy undercuts surface limitation for ordinary bacteria). Favour the weaker claim (mitochondria removed a constraint that bites only for very large cells) over the strong one (energy was *the* bottleneck). Judgment, not consensus.
- Ball: not discussed this session (no claim about Ball's view of Lane was made).

**Check 5** (if Lynch & Marinov hold, which claim is hit hardest?) → "i, sure" ✓ (surface limit)

## Assembly

Word-bank fill-in (outer · r³ · mitochondria · genome · gene · step) → "outer, r³, mitochondria, genome, gene, step sure" ✓ all six.

**Result:** recall ✓ ✓ (guess, reasoning right); checks ✓ ✓ ✓ ✓ ✓ all sure; assembly ✓ sure. **B6 ☑.**

---

## Teaching lessons

- The B4/B5 pacing (picture → mapping table → one named part → one-numeral check) gave all-sure answers on a [research] topic too.
- A word bank made the six-blank assembly easy where open multi-blank prompts failed before (2026-11-26).
- Fog flagged the recall as "sounds like a trick question" even with the right reasoning — trust the reasoning; say "sure" when the mechanism is clear.

## Sources

- Lane & Martin 2010, *Nature* 467:929 — https://www.nature.com/articles/nature09486.pdf
- Lynch & Marinov 2017, *eLife* 6:e20437 — https://pmc.ncbi.nlm.nih.gov/articles/PMC5354521
- Lynch & Marinov 2018 reply, *Biology Direct* 13:26 — https://link.springer.com/doi/10.1186/s13062-018-0228-3
- Martin 2025 preprint — https://arxiv.org/pdf/2503.16962

---

## Terms added to glossary (v24, merged this session)

New: Allometric scaling · Archezoa · CoRR (co-location for redox regulation) · Energy per gene · LECA · Mitochondrial genome (mtDNA).
Updated: Mitochondrion (own genome, dispute) · Surface-to-volume ratio (energy form, 1% counterpoint).

---

## Next recall prompt

**Recall (B6).** Two cells each grow 10× wider. Cell X is a bacterium that keeps a full genome copy under every patch of its outer membrane. Cell Y is a eukaryote packed with mitochondria and one nucleus.
(a) Which one's energy per nuclear (main) gene rises a lot, according to Lane? (i) X (ii) Y
(b) Lynch & Marinov's main evidence against Lane is: (i) a log–log plot of energy use vs. volume with no step between bacteria and eukaryotes, or (ii) the discovery of eukaryotes that never had mitochondria

Answer shape: one roman numeral each, plus "sure" or "guess."

<details>
<summary>Answer</summary>

(a) (ii) Y — its supply grows with volume while the nuclear genome stays one copy; X must multiply genome copies with membrane area, so its energy per copy stays flat. (b) (i) — the continuous allometric line; (ii) is false: no such eukaryotes exist (Archezoa were all secondary losses).

</details>

**Next:** Fog's choice. C5 (compartments and the cytoskeleton) is the remaining Block C unit; Block B is complete with B6.
