# Theme 1, unit 6: from genes to traits (many genes, small effects)

2026-12-28 to 12-29 · Theme 1, unit 6 · one thread, three short sittings · Unit status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position (none used in this unit). Percentages in the enhancer pictures are made up.

---

## 1. Recall (unit 5)

**Question.** Two genes shut each other off; V is high. V is removed long enough for U to build up. Which is high later?
- *My answer:* i, U, sure ✓

---

## 2. Many small pushes

**Picture.** A stack of cards, thick or thin at each position. No single card matters much.

```
 position      1      2      3      4      5      6
 Ann         THICK  thin   THICK  thin   thin   THICK    3 thick
```

| Stack of cards | Person |
|---|---|
| A position in the stack | A place in the DNA where people differ |
| Thick or thin card | Which version of the DNA the person has there |
| Height of the stack | The DNA's total push on body height |

A place where people's DNA differs is a **variant**, often a single base pair. Height depends on thousands of them **[consensus]**; among those found by 2014, the median shift was about [1.4 mm](https://pmc.ncbi.nlm.nih.gov/articles/PMC5536862).

Left out of the picture: two copies of each position, unequal card thickness, and surroundings.

**Check.** Ben's stack is exactly as tall as Ann's. Must his thick cards be at the same positions?
- *My answer:* ii, no, sure ✓. There are 20 ways to have 3 thick cards out of 6.

---

## 3. Why heights form a bell curve

A coin toss at each of six positions gives 64 stacks:

```
 thick cards    ways to get it
     0          █                       1
     1          ██████                  6
     2          ███████████████        15
     3          ████████████████████   20
     4          ███████████████        15
     5          ██████                  6
     6          █                       1
```

With thousands of positions this blurs into a bell curve. Such a trait is **polygenic**. **[consensus]**

$$G = \sum_i a_i x_i$$

*x*ᵢ is the version at position *i*; *a*ᵢ is how much it adds. A sum of many small, nearly independent terms tends to a Gaussian (central limit theorem).

**Check.** A trait splits people into two separate groups with nobody in between. This fits:
- *My answer:* i, one position with a large effect, sure ✓

---

## 4. Why one variant does so little

**Picture.** A dimmer switch: a small nudge changes the brightness a little and doesn't break the lamp.

```
 ANN   activators in cell:  A A A A
       [ enhancer: good fit for A   ]~~~[ gene ]▶▶▶▶▶     A there 50% of the time
 BEN   activators in cell:  A A A A
       [ enhancer: one base differs ]~~~[ gene ]▶▶▶▶      A there 45% of the time
```

