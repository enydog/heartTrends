# Fatigue Traffic Light — ΔRHR vs ΔTHR (README)

A compact, interactive sandbox to **track heart‑rate trends** and illustrate how changes in **Resting Heart Rate (ΔRHR)** and **Training Heart Rate (ΔTHR)** relate to day‑to‑day readiness and load decisions.

---

## What this simulation shows

**Three synchronized visuals**

1. **Scatter (ΔRHR vs ΔTHR)**
   Real‑time points classified by zones:

   * **Green** (center): deviations within the *green threshold* → proceed.
   * **Yellow** (ring): moderate deviation → caution / reduce intensity.
   * **Red** (outside): large deviation → deload or rest.

   **Quadrants** help with interpretation:

   * **↑RHR & ↑THR** → *Shut it down* (systemic stress / illness risk).
   * **↑RHR & ↓THR** → *Too tired* (fatigue / poor cardiac responsiveness).
   * **↓RHR & ↓THR** → *Suppression* (possible overreaching; monitor).
   * **↓RHR & ↑THR** → *Possible illness / stress* (dissociation; watch closely).

2. **Time series (last 200 samples)**
   Two lines: **ΔRHR (blue)** and **ΔTHR (pink)** with visible ±**green**/**caution** thresholds.
   Use it to spot **drift**, **plateaus**, or **suppression** patterns across time.

3. **Zone distribution (last 150 samples) + auto‑recommendation**
   A stacked bar (green/yellow/red) summarizing recent dominance and a short recommendation:

   * *Proceed as planned* / *Caution: reduce intensity 20–30%* / *Shut down / big deload*.

---

## How it works

* The simulator emits a **bivariate normal** stream with adjustable parameters:
  **μx = mean ΔRHR**, **μy = mean ΔTHR**, **σx, σy = dispersions**, **ρ = correlation**.
* Points are classified by **distance from origin** using two radii:
  **Green threshold** (inner radius) and **Caution threshold** (outer radius).
  Outside the outer radius = **Red**.
* Visual fading & shrinking emphasize recent samples (a flowing “stream” effect).

> **Note**: In the field, ΔRHR and ΔTHR are computed vs an athlete’s **individual baseline** (e.g., 21–28‑day rolling median with trimming). THR should be measured at a **constant workload** (same power/pace, duration, and conditions) for valid comparisons.

---

## Controls (left panel)

* **Presets**: quick scenarios (*Normal*, *Shut it down*, *Too tired*, *Suppression*, *Possible illness*).
* **Max samples**: cap of points retained on the scatter.
* **Stream (points/sec)**: how fast new samples are emitted.
* **μ ΔRHR / μ ΔTHR**: shift the center of the distribution.
* **σ RHR / σ THR**: widen or tighten spread (variability).
* **ρ correlation**: align trends positively/negatively.
* **Green / Caution thresholds (± bpm)**: set zone radii.
* **Start / Pause / Reset**: run control.
* **Export CSV**: download current cloud as `fatigue_traffic_light.csv`.

CSV schema:

```
dRHR,dTHR,zone
+0.532,-1.217,green
...
```

---

## Interpreting the signals (coach’s view)

* **Green dominance**: proceed with plan. Minor fluctuations are normal.
* **Yellow drift**: caution; reduce HIIT or volume **20–30%** for 24–48 h and reassess.
* **Red spikes / persistence**: deload or rest; screen for illness, heat stress, or sleep debt.
* **Quadrant‑specific cues**:

  * **↑RHR & ↑THR**: systemic stress/infection risk → rest or very easy.
  * **↑RHR & ↓THR**: accumulated fatigue; reduce intensity; extend recovery.
  * **↓RHR & ↓THR**: potential suppression; monitor mood, HRV, sleep, power.
  * **↓RHR & ↑THR**: dissociation; verify hydration, temperature, and measurement protocol.

> **Confounders to control**: caffeine, dehydration, heat/altitude, device drift, time‑of‑day, sleep debt. Keep the **THR test** standardized (e.g., 15–20′ @ Z2, same surface, similar dew point).

---

## Quick start

1. Open the HTML sandbox in a browser.
2. Click **Start**. Try a **Preset** and move **μ/σ/ρ** to see shape changes.
3. Adjust **Green/Caution thresholds** to match your context (typical starts: ±5 and ±10 bpm).
   Prefer **athlete‑specific** thresholds (z‑scores) when variability is low.
4. **Export CSV** to analyze distributions or train thresholds in your own pipeline.

---

## Suggested workflows

* **Daily readiness**: run the stream with parameters tuned to recent athlete behavior; read the **zone bar** + **quadrant**.
* **Block review**: use higher **ρ** and set **μ** toward expected drift; observe **time‑series** consistency.
* **Illness watch**: test preset *Shut it down / Possible illness* and raise thresholds slightly to stress‑test alerts.
* **Education**: demonstrate how measurement noise (σ) and correlation (ρ) impact decision banding.

---

## Limitations (and how to extend)

* This is a **didactic** generator; it doesn’t ingest your real data out of the box.
* Thresholds are **generic**. In production, replace bpm cut‑offs with **individualized z‑scores** (baseline median 21–28 d, robust σ) and condition adjustments (heat index / dew point).
* THR assumes **constant load**. If load changes, THR isn’t comparable.

**Extensions you can add easily**:

* Elliptical **density contour** on the scatter (covariance‑based).
* A composite **Readiness Index** (e.g., smoothed |zRHR| + |zTHR|) with adaptive thresholds.
* HRV and sleep context layers to reduce false positives.

---

## Implementation notes

* Pure **HTML + SVG + JS** (no external libraries).
* Synthetic data: standard normal → Cholesky transform to inject **σ** and **ρ**.
* UI colors: green/yellow/red overlays on a **dark gray** background for contrast.

---

## License & attribution

You’re free to use and adapt this sandbox for educational or coaching purposes. If you embed it in your app or posts, a short credit like *“Fatigue Traffic Light Sandbox (ΔRHR vs ΔTHR)”* is appreciated.
