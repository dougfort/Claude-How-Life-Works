# Theme 1, unit 2: many inputs, one gene (enhancers)

2026-12-25 · Theme 1, unit 2 · one day, several short sittings · Unit status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position (none came up in this unit; his chapters on gene regulation have not been seen)

---

## 1. Recall (unit 1)

**Question.** No lactose, no glucose, low output. Where is CRP?
- *My answer (after a picture of each protein's own signal):* i, **on** its spot, sure ✓
- CRP listens only to glucose, which is scarce. Output is low because the repressor holds the door.

---

## 2. The distance problem

**Picture.** A long, floppy rope with a door at one end. A helper grips it far away; the rope bends into a loop and brings the helper to the door.

```
 STRETCHED OUT
 [helper]══════════════════════════════[door]══[gene]   low

 LOOPED
          ╔═══════════╗
          ║           ║
          ╚═[helper]  ║
            [ door ]══╝
               ║
            [ gene ]▶▶  high
```

| Picture | Cell |
|---|---|
| Rope | DNA |
| Door | Promoter |
| Helper | Activator protein |
| The helper's faraway spot | **Enhancer** |

The enhancer is DNA; the activators are proteins sitting on it. It can lie thousands of letters from its gene, sometimes about a million. **[consensus]**

**Real case.** A limb enhancer for *Sonic hedgehog* lies about a million letters from the gene. Single-letter changes in it can cause extra fingers, though the gene is undamaged.

**Check.** The DNA between enhancer and promoter can't bend; activators still grip. Output?
- *My answer:* low, sure ✓

---

## 3. Combining inputs on one enhancer

**Picture.** A very heavy door: two people pulling together move it far more than twice as much as one.

Made-up round numbers; 1 = no activator on.

| Spot A | Spot B | Output |
|---|---|---|
| empty | empty | 1 |
| filled | empty | 10 |
| empty | filled | 10 |
| **filled** | **filled** | **100** |

Free energies add, so Boltzmann factors multiply:

$$\text{boost} = e^{-(\varepsilon_A+\varepsilon_B)/k_BT} = e^{-\varepsilon_A/k_BT}\times e^{-\varepsilon_B/k_BT}$$

- **[consensus]** Several proteins act together, and the combination sets the output.
- **[research]** The exact rule. Multiplication is the simplest model; real enhancers can give less or more.

**Check.** Both activators plentiful, but spot B is destroyed. Output?
- *My answer:* 10, sure ✓. Filled spots count, not proteins present.

---

## 4. One gene, several enhancers

**Picture.** Identical houses, each with one bell and two ropes, one for cooks and one for gardeners. The houses are the same; the people inside differ.

```
 same DNA in every cell
 LIMB CELL    [limb enhancer: FILLED]══[brain enhancer: empty ]══[gene]▶▶ on
 BRAIN CELL   [limb enhancer: empty ]══[brain enhancer: FILLED]══[gene]▶▶ on
 LIVER CELL   [limb enhancer: empty ]══[brain enhancer: empty ]══[gene]   off
```

Within one enhancer the logic leans toward AND; across separate enhancers it leans toward OR. **[consensus]** as a broad picture; enhancers of one gene can also influence each other **[research]**.

**Check.** Delete the limb enhancer of *Sonic hedgehog* in every cell. Output in the brain?
- *My answer:* normal, sure ✓. In real mice (Sagai et al. 2005) the limbs were severely shortened while the gene still worked elsewhere.

---

## 5. Worked case: *eve* stripe 2 in the fly embryo

**Picture.** A wide paint roller with masking tape on both sides; paint shows only in the gap.

```
 position:       1   2   3   4   5   6   7   8
              FRONT                          BACK
 HELPER          ■   ■   ■   ■   ■   ■   ·   ·
 FRONT BLOCKER   ■   ■   ·   ·   ·   ·   ·   ·
 BACK BLOCKER    ·   ·   ·   ·   ■   ■   ■   ·
 ─────────────────────────────────────────────
 eve OUTPUT      ·   ·   ▶   ▶   ·   ·   ·   ·
```

| Role | Protein |
|---|---|
| Helpers | Bicoid, Hunchback |
| Front blocker | Giant |
| Back blocker | Krüppel |

$$\text{output}(x) \propto \text{help}(x)\cdot\frac{1}{1+r_{\text{front}}(x)}\cdot\frac{1}{1+r_{\text{back}}(x)}$$

Each r is a repressor's concentration at position x divided by its K_d. **[consensus]** for the logic; positions and shapes are simplified. Source: [Small, Blair & Levine 1992](https://pubmed.ncbi.nlm.nih.gov/1327756/).

**Check.** The back blocker's spots are destroyed. The stripe?
- *My answer:* wider toward the back, sure ✓

---

## 6. Settled and disputed

**[consensus]** Enhancers act from far away; several proteins combine on each; one gene can have separate enhancers for different tissues.

**[research] How close must the enhancer come, and for how long?**
- *Sox2* gene ([Alexander et al. 2019](https://elifesciences.org/articles/41769)): transcription depended on the enhancer, but distance at any moment did not predict activity.
- A fly gene (Chen et al. 2018): the two ends stayed close while the gene was active.
- Proposed ways out: a brief touch with a lasting effect, or a cloud of proteins that carries the influence across a gap.
- Claude's assessment: genes may well differ, and "touch and stay" is too simple as a universal rule.

**Check.** Which claim does the *Sox2* result count against?
- *My answer:* that the enhancer must be close **at the moment** the gene is active, sure ✓

---

## 7. Closing check

**Part 1.** An enhancer with spots for activators A and B and repressor R; the cell contains all three.
- *My answer:* on, on, on, output low, sure ✓. This is the point that slipped in unit 1 (low output does not mean the activator is absent).

**Part 2, explain back.** Same DNA in both cells; why is the gene on only in the limb cell?
- *My answer:* the limb enhancer is filled in the limb cell and empty in the liver cell. True, but it stops one link short.
- *Asked what the limb cell contains that fills it:* "I don't know."
- **Fix.** The limb cell contains **limb activators**; the liver cell doesn't.

```
 limb activators present  →  limb enhancer filled  →  gene on
```

**Re-check, new case.** Limb activators are added to a liver cell, and nothing else stops them reaching their spots. The gene?
- *My answer:* turns on, sure ✓

## Takeaways

- An enhancer is DNA; what fills it is protein.
- Cells with the same DNA use different genes because they **contain different activators**.
- A sharp pattern can come from broad signals: wide "on" minus two "off" regions.

## Terms for glossary (merged in v28)

*eve* stripe 2 · ZRS (limb enhancer of *Sonic hedgehog*); updated: activator, enhancer

## Next recall prompt

**Recall (unit 2).** A gene is on in a brain cell and off in a skin cell. Both cells have the same DNA. What is **different** between them?
(i) the gene's **enhancers** (ii) the **activators** the cell contains

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii) the activators. Enhancers are DNA, so both cells have the same ones. Only the brain cell contains the proteins that fill the brain enhancer.

</details>

**Next:** Theme 1, unit 3, packed DNA. The re-check above assumed nothing stops activators from reaching their spots. In real cells, the way DNA is wrapped often does.
