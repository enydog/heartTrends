# Example CSVs for the ΔRHR/ΔTHR Fatigue Traffic Light

This README documents the **synthetic example datasets** generated for the sandbox. They are designed to be **drop‑in compatible** with the HTML/SVG simulator and to illustrate realistic temporal behavior across all training‑status scenarios.

---

## Files

* **`fatigue_traffic_light_example_5000.csv`**
  Minimal, fully compatible with the sandbox. Columns: `date,dRHR,dTHR`.

* **`fatigue_traffic_light_example_5000_with_phase.csv`**
  Same rows plus an extra human‑readable column `phase` (ignored by the sandbox). Columns: `date,dRHR,dTHR,phase`.

> Units are **bpm** and `date` is **YYYY‑MM‑DD**.

---

## Column definitions

* **`date`**: Day index for readability (simulated daily cadence). Not required by the sandbox, but useful for analysis.
* **`dRHR`**: Δ Resting Heart Rate = morning RHR − athlete’s rolling baseline (bpm).
* **`dTHR`**: Δ Training Heart Rate = steady‑state HR during a fixed‑load protocol − baseline (bpm).
* **`phase`** *(only in the with‑phase file)*: Label describing the intended state on that date: `normal`, `too_tired`, `suppressed`, `illness`, `shut`, or `transition`.

The sandbox reads **`dRHR`** and **`dTHR`** (and optionally `date`). Extra columns are ignored.

---

## Scenario coverage & temporal coherence

The 5,000‑row sequence cycles through all key scenarios with **7‑day smooth transitions** between them:

* **Normal (green)** → **Too tired (↑RHR, ↓THR)** → **Normal** → **Suppression (↓RHR, ↓THR)** → **Normal** → **Possible illness (↓RHR, ↑THR)** → **Shut it down (↑RHR, ↑THR)** → **Normal**, then repeat to reach 5,000 days.

Within each scenario:

* Means (μ), spreads (σ), and correlation (ρ) are scenario‑specific.
* Day‑to‑day values are generated with **AR(1) persistence** (φ≈0.6) to avoid "white‑noise" jitter and to reflect realistic drift/plateaus.
* Occasional small outliers (\~0.8%) emulate measurement artefacts or acute stress.

**Value range**: roughly within **±14.5 bpm** so everything fits the default plotting window.

---

## How to use in the sandbox

1. In the left panel, set **Data source → CSV upload**.
2. Select `fatigue_traffic_light_example_5000.csv`.
3. (Optional) Click **⚙️ Auto‑calibrate to CSV** to auto‑set μ/σ/ρ and zone radii from the file (inner ≈ p60 of radial distance; outer ≈ p85).
4. Press **▶ Start** to stream the points at the chosen rate. The scatter, time series, and zone bar will update together.

You can also export the currently visualized cloud with **📥 Export CSV** (schema: `dRHR,dTHR,zone`).

---

## Format compatibility

The sandbox accepts either of these header formats:

1. **Deltas (preferred):**

```
[date,] dRHR, dTHR
```

2. **Raw fields (the sandbox computes deltas):**

```
RHR_morning, THR_fixedload, RHR_baseline_21d, THR_baseline_21d
```

Notes:

* Headers are **case‑insensitive** in the loader; order must match the chosen format.
* Numeric values must be parseable as floats (decimal dot `.`).
* Missing or non‑numeric rows are skipped.

---

## Statistical profile (intent)

Per scenario (illustrative targets used in generation):

| Scenario         | μ(ΔRHR), μ(ΔTHR) bpm | σ\_RHR, σ\_THR bpm |       ρ |
| ---------------- | -------------------: | -----------------: | ------: |
| Normal           |             \~0, \~0 |       \~1.8, \~1.8 | \~+0.20 |
| Too tired        |       \~+3.6, \~−3.6 |       \~2.2, \~2.2 | \~−0.10 |
| Suppression      |       \~−3.2, \~−3.2 |       \~1.8, \~1.8 | \~+0.30 |
| Shut it down     |       \~+4.6, \~+4.8 |       \~2.1, \~2.2 | \~+0.40 |
| Possible illness |       \~−3.5, \~+3.5 |       \~2.0, \~2.0 | \~+0.10 |

Transitions interpolate the means linearly across 7 days; σ and ρ stay phase‑specific.

---

## Example (first few lines)

```
date,dRHR,dTHR
2012-01-01,0.32,-0.28
2012-01-02,0.55,-0.10
2012-01-03,0.47,0.09
...
```

The `with_phase` variant adds the phase label so you can validate that visuals and recommendations match the intended state.

---

## Reproducibility & extension ideas

* Data were produced with a fixed random seed and an AR(1) generator. You can regenerate variants by changing the seed, durations, or the (μ,σ,ρ) table.
* To make the dataset sport‑specific, generate separate streams per modality (run/bike) with distinct σ and thermal corrections, then concatenate with a `mode` column (the current loader will ignore extra columns).
* To integrate environment, add a `dew_point` column and adjust ΔTHR before loading (e.g., −0.4 bpm per °C above your baseline; calibrate on your historicals).

---

## Known limitations

* This is **didactic** data. It does not reflect any particular athlete’s baseline or season structure.
* The CSV does not include workload (TSS/TRIMP), HRV, sleep, or temperature; those can be layered externally for richer analyses.

---

## License

Free to use for demos, talks, and educational content. Attribution is appreciated: *“ΔRHR–ΔTHR Fatigue Traffic Light — synthetic CSV example.”*
