# Session notes — Recalls + C2 chunk 2, part 2a: the lac repressor puzzle and facilitated diffusion

**Date:** 2026-11-26 (two sittings, morning and afternoon) · **Theme 0, Block C** · **Unit status after session:** C2 ◐ (chunk 1 done; chunk 2 part 1 done; part 2a done; part 2b, single-molecule tests and Ball, next)

---

## Recall 1 (C2 chunk 2 part 1): the diffusion ceiling and viscosity

*Prompt:* Two proteins stick perfectly the moment they touch, so their binding is diffusion-limited. If the cytoplasm became more viscous, would their binding rate go up, go down, or stay the same? Shape: pick one, then one clause naming the quantity that changes and why it matters.

- Fog: "The binding rate would go down, because the diffusion rate would go down bringing fewer proteins in contact over a given time." **✓ unaided.**
- Wording refinement: "the **diffusion coefficient D** goes down," not "the diffusion rate."
- Full chain: viscosity η (eta) up → D down (Stokes–Einstein: D = k_B T / (6π η r)) → ceiling k_on,max = 4πDR down, since it is proportional to D → fewer meetings, and since every meeting already binds, nothing makes up for it.

---

## Recall 2 (Block A quiz, Q5): splice-site information

Asked in two parts, one at a time.

**Background given:** a splice site is the short RNA sequence at each end of an intron that marks where to cut. It carries about 8–9 bits (a bit = one yes/no choice), which is enough to single out roughly one position in a few hundred. A typical human gene is tens of thousands of bases long.

### Part (a): why 8–9 bits is a problem on its own

*Shape:* "In a gene tens of thousands of bases long, ___ would occur by chance, so the splice-site sequence alone can't ___."

- Fog: "...duplicates would occur by chance, so the splice-site sequence alone can't distinguish an individual protein."
- First blank ✓ in idea. The precise term is **cryptic splice sites**: many look-alikes, not a few duplicates.
- Second blank ✗. This is answering one level off (the protein rather than the cut position). It's a familiar pattern.
- One-step check: is the machinery picking out (i) which protein to make or (ii) which position in the RNA to cut at? → **"ii"** ✓
- Fill-in: "...can't tell the **real** site from the **look-alike** ones." **✓**

### Part (b): what solves it

*Shape:* "The cell uses ___ beyond the splice-site sequence itself, for example ___."

- Fog: "information ... for example don't recall." First blank **✓**. The mechanisms were then re-taught.

**The three sources of extra information:**

1. **Splicing enhancers and silencers** (information from neighboring sequence). These are short sequences near a site that recruit proteins. SR proteins (serine/arginine-rich) bind enhancers and promote use of the site. hnRNPs (heterogeneous nuclear ribonucleoproteins) bind silencers and block it.
2. **Exon definition** (information from spacing). Human exons are short (~150 bases) and introns are long (often thousands). The machinery first pairs the two sites on either side of an exon, so a real site needs a partner about 150 bases away.
3. **Timing, the window-of-opportunity model** (information from order). Splicing happens while RNA polymerase II (Pol II) is still making the RNA, so sites that appear earlier can be used before competing sites exist. A slower Pol II gives weaker sites more time.

Status: (1) and (2) are textbook consensus. That splicing happens during transcription and depends on Pol II speed is well established. How much timing decides splicing choices across the genome is active research.

**Anchoring check.** A look-alike site sits deep in a long intron, thousands of bases from any exon. Which mechanism most directly rules it out?

- Fog: "enhancers/silencers" ✗. Partly a question gap: nothing was said about the site's neighbors. The only fact given was distance, which is what exon definition uses.
- One-step check: under exon definition, is a site's partner about 150 bases away or thousands? → "thousands" ✗. **This was Claude's error:** a spatial question asked in words, against the log's "draw first" rule. Diagram then given:

```
   5′ ...────intron────...│●│═══ EXON ═══│●│...────intron────... 3′
        (thousands of bases)  ↑   ~150 bases   ↑  (thousands of bases)
                          site A           site B
                              └── paired ──┘
                              across the EXON
```

- Fill-in: "A look-alike site deep inside a long intron has no partner site about **150** bases away, so exon definition never pairs it." **✓**
- **Q5 passed with correction.**

---

## C2 chunk 2, part 2a: how the lac repressor finds its site

### Unit and symbol key

bp = base pair (one rung of DNA, about 0.34 nanometers) · M⁻¹s⁻¹ = per molar per second (unit of k_on) · D₃ = diffusion coefficient in 3D · D₁ = diffusion coefficient for sliding along DNA (1D) · τ (tau) = average time · ℓ (ell) = sliding length · L = genome length in bp

### 1. The puzzle (Riggs, Bourgeois & Cohn, 1970) [experimental result, consensus]

- The **lac repressor** switches off the *lac* (lactose-digesting) genes in *E. coli* by binding one ~20-bp DNA site, the **operator**.
- Measured in the test tube: **k_on ≈ 10¹⁰ M⁻¹s⁻¹.**
- Compared with last session's results: the Smoluchowski ceiling is 4πDR ≈ 10⁹, and a realistic estimate for a small, orientation-sensitive target is ~10⁸. So the repressor is about 100× faster than expected.
- So an assumption fails: that the only route to the target is 3D diffusion straight onto it.
- Clue: the rate went up at **low salt**. Salt screens charge. DNA is negatively charged and the repressor has positive patches, so low salt strengthens nonspecific attraction to *all* DNA. The rest of the DNA is part of the mechanism.

