# Theme 2, unit 2: shapeless proteins that attach

2026-12-30/31 · Theme 2 (molecular fuzziness), unit 2 · one thread · Status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position

---

## Recall (unit 1)

The *ensemble* of a shapeless protein is (i) its most common shape (ii) all the shapes it takes, and how often → **"ii sure"** ✓

---

## 1. Attaching and folding into a shape [consensus]

**Picture.** A limp silk glove has countless shapes on a table. On a hand it has one, because the hand holds it there. Pull the hand out and it goes limp again.

| Everyday | Cell |
|---|---|
| limp glove | shapeless stretch of protein |
| hand | folded partner protein |
| glove on the hand | the stretch, folded onto its partner |

**Example: CREB**, an activator (a protein that comes and goes, sits on an enhancer, and helps reading start). One shapeless stretch of it attaches to a folded helper protein (CBP) and coils into two short spirals (helices).

```
 1. alone             2. on the helper        3. alone again

   o-o   o-o           ⌇⌇⌇⌇   ⌇⌇⌇⌇              o-O   o-o
  o   o-O   o            O  O  O               o   o-o   O
                       └─ groove ─┘
 nowhere to hide      oily beads hidden       nowhere to hide
 many shapes          one shape               many shapes
```

- Alone, the stretch has too few oily beads to build a hiding place from water. The helper supplies one: an oily groove. Coiling lines the oily beads up along one side so they fit.
- This is **coupled folding and binding**: the chain folds as part of attaching.
- Detail not taught in the session: in cells the stretch grips well only after a phosphate group is added to it. NMR work suggests it touches the helper first and folds afterwards.

**Check.** The helper lets go. The stretch (i) keeps its spirals (ii) goes back to many shapes → **"i guess"** ✗. The picture hadn't shown what happens when the hand comes out. Fixed with frame 3: same chain, same water, so same behavior as frame 1. The chain keeps no memory of having been folded.

**New case.** The groove is lined with water-loving beads instead. The stretch (i) coils there (ii) stays shapeless → **"ii sure"** ✓

## 2. What folding costs [consensus]

**Picture.** Earn $10 for a job, pay a $7 fare, keep $3. The pay was good; what's kept is modest.

| Everyday | Chain |
|---|---|
| $10 earned | good contacts with the groove |
| $7 fare | giving up its possible shapes (entropy) |
| $3 kept | the grip left over |

If the free chain has W equally likely shapes and only one fits:

$$\Delta G_{\text{attach}} = \underbrace{\Delta G_{\text{contacts}}}_{\text{negative}} + \underbrace{k_BT \ln W}_{\text{positive: the price}}$$

**Check.** Same contacts; version A takes very many shapes when alone, version B is already coiled half the time. Which holds more tightly? → **"B sure"** ✓

**Real case: p53.** An activator that stops damaged cells from dividing. A shapeless stretch of it folds into a spiral on Mdm2, which holds p53 back and gets it destroyed. Altering p53 so the stretch was coiled more of the time when alone made the grip on Mdm2 tighter, and cells failed to stop dividing after DNA damage (Borcherds et al. 2014) [one study for the effect in cells]. The price of folding works like a setting that evolution can adjust.

**Check (own words).** "B holds more tightly because, when it attaches, B…" → "something to do with entropy but I don't know how to put it into words" ◐: right quantity, no wording. Counting shapes (1,000 → 1 against 2 → 1), then: which gives up more shapes? → **"A sure"** ✓

## 3. Attaching and staying loose [consensus that it happens]

**Picture.** Two strings of magnetic beads, one all north, one all south, in a shaken jar. They cling, but no bead keeps the same partner.

```
  moment 1            moment 2            moment 3

  + + +               − − + +             + − −
   − − − +           + +  −  −           −  + + −
     + −  −             − +               +  −  +

        always together, never one shape
```