About [nine in ten](https://pmc.ncbi.nlm.nih.gov/articles/PMC3771521/) variants linked to common diseases and traits lie outside protein-coding DNA. That many act by changing how much protein is made is **[consensus]**; which variant acts on which gene is often unknown **[research]**.

**Check (own words).** Ben's cells make slightly less protein, with just as much activator, because…
- *My answer:* "One base in the enhancer has been changed in Ben's cell." Right starting cause; the middle step was missing.
- **The chain:** one base differs → A fits less well and sits there less of the time → the gene is read less often → less protein.

**Check.** Cara's changed base makes A fit better. Step 2 is:
- *My answer:* "It sits there more of the time." ✓

---

## 5. Heritability

**Picture.** Fields sown from one mixed bag of seeds.

| Field | Seeds | Soil | Heritability of height |
|---|---|---|---|
| 1 | mixed | even | close to 1 |
| 2 | mixed | patchy | lower |
| 3 | identical | patchy | close to 0 |

**Heritability** is the share of the *differences* in a group that comes from genetic differences **[consensus]**:

$$h^2 = \frac{\mathrm{Var}(G)}{\mathrm{Var}(G) + \mathrm{Var}(E)}$$

(assuming G and E are independent and simply add). It describes a group in its surroundings, not a gene and not one individual.

**Check.** Field 3, identical seeds in patchy soil:
- *My answer:* ii, close to 0, sure ✓

### What a high heritability doesn't tell you

```
 FIELD 4   mixed seeds, RICH soil everywhere   tall, taller, tallest
 FIELD 5   mixed seeds, POOR soil everywhere   short, shorter, shortest
```

Heritability is close to 1 inside each field.

**Check.** The gap between the two fields comes from:
- *My answer:* ii, the soil, sure ✓

**People.** Family studies put the heritability of height at [about 0.7 to 0.8](https://pmc.ncbi.nlm.nih.gov/articles/PMC9119698). Yet South Korean women born in 1996 are [about 20 cm taller](https://www.wrh.ox.ac.uk/publication/637423) than those born in 1896, far too fast for DNA to have changed much. The usual explanation is better food and health.

---

## 6. Why so many genes?

[Yengo et al. 2022](https://www.ndm.ox.ac.uk/publication/1279058): 5.4 million people, about 12,000 variants for height, in stretches covering about a fifth of the genome. They explain about 40% of height differences in people of European ancestry, and only about 10–20% in other ancestries (this last sentence was not covered in the session).

**Picture.** A restaurant. The cook makes the food, but a slow dishwasher delays it too.

| Restaurant | Bone-growing cell |
|---|---|
| The cook | A **core gene**, which directly controls bone growth |
| Dishwasher, delivery driver | Genes doing routine jobs in the same cell |
| A different restaurant across town | A cell elsewhere, such as in the eye |

[Boyle, Li & Pritchard 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5536862) proposed that nearly every gene active in the right kind of cell affects the trait a little, by nudging the core genes through the network (the "omnigenic" model). **[research]** Thousands of variants are well established; this explanation is a hypothesis, and whether genes divide neatly into core and the rest is disputed.

**Check.** More likely to contain variants that shift height:
- *My answer:* i, a routine gene active in bone-growing cells, sure ✓

---

## 7. Closing checks (own words)

**1a.** "It's wrong to call this *the* gene for height, because…" (after asking for a picture)
- *My answer:* "it is only a small part of the overall effects." sure ✓

**1b.** How does one changed base in the enhancer lead to less protein?
- *My answer:* "The changed base causes the enhancer to be present for a smaller part of the time due to a poorer fit. I don't know what the activator does." Partly right.
- **Correction.** The enhancer is DNA and is always there. The **activator** is the protein that comes and goes.

```
 HELPER ON THE MAT     [ enhancer: A ]~~~[ gene ]▶▶▶▶▶     read often
 HELPER OFF THE MAT    [ enhancer:   ]~~~[ gene ]▶         read rarely
                             A  (drifting nearby)
```

The enhancer is the mat; the activator is the helper who pushes the heavy door (helps the gene's reading start).

- *Which spends less time in place in Ben's cells?* ii, the activator, sure ✓
- *Dan makes very little protein because the activator…* "is rarely attached." ✓
- *While attached, the activator makes the gene…* "be read more often." sure ✓

**2.** "Heritability is high in both fields, and yet…"
- *My answer:* "soil quality makes a difference in height." sure ✓

## Takeaways

- Most traits like height come from thousands of variants with tiny effects, plus surroundings.
- A typical variant changes how well an activator holds on, and so how much protein is made.
- Heritability is about differences within one group in its surroundings. It doesn't say that surroundings can't shift the whole group.

## Terms for glossary (merged in v32)

Core gene (omnigenic model) · Heritability · Polygenic trait · Variant (genetic); updated: Enhancer

## Next recall prompt

**Recall (unit 6).** Eve's cells contain plenty of activator A. One base in an enhancer differs, and A fits it poorly:

```
 EVE   activators in cell:  A A A A
       [ enhancer: poor fit for A ]~~~[ gene ]
```

Compared with someone whose enhancer fits A well, what is **different** in Eve's cells?
(i) the enhancer is there less of the time (ii) the activator is on the enhancer less of the time

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii). The enhancer is DNA and is always there. The activator attaches less of the time, so the gene is read less often and less protein is made.

</details>

**Next:** Theme 1, unit 7, is there a genetic program? Ball and Noble vs. Dawkins.
