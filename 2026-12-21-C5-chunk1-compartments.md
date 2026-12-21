# C5 chunk 1 — Compartments: why eukaryotes have rooms

2026-12-21 · Theme 0, Block C · one sitting (several messages)

## Recall (B6)

Two cells each grow 10× wider: X, a bacterium with a genome copy under every patch of membrane; Y, a eukaryote with mitochondria and one nucleus.
(a) Whose energy per nuclear gene rises a lot (Lane)? → **ii** ✓ (Y)
(b) Lynch & Marinov's main evidence? → **i** ✓ (log–log plot, no step)
Both sure. B6 recall done; don't reuse.

## Prerequisite

Of nucleus · ER · Golgi · lysosome · actin · microtubule, Fog recognized only **nucleus**. So each room was introduced one per message.

Fog noted that typing several answers in one box causes errors (Enter sends). From now on: one question per message, or answers that fit on one line ("ii, i sure"). Shift+Enter gives a line break in the app.

## Content

### Picture: studio apartment vs. house

| House | Cell |
|---|---|
| One-room studio | Bacterium: one open interior (mostly) |
| House with rooms | Eukaryotic cell |
| Walls | Membranes (C4: ions can't cross a bilayer) |
| Doors | Channels, carriers, pores |
| Each room's own conditions | Own pH, ion levels, proteins |
| Hallways and carts | Cytoskeleton and vesicles (chunk 2) |

Liver cell: plasma membrane ≈ 2% of all membrane; ER ≈ half [consensus; Alberts, *Molecular Biology of the Cell*].

**Check 1** (sauna): what pays to keep a compartment very different (e.g. acidic)? → **ii, pumps spending ATP** ✓ sure.

### Room 1: the nucleus

```
BACTERIUM (one room)                 EUKARYOTE (nucleus is its own room)

 DNA ══════════════════              ┌────── nucleus ──────┐
      │ RNA being made               │ DNA ═══════════     │
      ├─~~~~~~~~                     │   │ RNA made        │
      │   ◯ ◯ ◯  ribosomes start     │   ├─~~~~~~~~~~      │
      │   reading the RNA while      │   │ cut and pasted  │
      │   it is still being made     │   │ (splicing, A3)  │
                                     └───┼─────────────────┘
                                         ▼ finished RNA exits
                                       ◯ ◯ ◯  ribosomes read it
                                       out here, in the cytoplasm
```

Bacteria couple transcription and translation; the nuclear wall separates them, so RNA is finished (spliced) before ribosomes see it [consensus]. Introns-drove-the-nucleus hypothesis (Martin & Koonin 2006) [research].

**Check 2**: bacterium with introns and coupled translation → **i, ribosomes read the introns, wrong proteins** ✓ sure.

### Room 1's door: the nuclear pore

Picture: doorway with a curtain of sticky strands; a child slips through, an adult needs a pass that sticks to the strands.

| Doorway | Nucleus |
|---|---|
| Doorway | Nuclear pore complex through both nuclear membranes |
| Sticky strands | Disordered protein tails with many weakly sticky spots (A5, C3 stickers) |
| Child slips through | Small molecules and small proteins diffuse freely |
| Adult with a pass | Large protein carried by an escort (transport receptor) |

Numbers [consensus]: ~2,000–4,000 pores per human nucleus; ~30 kinds of protein, ~1,000 copies per pore; soft free-passage cutoff ~30–60 kDa; ~1,000 escorted crossings per second per pore. Barrier mechanism (gel-like mesh vs. waving brush) [research, disputed].

**Check 3**: 25 vs. 200 kDa, no escort → **i, only 25 kDa** ✓ sure.

### Room 2: the endoplasmic reticulum

Picture: mail-order house; goods for shipping or for the walls are made in a packing room and inspected; a label on each order says which room.

Ribosome starts in the cytoplasm; a label (signal sequence) at the protein's start steers it to the ER; the chain is threaded into the ER as it's made ("rough" ER = studded with ribosomes). Chaperones fold; misfolded proteins held back and destroyed. Blobel, Nobel 1999. ~1/3 of human proteins pass through the ER [consensus].

**Check 4**: secreted protein, label deleted → **i, stays in the cytoplasm** ✓ sure.

### Room 3: the Golgi

Shipping department: finishing touches (sugar chains), sorting by destination, vesicles as boxes.

```
           vesicle         Golgi stack         vesicles
 ER  ───►   (o)   ───►   ═════════════  ───►  (o) ──► outer membrane
 (packing)                ═════════════              (contents released
                          ═════════════               outside the cell)
                          entry ── exit        (o) ──► other rooms
```

Cisternal maturation vs. vesicle hopping: maturation favored by 2006 live imaging in yeast; some hopping still argued [research].

**Topology:** vesicle fusion joins inside to inside, so the interiors of ER, Golgi and vesicles form one compartment that connects to the cell's outside. The ER interior is topologically outside the cell.

**Check 5**: protein inside the ER, vesicles to the plasma membrane → **i, outside the cell** ✓ sure.

### Room 4: the lysosome

Recycling room with acid air and tools that only run in acid. pH ~4.5–5 inside vs. ~7.2 in the cytoplasm → ~300× more H⁺; ~15 kJ/mol per proton vs. ~50 per ATP. Enzymes work poorly at pH 7.2 (a safety lock). Missing enzyme → lysosomal storage disease (Tay–Sachs) [consensus].

**Check 6**: lysosome bursts → **ii, enzymes work poorly** ✓ sure.

### Wrap-up

Floor plan: nucleus with pores; ER → Golgi → vesicles → outside or lysosome; mitochondria (B4–B6); cytoplasm with free ribosomes. Bacteria are mostly one room but not entirely: carboxysomes (protein-shelled), photosynthetic internal membranes [consensus]. Unique to eukaryotes: nucleus plus the ER–Golgi–vesicle network.

**Assembly (word bank)**: conditions / ATP-driven pumps / label / outside → **a, c, e, g** ✓ sure.

All checks right and sure, first time.

## Terms for glossary (merged as v25)

Carboxysome · Endoplasmic reticulum (ER) · Golgi apparatus · Lysosomal storage disease · Lysosome · Nuclear pore complex · Plasma membrane · Signal sequence · Topology of the secretory pathway (in Secretory pathway) · Vesicle. Updated: Nucleus (pores, intron hypothesis), Prokaryote (not quite one room).

## Next recall prompt

**Recall (C5 chunk 1).** A protein is made to work inside the lysosome. Its gene is edited so it loses the label at its start.
Where does it end up? (i) in the lysosome anyway (ii) in the cytoplasm

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii) — without the label, a free ribosome makes it in the cytoplasm; it never enters the ER, so it can't reach the Golgi or travel by vesicle to the lysosome.

</details>

**Next:** C5 chunk 2, the cytoskeleton (filaments, dynamic instability, motors, motor-vs-diffusion crossover from C2).
