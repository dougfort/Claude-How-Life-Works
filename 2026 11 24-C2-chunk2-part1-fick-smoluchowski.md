# Session notes — Recalls + C2 chunk 2, part 1: Fick's law and the diffusion-limited rate

**Date:** 2026-11-24 · **Theme 0, Block C** · **Unit status after session:** C2 ◐ (chunk 1 done; chunk 2 part 1 done; part 2, lac repressor search, next)

***

## Recall 1 (C2 chunk 1): the squaring step

_Prompt:_ A protein takes about 0.02 seconds to diffuse across a 1-micrometer bacterium. A distance 1,000 times longer: about 1,000 times longer, or about 1,000,000 times longer? Shape: pick one, then one clause naming the rule.

* Fog: "1,000,000 times. The diffusion time is related to the square of the distance." **✓ unaided.** The rule was applied, not just named. This fixes the 2026-11-19 fill-in error (where "million" was written for "trillion").
* Wording refinement: say "**proportional to** the square of the distance" (t ∝ L²). "Related to" doesn't carry the exponent.
* For reference: 1,000 micrometers = 1 millimeter, about 6 hours for a protein.

***

## Recall 2 (Block A quiz, Q4): K_d, k_on vs. k_off, occupancy curve shift

_Prompt:_ Factor X has a tenfold lower K_d (dissociation constant = half-occupancy concentration) than factor Y. K_d = k_off / k_on. (a) Which rate mostly differs, and is X's faster or slower? (b) Is X's occupancy curve shifted left or right of Y's?

* Fog's first answer: "(a) k_on, X's is faster; (b) shifted right." **Both ✗.**
* (a) depended on a fact not yet taught (k_on is boxed in near a diffusion ceiling). That fact was taught later in this session.
* (b) should follow from the definition. Probable source of the error: "lower K_d" read as "X ranks higher" (tighter binding) rather than as a concentration.

Diagram used (concentration increases to the right):

```
occupancy
  1.0 |              ___________ X
      |         ___/      ______ Y
      |       /       ___/
  0.5 |- - - ● - - - ●- - - - - - -
      |    /      __/
      |  /    ___/
  0.0 |/_____/______________________
           ↑       ↑            concentration →
         K_d(X)  K_d(Y) = 10 × K_d(X)
```

