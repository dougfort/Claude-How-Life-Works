# Session notes: C3 recall + C3 chunk 3 part 2a, what makes a protein phase-separate

**Date:** 2026-12-07 · **Unit:** C3 Crowding · **Status:** C3 ◐ (chunks 1–2 done; chunk 3 parts 1 and 2a done; part 2b next)

Tags: **[consensus]** · **[active research]** · (Ball's view of condensates left out by Fog's choice, 2026-12-05)

Part 2 split into 2a (drivers) and 2b (consensus vs. disputed in cells; multicomponent c_sat).

---

## Recall (from C3 chunk 3 part 1)

c_sat 2 µM (micromolar), total 5 → 10 µM, two-component case → **"i" about 2 µM** ✓ unaided. Extra protein goes into the droplets; the dilute level is set by the free-energy curve.

---

## C3 chunk 3 part 2a content

**Symbols and units:** k_BT = thermal energy unit · µM = micromolar · ns = nanosecond (10⁻⁹ s) · valence = number of sticky sites per molecule.

### 1. Multivalency [consensus]

Part 1: linking units into a chain cuts mixing entropy → weaker stickiness suffices. Proteins concentrate stickiness at specific **sites**.

Li et al. 2012 (Rosen lab, *Nature* 483:336): engineered repeats of SH3 domains + repeats of their proline-rich motif (PRM) ligand → sharp liquid–liquid phase separation; droplets ~100× more concentrated than the bulk; kinases (phosphorylation) can switch it as regulation.

```
valence 1 + 1:     A—B      A—B      A—B        pairs only; growth stops at 2

valence 3 + 3:     A—B—A—B
                   |   |   |                    each molecule links to 3 others →
                   B—A—B—A—B                    branching network can grow to
                   |   |                        droplet size
                   A—B—A
```

Free-site count: one site each → after one bond, 0 free sites left → dead end. Three sites each → after one bond, 2 free on each → every new molecule brings fresh attachment points → branching. More sites per molecule acts like larger N in Flory–Huggins.

### 2. Stickers and spacers; disordered regions [consensus framework; details active research]

Associative-polymer picture: **stickers** (bonding sites, reversible non-covalent cross-links) strung along **spacers** (which position stickers and set how much the chain likes water).

Link to A5: many condensate proteins have long disordered, low-complexity **prion-like domains**, where single amino acids act as stickers. FUS (RNA-binding protein): Wang et al. 2018 (*Cell* 174:688) — phase separation driven mainly by tyrosine (prion-like domain) × arginine (RNA-binding domain) contacts, tuned by negative charges; model c_sat ∝ 1/(number of Arg × number of Tyr) → more stickers, lower c_sat; glycine keeps droplets fluid, glutamine and serine harden them [research].

### 3. Weak and many → liquid [consensus]

Bond lifetime grows exponentially with strength (Boltzmann factor, as in B2). Number ladder (illustrative base 1 ns per try; Claude's round number):

| Contact strength | Lifetime ≈ 1 ns × e^(strength) |
|---|---|
| 2 k_BT | ~7 ns |
| 15 k_BT | ~3 milliseconds |
| 30 k_BT | ~3 hours |

Many weak contacts: some always intact (molecule held on average), each one breaking constantly → flows, FRAP refills in seconds. Few strong contacts → locked in → solid. Link to A5: FUS-family proteins form liquid droplets but can also form aggregates linked to ALS and other neurodegenerative diseases.

---

## Checks

1. **(one step, diagram given first)** Which can build a droplet-sized network: (i) one site each, (ii) three each → **"i"** ✗. Fog's reasoning not stated; cause unknown. Fallback, free-site counting:
   - 1a. One site each, A binds B; free sites left on A? → **"0"** ✓
   - 1b. Three sites each, A binds B; free sites left on A? → **"2"** ✓ → (ii) explained.
2. **(one step, ladder given first)** FRAP refills in seconds; contacts (i) many ~2 k_BT, (ii) few ~30 k_BT → **"i"** ✓
3. **(assembly, two blanks with option pairs)** "many sticky sites … each contact is weak" ✓ in shape

Passed with correction on check 1. Note: the diagram alone didn't land; counting free sites per molecule did, at once.

---

## Terms for glossary (pending v15, add to part 1's 8)

- **Valence (multivalency)**: Number of sticky (binding) sites on one molecule. Phase separation needs valence ≥ 3 on enough molecules for networks to branch; one site each gives only pairs. Li et al. 2012. [consensus]
- **Stickers and spacers**: Associative-polymer picture of a phase-separating protein: stickers are sites that form reversible non-covalent cross-links; spacers hold them in place and set how much the chain likes water. [consensus framework; details research]
- **Prion-like domain**: Disordered, low-complexity protein region (rich in tyrosine, glycine, serine, glutamine) resembling yeast prion sequences; in FUS-family proteins its tyrosines act as stickers. [consensus]
- **FUS**: RNA-binding protein with a prion-like domain; model system for condensate "molecular grammar" (Wang et al. 2018: c_sat ∝ 1/(Arg × Tyr)); mutations linked to ALS. [research for the grammar]

---

## Next recall prompt

**Recall (C3 chunk 3 part 2a).** Protein A has **four** sticky sites. Its partner B has **one** sticky site. They are mixed at high concentration. Count the free sites on B after it binds A. *Answer shape:* one choice: (i) they build a branching, droplet-sized network, or (ii) growth stops at small clusters.

<details>
<summary>Answer</summary>

(ii) small clusters. Each B has 0 free sites after binding, so every B is a dead end. At most, one A is capped by four B's (A surrounded by B₄), and nothing more can attach. Branching needs multivalency on **both** partners.

</details>

**Next unit step:** C3 chunk 3 part 2b — consensus vs. disputed in cells: how many "condensates" really form by phase separation (McSwiggen et al. 2019; Alberti, Gladfelter & Mittag 2019); what they do; multicomponent c_sat (Riback et al. 2020, *Nature* 581:209: heterotypic interactions dominate; dilute NPM1 not fixed). Biology only, no Ball. Then B3.
