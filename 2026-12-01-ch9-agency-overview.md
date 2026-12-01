# Session notes: Chapter 9 overview, "Agency" (Ball), read as one argument

**Date:** 2026-12-01 · **Side session** (bridges B1 and the agency theme, Theme 6) · **Unit status:** no unit change; B2 still next

**Source:** Fog uploaded 28 Kindle screenshots of Ch. 9 (pp. 334–376) to the project's `Screenshots/` folder. Claude read all 28; they are legible and contiguous, so the chapter is complete. Endnotes 1–15 are cited but their text is not included. Fog chose option 3: one overview session on the whole chapter now, with the pieces revisited later.

Tags: **[consensus]** · **[active research]** · **[Ball]**

---

## Chapter map

| Section | Pages | Content |
|---|---|---|
| (Opening) | 334–336 | Life looks teleological; agency, information, meaning and purpose need a framework |
| Death as Equilibrium | 336–340 | Second Law, entropy as counting; nonliving order (hurricane, solar granules, Fig. 9.1); "dust devils with goals" |
| Schrödinger's Cell | 341–346 | *What Is Life?*: negative entropy, order-from-order, code-script, aperiodic crystal; Crick and Watson's debt |
| What Does It All Mean? | 346–350 | Information and meaning missing from Schrödinger; Shannon strips out meaning; Ball's definition of agency |
| Demon Tales | 351–357 | Maxwell's demon (Fig. 9.2); Szilárd, Landauer, Bennett; ion pumps and motors as demon-like but ATP-paid |
| Prediction Machines | 358–361 | Demon's four features; Wolpert and Kolchinsky; cells ~10× Landauer; Still and Crooks on prediction |
| What Makes an Agent? | 361–367 | Potter and Mitchell's criteria; Friston's free-energy principle; Tononi's integrated information theory |
| Bringing Purpose to Biology | 367–372 | Paley → Darwin; Dennett's intentional stance; Mayr's teleonomy; Ball vs. Dawkins; viruses |
| Adaptation without Evolution | 372–375 | England's dissipative adaptation; Smith and Morowitz |
| Biology Is Not Only Physics | 375–376 | Ball against Mayr's biology-is-special view |

---

## The chapter as one argument

```
 1. PHYSICS            Life = system held far from equilibrium.          [consensus]
        │              Necessary, not sufficient (a flame qualifies).
        ▼
 2. THE PUZZLE         How does molecular-scale order reliably become    [consensus puzzle;
        │              organism-scale order, given molecular noise?        Ball's answer]
        ▼
 3. INFORMATION        Information and free energy are interconvertible: [consensus physics]
        │              Maxwell's demon, Szilárd, Landauer, Bennett.
        ▼
 4. MEANING            Organisms use environment-correlated information  [active research + Ball]
        │              to harvest energy; survival-relevant information
        │              = "meaningful".
        ▼
 5. AGENCY & PURPOSE   Agents do step 4 for their own reasons. Purpose   [Ball, on Potter & Mitchell]
                       is an evolutionary invention, not a figure of speech.
```

The England material is a side branch off step 1 [active research, disputed].

### 1. Death as equilibrium [consensus]
Same as B1: an organism is a non-equilibrium steady state, and death means relaxing to equilibrium. "Dust devils with goals" (p. 340): the "dust devil" half is consensus; "with goals" is what the chapter tries to earn. **This settles the 30 November book lookup:** Ball does discuss thermodynamics at length in Ch. 9.

### 2. Schrödinger's puzzle
- **Puzzle [consensus]:** statistical laws need large numbers of molecules, yet mutations in "incredibly small groups of atoms" change the whole organism reliably.
- **Schrödinger's answer:** a code-script in an aperiodic crystal (ordered but not repetitive, so it carries information). DNA fit; Crick wrote to him in 1953.
- **Ball [Ball]:** right puzzle (taming noise), wrong answer (genes rigidly imposing order). His answer is causal emergence (his p. 214). Most molecular biologists would say the code-script was largely right *about heredity*. Ball's narrower point is that it doesn't explain how reliability survives noise.

### 3. Maxwell's demon [consensus]

**Szilárd engine (1929).** One molecule in a box at temperature T.

