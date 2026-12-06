# Session notes: glossary v14 merge, C3 recall + C3 chunk 3 part 1, condensates and phase separation

**Date:** 2026-12-06 · **Unit:** C3 Crowding · **Status:** C3 ◐ (chunks 1–2 done; chunk 3 part 1 done; part 2 next)

Tags: **[consensus]** · **[active research]** · **[Ball]** (Ball's view of condensates is left out by Fog's choice, 2026-12-05)

---

## Housekeeping

- **Glossary v14 merged** at Fog's request: new — Anomalous diffusion / subdiffusion, Caging (cage effect), Obstruction (roadblocks); unit α; updated — Diffusion coefficient, Macromolecular crowding, Soft (quinary) interactions. **Slip during the merge:** Anfinsen's principle lost its T0 tag (now *(T2)*, should be *(T0, T2)*). Fix at the next merge.

## Recall (from C3 chunk 2)

Catalytically perfect enzyme, crowded cell, D 10× lower → **"ii" slower** ✓ unaided. Diffusion-limited: first collision already succeeds, so caging adds nothing; lower D lowers the ceiling 4πDR.

## Prerequisite check

Phase separation and phase diagrams: **(b)** knows oil-and-water separation, not the free-energy treatment → built from S = k_B ln W.

---

## C3 chunk 3 part 1 content

**Symbols:** φ = volume fraction · N = chain length (linked units per molecule) · χ = stickiness (preference of like for like) · f = free energy per lattice site, in k_BT · W = number of arrangements.

### 1. What condensates are [consensus]

Membrane-less compartments: nucleolus, stress granules, P granules. Brangwynne et al. 2009, P granules in *C. elegans* embryos: round, fuse, drip and flow, dissolve on one side of the embryo and condense on the other → liquid droplets. FRAP (fluorescence recovery after photobleaching): bleached droplet refills in seconds → constant exchange with surroundings.

### 2. Physics of phase separation [consensus]

Lattice picture: mixing entropy (spread out) vs. stickiness χ (clump). Same G = H − TS tug-of-war as folding.

Number ladder, 100 sites, 10 units:

