# Theme 1, unit 4: RNA that never becomes protein, and how much of it matters

2026-12-26 to 12-27 · Theme 1, unit 4 · several short sittings · Unit status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position. Page numbers are from the Kindle edition of *How Life Works*, Chapter 3.

---

## 1. Recall (unit 3)

**Question.** Plenty of the right activator; its spot is in the middle of a spool; a remodeler slides the spool away. The spot is now filled:
- *My answer:* i, more often, sure ✓

---

## 2. RNAs that do a job themselves

**Picture.** A kitchen uses paper in two ways. Recipe sheets are read. Other sheets are folded into a funnel or cup, and their shape does the job.

| Picture | Cell |
|---|---|
| Sheet with a recipe | Messenger RNA |
| Sheet folded into a tool | **Non-coding RNA**, never read to make a protein |
| Folding the sheet | The strand pairing with itself |

```
 STRAIGHT
   start  G G A C U U C G G U C C  end

 FOLDED (same strand, bent back on itself)
   start  G G A C ─ U
          │ │ │ │    U      the middle letters
          │ │ │ │    C      form a loop
   end    C C U G ─ G
```

Transfer RNA and **ribosomal RNA** are non-coding. Ribosomal RNA, not a protein, joins the amino acids into a chain. **[consensus]**

**Check.** Ribosomal RNA can't fold. What is damaged directly?
- *My answer:* ii, the making of nearly all proteins, sure ✓

---

## 3. Tiny RNAs that turn genes down

**Picture.** A helper with a strip of a few words and a shredder. Where the words match a recipe sheet, the helper blocks it and soon shreds it.

| Picture | Cell |
|---|---|
| Recipe sheet | Messenger RNA |
| Strip | **MicroRNA**, about 22 letters |
| Helper | A protein that carries the microRNA |
| Words match | The letters pair (about 7 is often enough) |

```
                  [ helper protein ]
                    G A U G G A G ···      microRNA
                    │ │ │ │ │ │ │
 messenger  ─────── C U A C C U C ───────
                          ▼
               blocked, then destroyed sooner
```

Steady state from C1, with messengers made at rate α and destroyed at rate δ:

$$m = \frac{\alpha}{\delta}$$

A microRNA raises δ. Illustrative numbers: 1.5 δ gives 67%, 5 δ gives 20%. Most act as a dimmer, not an off switch. **[consensus]**

**Check.** The microRNA's gene is deleted. Protein P goes:
- *My answer:* i, up, sure ✓

The real case is *lin-4* in worms (1993). Ambros and Ruvkun shared the 2024 Nobel Prize.

---

## 4. A long RNA that silences a whole chromosome

**Picture.** Two radios, each with its own mute button that mutes only itself.

| Radios | A female cat's cell |
|---|---|
| Radio 1, plays "orange" | The X with the orange version |
| Radio 2, plays "black" | The X with the black version |
| Pressing a radio's mute button | That X makes **Xist** RNA (about 17,000 letters) |
| The radio goes quiet | Xist coats that same X; the proteins it brings in silence nearly all its genes |
| The word you still hear | The fur color you see |

```
 X number 1:  [Xist gene ON]  ~~~~coated~~~~  [ORANGE version]  off
 X number 2:  [Xist gene off]    no coat      [BLACK version]   ON  →  black fur
```

Each cell of the early embryo picks one X at random, and its descendants keep the choice, which gives the tortoiseshell patches. **[consensus]**

**Check (own words).** Xist is made from the orange X. "The fur is black because…"
- *My answer:* "The orange version of the xist coats the chromosome turning off the orange genes." guess ✓
- **Precision.** Xist has no orange version: Xist and the color gene are separate genes on the same X. Last link: the black version, on the uncoated X, is still read.

**Check.** The Xist gene is deleted from the **black** X. The fur is:
- *My answer:* i, all orange, sure ✗. It is all black: an X without Xist can't be silenced, so the orange X is silenced in every cell.
- A second case of the same kind: "I can't grasp this." The question stacked three negatives.

**Rebuilt with the radios.** Mute radio 1; which word is heard?
- *My answer:* ii, black, sure ✓

**Check.** Xist is made from the **black** X. The color you see:
- *My answer:* i, orange, sure ✓

(In the radio picture, the deletion case is a broken mute button on radio 2. Only radio 1 can be muted, so you always hear "black.")

---

## 5. How much of it matters?

