# C5 chunk 2 — The cytoskeleton: filaments, dynamic instability, motors

2026-12-22 to 12-23 · Theme 0, Block C · several sittings

## Recall (C5 chunk 1)

"A lysosome enzyme loses the label at its start; where does it end up?" → Fog: "This question isn't clear to me. I don't know how proteins get into the lysosome." **Claude's gap:** chunk 1 drew a Golgi → lysosome arrow but never said lysosomal enzymes take the secretory route. Filled in:

```
 label at start           Golgi adds a second tag
 steers ribosome    ER    ("send to lysosome")
 to the ER       ───►  ───►   Golgi  ───►  (o) vesicle ──► lysosome
                                     └───►  (o) vesicle ──► outside
                                            (no lysosome tag)
```

Lysosomal enzymes enter the ER by the label, get a sugar tag in the Golgi (mannose-6-phosphate) that sorts them into lysosome-bound vesicles; without the tag they're secreted (I-cell disease) [consensus].
One-step "does it enter the ER?" → **no** ✓ sure. Original → **ii, cytoplasm** ✓ sure.

## Content

### Picture: a tent that keeps rebuilding itself

Stiff poles, tough ropes, a fine net under the fabric; poles and net constantly rebuilt; poles double as rails. **Cytoskeleton** = three filament types, each a chain of one small protein.

### Filament 1: actin (the net)

~7 nm, two twisted strands; often 5–10% of all protein; polar (plus end grows faster). Mesh under the plasma membrane; growth pushes the membrane (cell crawling); tracks for myosin. **Brownian ratchet:** membrane jiggles away, a subunit fills the gap, the membrane can't return [consensus in outline; force details research].

**Check 1**: can the membrane jiggle back? → **ii, no** ✓ sure.

### Filament 2: microtubules (poles and long rails)

Hollow tubes ~25 nm, 13 strands of tubulin; grow from a hub (centrosome) near the nucleus, plus ends toward the edge; tracks for kinesin (outward) and dynein (inward); form the division spindle. Taxol freezes, vinblastine dismantles → dividing cells stall (cancer drugs).

```
          ╲    │    ╱          plus ends out toward the edge
     ──────  ◉ hub  ──────     (hub = centrosome, beside the nucleus)
          ╱    │    ╲          minus ends anchored at the hub
```

**Persistence length:** ⟨cos θ(s)⟩ = e^(−s/L_p), L_p = bending stiffness / k_BT. Actin ~10 µm (floppy on a 20 µm cell); microtubule ~1–5 mm (nearly straight).

**Check 2**: straight 20 µm strut → **ii, microtubule** ✓ sure.

### Filament 3: intermediate filaments (ropes)

~10 nm, rope-built from twisted fibrous proteins, no direction, no motors; floppy (L_p ~1 µm) but stretch 2–3× before breaking. Keratin (skin, hair, nails), lamins (lining the nucleus), neurofilaments (axons). Weak skin keratin → epidermolysis bullosa simplex (blistering) [consensus].

**Check 3**: weak keratin, rubbed → **i, cells tear, blisters** ✓ sure.

### Dynamic instability

Picture: tower built with glue that dries; wet-glue top layer holds; if drying reaches the top, it crumbles fast.

| Tower | Microtubule |
|---|---|
| New block with wet glue | GTP-tubulin |
| Glue dries | GTP → GDP after joining |
| Wet top layer | GTP cap |
| Crumbling | Catastrophe (rapid shrinkage) |

Mitchison & Kirschner 1984 [consensus]; shrinkage several times faster than growth; why the cap fails when it does [research].

**Check 4** (two-row table first): less free tubulin → catastrophes **i, more often** ✓ sure.

### Two-state model (Dogterom & Leibler 1993)

```
            catastrophe, rate f_c
 GROWING  ─────────────────────►  SHRINKING
 speed +v_g ◄─────────────────────  speed −v_s
              rescue, rate f_r
```

