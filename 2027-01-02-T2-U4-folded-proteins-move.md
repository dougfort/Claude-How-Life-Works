# Theme 2, unit 4: folded proteins that move

2027-01-01 / 01-02 · Theme 2 (molecular fuzziness), unit 4 · one thread · Status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position

---

## Recall (unit 3)

Both grips (100 on the right partner, 1 on the wrong) get ten times weaker. Less choosy, more choosy, or just as choosy? → **"iii sure"** ✓ Still 100 to 1.

---

## 1. Action at a distance: allostery [consensus]

**Picture.** Squeeze a clothespin's handles and the jaws open at the other end. Your fingers never touch the jaws.

| Clothespin | Lac repressor |
|---|---|
| handles | pocket for the inducer |
| jaws | the part that grips DNA |
| hinge and arms | the folded body in between |
| squeezing | the inducer settling in |

**Allostery** ("other place"): something attaching at one site changes how a different site works. The repressor's pocket is roughly 4 nanometers from the DNA.

```
  normal:   inducer → pocket fills → body shifts → grip loosens
  stiff:    inducer → pocket fills → body stuck  ✕ grip stays tight
```

**Check.** The repressor's body is made stiff; pocket and grip are normal; the inducer fills the pocket. The grip → "i guess" (loosens) ✗. It stays tight, because the change can't cross the body. The first clothespin drawing was also hard to read; the chain above replaced it.

**New case.** A drug settles on the far side of an enzyme and chemistry stops, with the active site empty. How? → **"i sure"** (the shape change reached the active site) ✓

## 2. How it works: two shapes and a shifted mix [consensus, as a simple model]

**Picture.** A garden gate hangs shut. Wind sometimes swings it open. A wedge fits under it only when it's open. The wedge doesn't push; it catches the gate and keeps it open.

| Gate | Lac repressor |
|---|---|
| shut (usual) | grips DNA tightly |
| open (now and then) | grips DNA loosely |
| wind | heat |
| wedge | inducer, which fits the loose shape much better |

If the inducer fits only the loose shape, it multiplies that shape's Boltzmann weight:

$$\frac{\text{loose}}{\text{tight}} = e^{-\Delta G/k_BT}\left(1 + \frac{[\text{inducer}]}{K_d}\right)$$

ΔG = cost of going from tight to loose; K_d = for the inducer on the loose shape.

**Rule: whatever shape the molecule fits, you get more of that shape.**

The clothespin (the molecule forces the change) and the gate (the molecule catches a change heat made) are two routes. Real proteins can use a mix of both, and the final proportions don't depend on the route.

**Check.** A molecule fits only the tight shape. Average grip → **"i guess"** (stronger) ✓ A latch instead of a wedge.

**Own words.** The wedge never pushes, so why is the gate open most of the time? → "heat causes the gate to open occasionally and then the wedge keeps it open" ✓ complete

## 3. Motion can set an enzyme's speed [consensus for this enzyme]

**Picture.** A photo booth: the flash is instant, the curtain is slow, so the curtain decides how many people get through.

**Adenylate kinase** moves a phosphate between two ADPs, making ATP and AMP. Two lids close over the active site and must open again to let the products out.

| Photo booth | Adenylate kinase (*E. coli*) | Speed |
|---|---|---|
| flash | phosphate moves (chemistry) | more than 5,000 per second |
| curtain opens | lids open | about 190 per second |

Time per round ≈ 1/5000 + 1/190 seconds, nearly all of it the lids.

**Check.** Which helps more, doubling the chemistry or the lid opening? → **"ii sure"** (lids) ✓

## 4. Does motion help the chemical step itself? [research, disputed]

Chemistry is a ball getting over a hill (the activation barrier). Two explanations for why an enzyme speeds it up:

| | Hill height | Shove |
|---|---|---|
| what the enzyme does | its charges already sit where the half-finished reaction needs them | its movements push the reaction over |
| who | Arieh Warshel and colleagues | several groups, in different versions ("shove" is a simplification) |
| in k ∝ e^(−ΔG‡/k_BT) | ΔG‡ smaller | factor in front bigger |

**Test case: DHFR, 2011.** An altered, stiffer enzyme did its chemistry more slowly. Its makers credited the lost motion. Warshel's group calculated that the change had also moved its charges, making the hill taller. Both explanations predict "slow," so the speed alone can't decide.

**Checks.**

