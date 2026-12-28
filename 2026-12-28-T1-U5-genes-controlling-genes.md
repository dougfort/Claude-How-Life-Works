# Theme 1, unit 5: genes controlling genes (feedback and memory)

2026-12-28 · Theme 1, unit 5 · one day, several short sittings · Unit status: ☑ done (passed with correction)

Tags: **[consensus]** textbook view · **[research]** active, unsettled · **[Ball]** Ball's interpretive position (none used in this unit; his pp. 127–135 cover DNA methylation and inheritance). All numbers in the models are made up.

---

## 1. Recall (unit 4)

**Question.** A stray RNA is a perfect copy of its DNA. Is that enough to show that it has a job?
- *My answer:* ii, no, sure ✓

---

## 2. A gene that turns itself down

**Picture.** A toilet tank: rising water lifts a float, which closes the inlet.

| Tank | Cell |
|---|---|
| Water level | Amount of protein R |
| Inlet | The gene for R being read |
| Float closing the inlet | R is a repressor that sits on its own gene's promoter |
| Water leaking out | R being destroyed, or diluted as the cell grows |

```
 LITTLE R      [ promoter: empty   ]══[ gene for R ]▶▶▶  much new R
 LOTS OF R     [ promoter: R on it ]══[ gene for R ]▶    little new R
```

This is **negative autoregulation**. **[consensus]**

$$\frac{dx}{dt} = \frac{\beta}{1 + x/K} - \alpha x$$

With β = 120, K = 10, α = 2:

| Amount of R | Made per minute | Lost per minute | So R |
|---|---|---|---|
| 10 | 60 | 20 | rises |
| **20** | **40** | **40** | **stays** |
| 40 | 24 | 80 | falls |

One stable fixed point, at 20.

**Check.** Half of the R is suddenly removed. Right afterwards, the making of R goes:
- *My answer:* i, up, sure ✓

