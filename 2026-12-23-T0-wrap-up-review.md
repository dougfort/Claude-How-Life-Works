# Theme 0 wrap-up review: one protein through all three blocks

2026-12-23 · Theme 0, Blocks A–C · one afternoon, several sittings

Tags: **[consensus]** textbook view. No [research] or [Ball] claims came up.

**Format.** Nine stops follow one protein, the gut's glucose carrier (SGLT1), from gene to working machine, one question per message. Each question could be answered cold or after asking for a "picture." Then an assembly question on the whole energy chain.

```
gene → RNA → protein chain → folded → shipped to membrane
              (Block A)                   (Block C)
                                              │
   mitochondria → ATP → sodium pump → carrier works
              (Blocks B and C)
```

## Results

| Stop | Idea | Units | Picture? | Answer |
|---|---|---|---|---|
| 1 | Slower fall-off → site mostly occupied | A2 | yes | iii ✓ sure |
| 2 | Skipped exon shifts the reading frame | A3, A4 | yes | ii ✓ sure |
| 3 | Ribosome doesn't check the amino acid | A4 | no | ii ✓ sure |
| 4 | Heating strengthens the entropy side | A5, B1 | no | ii ✓ sure |
| 5 | Vesicle interior becomes the outside | C5 | yes | i ✓ sure |
| 6 | Diffusion time grows as distance squared | C2, C5 | no | iii ✓ sure |
| 7 | The sodium gradient drives the carrier directly | C4 | no | ii ✓ sure |
| 8 | ATP must release more than the ions cost | B1, B3 | no | ii ✓ sure |
| 9 | Proton leak: oxygen use continues, ATP drops | B4, B5 | yes | ii ✓ sure |
| Assembly | Staircase stops → … → no glucose | B4, B5, B3, C4 | rebuilt | ✗ then ✓ (below) |

**Not tested in this review:** B2 (enzymes), B6 (Lane), C1 (scale), C3 (crowding, condensates).

## The questions (reusable as a quiz)

**1.** A site is occupied half the time. A mutation makes the factor fall off ten times more slowly; binding speed and concentration are unchanged. How much of the time is it occupied?

<details><summary>Answer</summary>

Much more than half: 10/11 ≈ 91%. Picture: a parking space that takes 1 hour to fill, with cars that now stay 10 hours instead of 1. K_d = k_off/k_on falls tenfold, so [T] = 10 × K_d in θ = [T]/([T] + K_d).

</details>

**2.** Exon 2 (100 letters) is skipped. How does the ribosome read exon 3?

<details><summary>Answer</summary>

In different groups of three, so it is garbled. Picture: [THECAT][SAWT][HEDOGRUN] reads THE CAT SAW THE DOG RUN; without the middle piece it reads THE CAT HED OGR UN. A 99-letter exon would cost 33 amino acids but leave exon 3 readable.

</details>

**3.** A synthetase puts serine on a tRNA that pairs with a valine codon. What gets added at a valine codon?

<details><summary>Answer</summary>

Serine. The ribosome checks only the tRNA–codon match. Codon meaning is fixed at the synthetase step (Chapeville et al. 1962).

</details>

**4.** Heating unfolds a protein. Which side of the tug-of-war got stronger, contacts or arrangements?

<details><summary>Answer</summary>

Arrangements. In ΔG = ΔH − TΔS, temperature multiplies ΔS. (Simplified: water's entropy also helps folding, and ΔH shifts with temperature.)

</details>

**5.** A carrier has end A inside a vesicle and end B in the cytoplasm. After the vesicle fuses with the outer membrane, which end faces outside?

<details><summary>Answer</summary>

End A. Picture: an air bubble in water with a toothpick through its wall; when the bubble joins the surface, its air joins the open air and the toothpick never flips.

</details>

**6.** The distance becomes ten times longer. How much longer does diffusion take?

<details><summary>Answer</summary>

About 100 times. t ≈ L²/(6D).

</details>

**7.** The gut fluid suddenly has glucose but no sodium. The sodium pump still has ATP. What does the carrier do in the first second?

<details><summary>Answer</summary>

It stops bringing glucose in. The sodium gradient drives it directly; the pump only keeps the gradient topped up.

</details>

**8.** Splitting one ATP releases 35 kJ/mol in a starved cell. One pump cycle costs 44. Can the pump still push sodium out?

<details><summary>Answer</summary>

No. The total is −35 + 44 = +9 kJ/mol, uphill. It could even run backward.

</details>

**9.** A drug makes the mitochondrial membrane leaky to protons. What happens to oxygen use and ATP production?

<details><summary>Answer</summary>

Oxygen use continues (it speeds up) but ATP production drops; the energy leaves as heat (uncoupling, as in brown fat). Picture: a water mill whose tank has holes. The pump keeps burning fuel, but most water misses the wheel.

</details>

## Assembly: where it broke and how it was fixed

"A poison stops the electron staircase in a gut cell with no other ATP source. Fill in the four steps before the carrier stops."

- Free recall → Fog asked for the word bank.
- Word bank of six phrases with two decoys → "this is totally obscure to me." **Claude's error:** six similar phrases, two decoys and two different gradients in one message.
- Two-tank picture:

```
 food → PUMP 1 → [ TANK 1 ] → wheel → charged batteries
                                             │
                                             ▼
                                          PUMP 2 → [ TANK 2 ] → wheel → glucose
                                                                        comes in
```

| Picture | Cell |
|---|---|
| Pump 1 | Electron staircase |
| Tank 1 | Proton gradient, in the mitochondrion |
| Batteries | ATP |
| Pump 2 | Sodium pump |
| Tank 2 | Sodium gradient, across the outer membrane |
| Second wheel | Glucose carrier |

- Pump 1 breaks, a few batteries left; which tank runs down **first**? → "ii guess" (tank 2) ✗. Fix: for each tank, ask whether its own pump is still running. Tank 1's is broken; tank 2's still runs on leftover batteries.
- Batteries gone; tank 2? → "ii sure" (runs down) ✓
- In the cell, which gradient fades **first**? → "i sure" (proton) ✓
- Three steps to order, no decoys → "c, b, a sure" ✓

**The full chain:** staircase stops → proton gradient fades → ATP runs low, so the sodium pump stops → sodium gradient fades → carrier stops bringing glucose in.

## Takeaways

- Single links between units are solid: nine of nine right and sure, five without a picture.
- Joining several links into one chain is the weaker skill. Passed with correction, and only after heavy scaffolding.
- For a chain of gradients, ask of each tank: "is its own pump still running?"

## Terms for glossary

None new; every term used is already in v26.

## Next recall prompt

**Recall (Theme 0 chain).** A different drug blocks only the **sodium pump** in a gut cell. The electron staircase and ATP synthase still work.
Which gradient starts to fade **first**? (i) the proton gradient (ii) the sodium gradient

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii) the sodium gradient. Its own pump has stopped, while the staircase still refills the proton gradient. In the picture: pump 2 breaks, so tank 2 runs down and tank 1 stays full.

</details>

**Next:** Theme 1, what genes actually do.
