# Session notes: B3 chunk 2, pumps, motors and other carriers

**Date:** 2026-12-10 · **Unit:** B3 ATP as currency; coupling reactions · **Status:** B3 ☑ (chunk 2 done, unit complete)

Tags: **[consensus]** · **[research]** · **[Ball]**

Glossary **v18 merged** this session (standing rule).

---

## Recall (from B3 chunk 1)

P → Q at +25 kJ/mol, coupled to ATP at −55 through a shared intermediate.
- (a) uncoupled → **"ii" Q → P** ✓
- (b) coupled → **"i" P → Q** ✓ (total +25 − 55 = −30)

Both unaided. **B3 chunk 1 recall passed.**

---

## 1. How far one ATP pushes a ratio [consensus]

The coupled reaction A + ATP → B + ADP + Pi stops where its total ΔG = 0:

  RT ln([B]/[A] ÷ K) − 55 = 0  ⟹  [B]/[A] = K × e^(55/RT) ≈ **K × 10⁹**

(RT ln 10 ≈ 5.9 kJ/mol at 37 °C; 55/5.9 ≈ 9.3.) Energies add, so ratios multiply.

| Setup (K = 10⁻³) | Total push (kJ/mol) | B per A where it stops |
|---|---|---|
| Alone | 0 | 10⁻³ |
| + 1 ATP | 55 | 10⁶ |
| + 2 ATP | 110 | 10¹⁵ |

**Check 1.** Second ATP multiplies the ratio by (i) 2 or (ii) another 10⁹ → **"ii"** ✓

## 2. A pump is a coupled reaction across a membrane [consensus]

Moving an ion from outside to inside:

  ΔG = RT ln(c_in/c_out) + zFΔψ   (F ≈ 96.5 kJ/mol per volt; Δψ = inside − outside ≈ −70 mV)

**Na⁺/K⁺ pump:** 3 Na⁺ out, 2 K⁺ in per ATP. Na⁺ 12 in / 145 out; K⁺ 140 in / 4 out (mM).

| Move | Concentration | Electrical | Per ion | × | Total |
|---|---|---|---|---|---|
| Na⁺ out | +6.4 | +6.8 | +13.2 | 3 | +39.5 |
| K⁺ in | +9.2 | −6.8 | +2.4 | 2 | +4.9 |
| All ion moves | | | | | **+44.4** |
| ATP | | | | | −55 |
| Whole cycle | | | | | **≈ −11** |

```
       outside (+)          Na⁺ 145   K⁺ 4
  ═════════════[ pump ]═════════════  membrane, Δψ = −70 mV
       inside (−)           Na⁺ 12    K⁺ 140
            3 Na⁺ ↑ out     2 K⁺ ↓ in     1 ATP → ADP + Pi
```

**Check 2.** Na⁺ out, electrical part alone: (i) downhill or (ii) uphill → **"ii"** ✓

## 3. How the pump enforces coupling [consensus]

The pump is its own shared intermediate (phosphorylated aspartate; a P-type ATPase). Alternating access: never open to both sides (airlock).

```
 (1) open INSIDE, binds 3 Na⁺  →  (2) ATP phosphorylates pump (only if Na⁺ bound); gate closes
 (4) Pi leaves (only if K⁺ bound), flips back, K⁺ released inside  ←  (3) open OUTSIDE: Na⁺ leave, 2 K⁺ bind
```

- Phosphorylation only with Na⁺ bound → ATP can't be spent without moving Na⁺.
- Dephosphorylation only with K⁺ bound → cycle can't reset without moving K⁺.
- Cycle direction set by **total** ΔG. Steep enough gradients run it backward and make ATP (Garrahan & Glynn 1967). Preview of B5: ATP synthase is a pump normally run "backward."

**Check 3.** Ions climb +70, ATP −55 → (i) forward or (ii) backward, makes ATP → **"ii"** ✓
**Assembly (pumps).** "gates act like **an airlock**; runs whichever way makes **the total ΔG** downhill" → **"airlock, total"** ✓

## 4. Motors: ATP to force × distance [consensus]

Coupling rule: **F × d ≤ |ΔG_ATP| per molecule**. Units: pN·nm = 10⁻²¹ J; one ATP in a cell ≈ 91 pN·nm ≈ 21 k_BT.

**Kinesin** walks hand over hand on microtubules, 8 nm per ATP (Yildiz et al. 2004).

```
 cargo
   │
   ╱╲        ← two heads, alternate leading
  ●  ●
 ━━━━━━━━━━━━━━━━━━━━━━  microtubule
  |<-8 nm->|  one ATP per step
```

