# Reference values — Run 1 (`archive_run1/Acc_DAG_1.csv`, `Gyro_DAG_1.csv`)

Use Run 1 as a **known-good test case** while you build the pipeline. If your number doesn't match
mine, one of us has a bug — and at this stage it's worth finding out which before you move on.

These are outputs, not code. Work out how to produce them yourself.

---

## Parameters these numbers assume

Your results will not match unless your parameters do. If you deliberately choose different ones,
expect different numbers and be able to say why.

| Parameter | Value |
|---|---|
| causal one-pole α | 0.30 |
| peak height threshold | 0.45 × 99th percentile of the smoothed signal |
| minimum peak separation | 0.60 s |
| heel-strike search window after mid-swing | [+80 ms, +450 ms] |
| plausible stride duration | 0.80 – 1.80 s |
| turn rejection threshold | 0.60 rad of integrated tibia-axis rotation |
| adjacent-to-rejected rule | **not applied** in Run 1 |

---

## Step 1 — clock and range

| Quantity | Expected |
|---|---|
| samples | 3863 |
| duration | 38.41 s |
| shared time base | **True** (Run 2 is False — a constant 7.46 ms offset) |
| sample rate from median Δt | 100.54 Hz |
| Δt median / p95 / max | 9.946 / 9.947 / 10.464 ms |
| per-axis \|a\| max | [1.20, 2.31, 1.47] g — 2.31 g on the tibia axis (clipping is a per-axis question) |
| per-axis \|ω\| max | [349, 361, 209] °/s — 361 °/s on the tibia axis |
| vector-magnitude max | \|a\| 23.8 m/s² (2.43 g); \|ω\| 6.90 rad/s (395 °/s) — the magnitude peak, not the same as the per-axis peak above |

## Step 2 — mounting geometry

| Quantity | Expected |
|---|---|
| mean acceleration vector | [0.70, 9.35, −2.46] m/s² |
| magnitude of that mean | 9.70 (**below** 9.81 — Run 2 exceeds it, and that's step 2's puzzle) |
| tibia axis | **Y**, tilted 15.3° from vertical |
| gyro std X / Y / Z | 1.821 / 1.367 / 0.936 rad/s |
| ML axis | **X** (in Run 2 it is **Z** — do not hardcode it) |
| phone roll about the tibia | ~27° |

## Step 5 — event detection

| Quantity | Expected |
|---|---|
| mid-swing peaks | 19 |
| heel strikes | 19 |
| candidate strides | 18 |
| impact vs gyro-minimum marker disagreement | median 30 ms, p95 110 ms |

Note how small that disagreement is compared with Run 2's median 50 ms / mean 100 ms. That contrast
is the whole of section 5d.

## Step 6 — stride validation

| Quantity | Expected |
|---|---|
| rejected, implausible duration | 4 |
| rejected, turning | 4 |
| accepted | 10 |
| stride time | 1.276 ± 0.109 s (sd is **population**, ddof=0; sample sd ddof=1 gives ± 0.114 s) |
| coefficient of variation | 8.5 % (ddof=0; **8.9 % with ddof=1** — decide which and use it everywhere, or a matching number will look like a bug) |
| range | 1.124 – 1.462 s |
| cadence | 94 steps/min |

## Step 8 — E0 baseline

| Quantity | Expected |
|---|---|
| samples evaluated | 738 |
| RMSE | 6.33 % |
| MAE | 5.07 % |
| max \|e\| | 15.42 % |

If your RMSE is wildly off, suspect the stride-indexing bug first: E0 for stride *i* needs the
duration of stride *i−1*, which means skipping the first stride and any stride whose predecessor was
rejected.

## Step 9 — textbook verification

| Quantity | Expected | Textbook |
|---|---|---|
| across-stride sd ÷ amplitude | 0.058 | < 0.10 = clean |
| waveform amplitude | 8.17 rad/s (468 °/s) | — |
| pre-swing minimum | 53 % | ~50–55 % |
| toe-off | 62 % | ~60 % |
| mid-swing peak | 76 % | ~75–80 % |
| implied stance / swing | 62 / 38 | 60 / 40 |

---

## Then move to Run 2

Change only the filenames. Everything else should keep working. What breaks tells you where you
hardcoded an assumption — most likely the ML-axis index, possibly the sign flip, possibly the
`allclose` clock check.

Run 2 then gives you three things Run 1 cannot: 39–57 accepted strides instead of 10, three walking
speeds for the last part of step 9, and the marker failure described in worksheet section 5d.
