# Session notes: glossary v13 merge, C3 recall + C3 chunk 2, crowding and motion

**Date:** 2026-12-05 · **Unit:** C3 Crowding · **Status:** C3 ◐ (chunks 1–2 done; chunk 3 condensates next)

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Housekeeping

- **Glossary v13 merged** at Fog's request: 10 new entries (Activity coefficient, Catalytic perfection, Depletion effect, Electrostatic steering, Excluded volume, Michaelis constant, Quasi-steady-state approximation, Soft (quinary) interactions, Specificity constant, Volume fraction); 2 updated (Macromolecular crowding, Michaelis–Menten kinetics); units g/L, φ, γ. Small cross-references added to Equilibrium constant, Occupancy, Two-state folding.
- **Decision:** C3 chunk 3 (biomolecular condensates) will cover the biology only. **Ball's interpretation of condensates is left out, by Fog's choice.**

## Recall (from C3 chunk 1)

Inert crowders; protein folded vs. unfolded (unfolded more spread out) → **"i" folded** ✓ unaided.

---

## C3 chunk 2 content

**Units:** D = diffusion coefficient, µm²/s (square micrometers per second) · η = viscosity · ⟨r²⟩ = mean-square displacement · α = exponent · k_on in M⁻¹s⁻¹ · bp = base pair · ℓ = sliding length.

### 1. The puzzle and three suspects [consensus]

| Where | D of GFP (µm²/s) | Slower than water by |
|---|---|---|
| water | ~90 | — |
| human cytoplasm | ~25 | ~4× |
| E. coli cytoplasm | ~7 | ~13× |

```
 (1) thicker fluid        (2) obstruction             (3) transient sticking
                             ● ● ● ● ●                   ● ● ● ●
  ~~~~~~~~~~~~~~~~~        ●  ◯→ ↘   ●                    ●  ◯=● ●   ◯ pauses on
  ~~~ ◯ →  ~~~~~~~        ●  ● ●  ↘ ●                   ● ● ●  ●    a neighbor,
  ~~~~~~~~~~~~~~~~~          ●  ●  ◯→ ●                   then lets go
```

1. **Thicker fluid:** Stokes–Einstein D = k_BT/(6πηr) → same slowdown factor for every size.
2. **Obstruction:** ~2 nm gaps; bigger molecules slowed more.
3. **Transient sticking:** soft (quinary) contacts; depends on surface chemistry.

Key fact: small dyes in mammalian cytoplasm are slowed only ~1.2–1.5× (Verkman lab; Luby-Phelps) → the fluid phase is nearly as runny as water; suspect 1 is not the main cause.

### 2. Obstruction vs. sticking [research, disputed]

- D falls steeply with protein size in E. coli (fits obstruction; sticking also grows with surface).
- McGuffee & Elcock 2010 whole-cytoplasm simulation: hard crowders alone → GFP too fast; weak attractions needed to match experiment. Ando & Skolnick 2010: obstruction + hydrodynamic interactions may suffice.
- Surface-charge test (Schavemaker, Śmigiel & Poolman 2017): positively charged GFP variants diffuse far more slowly, some nearly immobile, by sticking to negatively charged ribosomes. Most native E. coli cytoplasmic proteins are net negative; authors propose ribosome surface constrained proteome evolution [research].

### 3. Anomalous diffusion

⟨r²⟩ ∝ t^α; α < 1 = subdiffusion.

```
 log ⟨r²⟩
    │                                        ╱  slope 1 again:
    │                                     ╱     normal, smaller D
    │                     ___....───
    │               _.─'                        ← slope < 1: obstacles, pauses
    │            ╱
    │         ╱   slope 1: free motion in a gap
    └──────────────────────────────────────────►  log t
       short t          middle t          long t
```

- [consensus] Obstacles give a transient subdiffusive window; pauses with a typical length → long-time steps independent again → ordinary diffusion with smaller D (C2 argument).
- Persistent subdiffusion needs pauses with no typical length (heavy-tailed trapping).
- [research, disputed] Weiss et al. 2004 report α ≈ 0.75 for large molecules; other labs find ordinary diffusion for GFP-sized proteins.

### 4. Consequences [consensus in theory; net effects vary]