```
   insert partition       measure: "left"        isothermal expansion
   ┌─────┬─────┐          ┌─────┬─────┐          ┌───────────┐
   │  •  │     │   ──→    │  •  │     │   ──→    │    •  ──→ │  work out = kT ln 2
   └─────┴─────┘          └─────┴─────┘          └───────────┘  (heat drawn from
                          1 bit stored                           the surroundings)
                          in memory
```

W = kT ln(V_final/V_initial) = kT ln 2 per bit (k = Boltzmann's constant).

| Year | Who | Result |
|---|---|---|
| 1929 | Szilárd | Thought the *measurement* must cost ≥ kT ln 2 |
| 1961 | Landauer | *Erasing* one bit costs ≥ kT ln 2 of dissipated heat |
| 1982 | Bennett | Measurement can be reversible (no cost); the unavoidable cost is erasing the demon's memory |

**Correction to Ball (p. 353):** he credits Landauer (1961) with showing that measurement can be free of entropy cost. That is Bennett's result. Ball brings Bennett in a page later, but only for "forgetting."

**General form [consensus; experimentally confirmed]:** the Sagawa–Ueda bound for feedback control,

  W_extracted ≤ −ΔF + kT · I

where I is the **mutual information** (in nats) between the system and the controller's record. Experiments: Toyabe et al. 2010 (information-to-energy conversion); Bérut et al. 2012 (Landauer erasure cost measured).

**Biology [consensus]:** ion pumps and motor proteins are demon-like but pay in ATP, so the entropy accounting is visible. This links to B1 (ATP far from equilibrium) and C2 (motors as Brownian ratchets).

### 4. Meaningful information and prediction [active research]
- **Still, Sivak, Bell & Crooks (2012):** β⟨W_diss⟩ ≥ I_mem − I_pred (β = 1/kT). Remembering what doesn't predict the future costs dissipation. Ball's "balance memory against prediction" is a fair paraphrase.
- **Kolchinsky & Wolpert (2018):** *semantic information* = the part of system–environment mutual information whose removal (scrambling the correlation, by intervention) would reduce the system's viability. The closest formal version of Ball's "meaning." A research proposal.
- **"Cells ~10× the Landauer limit":** the estimate Claude knows (Kempes, Wolpert et al. 2017) treats *protein synthesis* as computation; Ball says "the total computation done by a cell." Check the endnote before relying on it.

### 5. Agency and purpose [Ball, building on Potter & Mitchell]
**Potter & Mitchell criteria:** (1) thermodynamically distinct, with a boundary; (2) persists over time; (3) endogenous activity, not purely stimulus → response; (4) holistic integration; (5) reasons: selective attention to what matters for goals, with history mattering.

**Ball's further positions [Ball]:** agency "fires up" at the cellular level, with genes and proteins weak at most; purpose is a real evolutionary innovation like eyes; Mayr's teleonomy is useful but his "closed program" in the genome is wrong; viruses "acquire agency" when they infect a cell.

**Corrections and caveats:**
- **Chemotaxis isn't gradient descent [consensus; Berg].** Ball's example of the free-energy principle has a bacterium pick the steepest path. *E. coli* is too small to sense a direction. It compares concentration over time and tumbles less while things improve: a biased random walk (link to C2). Ball's sketch of the free-energy principle is also loose (it minimizes a variational bound on surprise).
- **Integrated information theory** is heavily disputed (2023 open letter by over a hundred researchers calling it pseudoscience). Ball doesn't mention this.
- **Mayr quote (p. 375):** "…an understanding of the *physical* world" is almost certainly meant to be "*living* world." Check against print.

### England's dissipative adaptation [active research, disputed]
Driven systems settle into configurations good at absorbing and dissipating work (shaken sand resonating with the drive), with no replication; Darwinian adaptation as a special case. The objection (from 30 November): high dissipation is generic, so it doesn't select biology's specific organized structures. Ball's "no one knows" undersells how unsettled this is.

---

## Checks

**1.** In Bennett's resolution, where does the unavoidable entropy cost land: (i) measuring, or (ii) erasing the memory? → **"ii"** ✓

**2.** How does *E. coli* find food: (i) sensing the direction of steepest rise, or (ii) comparing now vs. a moment ago and tumbling less when concentration rises? → **"ii"** ✓

**3.** Fill-in: "…one measurement gives the demon one ___ of information, and to keep cycling it must eventually ___ it." → **"bit, erase"** ✓

All three first time, in shape. The one-step format held up on brand-new material.

---

## Terms for glossary v12 (pending; not yet merged into `glossary.md`)

- **Maxwell's demon** — Maxwell's 1867 thought experiment: a "finite being" operating a trapdoor sorts fast from slow molecules, apparently beating the Second Law. Named "demon" by Thomson (1874); Maxwell preferred "valve." Resolved by Landauer + Bennett: the demon must eventually erase its memory, which costs ≥ kT ln 2 per bit. [consensus] Ball uses it as the archetypal agent [Ball].
- **Szilárd engine** — One-molecule heat engine (1929): measure which half the molecule is in, then let it expand isothermally; extracts kT ln 2 per bit of information. [consensus]
- **Landauer's principle (Landauer limit)** — Erasing one bit dissipates at least kT ln 2 of heat (~3 × 10⁻²¹ J at body temperature). Measurement and logically reversible computation can in principle be free (Bennett 1982). Measured experimentally (Bérut et al. 2012). [consensus]
- **Mutual information (I)** — How much knowing one variable reduces uncertainty about another: I(X;Y) = H(X) − H(X|Y). Zero for independent variables. The formal version of "correlation with the environment." Enters the Sagawa–Ueda bound W ≤ −ΔF + kT·I. [consensus]
- **Thermodynamics of prediction** — Still, Sivak, Bell & Crooks (2012): a system driven by a signal dissipates at least kT × (I_mem − I_pred), the non-predictive part of what it remembers. [research, well-cited]
- **Semantic information** — Kolchinsky & Wolpert (2018): the part of system–environment mutual information that is causally necessary for the system to keep itself alive, found by scrambling correlations and seeing whether viability drops. Formal candidate for Ball's "meaningful information." [research]
- **Aperiodic crystal / code-script** — Schrödinger's 1944 prediction: hereditary information sits in a molecule that is ordered but not repetitive. Fitted by DNA. [consensus history]
- **Teleonomy** — Mayr's term for goal-directedness that "owes its goal-directedness to the influence of an evolved program"; programs either closed (fixed in DNA) or open (learning adds information). Ball accepts the term but rejects the closed-program idea [Ball].
- **Intentional stance** — Dennett: predicting a system's behavior by treating it *as if* it were a rational agent with beliefs and desires. Ball calls biology's version the "purposive stance" and wants more than "as if" [Ball].
- **Chemotaxis (run and tumble)** — How bacteria such as *E. coli* move toward food: straight runs broken by random tumbles; tumbling less often when concentration is rising (compared over ~1 s) biases the walk up the gradient. Too small to sense direction directly. [consensus; Berg]
- **Free-energy principle** — Friston: agents act to minimize variational free energy, an upper bound on surprise about their sensory states. [research; broad and contested]
- **Integrated information theory (IIT)** — Tononi: measures a system's integration of information (Φ) from the structure of its interaction network; proposed as a theory of consciousness. [research; heavily disputed]
- **Dissipative adaptation** — Update the existing "Dissipation-driven adaptation" entry: Ball, Ch. 9 pp. 372–375, quotes England that adapted-looking structures need not "have had parents"; Smith & Morowitz argue life is thermodynamically likely.
- **Agency** — Update the existing entry: Potter & Mitchell's criteria (listed above); Ball's demon-based four features (goal; collects goal-relevant information; stores it; acts on it).

---

## Next recall prompts

The two from 30 November stay queued for the next B-block session. Add one for later:

**Recall (Ch. 9 overview).** A demon has a memory that holds 1,000 bits and is now full. *Answer shape:* one word: what must happen before it can make another useful measurement?

<details>
<summary>Answer</summary>

"Erase" (or "reset"). Each erased bit costs at least kT ln 2 of dissipated heat, and that is where the demon pays back what it gained (Landauer, Bennett).

</details>

**Next unit step:** B2: Enzymes and catalysis. The fuller Maxwell's demon / information-thermodynamics extension (Szilárd engine worked through, proofreading as erasure) stays slotted after B2 or with the agency theme.