1. Which explanation does Warshel's result fit? → "ii sure" (kick) ✗. It's hill height. The labels invited the slip: a *higher* hill had to be matched to an idea called "*lower* hill." Renamed, and drawn as three frames.
2. Movement same, one charge gone, slower → **"i guess"** (hill height) ✓
3. Charges and hill same, movement damped, slower → **"ii sure"** (shove) ✓

**How to sort them: ask what changed.**

**Where it stands.** Warshel's side says no experiment has shown motion speeding the chemical step. Part of the fight is over the word "motion": slow shape changes that bring charges into place are widely accepted; a shove during the crossing looks small in most calculations found. Claude's view: Warshel's side has the better case on the narrow question. Caveat: two of the sources are reviews by Warshel's own group. Section 3 isn't affected.

## 5. Ball (p. 163)

| Ball says | Claude's assessment |
|---|---|
| A protein's structure is better seen as a set of shapes, like a dancer's poses. | Fair, and mainstream. |
| Flexible loops around active sites give enzymes several functions; altering loop motions can give new ones. | Reasonable. But altering a loop also moves its charges, so motion alone may not deserve the credit. |
| Disorder is likely "a key enabler" of allostery (Hilser and Thompson). | Useful, stated too strongly. The 2007 paper is a mathematical model, and the mostly folded lac repressor does allostery well. |

In the model, each part of a protein can be folded or unfolded, and the signal is strongest when the protein is balanced between states to begin with.

**Check.** Protein A is always in shape 1; B flips 60/40. Which can pass a signal by shifting its mix? → **"B sure"** ✓

---

## Closing explain-back

**Question.** An enzyme flips between shape 1 (active site works) and shape 2 (it doesn't). A drug fits a far-side pocket that exists only in shape 2. How does it nearly stop the chemistry?

- Fog asked first: does the drug in its pocket reduce the chance of flipping back to shape 1? **Yes.** To flip back, the enzyme must let go of the drug and lose the contacts holding it.
- "The enzyme flips between shape 1 and shape 2 on its own. When it is in shape 2 the drug can fit its pocket. When there is a lot of the drug, more [of] it will be present when the enzyme changes to shape 2 and will occupy the pocket. sure." ✓
- Missing step, asked alone → "The active [site] doesn't work in most instances of the enzyme." ✓

```
  heat flips the enzyme into shape 2
    → the drug takes the pocket
    → flipping back becomes rare
    → in most copies the active site doesn't work
    → the chemistry nearly stops
```

## Takeaways

- Allostery: attaching at one site changes another site through the protein's shape.
- A molecule can do this without pushing. It catches the shape it fits, and the mix shifts.
- For some enzymes a shape change, not the chemistry, sets the pace.
- Whether motion speeds the chemical step itself is disputed; the evidence leans toward charges already in place.

## Terms for glossary (merged in v37)

New: Adenylate kinase; Allostery; Conformational selection; DHFR; Rate-limiting step. Updated: Electrostatic preorganization; Induced fit; Lac repressor.

## Sources

- Adenylate kinase speeds: https://pmc.ncbi.nlm.nih.gov/articles/PMC4318763
- Lid opening limits two adenylate kinases (abstract): https://scholarworks.brandeis.edu/esploro/outputs/journalArticle/Linkage-between-dynamics-and-catalysis-in/9923957816001921
- Moliner 2011, commentary on the DHFR studies: https://pmc.ncbi.nlm.nih.gov/articles/PMC3174583
- Kamerlin & Warshel 2010, review (abstract): https://portal.research.lu.se/en/publications/at-the-dawn-of-the-21st-century-is-dynamics-the-missing-link-for-/
- Warshel & Bora 2016, review: https://pmc.ncbi.nlm.nih.gov/articles/PMC4866948
- Hilser & Thompson 2007: https://pmc.ncbi.nlm.nih.gov/articles/PMC1895946
- Ball, *How Life Works*, p. 163

(Papers read as abstracts or machine summaries, not in full. The repressor's 4 nanometers and the existence of stiff-type mutants are from Claude's general knowledge; the snapshot numbers are made up.)

## Next recall prompt

**Recall (Theme 2, unit 4).** An enzyme flips between a working shape and a resting shape. A new molecule fits only the **working** shape. You add a lot of it, and it doesn't block the active site. Does the enzyme's chemistry (i) speed up (ii) slow down?

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(i). You get more of whatever shape the molecule fits, so more copies are in the working shape.

</details>

**Next:** Theme 2, unit 5: droplets again. Do they control genes, and what happens when they harden?