- **Histone H1** (net charge +53, sits on wound-up DNA; small folded part, long shapeless tails) and **prothymosin α** (net charge −44, helps H1 move around). Attached, the shapeless parts stay shapeless and keep moving.
- A pair like this is a **fuzzy complex**.

**Check.** Which gives up more shapes on attaching, C (CREB's stretch) or P (prothymosin α)? → **"C sure"** ✓

## 4. What is settled and what isn't

- **Settled [consensus]:** the two attach, stay loose, and are held by opposite charges.
- **Disputed [research]:** how tightly, at the same salt level (165 mM).

| Group | Method | Half attached at (K_d) |
|---|---|---|
| Borgia et al. 2018 | dyes on single molecules (smFRET) | ~2 × 10⁻¹² M |
| Feng et al. 2018 | heat of mixing, no dyes (ITC) | ~5 × 10⁻⁷ M |

A factor of about 200,000. Feng's group blames the dyes.

**Check.** Lots more salt covers the charges. The grip becomes (i) weaker (ii) tighter → **"i sure"** ✓

## 5. Ball (around pp. 161–162)

- Some disordered proteins "fold on binding" into a shape that depends on the partner; others form "fuzzy unions." Both [consensus] as phenomena.
- **[Ball]:** because this looseness sits at the cell's most important junctions, "the whole logic" of how information is passed around needs rethinking.
- He says disordered proteins can't have lock-and-key specificity. Fair if that means a rigid fit, but loose isn't the same as unselective: CREB's stretch needs the right kind of groove. (Unit 3.)
- He puts disordered segments at 37–50% of the human proteome; unit 1 used about a third. The figure depends on the prediction method.
- **Claude's view:** the biology on these pages is mostly sound; the conclusion is bigger than this evidence.

---

## Closing explain-back

**Question.** CREB's stretch has many good contacts with its helper but holds on only modestly. Why? (one sentence, using "shapes") → **"I don't know"** ✗ (Claude's error: the whole chain asked at once)

**In steps.** $10 / $7 / $3 picture, then: what does the stretch give up? → **"possible shapes"** ✓

**New case.** A chemical staple locks a floppy chain into its spiral before it meets its partner. It often grips more tightly because it… → **"has fewer choices"** ✓ on the cause. Last link supplied by Claude: *so it has less to give up when it attaches, and pays a smaller price.*

Two limits on the staple case: the locked shape has to be the one that fits, and real staples can also change the contacts, so tighter grip is common but not guaranteed.

## Takeaways

- Some shapeless chains fold on their partner; the partner supplies what the chain lacks alone.
- Folding is paid for in lost shapes, so good contacts can still give a modest grip.
- Some pairs never settle: held by opposite charges, loose throughout.

## Terms for glossary (merged in v35)

New: CREB; Fuzzy complex; p53; Prothymosin α. Updated: Coupled folding and binding; Salt screening.

## Sources

- Turjanski et al. 2008, on CREB's stretch (pKID) and KIX: https://pmc.ncbi.nlm.nih.gov/articles/PMC2675572
- Borcherds et al. 2014, p53–Mdm2: https://digitalcommons.usf.edu/bcm_facpub/165
- Borgia et al. 2018, *Nature* 555: https://pmc.ncbi.nlm.nih.gov/articles/PMC6264893
- Feng, Zhou & Bai 2018, *Biochemistry* 57: https://pmc.ncbi.nlm.nih.gov/articles/PMC7984725
- Ball, *How Life Works*, pp. 159–166

(Papers read as abstracts or summaries, not in full.)

## Next recall prompt

**Recall (Theme 2, unit 2).** Two chains make the same contacts with the same partner. Chain 1 takes thousands of shapes when alone. Chain 2 takes only a few. Which one pays the **smaller** price when it folds onto the partner?

Answer shape: "1" or "2" plus "sure" or "guess."

<details>
<summary>Answer</summary>

Chain 2. It has fewer shapes to give up, so more of the pull from the contacts is left over as grip.

</details>

**Next:** Theme 2, unit 3: one protein, many partners. How weak, loose contacts can still be selective.