| Quantity | pN·nm or pN |
|---|---|
| ATP available | 91 |
| Ceiling: 91 ÷ 8 nm | ≈ 11 pN |
| Measured stall force | ≈ 6–7 pN |
| Work at stall | ≈ 48 |
| Efficiency at stall | ≈ 50% |

**Stall force:** the backward pull (laser trap) at which the motor stops advancing.

Mechanism: neck-linker docking on ATP binding throws the rear head forward; free head finds its site partly by thermal search. Power stroke vs. rectified Brownian motion share is argued **[research]**.

**[Ball]** As Claude understands it, Ball argues "machine" misleads because motors work *with* thermal noise. The noise-rectifying physics is consensus; whether the metaphor is harmful is his interpretation, and many biophysicists use "machine" while knowing all this. (Not checked against a page reference this session.)

**Check 4.** First wording ("the most force it could possibly hold against") → Fog: **couldn't parse "hold against."** Claude's wording error. Reworded with the laser-trap picture and F × d ≤ 91 → 16 nm steps give (i) larger or (ii) smaller max backward pull → **"ii"** ✓. Real case: **myosin V**, 36 nm steps, stalls at ~2–3 pN.

## 5. Other carriers [consensus]

- **GTP:** same phosphate energy as ATP; separate pool used mainly for switches and timers (EF-Tu in A4; G proteins later in T3).
- **NADH / NADPH:** electron carriers. Redox coupling: **ΔG = −nFΔE**. NADH → O₂: ΔE ≈ 1.14 V, n = 2 → ≈ −220 kJ/mol (~4 ATPs' worth); respiration gets ~2.5 ATP per NADH (B4, B5).

| Pool (cytosol) | Empty : loaded | Good at | Used for |
|---|---|---|---|
| NAD⁺ / NADH | ~700 : 1 | taking electrons | breaking food down |
| NADP⁺ / NADPH | ~1 : 100 | giving electrons | building molecules |

Same chemistry and nearly the same voltage; the **ratio** sets the push, as with ATP:ADP.

**Check 5.** Why two carriers? (i) opposite ratios held at once, or (ii) NADPH carries more energy per electron → **"i"** ✓

## 6. ATP budget

- [consensus] Adult holds well under 100 g of ATP but turns over ~body weight per day (~1,000 recharges per molecule per day); a cell's pool lasts seconds to a minute without regeneration. Currency, not store.
- [research: estimates vary] Na⁺/K⁺ pump ~20–25% of resting whole-body ATP (~half in the brain); protein synthesis ~20–30% in mammals, the largest item (often over half) in fast-growing bacteria; ~4 ATP equivalents per peptide bond.

**Assembly (whole chunk).** "Each ATP multiplies the stopping ratio by about **(a)** ___; a carrier's push is set by its **(b)** ___." → **"two, ratio"**: (b) ✓, (a) ✗.
- Claude's error contributed: the answer-format example was literally "two, ratio", an actual option pair. **Don't build format examples from real options.**
- Correction: ΔG sits in an exponent; +55 multiplies the ratio by e^(55/RT) ≈ 10⁹. One-step re-check (i) 2 or (ii) 10⁹ → **"ii"** ✓.

**Result:** all five checks ✓ first time (check 4 after rewording); pumps assembly ✓; whole-chunk assembly passed with correction. **B3 ☑.**

---

## Terms added to glossary (v18, merged this session)

New: Alternating access · Electrochemical gradient (ion ΔG) · Kinesin · Membrane potential · Myosin V · Na⁺/K⁺ pump · NAD⁺/NADH · NADP⁺/NADPH · Redox potential (ΔG = −nFΔE) · Stall force · units F (Faraday constant), pN and pN·nm.
Updated: ATP (turnover, budget) · Coupled reaction (where it stops, ×10⁹ per ATP) · GTP (switches) · Motor protein · mV.

---

## Next recall prompt

**Recall (B3 chunk 2).** A cell couples an uphill step A → B to ATP.
(a) Coupled to **one** ATP, the ratio [B]/[A] where it stops is multiplied by about: (i) 2 or (ii) 10⁹
(b) Coupled to **two** ATPs instead, compared with one, the ratio is multiplied by about: (i) another 2 or (ii) another 10⁹

<details>
<summary>Answer</summary>

(a) (ii) 10⁹ — ATP adds about 55 kJ/mol, and ΔG sits in the exponent: ratio = K × e^(55/RT) ≈ K × 10⁹. (b) (ii) another 10⁹ — energies add, so ratios multiply: 10⁹ × 10⁹ = 10¹⁸.

</details>

**Next:** B3 is complete. Per the interleave order, the next unit is C4 (membranes and transport: channels, carriers, secondary transport, which now builds directly on the Na⁺/K⁺ pump) or B4 (glycolysis and respiration overview, where NADH gets cashed in).
