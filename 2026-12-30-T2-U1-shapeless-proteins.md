# Theme 2, unit 1: proteins with no fixed shape

2026-12-30 · Theme 2 (molecular fuzziness), unit 1 · one afternoon, one thread · Status: ☑ done (passed)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position

**Theme 2 route (proposed today):** 1. proteins with no fixed shape · 2. what happens when they attach · 3. one protein, many partners · 4. folded proteins that move · 5. droplets again · 6. is the cell a machine?

---

## Recall (acetyl tags, from the Theme 1 review)

Fog asked for a picture: "I'm still not clear on the acetyl tags."

**What fixed it.** The word "tag" sounds like something that fastens. An acetyl tag is a **cover over something sticky**: paper over tape. It cancels a positive charge on the spool, so the negative DNA is held less tightly there.

```
 patch without a tag          patch with a tag

 ==== DNA (−) ====            ==== DNA (−) ====
   [sticky patch +]                 (gap)
 #### spool ####                 [acetyl tag = cover]
                                 [sticky patch]
 held                         #### spool ####     not held here
```

- Tags taken off, DNA is held (i) more tightly (ii) more loosely → **"i sure"** ✓
- New case: tags **added** where the enhancer is wound up; which comes first, (i) activator grips (ii) DNA loosens → **"ii sure"** ✓

```
tags off → DNA held tighter → activator loses its grip → gene read less
```

---

## 1. Why some proteins never settle into a shape [consensus]

A string of beads in water, some oily and some water-loving.

```
 many oily beads (O inside)        few oily beads: one string, three moments

      o - o - o                      o-o              o-o-o         o
     o  O - O  o                        o-O-o        O     o         o-o-O
      o O - O o                             o-o       o-o             o-o
        o - o
   balls up, stays put               never settles into one shape
```

| Everyday | Cell |
|---|---|
| string of beads | protein chain |
| oily beads | oily (hydrophobic) side chains |
| water-loving beads | side chains that like water, many charged |

- Hiding oily side chains frees the water around them, which pays for folding (unit A5). With few oily beads there is little to gain.
- Charges of the same sign push apart, which also keeps the chain open.
- A disordered protein isn't broken or waiting to fold. Wriggling is its normal state.

**Check.** Chain X: 45% oily, 15% charged (mixed). Chain Y: 15% oily, 40% charged (nearly all −). Which has no fixed shape? → **"Y sure"** ✓

## 2. Describing something with no shape [consensus]

**Picture.** Photograph two people every minute. For a sleeper, one photo is enough. For a toddler loose in a room, only the whole pile of photos is a description. That pile is the **ensemble**: all the shapes the chain takes, and how often it takes each.

$$p(\text{shape}) \propto e^{-G(\text{shape})/k_BT}$$

A folded protein has one narrow peak. A disordered one has a broad distribution over many shapes of similar free energy. The distribution is broad, but the sequence still sets it.

**Check.** X-rays add up billions of copies. For a disordered protein the sum is (i) sharp (ii) a faint blur → **"ii sure"** ✓ Disordered stretches often show up as gaps in X-ray structures, one reason they were overlooked.

**Width of the chain** (N = number of beads):

| | Width grows as | Chain 8 times longer |
|---|---|---|
| Folded (packed ball) | N^(1/3) | 2 times wider |
| Shapeless (random walk) | about N^(1/2) | about 2.8 times wider |

The exponent rises toward 0.6 when beads repel (0.598 ± 0.028 in chemically unfolded proteins, Kohn et al. 2004) and falls when they stick to each other.

**Check (own words).** Swap many of Y's charged beads for oily ones. "The chain becomes narrower because the oily beads…" → **"ball up and stay put"** ◐: what they do, not why. Missing: they gather **to hide from the water**. Also, narrower doesn't have to mean one fixed shape.

**New case.** The string with many oily beads sits in **oil** instead of water. Is there still a reason to gather? → **"ii [no] sure"** ✓

## 3. How common, and what is disputed

- **How common:** about a third of the amino acids in human proteins are predicted to be in disordered stretches (32.8% in Alderson et al. 2022, preprint). Usually one protein has both kinds of part, like a kite with a stiff frame and a floppy tail. [consensus that it is common; the figure depends on the prediction method]
- **Inside cells:** α-synuclein stays disordered in living mammalian cells, though more compact than in a test tube (Theillet et al. 2016). [research; one protein doesn't settle it for all]
- **Agreed:** "sequence → one shape → job" is not the whole story.
- **[Ball]:** he reads disorder as counting against the cell as a machine run from a genetic program. Exact wording still to be checked against his protein chapter (unit 6).
- **The reply [research]:** sequence still decides a great deal; it sets a spread of shapes instead of one. Tesei et al. 2024 simulated 28,058 human disordered regions and report conformational properties conserved across related species.
- **Claude's view:** disorder defeats "one sequence, one shape" but doesn't show that sequence stops mattering.

**Check.** The bead-swapping result fits (i) sequence affects behavior (ii) sequence makes no difference → **"i sure"** ✓

---

## Closing explain-back

**Question.** Why does chain Y never settle into one shape, when chain X does?

**Fog's answer:** "If chain Y has few enough oily beads there is not one optimum configuration that hides them from the water. The configuration can change without a lot of energy." ✓

**Feedback.** Complete: cause (little to hide from the water), consequence (no single best shape), and the flat energy landscape, which had appeared only as a formula. Precise form: many shapes have nearly the same *free* energy, within a few k_BT of each other, so ordinary thermal jostling moves the chain between them.

## Takeaways

- Few oily beads and many like charges → no single best shape.
- Describe a shapeless protein by its ensemble, not by one picture.
- No fixed shape is not the same as no rules.

## Terms for glossary (merged in v34)

New: Conformational ensemble; Scaling exponent ν (chain width). Updated: Intrinsically disordered protein / region; Histone acetylation.

## Sources

- Kohn et al. 2004, *PNAS*, dimensions of chemically unfolded proteins
- Alderson et al. 2022, bioRxiv 2022.02.18.481080
- Theillet et al. 2016, *Nature* 530
- Tesei et al. 2024, *Nature* 626

(Read as abstracts or web summaries, not in full.)

## Next recall prompt

**Recall (Theme 2, unit 1).** A shapeless protein is described by its *ensemble*. What is that?
(i) the one shape it takes most often (ii) all the shapes it takes, and how often it takes each

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii). It is the whole pile of photos, not the most common photo.

</details>

**Next:** Theme 2, unit 2: what happens when a shapeless protein attaches to a partner. Some fold onto it, and some stay loose.
