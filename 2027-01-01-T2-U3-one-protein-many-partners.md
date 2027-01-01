# Theme 2, unit 3: one protein, many partners

2026-12-31 / 2027-01-01 · Theme 2 (molecular fuzziness), unit 3 · one thread · Status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position

---

## Recall (unit 2)

Two shapeless chains make the same contacts with the same partner. Chain 1 takes thousands of shapes when alone, chain 2 only a few. Which pays the **smaller** price? → **"2 sure"** ✓

Chain 2 has fewer shapes to give up, so more of the pull from its contacts is left over as grip.

---

## 1. One stretch, several shapes [consensus]

**Picture.** Press a pipe cleaner into a mold. A spiral mold gives a spiral, a straight slot a straight piece, a bent slot a bend. The mold sets the shape.

| Everyday | Cell |
|---|---|
| pipe cleaner | a short shapeless stretch of protein |
| molds | different folded partners |
| shape in the mold | shape the stretch takes on that partner |

**p53's tail.** p53 is an activator that switches on genes to stop a damaged cell from dividing. Near its far end is a shapeless tail. About ten amino acids of it have been seen on several partners:

```
            the same bit of p53's tail

  on S100B          on a sirtuin       on CBP

   ⌇⌇⌇⌇⌇            ─────────          ───╮
                                          │
                                       ───╯
   spiral           straight           bend
```

- **S100B** senses calcium. **Sirtuins** remove acetyl tags. **CBP** is the helper CREB's stretch folds onto; a different part of CBP holds p53's tail.
- A rigid protein shows every partner the same surface. A shapeless stretch can show each one a different surface.

**Check.** The tail leaves S100B (spiral) and attaches to a sirtuin. Its shape there: (i) spiral (ii) straight strand → **"ii sure"** ✓ (The unit 2 miss on "after letting go" is fixed.)

## 2. Weak can still be choosy [consensus]

**Picture.** Superglue holds very hard and holds almost anything: strong, not choosy. A fridge magnet comes off with one finger but holds steel and ignores wood: weak, very choosy.

Grip on one partner depends on its ΔG of attaching. Choosiness depends only on the **difference** between partners:

$$\frac{\text{grip on right}}{\text{grip on wrong}} = e^{\,(\Delta G_{\text{wrong}} - \Delta G_{\text{right}})/k_BT}$$

Weaken both by the same ΔG and the ratio doesn't change. Loose holding is also useful: the protein lets go quickly, so signals can change fast.

**Check.** Which is **choosier**? → **"B sure"** ✓

| | grip on right partner | grip on wrong partner | ratio |
|---|---|---|---|
| A | 1,000,000 | 500,000 | 2 to 1 |
| B | 100 | 1 | 100 to 1 |

## 3. Where choosiness comes from: the crowd [one well-known study]

**Picture.** Your house key must open your door and none of your neighbors'. If it also opened a door in a distant city, nobody would notice or fix it.

**Pbs2** helps yeast survive salty surroundings. A short shapeless stretch of it attaches to a pocket (an SH3 domain) on its partner **Sho1**. The same type of pocket sits on 26 other yeast proteins.

```
  Pbs2's stretch meets...

  Sho1 (right partner)               attaches
  the 26 other yeast pockets         ignores every one
  pockets from other species         attaches to several
```

Altered versions that attached to wrong yeast pockets made yeast grow less well.

**Check, own words.** What's different about the pockets from other species? → "A yeast cell is not likely to encounter pockets from other species, just as my key is not likely to encounter locks in a distant town. sure" ✓

**Last link (supplied by Claude).** A Pbs2 that grabs a wrong *yeast* pocket costs the cell growth, so that version is weeded out. Grabbing a foreign pocket costs nothing, so nothing weeds it out. Avoiding wrong partners this way is called **negative selection**.

## 4. Switching a partner on [consensus]

**Picture.** A festival guard admits anyone wearing a wristband. Same person, but the wristband decides.

```
  tail without the tag          tail with the tag

  ─────────                     ────●────
                                    │
  ╲___╱  CBP's pocket           ╲___●___╱

  barely holds                  holds
```

- On packed DNA an acetyl tag is a **cover** that hides a positive charge. Here it does a second job: CBP has a pocket shaped to hold it.
- Enzymes add and remove tags, so the tail's best partner changes from moment to moment.