* One-step check (k_on held equal; K_d ten times smaller for X → X's k_off smaller or larger?) → **"smaller"** ✓

* A bundled two-part one-step check (X's half-occupancy lower/higher; lower concentration left/right) → "higher, right" **✗ ✗**. This was a question-design flaw: two questions under one number. Split:

  * Step 1: X's half-occupancy concentration lower or higher? → **"lower"** ✓
  * Step 2: on a left-to-right number line, is the lower concentration left or right of Y's? → **"left"** ✓

* Fill-in: "X's K_d is ten times lower → so X's site is half-occupied at a **lower** concentration → so X's occupancy curve sits to the **left** of Y's." **✓**

* **Q4 passed with correction.** Takeaway: when comparing K_d values, translate "lower K_d" into "half-occupied at a lower concentration" before thinking about the picture.

***

## C2 chunk 2, part 1: from random walks to Fick's law, and the speed limit on binding

All content in this part is textbook consensus.

### Unit and symbol key

µm = micrometer (10⁻⁶ meter) · nm = nanometer (10⁻⁹ meter) · s = second · D = diffusion coefficient (square micrometers per second, µm²/s) · c = concentration · M = molar (moles per liter) · nM = nanomolar (10⁻⁹ molar) · J = flux · ∂ = partial derivative · ∇ = gradient; ∇² = Laplacian (3D second derivative) · k_on in M⁻¹s⁻¹ ("per molar per second")

### 1. Flux (elaborated at Fog's request)

**Flux** = net number of molecules crossing a surface, per unit area, per unit time.

```
              imaginary window (area A)
                       │
     ●  →              │  ← ●
         ●  →          │         ← ●
     ●  →              │
          ●  →         │  ← ●
     ●  →              │
                       │
    5 cross left→right    3 cross right→left
    net = 2 to the right, during time Δt
```

* J = (net crossings) / (A × Δt). Only the imbalance counts.
* Sign: positive means net flow toward +x.
* Dividing by area makes flux a local property of the fluid. Total rate through a surface = J × area (when J is uniform on it).
* In 3D, flux is a vector field **J**(x, t). It's the same object as current density in electromagnetism or heat flux in thermodynamics.

### 2. Fick's first law: net flow with no force

Two adjacent slabs, each one step (width a) thick. In each step time τ (tau), half of each slab's molecules step across the boundary.

```
     slab 1          slab 2
   ●  ●  ●  ●   |   ●    ●
   ●  ●  ●  ●   |      ●
   ●  ●  ●  ●   |   ●
   (12 molecules)  (4 molecules)

   each step: half of slab 1 crosses right → 6 cross →
              half of slab 2 crosses left  ← 2 cross ←
              net: 4 flow right, down the gradient
```

No molecule prefers a direction. Net flow comes only from there being more molecules on one side. Per unit area and time, with the slab difference turned into a derivative:

**J = −(a²/2τ) ∂c/∂x = −D ∂c/∂x** (3D: **J** = −D∇c)

This is the same D = a²/(2τ) as in chunk 1. The flux is a statistical effect with no force behind it. Uniform concentration means zero flux, even though every molecule keeps moving.

### 3. The diffusion equation

Conservation (molecules aren't created or destroyed in transit): ∂c/∂t = −∂J/∂x (3D: −∇·**J**, the continuity equation). Substituting Fick's law:

**∂c/∂t = D ∂²c/∂x²**

* This is the heat equation.
* Reading of the second derivative: concentration rises where the profile curves up (dips fill in) and falls where it curves down (peaks flatten).
* Point-source solution: a Gaussian with variance 2Dt, the same spreading as chunk 1's 500 walkers. Random walk and diffusion equation are the same physics at two scales.

### 4. Smoluchowski's diffusion-limited rate (1917)

Take an absorbing target of radius R, with partner concentration c∞ ("c-infinity") far away. In 3D at steady state, ∇²c = 0. The spherically symmetric solution with c = 0 at the surface:

**c(r) = c∞ (1 − R/r)**

```
   concentration around an absorbing target
   c∞ ─────────────────────────────────────
                         ___..---‾‾‾
               __..--‾‾
          _.-‾
       .-‾      depleted zone: molecules near the
     /          target have already been captured
  0 ●─────────────────────────────────────── r
    R (target surface)
```

Flux at the surface × area 4πR² gives total rate = 4πDR · c∞, so:

**k\_on,max = 4πDR**, roughly **10⁹ M⁻¹s⁻¹** for protein-sized D and R (a few nanometers).

* At this ceiling every encounter results in binding. More stickiness can't help, so the rate is set by how fast diffusion brings the molecules together.
* Real protein–protein k_on values are typically \~10⁵–10⁷ M⁻¹s⁻¹, lower because only a small surface patch works and orientation matters. They span only a few orders of magnitude. k_off spans \~10 orders (complexes lasting milliseconds to days).
* **This answers Recall 2 (a):** K_d differences between binders are mostly k_off differences, because k_on is boxed in by diffusion.

### Check

_Question:_ Why can't a protein bind its partner faster than 4πDR, however strongly the two stick once they meet? Shape: "At the limit, every \_\_\_ already leads to binding, so the rate is set entirely by how fast \_\_\_."

* Fog: "At the limit, every encounter already leads to binding, so the rate is set entirely by how fast the molecules flow." **✓**, with a wording refinement.
* Refinement: "flow" suggests a driven current, the picture Fick's law rules out. Precise version: "...set entirely by **how fast diffusion brings the molecules together**." That's why D appears in the formula: more viscous fluid → smaller D → lower ceiling.

***

## Terms introduced (glossary additions pending until C2 is complete)

flux J · Fick's first law · diffusion equation (heat equation) · continuity equation · Laplacian ∇² · diffusion-limited (Smoluchowski) rate k_on,max = 4πDR · depletion zone · M⁻¹s⁻¹

(Plus the chunk 1 list: Brownian motion · random walk · mean-square displacement ⟨x²⟩ · diffusion coefficient D · Stokes–Einstein relation · viscosity η · GFP · diffusion time t ≈ L²/(6D) · axon · motor protein · crossover length L\* ≈ 6D/v)

***

## Next recall prompts

**Recall 1 (C2 chunk 2 part 1, the diffusion ceiling).** Two proteins stick perfectly the moment they touch, so their binding is diffusion-limited. If the cytoplasm became more viscous (thicker), would their binding rate go up, go down, or stay the same? _Answer shape:_ pick one, then one clause naming the quantity that changes and why it matters.

\<details> \<summary>Answer\</summary>

Down. Higher viscosity lowers the diffusion coefficient D (Stokes–Einstein: D = k_B T / (6π η r)), and the diffusion-limited rate 4πDR is proportional to D. Molecules meet less often, and since every meeting already leads to binding, nothing compensates.

\</details>

**Recall 2 (Block A quiz, Q5).** Pull from `block-a-quiz-2026-11-13.md` at session start. Remaining key chains after Q5: Q8, Q9.

**Next unit:** C2 chunk 2, part 2. The lac repressor puzzle: measured binding \~100× faster than the naive Smoluchowski estimate for its DNA site (Riggs et al. 1970); facilitated diffusion (1D sliding along DNA plus 3D hops; Berg, Winter & von Hippel 1981); single-molecule tests (Hammar et al. 2012) \[research]. Ball on proteins' search.
