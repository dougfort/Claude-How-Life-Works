# Session notes — Recalls + C2 chunk 2, part 2b: facilitated diffusion in living cells, and Ball

**Date:** 2026-11-27 · **Theme 0, Block C** · **Unit status after session:** **C2 ☑** (all chunks done; Ball checked; glossary v9)

---

## Recall 1 (C2 part 2a): why not slide the whole genome

*Prompt:* Sliding checks every site it passes. Why doesn't the repressor slide along the whole 4.6-million-base-pair genome? *Shape:* "Because the time to slide a distance grows as the ___ of that distance."

- Fog: "square." **✓ unaided.**
- Why it matters: a 1D walk keeps going back over sites it has already checked (time ∝ distance²). 3D jumps move the repressor to fresh stretches, and short slides scan each one efficiently.

---

## Recall 2 (Block A quiz, Q8): where codon meaning is fixed

**Reminder given:** a codon is a three-letter word in the mRNA. A tRNA is an adapter: one end carries an amino acid, the other end has an anticodon that pairs with the codon. Two steps involve the tRNA: (1) the synthetase enzyme attaches an amino acid to the tRNA; (2) in the ribosome, the anticodon pairs with the codon.

### Part (a): which step fixes the meaning?

- Fog: "2" **✗.** It's an easy guess, because the ribosome is where codon and tRNA visibly meet.
- Diagram given:

```
        amino acid          ← attached in step 1
            │                  (by the synthetase enzyme)
     ┌──────┴──────┐
     │    tRNA     │        (about 7 nanometers long;
     │  (L-shaped  │         the two ends are far apart)
     │   adapter)  │
     └──────┬──────┘
       ┌─┬─┬─┐
       │A│C│G│  anticodon   ← paired in step 2
       └─┴─┴─┘                (inside the ribosome)
       │U│G│C│  codon on the mRNA
  ─────┴─┴─┴─────────────
```

- One-step: does the ribosome also check which amino acid is on the far end? → **"no"** ✓
- One-step: a wrong amino acid on a tRNA with the correct anticodon: (i) rejected, or (ii) put into the protein anyway? → **"ii"** ✓
- Fill-in: "The meaning of a codon is fixed at step **1**, when the synthetase attaches the amino acid, because in step 2 the ribosome only checks the **anticodon** and never the amino acid." **✓** (Fog wrote "i" for step 1, which Claude read as 1.)

### Part (b): the experiment

- Setup given: Chapeville et al. 1962 took tRNA for cysteine, already loaded with cysteine, and chemically converted the attached cysteine into alanine. The anticodon was left untouched.
- Question: where did the alanine end up? Fog: "Wherever a **cysteine** codon appeared in the mRNA." **✓**
- Note: Claude described the setup, so this tested the conclusion rather than recall of the experiment.
- **Q8 passed with correction.** Q9 is the last quiz question left.

---

## C2 chunk 2, part 2b: does facilitated diffusion happen in living cells?

**Unit key:** ms = millisecond · µm²/s = square micrometers per second (unit of D) · bp = base pair

### 1. Elf, Li & Xie 2007, *Science* [experimental result, widely accepted]

- **Method:** a fluorescently tagged lac repressor is filmed one molecule at a time in living *E. coli*. A freely diffusing repressor blurs across the cell; one held on DNA shows up as a tighter spot.
- **Results:** about **90%** of search time is spent nonspecifically bound to DNA (about 87% in the detailed analysis). Each stint on the DNA lasts **under 5 ms**. The sliding diffusion coefficient, measured on stretched DNA in a test tube, is D₁ ≈ 0.046 µm²/s ≈ 4 × 10⁵ bp²/s.
- **Estimate:** ℓ = √(2D₁τ₁) ≈ √(2 × 400,000 × 0.005) ≈ 60 bp. Li & Xie (2011, *Nature* review) estimate about 100 bp inspected per landing, which gives about a 100-fold speed-up. That matches the Riggs gap.

**Check (one step):** the optimum is τ₁ = τ₃ (50% on DNA) and the measurement is about 90%. More or less time on DNA than the optimum? → **"more"** ✓