J = (v_g f_r − v_s f_c)/(f_c + f_r). J < 0 bounded: exponential length distribution, ⟨L⟩ = v_g v_s/(v_s f_c − v_g f_r). J > 0 unbounded: drift plus spread (random walk with drift). (Long-time effective diffusion D_eff = (v_g + v_s)² f_c f_r / (f_c + f_r)³, not taught.)

Illustrative: v_g = 10, v_s = 20 µm/min, f_r = 0.5/min: f_c = 1/min → J = −10 µm/min, ⟨L⟩ ≈ 13 µm; f_c = 0.2/min → J = +1.4 µm/min. Cells tune the switching rates.

**Check 5**: J > 0 → **ii, keeps growing until stopped** ✓ sure.

### Search and capture

Picture: casting fishing lines at random in murky water, reeling in empty ones, holding any that bite. Kirschner & Mitchison 1986 [consensus]. Pure random search too slow for 46 chromosomes (Wollman et al. 2005); chromosomes emit a signal that stabilizes nearby microtubules and nucleate their own [research]. "Explore at random, keep what works" returns in Theme 5 and the agency theme.

**Check 6**: no catastrophes → **i, wrong-direction growth wastes time** ✓ sure.

### Motors: dynein joins kinesin

Picture: one-way delivery trucks on roads from a depot. Kinesin outbound (plus end), **dynein** inbound (minus end), ~1 µm/s, one ATP per step. Axon: all microtubules plus-end out.

```
 cell body (minus end) ◄──── dynein ────  ──── kinesin ────► tip (plus end)
                           (inbound)        (outbound)
```

**Check 7**: dynein blocked, which traffic **stops**? → "i" ✗. Fog: "I thought the question was which traffic continues." Picture right, question misread. One-step "dynein walks toward" → **ii, the cell body** ✓ sure. Fix: put the deciding word in bold.

### The C2 crossover revisited

t_diffusion / t_motor = vL/(6D) = Péclet number (usually vL/D) [consensus physics]; L* ≈ 6D/v. C2's argument holds; what it missed is the cargo dependence:

| Cargo | D in cytoplasm | L* (v ≈ 1 µm/s) |
|---|---|---|
| Small protein (GFP) | ~25 µm²/s | ~150 µm: diffusion fine |
| Vesicle ~100 nm | ~0.01 µm²/s or less | ~0.06 µm: motors win |

Stokes–Einstein alone would give only ~20× slower than GFP; the actin mesh (gaps ~50 nm) traps larger particles (Luby-Phelps 2000) [vesicle D a rough research estimate]. The cytoskeleton both traps big cargo and carries it.

**Check 8**: 100 nm vesicle, 5 µm → motor **i, needed** ✓ sure.

### Bacteria

Relatives of all three filaments [consensus]: FtsZ (tubulin-like, division ring), MreB (actin-like, rod shape), crescentin (intermediate-filament-like, crescent shape). No long-track motor traffic, fitting their small size.

### Assembly (word bank)

stiff / longer / cap / search / mesh → **a, c, e, g, h** ✓ sure.

All checks right and sure except check 7 (question misread; fixed at once).

## Terms for glossary (merged as v26)

New: Actin, Brownian ratchet, Catastrophe and rescue, Centrosome, Dynamic instability, Dynein, FtsZ / MreB / crescentin, I-cell disease, Intermediate filament, Keratin, Lamins, Mannose-6-phosphate tag, Microtubule, Péclet number, Persistence length, Search and capture, Taxol / vinblastine, Tubulin, Two-state (Dogterom–Leibler) model. Updated: Cytoskeleton, Motor protein (crossover revisited).

## Next recall prompt

**Recall (C5 chunk 2).** A drug **lowers** the rate of catastrophes in a cell's microtubules, so growing wins on average (J turns positive).
What happens to the typical microtubule? (i) it settles around a typical length (ii) it keeps growing until something stops it

Answer shape: one numeral plus "sure" or "guess."

<details>
<summary>Answer</summary>

(ii) — with J > 0 the length drifts upward without limit until it hits an obstacle such as the cell edge. (Taxol has a similar effect by stabilizing microtubules, which is why it stalls division.)

</details>

**Next:** Theme 0 wrap-up review (quiz / flashcards). C5 and Block C are complete.