**Extra (not covered in the session).** This loop also reaches its steady level faster than a plain gene with the same final level: [Rosenfeld, Elowitz & Alon 2002](https://authors.library.caltech.edu/102878).

---

## 3. A gene that turns itself up

**Picture.** A campfire. A match held long enough lights the logs; then the fire's own heat keeps them burning without the match. Held too briefly, the logs go cold again.

| Campfire | Cell |
|---|---|
| Heat | Amount of protein A |
| Logs burning | The gene for A being read |
| Heat keeps the logs burning | A is an activator that sits on its own gene's control site |
| Match | A brief outside signal that makes some A |
| Heat escaping | A being destroyed or diluted |

```
 COLD       [ control site: empty ]══[ gene for A ]       no A made

 BURNING    [ control site: A A   ]══[ gene for A ]▶▶▶    more A made
                             ▲                   │
                             └───────────────────┘
```

This is **positive autoregulation**. **[consensus]** Two copies of A must sit there together, so x is squared:

$$\frac{dx}{dt} = \frac{\beta x^2}{K^2 + x^2} - \alpha x$$

With β = 100, K = 40, α = 1:

| Amount of A | Made per minute | Lost per minute | So A |
|---|---|---|---|
| **0** | 0 | 0 | **stays** |
| 10 | 6 | 10 | falls |
| 20 | 20 | 20 | balanced on a knife edge |
| 40 | 50 | 40 | rises |
| **80** | 80 | 80 | **stays** |
| 100 | 86 | 100 | falls |

```
 0 ◀─────────── 20 ───────────────────▶ 80 ◀────── 100
 stable       tipping                 stable
 "off"         point                   "on"
```

Two stable levels in the same surroundings: **bistability**.

**Check.** A signal pushes A up to 50 and ends. Much later, A is close to:
- *My answer:* iii, 80, sure ✓

### The loop is the memory

**A real case [consensus].** The *lac* importer brings in inducer, which frees the genes to make more importer. With a lactose look-alike that can't be digested, at middle doses, "on" cells stay on and "off" cells stay off in the same broth (Novick & Weiner 1957; [Ozbudak et al. 2004](https://www.doi.org/10.1038/NATURE02298)).

**Check (own words).** All of last week's A has been destroyed and the signal is over. "The gene is still on because…"
- *My answer:* "The cell remembers the signal because the control site is still occupied." sure, half right
- **Missing link.** Occupied by **newly made** A, not by last week's molecules. The gene keeps replacing them.

```
 LAST WEEK   A₁ on the site ──▶ gene read ──▶ makes A₂
 LATER       A₁ destroyed.  A₂ on the site ──▶ gene read ──▶ makes A₃
 TODAY       A₂ destroyed.  A₃ on the site ──▶ gene read ──▶ makes A₄ ...
```

**Check.** A drug blocks the making of A until all A is destroyed, then is washed out. The gene is now:
- *My answer:* ii, off, sure ✓. The DNA is untouched, but the memory is gone.

---

## 4. Two genes that shut each other off

**Picture.** Two arm wrestlers, Ursula and Victor. Whoever is on top pins the other, who then can't push back.

```
 STATE 1: U wins
   proteins present:  U U U U U U
   [ U's promoter: empty ]══[ gene U ]▶▶▶      on
   [ V's promoter: U U   ]══[ gene V ]         off

 STATE 2: V wins
   proteins present:  V V V V V V
   [ U's promoter: V V   ]══[ gene U ]         off
   [ V's promoter: empty ]══[ gene V ]▶▶▶      on
```

**Check.** U is high. A signal disables U long enough for V to build up, then ends. Which is high later?
- *My answer:* "I can't get this." The message held a picture, two diagrams, equations and a table, and the question packed in several steps (Claude's error).

**Rebuilt one step at a time.**

```
 1. BEFORE       U high   sits on V's promoter    V off
 2. SIGNAL       U gone   V's promoter is empty   V turns on
 3. V BUILDS UP  V high   sits on U's promoter    U off
 4. SIGNAL ENDS  V high   still on U's promoter   U stays off
```

- *Nothing on V's promoter; gene V is:* i, on, sure ✓
- *V on U's promoter; gene U is:* ii, off, sure ✓
- *Starting from the other side (V high, V removed); high later:* i, U, sure ✓

This is a **toggle switch**, first built on purpose in *E. coli* by [Gardner, Cantor & Collins 2000](https://www.doi.org/10.1038/35002131). **[consensus]**

### The math, for later

Shown once and then set aside; not checked. Amounts are in units of K:

$$\frac{du}{dt} = \frac{\beta}{1+v^2} - u \qquad \frac{dv}{dt} = \frac{\beta}{1+u^2} - v$$

With β = 10.1: stable at (10, 0.1) and (0.1, 10), with an unstable tie near (2, 2). More U means less V, and less V means more U, so two "turn down" arrows in a ring act like one "turn up" arrow.

---

## 5. How a cell passes its state to its daughters

Each daughter gets a share of the proteins, so a running loop keeps running. Animal cells also mark the DNA itself.

**Picture.** A zipper with a dot of paint on both sides at one spot. Split it, give each half a blank partner, and a painter adds the missing dots.

| Zipper | Cell |
|---|---|
| Two sides | The two strands of DNA |
| Splitting and adding blank partners | DNA being copied |
| Dot of paint | A **methyl group** on a cytosine |
| Painter | An enzyme (its name is DNMT1) that finds half-marked spots and marks the other strand |

```
 BEFORE COPYING        old  ───●───
                       old  ───●───

 JUST AFTER            old  ───●───        old  ───●───
 (two DNAs)            new  ───────        new  ───────

 AFTER THE PAINTER     old  ───●───        old  ───●───
                       new  ───●───        new  ───●───
```

**My question.** Is the "C" the English letter or the chemical cytosine?
- The chemical. A methyl group is CH₃, bonded to the cytosine, which still pairs with G, so the sequence doesn't change. The mark sits mostly where C is followed by G, which reads C-G on both strands, so each strand has a cytosine to mark:

```
              ●
 strand 1   ─ C ─ G ─▶
              │   │
 strand 2  ◀─ G ─ C ─
                  ●            ● = methyl group
```

**Check.** The painter is blocked and the cells divide many times. Most strands at this spot are:
- *My answer:* ii, blank, sure ✓. The marked share is 1/2ⁿ after n divisions.

### Settled and disputed

- **[consensus]** Methyl marks are copied when a cell divides and help cells stay the type they are. Heavy marking at a promoter usually goes with a gene that is off.
- **[research]** Whether the marks switch a gene off, or mostly lock in a gene that is already off.
- **[research, disputed]** Whether people pass such marks across generations. Most are wiped and rewritten when eggs, sperm and early embryos form. A skeptical review: [Horsthemke 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6065375/). In plants, inheritance across generations is well established.

---

## 6. Closing check (own words)

**Question.** A brief signal in the embryo turned on the gene for M. A year later every M from the embryo has been destroyed, yet the gene is on. Where did today's M come from, and why does that keep the gene on?
- *My answer:* "In a loop, the gene keeps producing enough M to occupy the control site, which triggers the production of more M." sure ✓. This supplies the link that was missing in section 3.

## Takeaways

- A gene that turns itself down holds a steady level; a gene that turns itself up can have two levels and remember.
- What lasts is the loop, not the molecules. Break it long enough and the memory is lost, with the DNA unchanged.
- Two genes that block each other also remember, by the same logic.
- Methyl marks on DNA survive division only because an enzyme keeps restoring them.

## Terms for glossary (merged in v31)

Bistability · CpG site · DNA methylation · Epigenetic inheritance · Negative autoregulation · Positive autoregulation · Tipping point · Toggle switch; updated: Hill function, Lac operon

## Next recall prompt

**Recall (unit 5).** Two genes shut each other off. Right now V protein is high and sits on gene U's promoter:

```
   proteins present:  V V V V V V
   [ U's promoter: V V   ]══[ gene U ]
   [ V's promoter: empty ]══[ gene V ]▶▶▶
```

A signal removes all the V protein, long enough for U to build up. Then the signal ends. Which protein is **high** a long time later?
(i) **U** (ii) **V**

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(i) U. With V gone, U's promoter is empty, so U builds up and sits on V's promoter. When the signal ends, U is still there, so V stays off.

</details>

**Next:** Theme 1, unit 6, from genes to traits: many genes with small effects.
