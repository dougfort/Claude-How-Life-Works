# Session notes: C3 recall + C3 chunk 3 part 2b, condensates in real cells

**Date:** 2026-12-08 · **Unit:** C3 Crowding · **Status:** **C3 ☑** (chunks 1–3 done)

Tags: **[consensus]** · **[active research]** · (Ball's view of condensates left out by Fog's choice, 2026-12-05)

---

## Recall (from C3 chunk 3 part 2a)

A has 4 sticky sites, B has 1; high concentration. Asked in two parts:
- (a) Free sites left on B after it binds A → **"0"** ✓
- (b) Network or small clusters → **"ii" small clusters** ✓

Both unaided. Branching needs multivalency on **both** partners; at most A is capped by four B's.

---

## C3 chunk 3 part 2b content

**Units and symbols:** µM = micromolar (10⁻⁶ mol/L) · c_sat = saturation concentration · FRAP = fluorescence recovery after photobleaching · NPM1 = nucleophosmin (nucleolar protein) · rRNA = ribosomal RNA.

### 1. Agreed [consensus]

- Many membraneless compartments exist (nucleolus, stress granules, P granules, P-bodies).
- Some behave as liquids (fuse, drip, exchange; Brangwynne 2009).
- Purified proteins with the right stickers/valence phase-separate in vitro.
- Some condensates are layered: the nucleolus has three immiscible nested phases ordered by stickiness (Feric et al. 2016); the layer order roughly follows ribosome assembly, inside → out.

### 2. Disputed: is every "condensate" phase-separated? [active research]

McSwiggen et al. 2019 and Alberti, Gladfelter & Mittag 2019: the usual evidence doesn't prove phase separation.

| Commonly cited evidence | Why not enough alone |
|---|---|
| Round spots | Any many-contact cluster looks round at light-microscope resolution |
| Fast FRAP | Binding/unbinding at fixed sites also recovers fast |
| Dissolves in 1,6-hexanediol | Hexanediol disrupts many structures, can kill cells |
| Purified protein phase-separates | Test-tube concentrations often far above cellular levels |

Counterexample: McSwiggen et al. 2019 (*eLife*): RNA polymerase II piles up in herpes virus replication compartments, but its motion fits transient binding to many DNA sites, not a separate liquid phase → accumulation by **DNA binding, not phase separation**.

Transcriptional condensates at enhancers (Hnisz 2017; Sabari 2018): clustering real; whether it is phase separation and whether it matters for gene control is open.

**Percolation** (Mittag & Pappu 2022): sticker networks connecting across a region; can occur with or without a sharp phase boundary. Part 2a's free-site counting is the percolation question.

### 3. Proposed functions

- Reaction crucibles: concentrating enzymes + substrates (Rosen lab T-cell signaling clusters) [research, well supported]
- Storage / sequestration: stress granules hold stalled mRNAs [formation consensus; function debated]
- Noise buffering: pinned dilute level reduces cell-to-cell variation (Klosin et al. 2020) [research]; requires fixed c_sat.

### 4. c_sat with many components [research; Riback et al. 2020, *Nature* 581:209]

Part 1's rule (dilute level fixed, extra goes into droplets) is exact only for two components. In living cells, dilute NPM1 **rose** with total NPM1.

| | Total NPM1 | Dilute NPM1 |
|---|---|---|
| Two components (part 1 rule) | 5 µM | 2 µM |
| | 10 µM | 2 µM |
| Nucleolus (illustrative, Claude's numbers) | 5 µM | 2 µM |
| | 10 µM | ~3 µM |

Why: the droplet also holds rRNA and other proteins. Adding only NPM1 changes the droplet's makeup (more NPM1 per rRNA), which changes how tightly it holds NPM1. Riback: heterotypic interactions (NPM1 with rRNA and partners) dominate over homotypic ones. Consequence: buffering is partial at best in multicomponent condensates.

---

## Checks

1. **(one step)** Round spots + fast FRAP + hexanediol-sensitive: proof of phase separation by itself? → **"no"** ✓
2. **(one step, ladder given first)** Double P, R unchanged: droplet's P:R makeup changed? → **"yes"** ✓
3. **(assembly, two blanks with option pairs)** "…also contains **other molecules** … changes the droplet's **composition**" ✓ in shape

All first time. **C3 ☑.**

---

## Terms for glossary (pending v16)

- **Percolation (in condensates)**: Formation of a sticker-linked network that spans a region; can accompany phase separation or occur without a sharp phase boundary. Mittag & Pappu 2022. [research framework]
- **Heterotypic / homotypic interactions**: Contacts between different molecules (e.g., NPM1–rRNA) vs. between copies of the same molecule. Riback et al. 2020: heterotypic dominate in the nucleolus. [research]
- **Multiphase nucleolus**: The nucleolus as three nested, immiscible liquid phases ordered by stickiness (Feric et al. 2016). [consensus]
- **1,6-hexanediol**: Aliphatic alcohol that disrupts weak hydrophobic contacts; widely used but non-specific test for condensates. [consensus on its limits]
- **NPM1 (nucleophosmin)**: Abundant nucleolar protein; model for multicomponent condensate behavior. [consensus]
- **Saturation concentration (update)**: Fixed only in the two-component case; can drift with total in multicomponent systems (Riback et al. 2020).

---

## Next recall prompt

**Recall (C3 chunk 3 part 2b).** A droplet contains protein P and RNA R. The cell **doubles its R** and leaves P unchanged.
(a) Does the droplet's P:R makeup change? *Answer shape:* (i) yes or (ii) no.
(b) Must the dilute level of P stay exactly where it was? *Answer shape:* (i) yes or (ii) not necessarily.

<details>
<summary>Answer</summary>

(a) (i) yes — less P per R inside. (b) (ii) not necessarily — in a multicomponent droplet, changing any component's amount can shift how tightly the droplet holds P, so the dilute P level can move (Riback et al. 2020). The fixed-c_sat rule holds exactly only for one protein plus water.

</details>

**Next unit:** B3 — ATP as currency; coupling reactions. Watch the sign-vs.-direction and rate-vs.-direction patterns (see progress log).