**Check.** A sirtuin takes the tag off. CBP's grip becomes (i) tighter (ii) weaker (iii) the same → **"ii sure"** ✓

## 5. Hubs

A **hub** is a protein with far more partners than most.

```
  one pipe cleaner,                one mold,
  many molds                       many pipe cleaners

        mold 1                        ~~~~ 1
       /                                   \
  ~~~~── mold 2                     ~~~~ 2──╲___╱
       \                                   /
        mold 3                        ~~~~ 3

  p53's tail:                      14-3-3:
  shapeless hub,                   folded hub,
  folded partners                  shapeless partners
```

- **[consensus]** Shapeless stretches are common where hubs meet partners. In one analysis 60 of 84 known p53 attachments (71%) used its shapeless parts, about 29% of the protein.
- **[research]** Whether hubs themselves tend to be shapeless. Kim et al. 2008 found it only for hubs using a single attachment site.

**Check.** A new protein has 200 partners. Must it be shapeless? (i) yes (ii) no, it could be folded → **"ii sure"** ✓

## 6. Ball (pp. 161–165)

| Ball says | Claude's assessment |
|---|---|
| Disordered proteins can't have lock-and-key specificity; they may prefer a partner, "but not exclusively so." | Fair for many, too strong as a rule. Pbs2's stretch picks one pocket out of 27 in yeast. |
| Many central proteins seem shaped by evolution to be promiscuous. | Reasonable for hubs like p53. Pbs2 shows evolution pushing the other way too. |
| p53 has up to 500 *potential* partners. | Lab lists include contacts that may never happen, or matter, in a living cell. |
| Signal routes are "not preprogrammed into the system." **[Ball]**, leaning on Ewa Grzybowska | Half right. No fixed wiring list, but sequence, tags and which partners are present decide who wins, and those are regulated and evolved. "Flexible" is safer than "unprogrammed." |

---

## Closing explain-back

**Question.** "p53's tail holds its partners weakly, so it must stick to just about anything." What's wrong with that? → "p53 may have many potential partners but that isn't the same as 'just about anything'. The potential partners have similarities." ◐

- Right: many isn't any.
- Partly right: the partners don't share one pocket shape (spiral, strand, bend). Each has a pocket suited to *some* shape the tail can take, sometimes only when tagged.
- Missing: why the step "weak → not choosy" fails.

**Follow-up.** Superglue or fridge magnet, and what does it do that shows the step is wrong? → "The magnet holds weakly but only some substances: metal and not wood. sure" ✓ (Strictly, steel and a few other metals; aluminum and copper are ignored too.)

## Takeaways

- One shapeless stretch can take a different shape on each partner.
- Strength is the size of a grip. Choosiness is the ratio between grips. They're separate.
- Choosiness is tuned against the partners a protein actually meets, and tags can switch partners on and off.
- A hub can be shapeless or folded.

## Terms for glossary (merged in v36)

New: 14-3-3; CBP; Hub (protein); Negative selection (in binding); Selectivity (choosiness). Updated: Lock and key; p53.

## Sources

- p53's tail and its partners: https://pmc.ncbi.nlm.nih.gov/articles/PMC4814905
- Zarrinpar, Park & Lim 2003, *Nature* 426: https://www.yeastgenome.org/reference/S000075316
- Oldfield et al. 2008, p53 and 14-3-3: https://pmc.ncbi.nlm.nih.gov/articles/PMC2386051
- Kim et al. 2008, disorder in hubs: https://pmc.ncbi.nlm.nih.gov/articles/PMC2290937
- Ball, *How Life Works*, pp. 161–165

(Papers read as abstracts or summaries, not in full. The count of 26 other yeast pockets and "hundreds" of 14-3-3 partners are from Claude's general knowledge.)

## Next recall prompt

**Recall (Theme 2, unit 3).** A protein grips its right partner at 100 and a wrong one at 1. A change makes **both** grips ten times weaker. Is the protein now (i) less choosy (ii) more choosy (iii) just as choosy?

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(iii). The grips are now 10 and 0.1, still 100 to 1. Strength fell; choosiness didn't.

</details>

**Next:** Theme 2, unit 4: folded proteins that move. Action at a distance (allostery), and the dispute over motion in enzymes.
