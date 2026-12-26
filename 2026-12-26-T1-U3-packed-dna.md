# Theme 1, unit 3: packed DNA (nucleosomes and which genes can be read)

2026-12-25 to 12-26 · Theme 1, unit 3 · several short sittings · Unit status: ☑ done (passed)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position (none came up in this unit; his chapters on genes have not been seen)

---

## 1. Recall (unit 2)

**Question.** A gene is on in a brain cell and off in a skin cell; same DNA, and nothing blocks any protein from reaching it. What is **different**?
- *My answer:* ii, the activators the cell contains, sure ✓

---

## 2. DNA wound on spools

**The problem.** About 2 meters of DNA must fit in a nucleus about 10 micrometers (millionths of a meter) wide.

**Picture.** A printed ribbon wound around many small spools, with short bare stretches between. A reader can't grip a word that is on a spool.

```
 WORD ON A BARE STRETCH
             [reader]
                ▼
  ══( spool )══WORD══( spool )══( spool )══     reader grips

 WORD WOUND ON A SPOOL
             [reader]  nowhere to grip
  ══( spool )════( WORD on )════( spool )══     reader drifts off
                 (  spool  )
```

| Picture | Cell |
|---|---|
| Ribbon | DNA |
| Spool | A cluster of eight proteins (histones) |
| Spool with its ribbon wound on | **Nucleosome** |
| Printed word | An activator's spot |
| Reader | An activator |

Each spool holds about 147 letters, a bit more than one and a half turns. DNA is negative and the histones are positive, so the ribbon stays on. **[consensus]**

**Check.** Plenty of activators, enhancer undamaged, but the spots are **wound on a spool**. Output?
- *My answer:* low, sure ✓

---

## 3. The wrapping jiggles

An end of the ribbon peels off for a moment, then settles back. Spots near the **edge** are bared fairly often, spots in the **middle** very rarely.

K_d is the activator concentration that fills a bare spot half the time; p is the fraction of time the spot is bared. If the activator grips only while the spot is bared:

$$\text{fraction of time filled} = \frac{[A]}{[A] + K_d/p}$$

This is the usual occupancy formula with K_d replaced by K_d/p. Wrapping acts like a weaker grip.

Rounded numbers, activator at 10 × K_d:

| Where the spot is | Bared (p) | Filled |
|---|---|---|
| Bare stretch | always | 91% |
| Edge of a spool | 1/100 of the time | 9% |
| Middle of a spool | 1/100,000 of the time | 0.01% |

**[consensus]** for the peeling and for edges opening more often than middles. The values of p are rough sizes from test-tube experiments and vary with the DNA sequence.

**Check.** Spot at the **edge**, 100 times more activator. Filled how often?
- *My answer:* about 91%, sure ✓. The extra 100× makes up for p = 1/100.

---

## 4. Loosening the wrapping: acetyl tags

**Picture.** The spool has sticky patches; small covers over them make the ribbon cling less.

| Picture | Cell |
|---|---|
| Sticky patches | Positive charges on the histones |
| Small cover | An **acetyl tag**, which cancels one positive charge (taken from acetyl-CoA) |
| Person adding covers | An enzyme that adds the tags |
| Person removing covers | A different enzyme that removes them |

Tags raise p.

- **[consensus]** Tagged histones go with active genes; the tag cancels a charge; activators often bring in the tagging enzymes; some proteins recognize the tag, bind it, and help switch the gene on.
- **[research]** How much of the effect comes from each route, and how often tags cause activity or merely follow from it.

**Check.** A drug blocks the enzymes that **remove** the tags. The DNA is wrapped:
- *My answer:* more loosely, sure ✓. A few such drugs are used against certain blood cancers.

---

## 5. Moving the spool: remodelers

```
 BEFORE: the word is on the spool
   [activator]  nowhere to grip
 ══════( WORD )══════════════( spool )══     gene off

      worker slides the spool to the right, burning ATP

 AFTER: the word is on a bare stretch
   [activator]
        ▼
 ══════WORD══════( spool )═══( spool )══     gene on
```

A **remodeler** is a protein machine that uses ATP to shift, remove or swap spools. **[consensus]**

**Check (own words).** No new activators, same DNA letters. "The gene turned on **because**…"
- *My answer:* "the spool has moved exposing the word on a bare stretch" ✓. Last link, added by Claude: the activator can now grip.

```
 spool moved  →  word bared  →  activator grips  →  gene on
```

---

## 6. Silencing a whole stretch

**Picture.** A row of people; a helper who sees a "stay closed" sticker puts one on the next person, until a barrier stops it.

```
 start    [■][ ][ ][ ][ ][ ]
 later    [■][■][■][ ][ ][ ]
 later    [■][■][■][■][■]║[ ]     ║ = a barrier stops the spread

 ■ = spool with the "stay closed" tag
```

The sticker is a **methyl tag** at particular places on the histones. It doesn't change the charge; other proteins bind it and pull the spools together. Methyl tags at some other places go with **active** genes. **[consensus]**

**Real case.** In some flies a rejoined chromosome puts a gene needed for red eyes next to a silent region. Its DNA is undamaged, but silencing reaches it in some cells and not others, giving a red and white patchwork. **[consensus]**

**Check.** The enzyme that **spreads** the tag is destroyed. The eye?
- *My answer:* mostly red, sure ✓

---

## 7. Who goes first? Settled and disputed

Activators bring in the enzymes that loosen spools, but need loosened spools to grip. A **pioneer factor** can grip DNA while it is on a spool and help open it (example: FOXA1).

- **[consensus]** Some activators can do this.
- **[research]** Whether pioneers are a special class, or the strong end of one scale. [Hansen et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8849321) put FOXA1 (supposed pioneer) and HNF4A (supposed ordinary activator) one at a time into cells that normally lack them. Both gripped and opened closed sites; FOXA1 needed fewer copies of its word.
- Claude's assessment: a scale fits this better, and matches the formula, since a small K_d can make up for a small p. It is one study in one cell type.

**Check.** Which claim does the result count **against**?
- *My answer:* that **only** a special class can open closed DNA, sure ✓

---

## 8. Closing check (own words)

**Question.** Two cells have the same DNA and plenty of the same activator A, and no repressor. The gene is on in cell 1 and off in cell 2. Why can it be off in cell 2?
- *My answer:* "The gene in cell 2 could be wound around a spool and not accessible to the activators." sure ✓
- **Precision.** What must be reachable is A's **spot** (in the enhancer), and the promoter. Those can be wound up or bared separately from the rest of the gene.

## Takeaways

- A gene needs the right activators **and** reachable spots.
- Wrapping acts like a weaker grip: K_d becomes K_d/p.
- Cells change the wrapping by tagging spools, by moving them, and by packing whole stretches.

## Terms for glossary (merged in v29)

acetyl tag (histone acetylation) · chromatin · heterochromatin · histone · histone methylation · nucleosome · pioneer factor · position-effect variegation · remodeler · site exposure; updated: activator, enhancer

## Next recall prompt

**Recall (unit 3).** A cell has plenty of the right activator. Its spot is in the **middle** of a spool. A remodeler slides the spool away. The activator's spot is now filled:
(i) **more** often (ii) **less** often

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(i) more often. The spot goes from almost never bared to always bared, so the same amount of activator can now fill it.

</details>

**Next:** Theme 1, unit 4, RNA that never becomes protein, and the dispute over how much of it matters.
