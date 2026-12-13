# Session notes: C4 recall + C4 chunk 2, carriers and secondary transport

**Date:** 2026-12-12 · **Unit:** C4 Membranes and transport · **Status:** C4 ☑ (unit complete)

Tags: **[consensus]** · **[research]** · **[Ball]** (none of Ball's positions came up; everything this chunk is consensus)

Glossary **v20 merged** this session (standing rule).

---

## Recall (from C4 chunk 1)

Drug opens extra K⁺ channels: (a) voltage toward **"i" −95 mV** ✓; (b) set mainly by **"i" the change in open channels** ✓. Both unaided; fixes the chunk 1 assembly miss.

---

## 1. Carriers; uniporter GLUT1 [consensus]

Carriers: alternating access without ATP; ~10²–10⁴/s (vs ~10⁸ for channels) because each crossing needs a shape change.

```
  open OUTSIDE      closed (occluded)     open INSIDE
   out ╲   ╱          out ═╗   ╔═          out ═╗   ╔═
        ╲G╱                ║ G ║                ║   ║
   in ══╝ ╚══         in  ═╝   ╚═           in  ╱ G ╲
```

GLUT1 uniporter: glucose only, downhill only; Michaelis–Menten, K_M a few mM. Name clash: "facilitated diffusion" here ≠ C2's DNA search. Hexokinase sink (glucose → glucose-6-phosphate, not carried) keeps the gradient open.

| Free glucose out → in (mM) | RT ln(c_in/c_out) | Net flow |
|---|---|---|
| 5 → 5 | 0 | none |
| 5 → 0.1 | ≈ −10 kJ/mol | inward |

**Check 1.** GLUT alone raise inside to 50 mM from 5 outside? → **"ii" no** ✓

## 2. Symport: SGLT1 [consensus]

2 Na⁺ + 1 glucose in together. Na⁺ in falls 13.2 kJ/mol per ion (−6.4 concentration, −6.8 electrical).

  RT ln(glucose_in/glucose_out) ≤ n × 13.2 ⟹ max ratio = e^(n × 13.2/RT)

| Carrier | n Na⁺ | Na⁺ drop | Max in : out |
|---|---|---|---|
| GLUT1 | 0 | 0 | 1 |
| SGLT2 | 1 | −13.2 | ≈ 170 |
| SGLT1 | 2 | −26.4 | ≈ 3 × 10⁴ |

Secondary active transport: ATP → pump → Na⁺ gradient → SGLT1 → glucose gradient. Na⁺ gradient = second currency. Payoffs: oral rehydration solution; SGLT2 inhibitors (gliflozins).

**Check 2.** Ouabain blocks pump; first few seconds SGLT1 (i) keeps going or (ii) stops → **"ii"** ✗ — the predicted "slow builder vs. fast setter" pattern, recurring.
- Correction: SGLT1 uses the gradient already there; it runs down over minutes.
- One-step everyday analog: tank filled by a pump, tap at the bottom, pump off → tap (i) keeps flowing → **"i"** ✓. Mapping table: pump = pump, water level = Na⁺ gradient, tap = SGLT1.
- Re-check a step further: gradient runs down (drop 13.2 → ~6) → max glucose ratio (i) shrinks → **"i"** ✓.
- Fog didn't say what made (ii) look right (asked as optional).

## 3. Antiport: Na⁺/Ca²⁺ exchanger [consensus]

Resting Ca²⁺ ~100 nM inside vs ~1.5 mM outside (signal). NCX: 3 Na⁺ in, 1 Ca²⁺ out.

| Move (kJ/mol) | −70 mV | 0 mV |
|---|---|---|
| Ca²⁺ out, concentration | +24.8 | +24.8 |
| Ca²⁺ out, electrical (z = 2) | +13.5 | 0 |
| 3 Na⁺ in | −39.6 | −19.2 |
| **Net** | **≈ −1.3 (Ca²⁺ out)** | **≈ +5.6 (reverse mode)** |

Digoxin (foxglove; Withering 1785): partly blocks pump → Na⁺ in rises → smaller Na⁺ drop → less Ca²⁺ removed → stronger heartbeat.

**Check 3.** Digoxin → NCX removes Ca²⁺ (i) less effectively → **"i"** ✓
**Assembly.** "SGLT1 is driven directly by **(a)** ___; a second Na⁺ per glucose **(b)** ___ the reachable ratio." → **"2, 1"** (the Na⁺ gradient already there; multiplies by ~170) ✓ — first time.

**Result:** checks ✓, ✗ → analog ✓ → re-check ✓, ✓; assembly ✓. Passed with correction. **C4 ☑.**

---

## Terms added to glossary (v20, merged this session)

New: Calcium (Ca²⁺) as a signal · Carrier (transporter) · Digoxin · GLUT1 · Na⁺/Ca²⁺ exchanger (NCX) · Oral rehydration solution · Secondary active transport · SGLT1 / SGLT2 · Uniport / symport / antiport.
Updated: Facilitated diffusion (name clash noted).

---

## Next recall prompt

**Recall (C4 chunk 2).** A gut cell's Na⁺/K⁺ pump is blocked by a drug.
(a) In the first few seconds, SGLT1 glucose uptake: (i) continues or (ii) stops
(b) After an hour, as Na⁺ has leaked in and the gradient is mostly gone, the highest glucose ratio SGLT1 can reach is: (i) much lower than before or (ii) unchanged

<details>
<summary>Answer</summary>

(a) (i) continues — SGLT1 runs on the existing Na⁺ gradient (the water level), not on the pump. (b) (i) much lower — the reachable ratio is e^(n × Na⁺ drop / RT), and the drop has shrunk.

</details>

**Next:** B4 (glycolysis and respiration overview: where glucose's energy goes, NADH cashed in), then B5 chemiosmosis (ATP synthase as a pump run backward).