Most of our DNA is copied into RNA; about 2% codes for protein. **[consensus]** Being copied isn't proof of a job.

**Picture.** A cookbook copied by hand for hundreds of generations. Typos on used pages get weeded out. Typos on unused pages pile up.

$$\text{share of changes weeded out} = 1 - \frac{K}{K_0}$$

K₀ is the number of changes expected with no weeding out; K is the number seen. One careful genome-wide version finds about 8% of our DNA protected by selection ([Rands et al. 2014](https://journals.plos.org/plosgenetics/article/info:doi/10.1371/journal.pgen.1004525), 7–9%). **[research]**

**Check.** A long RNA has as many changes as an unused page. Its exact letters:
- *My answer:* ii, don't matter much, sure ✓

**Limit of this test.** Sometimes the act of copying does the job and the letters don't matter (Airn, Ball p. 118).

### Ball and his critics

- **[Ball]** Copied doesn't prove a job, and some of this RNA is noise (p. 124). The working share is "probably not 80 percent"; he cites a guess of 30% (p. 125). Yet the elephant's genome is "dedicated mostly to making noncoding RNAs with regulatory functions" (p. 126).
- **Moran** [argues](https://sandwalk.blogspot.com/2024/10/philip-ball-says-rna-may-rule-our-genome.html) that Ball sides with a minority. Ball [replies](https://sandwalk.blogspot.com/2024/10/philip-ball-strikes-back.html) that he reported both sides and never said most of these RNAs have jobs.
- **[Ponting & Haerty 2022](https://www.research.ed.ac.uk/en/publications/genome-wide-analysis-of-human-long-noncoding-rnas-a-provocative-r/):** most human long non-coding RNAs are probably noise or play minor roles; relatively few are central.
- **Direct test [research]:** [16,401 long non-coding RNA genes switched off](https://pubmed.ncbi.nlm.nih.gov/27980086/) one at a time in seven kinds of human cell; 499 (about 3%) changed growth. Only growth was tested. The method silences the DNA site, so an effect may come from nearby DNA instead of the RNA.
- **A paper to be careful with (added after the session).** A 2024 *Cell* paper, widely reported as finding hundreds of essential long non-coding RNAs, has been [retracted](https://pubmed.ncbi.nlm.nih.gov/41344327/). I couldn't open the notice to read the reason. An overlapping group published a similar study in 2026 (788 essential of about 5,500 tested); I have seen only a third-party summary of it.
- **Claude's assessment.** Ball is right that non-coding RNA is essential and was underrated. His p. 126 sentence goes beyond the evidence and clashes with his p. 125.

**Check.** Which claim does 499 of 16,401 count against?
- *My answer:* i ("some matter"), sure ✗. Cause: "I missed 'against'." The result supports "some" and counts against "most."

**Re-check (100 wall switches, 3 work a light in this room).** Which statement fits?
- *My answer:* ii, a few, sure ✓

---

## 6. Closing check (own words)

**Question.** "Most of our DNA is copied into RNA. So most of our DNA must be doing a job." What is wrong with that?
- *My answer:* "Just being copies isn't proof of a job. Many copies are inaccurate." sure ✓ on the main point
- **Correction.** The copies need not be inaccurate. A stray RNA can match its DNA exactly and still be useless, because copying started where nothing useful is made. (Claude's phrase "the copying machinery is imprecise" was unclear.) Not re-tested.

## Takeaways

- Some RNAs work as RNA: ribosomal RNA builds proteins, microRNAs turn messengers down, Xist silences the X that makes it.
- Being copied into RNA isn't proof of a job.
- Two tests: does selection protect the letters, and does anything change when the gene is switched off? Each can miss some jobs.

## Terms for glossary (merged in v30)

Airn · ENCODE · junk DNA · long non-coding RNA · microRNA · purifying selection (constraint) · ribosomal RNA · transcriptional noise · X-chromosome inactivation · Xist; updated: non-coding RNA

## Next recall prompt

**Recall (unit 4).** A stray RNA is a perfect copy of its DNA. Is that enough to show that it has a job?
(i) **yes** (ii) **no**

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii) no. An exact copy can still be useless if copying started where nothing useful is made. Evidence of a job comes from selection protecting the letters, or from something changing when the gene is switched off.

</details>

**Next:** Theme 1, unit 5, genes controlling genes: feedback, memory and dynamical systems.
