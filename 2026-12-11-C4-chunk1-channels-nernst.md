# Session notes: B3 recall + C4 chunk 1, channels, selectivity and the resting voltage

**Date:** 2026-12-11 · **Unit:** C4 Membranes and transport · **Status:** C4 ◐ (chunk 1 done)

Tags: **[consensus]** · **[research]** · **[Ball]** (none of Ball's positions came up)

Glossary **v19 merged** this session (standing rule).

---

## Recall (from B3 chunk 2)

Ratio multiplier per ATP: (a) one ATP → **"ii" 10⁹** ✓; (b) second ATP → **"ii" another 10⁹** ✓. Both unaided; fixes the B3 chunk 2 assembly miss.

---

## 1. Why ions need channels [consensus]

Born energy (diagnostic): ΔG_Born ≈ (N_A e²/8πε₀a)(1/ε_core − 1/ε_water), ε_water ≈ 80, ε_core ≈ 2. For a ≈ 0.2 nm: **≈ +170 kJ/mol** (~29 factors of 10). Bare ions don't cross a bilayer.

A **channel** is a protein with a water-filled pore. Puzzle: K⁺ channels pass ~10⁴ K⁺ per Na⁺ although Na⁺ is smaller (0.095 vs 0.133 nm), at ~10⁸ ions/s.

## 2. The selectivity filter [consensus core; details research]

MacKinnon (Doyle et al. 1998; Nobel 2003): a short tube lined with backbone oxygens spaced like K⁺'s water shell.

```
      outside
   O   ┊   O      ← rings of backbone oxygens,
   O  K⁺   O        spaced like the water shell
   O   ┊   O        around a K⁺
   O  K⁺   O
      ┊
  ~~~ wider water-filled cavity ~~~
      inside
```

| Ion | Strip water shell | Regained from filter (illustrative) | Net |
|---|---|---|---|
| K⁺ | +295 | −295 | ≈ 0 |
| Na⁺ | +365 | −340 | ≈ +25 (~10⁴ preference) |

Knock-on: several K⁺ in the filter repel, pushing each other through → fast as well as picky.

[research] Filter fluctuates by about the Na⁺/K⁺ size difference; coordination number and charge may matter more than snug fit (Noskov & Roux 2004). Water between K⁺ ions vs. direct K⁺–K⁺ contact (Köpfer et al. 2014).

**Check 1.** Mutant filter that closes in snugly on Na⁺ → Na⁺ entry (i) more or (ii) less favorable → **"i"** ✓. Real Na⁺ channels: wider, charged filter; prefer Na⁺ only ~10–30×.

## 3. The Nernst potential and the resting voltage [consensus]

Set the ion ΔG (B3) to zero:

  RT ln(c_in/c_out) + zFΔψ = 0  ⟹  **Δψ_eq = (RT/zF) ln(c_out/c_in)**, 61.5 mV per factor of 10 (z = +1, 37 °C)

| Ion | out / in (mM) | Nernst voltage |
|---|---|---|
| K⁺ | 4 / 140 | −95 mV |
| Na⁺ | 145 / 12 | +67 mV |

Story: K⁺ leaks out through open K⁺ channels, inside goes negative, the negative inside pulls K⁺ back; balance at Nernst. Only ~1 in 10⁴–10⁵ of the K⁺ moves.

GHK equation: Δψ = 61.5 mV × log₁₀[(P_K·K_out + P_Na·Na_out)/(P_K·K_in + P_Na·Na_in)]; P_Na/P_K ≈ 0.04 → **≈ −71 mV**.

**Check 2.** Close K⁺ channels, open Na⁺ channels → voltage toward (i) −95 or (ii) +67 → **"ii"** ✓. That's the action potential's rise (Hodgkin & Huxley 1952: four coupled nonlinear ODEs, an excitable system; return in T3).

**Assembly.** "Filter oxygens **(a)** ___; resting voltage near K⁺'s Nernst value because **(b)** ___."
→ **"1, 1"**: (a) "replace K⁺'s water shell at the right distance" ✓; (b) "the pump moves more K⁺ than Na⁺" ✗ (correct: at rest the membrane lets K⁺ through far more easily than Na⁺).
- Correction: the pump builds the gradients (minutes to hours); open channels set the voltage (milliseconds). The pump's own 3:2 charge imbalance adds only a few mV. Ouabain blocks the pump and the voltage barely moves at first.
- One-step re-check: block the pump, first second → (i) stays near −70 or (ii) jumps to 0 → **"i"** ✓.

**Result:** checks ✓ ✓ first time; assembly (b) ✗ → one-step ✓. Passed with correction.

**Pattern note:** "upstream cause vs. immediate setter" — the pump (upstream, slow) was taken as what sets the voltage, rather than the channels (immediate, fast). Watch for this in secondary transport (chunk 2), where the pump is again upstream.

---

## Terms added to glossary (v19, merged this session)

New: Action potential · Goldman–Hodgkin–Katz equation · Ion channel · Nernst equation · Ouabain · Selectivity filter.
Updated: Born energy (≈ +170 kJ/mol) · Lipid bilayer · Membrane potential (channels set the voltage).

---

## Next recall prompt

**Recall (C4 chunk 1).** A cell's pump is working normally. A drug suddenly opens many extra **K⁺** channels (Na⁺ channels unchanged).
(a) Within a second, the resting voltage moves toward: (i) −95 mV or (ii) +67 mV
(b) What set the size of that move, mainly: (i) the change in open channels or (ii) a change in pump speed

<details>
<summary>Answer</summary>

(a) (i) −95 mV — more K⁺ permeability gives K⁺'s Nernst value more weight in the GHK average. (b) (i) the change in open channels — the pump builds gradients slowly; channels set the voltage within milliseconds.

</details>

**Next:** C4 chunk 2: carriers and secondary transport — uniporters (GLUT), symporters (SGLT1: 2 Na⁺ per glucose), antiporters (Na⁺/Ca²⁺ exchanger); the Na⁺ gradient as a second currency, with the coupling rule and a height ladder.