**How much that costs.** With x = τ₁/τ₃, T ∝ (x + 1)/√x. At the optimum x = 1, which gives 2. At 90% bound x = 9, which gives 10/3 ≈ 3.3. So the search is about **1.7× slower** than the optimum. The minimum is shallow. *(This is Claude's back-of-envelope figure from the simple model, not a published number.)*

### 2. Hammar et al. 2012, *Science* [experimental result; interpretation is active research]

- **Method:** change the DNA around the operator and time how fast the repressor finds it in living cells.
- **Results:** the repressor slides **45 ± 10 bp** on chromosomal DNA. **Other DNA-bound proteins near the operator block sliding.** In over 90% of cases it **slides over the operator several times before binding**. One repressor takes **3–5 minutes** to find one operator, matching the facilitated-diffusion prediction (3.5 minutes).
- In vivo sliding (45 bp) is much shorter than in-vitro estimates (Marklund et al. 2013 give about 240 bp in vitro). Obstruction by other proteins is part of the reason. *(This connects to C3, crowding.)*

```
  other protein                                 other protein
  parked on DNA                                 parked on DNA
      ▓▓                                             ▓▓
  ════▓▓══════════════════[OPERATOR]═════════════════▓▓════  DNA
      ▓▓   ←── slide ──→ ··· passes over ··· ←── slide ──→
           blocked here     often doesn't         blocked here
                            stop the first time
```

### 3. The speed–stability paradox [theory: Slutsky & Mirny 2004; idea textbook-level, details active research]

- **To slide fast**, the repressor needs about the same binding energy at every base pair (a smooth landscape). Strong sequence reading would make the landscape rough, and it would get stuck at near-matches.
- **To stop at the operator**, it needs to bind the operator far more tightly than anything else.
- **Proposed resolution:** two modes. A loose **search mode** that barely reads sequence, and a tight **recognition mode** that it must switch into at the operator. The switch often doesn't happen in time, so it slides past and comes back.
- **Link to the 90% figure:** spending more time on DNA than the simple optimum gives more passes over the operator for each nearby landing, which helps make up for the missed switches. Hammar et al. call this a trade-off between fast search and fast binding at the target.

**Check (one step):** in search mode, does it bind all DNA (i) about equally strongly, or (ii) much more strongly at operator-like sequences? → **"i"** ✓

**Assembly fill-in:** "In search mode the repressor binds all DNA about **equally strongly**, so it slides quickly, but it often fails to **bind** when it reaches the operator, and slides past it." **✓**

- Precision note: more exactly, it fails to **switch into recognition mode**, the tight-binding state. "Bind" is right in effect.

---

## Ball on protein search (checked against the book)

Claude couldn't find Ball's treatment by web search, so Fog searched the book.

- **p. 114 (Fog's quote):** the *lac* operon as the genetic unit for switching between metabolisms, showing "how one gene (here the lacI gene that encodes the repressor protein) may regulate the activity of another." **Assessment:** standard history (Jacob & Monod, ~1960–61), consensus, not Ball's own interpretation. Two precision points: the gene is ***lacI***, with a capital letter I (for "inducibility"), not the numeral 1; and strictly lacI regulates three genes (lacZ, lacY, lacA) through the operator. This is the switch's *genetics*, not the *physics* of finding the site.
- **p. 147 (Fog's quote):** "This search problem becomes solvable because the landscape is not really so flat but is funnel-shaped, rapidly sequestering the search into the right neighborhood." **Assessment:** this is about **protein folding** (Levinthal's paradox and the folding funnel, A5), not transcription-factor search. Consensus physics.
- **Conclusion:** Ball doesn't appear to discuss facilitated diffusion. This rests on two searches; a passage elsewhere can't be ruled out, but further searching isn't worthwhile.

### A connection his folding passage suggests: two search problems

| | Protein folding (A5) | Repressor finding its operator (C2) |
|---|---|---|
| Naive search | try every shape at random | 3D diffusion straight onto a 20-bp target |
| Why that's too slow | astronomically many shapes | target too small; k_on would be ~100× lower than measured |
| What fixes it | funnel-shaped landscape steers it downhill | sliding turns nearby DNA into an antenna, a bigger effective target |
| Landscape language | must be smooth enough to slide downhill, not trapped in false minima | must be smooth for fast sliding, yet operator must stand out (speed–stability) |

In both, a rough energy landscape traps the searcher.

**Check (one step):** in both cases, what makes the search fast? (i) the molecule moves faster, or (ii) it doesn't try possibilities blindly, because something narrows where it looks. → **"ii"** ✓

**C2 ☑.** Glossary updated to v9 with all C2 terms.

---

## Terms introduced (now in glossary v9)

single-molecule tracking · residence time · in vivo / in vitro · obstruction (of sliding) · speed–stability paradox · search mode / recognition mode · rough vs. smooth energy landscape · operator / operon · lacI

---

## Next recall prompts

**Recall 1 (C2 part 2b).** In living cells the lac repressor spends about 90% of its search time on DNA, more than the 50% the simple model calls optimal. Give the reason suggested by the "slides past the operator" finding. *Answer shape:* fill in: "Because in search mode it often fails to ___ at the operator, extra time on DNA gives it more ___ over the operator before it leaves."

<details>
<summary>Answer</summary>

"switch into recognition mode" (or "bind"); "passes." Its search mode binds all DNA about equally, which is good for fast sliding but bad for stopping. So it often slides over the operator without catching it, and staying on the DNA longer gives it repeated chances. The cost of being away from the τ₁ = τ₃ optimum is small, about 1.7× by the simple model, because the minimum is shallow.

</details>

**Recall 2 (Block A quiz, Q9).** Pull from `block-a-quiz-2026-11-13.md`. Ask in parts, one blank at a time. Draw the growing chain tip for polymerase and ribosome first, since it's about *where* the energy sits.

**Next unit:** B1, free energy, equilibrium, and why life runs far from equilibrium.