| Case | W | ln W (k_B) |
|---|---|---|
| 10 separate molecules | ~1.7 × 10¹³ | ~30 |
| 10 units linked as one chain | ~2 × 10⁸ (Claude's rough count, overlaps ignored) | ~19 |

Linked units can't be placed independently → less mixing entropy → weaker stickiness suffices. Flory–Huggins critical stickiness: χ_c = 2 for small molecules, → ½ for long chains.

Free energy per site: f(φ) = (φ/N) ln φ + (1 − φ) ln(1 − φ) + χ φ(1 − φ).

```
 f(φ)   weak stickiness: one bowl          strong stickiness: two wells, hump between
   │                                       │
   │ ╲                ╱                    │ ╲                    ╱
   │  ╲              ╱                     │  ╲     ___          ╱
   │   ╲            ╱                      │   ╲   ╱   ╲        ╱
   │    ╲__      __╱                       │    ╲_╱     ╲_____╱
   │       ‾‾‾‾‾‾                          │     ●·············●   ← one line touching both wells
   └──────────────────────► φ              └──────────────────────► φ
                                                φ_dilute     φ_dense
```

Number ladder (made-up f): wells at φ = 0.1 and 0.5 (f = −0.5), hump at 0.3 (f = −0.2). A mixture at 0.3 splitting half-and-half averages −0.5 < −0.2 → splits. General rule: lowest straight line under the curve (convex hull); where the curve sags above it, the mixture splits into the two touching points.

**Saturation concentration (c_sat):** touching points are set by the curve (stickiness, temperature), not by the amount of protein. More protein → same two concentrations, more volume dense.

| Overall φ | Dilute φ | Dense φ | Dense share of volume |
|---|---|---|---|
| 0.3 | 0.1 | 0.5 | 50% |
| 0.4 | 0.1 | 0.5 | 75% |
| 0.45 | 0.1 | 0.5 | 87.5% |

Exact for two components [consensus]; leakier in multicomponent cells (part 2). Phase diagram: split points trace a dome on a temperature-vs-φ plot; critical point at its top.

---

## Checks

1. **(one step)** Same χ; small unit P vs. long chain Q, which more likely phase-separates → **"ii" Q** ✓
2. **(one step)** Overall φ 0.3 → 0.45, curve unchanged; dilute φ? → **"I have no idea."** Question jumped a step (abstract curve result applied to a changed amount with no ladder for changing amounts). Fallback:
   - 2a. Oil and water picture; add more oil, water layer → **"i" same water, same trace, smaller layer** ✓
   - Table with overall 0.3 and 0.4 rows; check 2 re-asked → **"i" still 0.1** ✓
3. **(assembly, two blanks with option pairs)** "A long chain gains little **entropy** by spreading out … changes how much volume is in the **dense** phase, but not the concentration in either phase." ✓ in shape

Passed with a fallback on check 2. Claude's guess (unconfirmed): "the touching points are fixed by the curve" wasn't connected to "what happens when the amount changes"; an everyday analog Fog already knew, then the ladder, fixed it at once.

---

## Terms for glossary (pending v15)

- **Biomolecular condensate**: Membrane-less compartment of concentrated protein and/or RNA (nucleolus, stress granules, P granules) that behaves like a liquid droplet: round, fuses, flows, exchanges molecules with its surroundings (FRAP). Brangwynne et al. 2009. [consensus that liquid-like condensates exist; how many form by phase separation is disputed — part 2]
- **Phase separation (liquid–liquid)**: A mixture splitting into a dense and a dilute phase because doing so lowers total free energy; happens when the free-energy curve f(φ) has a hump between two wells. [consensus]
- **Flory–Huggins theory**: Lattice model of polymer mixing: f(φ) = (φ/N) ln φ + (1 − φ) ln(1 − φ) + χ φ(1 − φ). Chain length N shrinks mixing entropy, so long chains separate at weaker stickiness (χ_c → ½ vs. 2 for small molecules). [consensus]
- **χ (Flory–Huggins parameter)**: Stickiness; how much like prefers like, in k_BT per contact. Add to Units.
- **Convex hull (common-tangent) construction**: The equilibrium free energy is the lowest straight line under f(φ); where f sags above it, the mixture splits into the two touching points. [consensus]
- **Saturation concentration (c_sat)**: Concentration of the dilute phase once droplets exist; fixed by stickiness and temperature in a two-component system, so extra protein goes into droplets. Leakier in multicomponent cells. [consensus for two components]
- **Phase diagram / critical point**: Dome of split points on a temperature-vs-φ plot; above the critical point no split occurs. [consensus]
- **FRAP (fluorescence recovery after photobleaching)**: Bleach fluorescent molecules in a region with a laser and time the recovery as fresh ones move in; measures exchange and mobility. [established method]
- **Fix:** Anfinsen's principle tag back to *(T0, T2)*.

---

## Next recall prompt

**Recall (C3 chunk 3 part 1).** A protein forms droplets in a cell. Its saturation concentration c_sat is 2 µM (micromolar). The cell holds 5 µM in total, so droplets are present. The cell then doubles production, to 10 µM total, with temperature and stickiness unchanged. Treat it as the simple two-component case. *Answer shape:* one choice: the concentration outside the droplets is now (i) about 2 µM, or (ii) about 4 µM.

<details>
<summary>Answer</summary>

(i) about 2 µM. The dilute-phase concentration is set by the free-energy curve, not by the total; the extra protein goes into the droplets, which take up more volume. (In real multicomponent cells it can drift up somewhat — part 2.)

</details>

**Next unit step:** C3 chunk 3 part 2 — what drives condensation in cells (multivalency, many weak sites, disordered regions; link to A5 IDPs and C3's soft interactions), then consensus vs. disputed (how many "condensates" really form by phase separation; what they do; multicomponent c_sat). Biology only, no Ball. Then B3.