### 2. Facilitated diffusion (Berg, Winter & von Hippel, 1981) [consensus mechanism]

```
         3D excursion                3D excursion
       (free in cytoplasm)        (free in cytoplasm)
         .-‾‾‾‾‾‾‾-.                 .-‾‾‾‾‾‾-.
        /           \               /          \
       /             \             /            ↓
  ════●═══════════════●═══════════●════════════●══════[OP]══════  DNA
      ←─ slide ─→     ←─ slide ─→              ←─ slide ─→
       (1D, ~ℓ bp)                              lands within ℓ
                                                of the operator
                                                → slides onto it
```

- **3D excursion:** the repressor comes off the DNA, diffuses, and lands somewhere essentially random. Average time τ₃.
- **1D sliding:** it stays loosely bound and random-walks along the DNA, checking sites as it goes. Average time τ₁, covering ℓ ≈ √(2D₁τ₁) bp (chunk 1's ⟨x²⟩ = 2Dt in one dimension).
- **Why it helps:** any landing within ~ℓ bp of the operator leads to it. The nearby DNA acts as an **antenna**, so the effective target grows from ~20 bp to ~ℓ bp.
- **Why pure sliding fails:** a 1D walk keeps rechecking the same sites, and scanning time grows as distance². Sliding the whole 4.6-million-bp *E. coli* genome would take far too long. Sliding is efficient over short stretches; 3D jumps are better over long ones, because each landing is somewhere fresh.

### 3. Optimal mix [textbook theory: Slutsky & Mirny 2004; Halford & Marko 2004]

Each round scans ~ℓ new bp, so covering L bp takes ~L/ℓ rounds:

**T ≈ (L/ℓ)(τ₁ + τ₃),  ℓ = √(2D₁τ₁)  ⇒  T ∝ (τ₁ + τ₃)/√τ₁**

Minimizing over τ₁:

d/dτ₁ [(τ₁ + τ₃) τ₁^(−1/2)] = τ₁^(−1/2) − ½(τ₁ + τ₃)τ₁^(−3/2) = 0  →  **τ₁ = τ₃**

- The search is fastest with **equal time sliding and in 3D**. Speed-up over pure 3D search is about **ℓ/2**. With ℓ in the tens to hundreds of bp, that's roughly the 10–100× gap.
- Status: the model is consensus. Whether real proteins in real cells sit near the optimum is **active research**. In living cells the repressor spends most of its time nonspecifically bound, more than the optimum suggests, and crowding and other DNA-bound proteins complicate the picture. This comes up next part.

### Check

*Question:* 1D sliding is slow (time ∝ distance²). Why do short bouts of sliding still make the search faster than pure 3D diffusion? *Original shape:* "Each time the repressor lands on DNA, it checks about ___ bp instead of ___, so the operator acts like a target that is ___."

- Fog: "I can't answer this." Three blanks in a first attempt on a new idea was too much (question design).
- One-step: after landing, does it check (i) one spot or (ii) a stretch of ~ℓ bp? → **"ii"** ✓
- One-step: must it land (i) exactly on the operator or (ii) anywhere within ~ℓ bp? → **"ii"** ✓
- One-step: is the effective 3D target bigger or smaller than the 20-bp operator? → **"bigger"** ✓ (and a bigger target is found faster: 4πDR grows with R)
- Fill-in: "Each time the repressor lands on DNA, it checks about **ℓ** base pairs instead of just **1**, so the operator acts like a target that is **bigger**." **✓**
- Precision note: "a target about ℓ bp wide," which is where the ℓ/2 speed-up comes from.
- **Check passed after one-step breakdown.**

---

## Terms introduced (glossary additions pending until C2 is complete)

lac repressor · operator · nonspecific binding · salt screening · facilitated diffusion · 1D sliding · 3D excursion · sliding length ℓ · antenna effect · τ₁ = τ₃ optimum · cryptic splice site (review) · exon definition (review)

---

## Next recall prompts

**Recall 1 (C2 part 2a, why not slide the whole way).** Sliding along DNA checks every site it passes. Why doesn't the repressor just slide along the whole 4.6-million-base-pair genome until it hits the operator? *Answer shape:* one clause, filling in: "Because the time to slide a distance grows as the ___ of that distance."

<details>
<summary>Answer</summary>

Square. A 1D random walk keeps going back over sites it has already checked, and the time to cover distance x grows as x². Over millions of base pairs that's far too slow. 3D excursions move the repressor to fresh, random stretches of DNA, and short slides then scan each stretch efficiently.

</details>

**Recall 2 (Block A quiz, Q8).** Pull from `block-a-quiz-2026-11-13.md` at session start. Ask it in parts, one blank at a time. Remaining after Q8: Q9.

**Next unit:** C2 chunk 2, part 2b. Single-molecule tests in living *E. coli* (Elf et al. 2007; Hammar et al. 2012) [research]: measured sliding length, time spent nonspecifically bound, and the repressor often sliding over its operator without binding. Then Ball on protein search (check what the book actually says before presenting it). Then C2 is complete: glossary update with all C2 terms.
