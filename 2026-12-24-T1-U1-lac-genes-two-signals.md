# Theme 1, unit 1: a gene that reads its surroundings (the *lac* genes)

2026-12-24 · Theme 1, unit 1 · one afternoon, two sittings · Unit status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position (none came up in this unit)

## Theme 1 route (proposed 2026-12-24)

1. A gene that reads its surroundings (this unit)
2. Many inputs, one gene: distant enhancers in animal cells
3. Packed DNA: how wrapping controls which genes can be read
4. RNA that never becomes protein, and the dispute over how much matters
5. Genes controlling genes: feedback loops and memory as dynamical systems
6. From genes to traits: many genes with small effects
7. Is there a genetic program? Ball and Noble against Dawkins

---

## 1. Recall (Theme 0 chain)

**Question.** A drug blocks only the sodium pump in a gut cell. Which gradient fades **first**?
- *My answer (after the two-tank picture):* ii, the sodium gradient, sure ✓
- The staircase still refills the proton gradient; nothing refills the sodium gradient.

---

## 2. First signal: is lactose there? [consensus]

**The problem.** *E. coli* can live on lactose but needs special proteins to import and split it. Making them with no lactose around is waste.

**Picture.** A guard grips a workshop door. A token in the guard's pocket loosens the hand.

```
 no token:    [guard]══grips══[DOOR shut]     workers can't enter
 token:       [guard + token]   [DOOR open]   workers enter
```

| Picture | Cell |
|---|---|
| Workshop | The genes for using lactose |
| Door | The DNA site where the genes' transcription starts |
| Workers | RNA polymerase |
| Guard | Lac repressor |
| Token | **Inducer**: a small molecule made from lactose |

Hand and pocket are different places on one protein; filling the pocket changes the shape and weakens the grip. In occupancy terms, θ = [R]/([R] + K_d), and the inducer raises K_d roughly a thousandfold.

**Check.** The repressor's pocket is broken; its DNA grip is normal; plenty of lactose. Genes mostly on or off?
- *My answer:* off, sure ✓. The gene responds to the **repressor's state**, not to lactose directly.

---

## 3. Second signal: is glucose there? [consensus]

**The problem.** Glucose is the better food, so the lactose proteins are mostly a waste when glucose is present.

**Picture.** The door is also heavy, so workers rarely get in alone. A helper pulls them in, but comes to work only when glucose is scarce.

| Picture | Cell |
|---|---|
| Heavy door | A weak promoter |
| Helper | **CRP**, an activator that binds next to the promoter |
| Helper comes to work | CRP grips DNA only when glucose is scarce |
| Pulling workers in | CRP touches polymerase and helps it stay |

The repressor **blocks** polymerase; CRP **recruits** it.

**Check.** Plenty of lactose and plenty of glucose: a lot or a little output?
- *My answer:* a little, sure ✓

---

## 4. Two signals, one decision

Rounded, realistic numbers; 1 = open door, no helper.

| Lactose? | Glucose? | Repressor factor | CRP factor | Output |
|---|---|---|---|---|
| no | yes | 1/1000 | 1 | 1/1000 |
| no | no | 1/1000 | 50 | 1/20 |
| yes | yes | 1 | 1 | 1 |
| **yes** | **no** | **1** | **50** | **50** |

Output is high only for lactose **and** not glucose: roughly a logical AND.

**From a partition function.** With p = polymerase's weight (small), r = [repressor]/K_d, a = [CRP]/K_d, and ω > 1 the Boltzmann factor for CRP touching polymerase:

$$\text{output} \propto p \cdot \frac{1}{1+r} \cdot \frac{1+a\omega}{1+a}$$

The middle term is the chance the repressor is off. The last is CRP's boost; with ω = 1 CRP binds but does nothing.

**How solid?**
- **[consensus]** The two-protein control, and that glucose lowers output. Glucose also blocks lactose from entering the cell (inducer exclusion), so the repressor stays on.
- **[research]** The formula assumes equilibrium binding. The measured response (Setty et al. 2003) is softer than a clean AND, with in-between levels.

**Check.** No repressor at all; no lactose, no glucose.
- *My answer:* a lot, sure ✓. The AND has lost one input and listens only to glucose.

**Compare the mutants.** Broken pocket: stuck off. No repressor: can't shut off fully. The lactose-digesting genes are undamaged in both; only the **control** changed.

---

## 5. Assembly

**Question.** A cell has no lactose and no glucose; then lactose arrives. Before: repressor on/off? CRP on/off? Which protein changes?
- *My answer (after a picture):* on, **off** ✗, repressor, sure
- **Fix.** CRP was already **on** the DNA: its rule looks only at glucose, and glucose was absent. Output was low only because the repressor blocked the door.

```
 BEFORE (no lactose, no glucose)
   [ HELPER ]═══[ GUARD on door ]═══[ genes ]     output low
 AFTER (lactose, no glucose)
   [ HELPER ]═══[  door open    ]═══[ genes ]▶▶   output high
```

**Re-check, new case.** No lactose; glucose runs out. Which protein changes its grip?
- *My answer:* CRP, sure ✓

## Takeaways

- Each protein follows its own signal and knows nothing about the other, or about the output.
- Low output does not mean the activator is absent.
- A control mutation can change what a gene does without touching the gene's product.

## Terms for glossary (merged in v27)

CRP · inducer · inducer exclusion · *lac* operon · regulatory input function; updated: activator, lac repressor, thermodynamic model

## Next recall prompt

**Recall (unit 1).** A cell has **no lactose** and **no glucose**. Output from the lactose genes is low. Where is CRP, the helper?
(i) **on** its DNA spot (ii) **off** its DNA spot

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(i) on. CRP responds only to glucose, which is absent. Output is low because the repressor still blocks the promoter.

</details>

**Next:** Theme 1, unit 2, many inputs and one gene: enhancers in animal cells.
