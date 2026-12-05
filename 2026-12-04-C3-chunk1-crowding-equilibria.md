# Session notes: B2 recall + C3 chunk 1, crowding and equilibria

**Date:** 2026-12-04 (afternoon) · **Unit:** C3 Crowding · **Status:** C3 ◐ (chunk 1 done)

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Recall (from B2 chunk 2 part 2)

[S] = K_M → what % of V_max? → **"50"** ✓ unaided.

## C3 plan (given at start)
1. How crowded; what crowding does to equilibria (entropy). ← this chunk
2. What crowding does to motion: 4–13× slower diffusion, k_on, DNA sliding obstruction.
3. Possibly: biomolecular condensates (phase separation) [research; Ball].

Prerequisites (C2 random walks, Stokes–Einstein; B1 entropy as counting, K ↔ ΔG) all in hand.

---

## C3 chunk 1 content

**Units:** g/L = grams per liter · nm = nanometer · fL = femtoliter · φ = volume fraction occupied by macromolecules · γ = "fitting-in" factor (activity coefficient).

### 1. Numbers [consensus]
- E. coli cytoplasm: ~300–400 g/L of protein + RNA (Zimmerman & Trach 1991); egg white ~100 g/L; test-tube assays < 1 g/L.
- φ ≈ 0.2–0.3.
- ~3 million proteins in 1 fL → centers ~7 nm apart; proteins ~5 nm across → gaps ~2 nm, less than one protein width.

```
   test tube (~1 g/L)                  cytoplasm (~300 g/L)

   ○                    ○              ○○●○◐○●○○◐○●
                                       ●○◐○○●○◐○●○○
          ○                            ○◐○●○○◐●○○◐○
                  ○                    ◐○●○◐○○●○◐●○
   ○                         ○         ○●○○◐○●○◐○○●
                                       (neighbors ~ 7 nm apart)
```

### 2. Excluded volume and the depletion effect [consensus on direction]
Each large molecule carries an exclusion shell no crowder's center can enter. Pairing overlaps the shells and returns volume to the crowders.

```
                        excluded to crowders' centers
 A and B apart:         A's shell 10  +  B's shell 10  =  20
 A and B touching:      shells overlap by 4            =  16
 volume handed back to the crowders when A and B pair:      4
```

More free volume → more crowder arrangements (W) → higher entropy → lower free energy. Favors binding, folding/compaction and aggregation, with no A–B attraction needed (Asakura & Oosawa 1954). "Depletion attraction" is an effective, entropic force; it vanishes without the crowders.

Formal: K_crowded / K_dilute = γ_A·γ_B / γ_AB > 1. Hard-sphere theory at φ ≈ 0.3: 10–100× (≈ 6–12 kJ/mol) (Minton).

### 3. Real cells [research, disputed]
In-cell measurements usually find smaller effects, sometimes reversed: crowders also make weak sticky ("soft," "quinary") contacts that can favor unfolded/separated states (Pielak; Gruebele). Direction of pure excluded volume: textbook. Net size in vivo: open.

---

## Checks

1. **(one step)** Inert crowders: A + B ⇌ AB shifts toward → **"i" AB** ✓
2. **(one step)** Driver → **"ii" crowders gain room/arrangements** ✓ (nuance given: "depletion attraction" is the effective-force name)
3. **(assembly, two blanks with option pairs)** "…frees up **volume** for the crowders, which raises their **entropy**." ✓ in shape

All first time.

---

## Terms for glossary (pending v13 merge, with the 2026-12-04 morning terms)

- **Volume fraction (φ)**: Share of a volume occupied by macromolecules; ~0.2–0.3 in E. coli cytoplasm (~300–400 g/L). [consensus]
- **Excluded volume**: The region around a molecule that another molecule's center cannot enter (radius = sum of the two radii). [consensus]
- **Depletion effect (depletion attraction; Asakura–Oosawa)**: Inert crowders push large molecules together because pairing returns excluded volume to the crowders, raising their entropy. An effective, entropic force. [consensus]
- **Activity coefficient (γ)**: Factor by which a molecule behaves as if more concentrated because it is hard to fit in; K_crowded/K_dilute = γ_Aγ_B/γ_AB. [consensus]
- **Soft (quinary) interactions**: Weak, nonspecific, often sticky contacts between proteins and the crowded cellular environment; can offset or reverse excluded-volume effects. [research]
- **Macromolecular crowding** (update existing entry): add the entropic mechanism, the γ formula, and the in-vivo caveat.

---

## Next recall prompt

**Recall (C3 chunk 1).** Inert crowders are added to a solution of a protein that can be folded or unfolded (the unfolded chain is more spread out). *Answer shape:* one choice: the crowders favor (i) folded, (ii) unfolded, (iii) neither.

<details>
<summary>Answer</summary>

(i) folded. The compact folded state has the smaller exclusion shell, so folding returns volume to the crowders and raises their entropy. (In real cells, sticky soft interactions can reduce or reverse this.)

</details>

**Next unit step:** C3 chunk 2: crowding and motion (why D in cytoplasm is 4–13× below water; fluid-phase viscosity vs. obstruction vs. transient binding; anomalous diffusion; consequences for k_on and for DNA sliding, 45 bp in vivo vs. ~240 bp in vitro).