**(a) k_on.** Lower D lowers the Smoluchowski ceiling 4πDR. **Caging:** crowders hold met partners together → many re-collisions per meeting. Minton's rule of thumb: crowding slows diffusion-limited reactions, speeds reactions limited by what happens after meeting. The activity-coefficient boost (chunk 1) adds to the speed-up.

Number ladder (arbitrary numbers):

```
                         meetings   collisions    conversions   conversions
                         per sec    per meeting   per collision per sec
 X, dilute                 100          1            1             100
 X, crowded                 10         20            1              10   ← 10× slower
 Y, dilute                 100          1          1/100             1
 Y, crowded                 10         20          1/100             2   ← 2× faster
```

**(b) DNA sliding.** Lac repressor ~240 bp per landing in vitro vs. 45 bp in vivo (Hammar et al. 2012): mainly 1D obstruction by other DNA-bound proteins (roadblocks). Smaller antenna, yet measured 3–5 min search time matches theory with the in vivo ℓ. Closes the C2 open thread.

---

## Checks

1. **(one step)** Small molecules ~1.3× slower, proteins ~4×: which suspect ruled out as main cause → **"i" thicker fluid** ✓
2. **(one step)** Same-size GFP variants, positive vs. negative surface, ribosome-rich crowd → **"iii" transient sticking** ✓
3. **(one step)** Pauses of typical length; long-time motion → **"i" ordinary diffusion with smaller D** ✓
4. **(one step)** X converts on first collision, Y on 1 in 100; which may come out faster when crowded → **"i" X** ✗. Question flaw in part: "several extra collisions" left the outcome for Y unclear. Number ladder given; correct answer (ii) Y.
5. **(one step, after ladder)** X caged with 20 collisions: how many produce product → **"i" only the first** ✓
6. **(assembly, two blanks with option pairs)** "…X already succeeds on the **first** collision, and caging only helps when most single collisions **fail**." ✓ in shape

Passed with correction on check 4. Possible cause (Claude's guess, unconfirmed): read the reaction that succeeds per collision as the one that comes out ahead overall. Number ladder fixed it at once.

---

## Terms for glossary (pending v14)

- **Anomalous diffusion / subdiffusion**: ⟨r²⟩ ∝ t^α with α ≠ 1; α < 1 = subdiffusion. Obstacles and sticking give a transient subdiffusive window; persists only with heavy-tailed pause times. Extent in real cytoplasm disputed. [consensus mechanism; research on in vivo extent]
- **Caging (cage effect)**: Crowders around two partners that have just met keep them close, so they re-collide many times before separating. Helps reactions where most single collisions fail; can't help diffusion-limited ones. [consensus]
- **Obstruction (roadblocks)**: Slowing of diffusion by obstacles a molecule must go around; grows with molecule size. 1D version on DNA: other DNA-bound proteins cutting slides short (lac repressor 45 bp in vivo vs. ~240 bp in vitro). [consensus mechanism]
- **Diffusion coefficient** (update): in-cell slowdown explained — fluid phase near water (small dyes ~1.2–1.5×), the rest obstruction + sticking, split disputed.
- **Macromolecular crowding** (update): motion effects — lower D, caging, Minton's rule of thumb.
- **Soft (quinary) interactions** (update): surface-charge test (Schavemaker et al. 2017).

---

## Next recall prompt

**Recall (C3 chunk 2).** A catalytically perfect enzyme (from B2: almost every substrate that binds is converted, so its speed is limited only by how fast substrate arrives) moves from dilute water into a crowded cell where D is 10× lower. *Answer shape:* one choice: crowding makes it (i) faster, (ii) slower, (iii) no change.

<details>
<summary>Answer</summary>

(ii) slower. It is diffusion-limited: its first collision already succeeds, so caging adds nothing, and the lower D lowers the arrival rate (the Smoluchowski ceiling 4πDR).

</details>

**Next unit step:** C3 chunk 3, biomolecular condensates (phase separation, liquid droplets, IDP-driven multivalent interactions, what's consensus vs. disputed), **biology only, no Ball**. After that, per the interleave order, back to Block B (B3: ATP as currency; coupling reactions).
