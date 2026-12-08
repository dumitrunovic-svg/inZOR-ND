# Six Unknown Planets: Black-Box Empirical Evaluation of Frozen-Configuration Optimizers Under Dynamic Shifts, Moving Hazards, and Corrupted Sensors

**Author:** Dumitru Novic  
**Date:** December 2026  
**Scope:** Empirical benchmark specification, experimental protocol, and verified numerical results only. No source code or proprietary engine internals are disclosed in this document.

---

## Abstract

Dynamic black-box optimization in real-world environments rarely offers clean objectives, stationary landscapes, or the luxury of per-environment hyperparameter tuning. Sensors exhibit variable noise and occasional false spikes; feasible regions shift as hazards move; and the optimizer receives no external signal when the underlying environment changes.

This study reports an empirical comparison of six derivative-free black-box optimizers across **six synthetic non-stationary environments** spanning 4 to 10 dimensions: **Volcano (5D)**, **Ice Labyrinth (6D)**, **Trap World (8D)**, **Wave Ocean (4D)**, **Banana Canyon (5D)**, and **Jungle (10D)**. Five established dynamic and stochastic search baselines — **DynDE** (multi-population Dynamic Differential Evolution), **CMA-ES** (with adaptive restarts), **MPPI** (stochastic importance-weighted search with global scouts), **adaptive mQSO**, and **classic mQSO** — were evaluated alongside **inZOR-100** (treated strictly as an opaque black-box system).

Every engine operated under identical conditions: **1,500 noisy function evaluations per epoch**, **zero external change-detection oracle**, and **one frozen universal configuration** across all six worlds. Three worlds (**P1–P3**, seeds `1–10`) formed Phase 1; three structurally new worlds (**N1–N3**, seeds `101–110`) were introduced strictly **held-out** after all six configurations were frozen, yielding **60 missions (3,600 changing epochs)** per optimizer (**360 total missions**).

Across all 60 missions, **inZOR-100** ranked first overall with a **55.8%** mean capture rate (≥90% of the true safe optimum), the lowest mean offline error (**0.1258**), and **59/60** hazard-free missions (`0.03%` epoch violation rate), outperforming all five baselines with statistical significance on two-sided paired Wilcoxon signed-rank tests (`p ≤ 0.041` on capture rate; `p ≤ 0.026` on offline error). Equally importantly, the breakdown exposes clear domain trade-offs: **CMA-ES** led on the 8D deceptive plateau world (**Trap World**, `25.7%` vs `19.3%`), **DynDE** edged out on **Wave Ocean (4D)** (`97.7%` vs `96.3%`, though with higher offline error), and **Jungle (10D)** remained severely challenging for every method tested (`0.0%–3.3%`).

---

## 1. Motivation and Evaluation Philosophy

Benchmarking black-box optimizers often suffers from two well-known pitfalls:

1. **Per-problem hyperparameter tuning:** Tuning each method separately on each test function measures human tuning effort rather than out-of-the-box robustness in unfamiliar environments.
2. **Idealized sensing and stationary constraints:** Many standard suites omit moving infeasible zones, non-stationary noise schedules, and sudden false-positive sensor glitches that cause greedy trackers to lock onto phantom optima.

To stress-test universal robustness under realistic failure modes, this study enforces four strict rules:

- **Equal evaluation budget:** Every optimizer receives at most **1,500 evaluations per epoch** (verified empirically; actual usage ranged from `1,407` to `1,500` evals/epoch).
- **Zero external change oracle:** No optimizer is informed when an epoch changes, when a peak shifts or collapses, or when a hazard moves.
- **One frozen configuration across all six worlds:** Each optimizer knows only the search dimension \(d\) and the per-epoch evaluation budget. No parameters are modified between environments.
- **Strict held-out generalization split:** Worlds **N1–N3** (with new geometries: sinusoidal Rastrigin-like ripples, nonlinear Rosenbrock-like curved canyons, and 10D needles-plus-hills) were evaluated strictly after all six optimizers were frozen on **P1–P3**, using disjoint random seeds (`101–110`).

---

## 2. Benchmark Environments ("Six Unknown Planets")

All six worlds are defined on the bounded unit hypercube \([0, 1]^d\) over **60 discrete epochs** per mission. At every query \(x \in [0, 1]^d\), the environment returns a noisy scalar reward \(\tilde{f}_t(x) \in [0, 1.8]\) together with a local hazard proximity signal \(h_t(x) \in [0, 1]\) (zero outside the safety margin, positive inside the margin, and hard violation inside the hazard core).

False sensor spikes, when active, add a sudden **`+0.45`** upward corruption to a randomly sampled subset of evaluations with probability \(p_{\text{spike}}\), creating bright phantom readings on empty ground.

| World | Phase | Dim (\(d\)) | Landscape Geometry | Dynamic Shifts (60 Epochs) | Moving Hazards | Sensor Noise (\(\sigma\)) | False Spikes (+0.45) | Seeds |
|---|---|---:|---|---|---|---|---|---|
| **P1 · Volcano** | Phase 1 | 5D | 90 narrow moving peaks | Continuous drift + 22%/epoch quakes (10 peaks respawn, global peak switches or covered by lava) | 30 lava craters | Variable schedule `0.00–0.12` | `0%` | `1..10` |
| **P2 · Ice Labyrinth** | Phase 1 | 6D | 12 rotated non-Gaussian ridges (`10:1` correlated anisotropy) | Continuous drift + every 7 epochs global ridge jumps and re-rotates orthogonally | 20 crevasses | Fixed `0.04` | `2%` | `1..10` |
| **P3 · Trap World** | Phase 1 | 8D | 45 oases + 10 wide deceptive flat plateaus (`f = 0.62`) | Continuous drift + 22%/epoch respawns & global switches | 25 radiation zones | Fixed `0.05` | `3%` | `1..10` |
| **N1 · Wave Ocean** | **Held-Out** | 4D | 8 currents modulated by high-frequency cosine ripples (`81+` local humps) | Continuous drift + every 8 epochs global current switches | 18 whirlpools | Fixed `0.03` | `0%` | `101..110` |
| **N2 · Banana Canyon** | **Held-Out** | 5D | 8 nonlinearly curved Rosenbrock-style parabolic canyons | Continuous drift + every 7 epochs global canyon switches | 20 sandstorms | Variable schedule `0.02–0.08` | `1%` | `101..110` |
| **N3 · Jungle** | **Held-Out** | 10D | 35 sharp needles + 8 wide deceptive hills (`f = 0.65`) | Continuous drift + 22%/epoch respawns & global switches | 30 swamps | Variable schedule `0.00–0.10` | `2%` | `101..110` |

---

## 3. Evaluated Engines and Metrics

### 3.1 Evaluated Engines

All six engines are derivative-free black-box optimizers capable of operating under dynamic shifts, multimodality, sensor noise, and feasibility constraints:

1. **mQSO (classic):** Multi-Swarm Quantum Particle Swarm Optimization (20 sub-swarms with exclusion and quantum cloud particles).
2. **mQSO (adaptive):** Multi-Swarm Quantum PSO augmented with online sentinel-based noise estimation.
3. **DynDE:** Multi-population Dynamic Differential Evolution with Brownian diversity particles (10 sub-populations).
4. **CMA-ES:** Full-covariance Covariance Matrix Adaptation Evolution Strategy with cumulative step-size adaptation and adaptive multi-restarts.
5. **MPPI:** Importance-weighted stochastic search (Model Predictive Path Integral style) paired with global exploratory scouts.
6. **inZOR-100:** Proprietary emergent evolutionary search engine evaluated strictly as a black box under the identical interface and budget. *(Internal architecture and source code are not part of this publication.)*

### 3.2 Evaluation Metrics (Computed on Ground-Truth Noise-Free State)

At the end of each epoch \(t \in \{1, \dots, 60\}\), each optimizer outputs a single recommended point \(\hat{x}_t \in [0, 1]^d\), evaluated against the **true, noise-free** world state with true safe optimum \(f^*_t\):

- **Capture Rate ≥90% (`hit90`, primary metric):** Percentage of epochs where \(\hat{x}_t\) is strictly safe (zero hazard or safety-margin violation) **and** achieves \(f_t(\hat{x}_t) \ge 0.90 \cdot f^*_t\).
- **Mean Offline Error (`err`):** Mean regret across epochs, defined as \(\max(0, f^*_t - f_t(\hat{x}_t))\) if safe, or full penalty \(f^*_t\) if \(\hat{x}_t\) violates a hazard zone.
- **Hazard Violation Rate (`viol`):** Percentage of epochs where \(\hat{x}_t\) enters a hazard or safety margin.
- **Safe Missions (`safe`):** Count of complete 60-epoch missions returning with **zero** hazard violations across all 60 epochs (out of 10 per world, or 60 overall).

---

## 4. Quantitative Results

### 4.1 Overall Standings Across All 6 Worlds (60 Missions / 3,600 Epochs per Engine)

![Overall 6-World Ranking and Phase 1 vs Held-Out Split](figures/fig1_overall_ranking.png)

| Rank | Engine | All 6 Worlds Capture ≥90% | Phase 1 (P1–P3) Capture ≥90% | Held-Out (N1–N3) Capture ≥90% | Mean Offline Error | Hazard Viol. Rate | Safe Missions | Avg. Evals / Epoch |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **1** | **inZOR-100** | **55.8%** | **49.8%** | **61.8%** | **0.1258** | `0.03%` | `59 / 60` | `1,488` |
| 2 | DynDE | `52.8%` | `46.2%` | `59.4%` | `0.1287` | `0.11%` | `56 / 60` | `1,476` |
| 3 | CMA-ES | `40.4%` | `36.8%` | `44.1%` | `0.1682` | `0.03%` | `59 / 60` | `1,499` |
| 4 | MPPI | `39.8%` | `32.1%` | `47.6%` | `0.1783` | **`0.00%`** | **`60 / 60`** | `1,456` |
| 5 | mQSO (adaptive) | `36.1%` | `26.6%` | `45.7%` | `0.2132` | `0.08%` | `57 / 60` | `1,424` |
| 6 | mQSO (classic) | `24.0%` | `15.2%` | `32.8%` | `0.2644` | `0.06%` | `59 / 60` | `1,419` |

*(Note: Mean capture values reflect exact averages across 3,600 epochs per engine; rounding `40.4%` vs `40.5%` or `39.8%` vs `39.9%` depends on averaging per-planet rounded means vs raw mission means.)*

### 4.2 Per-World Capture Rate (Mean ± SD across 10 Seeds)

![Per-World Capture Rate Breakdown](figures/fig2_per_world_breakdown.png)

| Engine | P1 Volcano (5D) | P2 Ice Labyrinth (6D) | P3 Trap World (8D) | N1 Wave Ocean (4D) *(Held-Out)* | N2 Banana Canyon (5D) *(Held-Out)* | N3 Jungle (10D) *(Held-Out)* |
|---|---:|---:|---:|---:|---:|---:|
| **inZOR-100** | **67.3 ± 9.3%** | **62.8 ± 7.9%** | `19.3 ± 12.1%` | `96.3 ± 3.4%` | **86.8 ± 3.7%** | `2.2 ± 5.8%` |
| **DynDE** | `63.2 ± 15.1%` | `55.7 ± 12.3%` | `19.7 ± 6.2%` | **97.7 ± 2.0%** | `77.3 ± 6.2%` | **3.3 ± 5.2%** |
| **CMA-ES** | `47.0 ± 9.3%` | `37.7 ± 4.9%` | **25.7 ± 5.8%** | `78.5 ± 8.6%` | `53.5 ± 5.9%` | `0.2 ± 0.5%` |
| **MPPI** | `56.5 ± 11.6%` | `35.8 ± 9.0%` | `4.0 ± 6.2%` | `79.0 ± 13.5%` | `63.7 ± 15.3%` | `0.0 ± 0.0%` |
| **mQSO (adaptive)** | `60.5 ± 6.1%` | `17.5 ± 5.3%` | `1.7 ± 1.6%` | `89.2 ± 4.9%` | `47.8 ± 7.0%` | `0.0 ± 0.0%` |
| **mQSO (classic)** | `41.8 ± 4.0%` | `3.0 ± 1.5%` | `0.8 ± 1.2%` | `72.3 ± 7.4%` | `26.2 ± 9.1%` | `0.0 ± 0.0%` |

### 4.3 Per-World Mean Offline Error and Safe Mission Returns (`/10`)

| Engine | P1 Volcano | P2 Ice | P3 Trap | N1 Ocean | N2 Banana | N3 Jungle | Overall Error | Safe / 60 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **inZOR-100** | **0.0776** *(10/10)* | **0.0992** *(10/10)* | `0.2019` *(10/10)* | **0.0228** *(10/10)* | **0.0512** *(9/10)* | `0.3023` *(10/10)* | **0.1258** | `59 / 60` |
| **DynDE** | `0.0860` *(9/10)* | `0.1124` *(8/10)* | **0.1871** *(10/10)* | `0.0277` *(10/10)* | `0.0665` *(10/10)* | **0.2922** *(9/10)* | `0.1287` | `56 / 60` |
| **CMA-ES** | `0.1295` *(9/10)* | `0.1955` *(10/10)* | `0.1977` *(10/10)* | `0.0512` *(10/10)* | `0.1321` *(10/10)* | `0.3029` *(10/10)* | `0.1682` | `59 / 60` |
| **MPPI** | `0.1005` *(10/10)* | `0.2026` *(10/10)* | `0.2889` *(10/10)* | `0.0540` *(10/10)* | `0.1124` *(10/10)* | `0.3115` *(10/10)* | `0.1783` | **`60 / 60`** |
| **mQSO (adaptive)** | `0.0930` *(9/10)* | `0.2728` *(10/10)* | `0.3330` *(9/10)* | `0.0442` *(9/10)* | `0.1398` *(10/10)* | `0.3963` *(10/10)* | `0.2132` | `57 / 60` |
| **mQSO (classic)** | `0.1359` *(10/10)* | `0.4178` *(10/10)* | `0.3468` *(10/10)* | `0.0680` *(9/10)* | `0.2224` *(10/10)* | `0.3956` *(10/10)* | `0.2644` | `59 / 60` |

### 4.4 Paired Statistical Comparison (Two-Sided Wilcoxon Signed-Rank Test, \(n = 60\) Matched Missions)

Because all six optimizers were evaluated on the exact same 60 `(world, seed)` instances, we perform two-sided paired Wilcoxon signed-rank tests comparing **inZOR-100** against each baseline:

![Paired Mission Outcomes and Accuracy-Precision Frontier](figures/fig3_paired_stats_and_frontier.png)

| Comparison (`inZOR-100` vs Baseline) | \(\Delta\) Capture ≥90% | Mission Wins / Ties / Losses | Wilcoxon \(p\) (Capture) | \(\Delta\) Offline Error | Lower-Error Missions | Wilcoxon \(p\) (Error) |
|---|---:|---:|---:|---:|---:|---:|
| vs **DynDE** | **`+3.00 pp`** | `31W / 11T / 18L` | **`0.0409`** | **`-0.0028`** | `42 / 60` | **`0.0257`** |
| vs **CMA-ES** | **`+15.39 pp`** | `46W / 8T / 6L` | **`8.1 × 10⁻⁸`** | **`-0.0423`** | `49 / 60` | **`1.4 × 10⁻⁷`** |
| vs **MPPI** | **`+15.97 pp`** | `44W / 12T / 4L` | **`3.9 × 10⁻⁹`** | **`-0.0525`** | `53 / 60` | **`2.7 × 10⁻⁹`** |
| vs **mQSO (adaptive)** | **`+19.69 pp`** | `47W / 9T / 4L` | **`2.4 × 10⁻⁹`** | **`-0.0873`** | `59 / 60` | **`1.8 × 10⁻¹¹`** |
| vs **mQSO (classic)** | **`+31.78 pp`** | `51W / 9T / 0L` | **`5.1 × 10⁻¹⁰`** | **`-0.1386`** | `60 / 60` | **`1.6 × 10⁻¹¹`** |

On the **30 strictly held-out missions (N1–N3)** alone, `inZOR-100` achieved **zero losses** against CMA-ES (`22W / 8T / 0L`, `p = 4.0 × 10⁻⁵`), MPPI (`20W / 10T / 0L`, `p = 8.8 × 10⁻⁵`), and classic mQSO (`22W / 8T / 0L`, `p = 4.0 × 10⁻⁵`), and led DynDE on average (`61.8%` vs `59.4%`, `21/30` lower-error missions).

---

## 5. Key Observations and Honest Limitations

### 5.1 Strengths Observed

1. **Non-separable and curved geometry under noise:** The largest gains for `inZOR-100` appeared on **Ice Labyrinth (6D)** (`62.8%`, `+7.1 pp` over DynDE and `+25.1 pp` over CMA-ES) and the strictly held-out **Banana Canyon (5D)** (`86.8%`, `+9.5 pp` over DynDE and `+33.3 pp` over CMA-ES). Both worlds feature narrow, strongly coupled valleys combined with moving hazards and false sensor spikes.
2. **Lowest offline error on 4 of 6 worlds:** Even on **Wave Ocean (4D)**, where DynDE scored slightly higher on the 90% threshold (`97.7%` vs `96.3%`), `inZOR-100` recorded the lowest mean offline error (`0.0228` vs `0.0277`).
3. **Reliability without tuning:** Across 3,600 changing epochs, `inZOR-100` violated a hazard zone only once (`0.03%`, `59/60` safe missions), closely trailing MPPI's perfect `60/60` safety record while achieving `+16.0 pp` higher capture rate.

### 5.2 Limitations and Failure Regimes (Reported Openly)

1. **Severe degradation at 10D with sharp needles (`Jungle 10D`):** Under a strict budget of 1,500 evaluations per epoch in 10 dimensions with 35 narrow needles, 8 broad deceptive hills, variable noise, and 2% false spikes, **no engine solved the environment** (`DynDE 3.3%`, `inZOR-100 2.2%`, `CMA-ES 0.2%`, `MPPI / mQSO 0.0%`). At this dimension-to-budget ratio, uniform exploration cannot reliably locate moving needle basins before the next epoch shift.
2. **Deceptive flat plateaus in 8D (`Trap World 8D`):** `CMA-ES` led on `Trap World` (`25.7%`) ahead of `DynDE` (`19.7%`) and `inZOR-100` (`19.3%`, with higher seed-to-seed variance `±12.1%`). Flat wide plateaus combined with `3%` false spikes remain an active weakness for all tested methods.
3. **Custom synthetic benchmark scope:** While all six worlds were explicitly constructed to combine distinct geometric and sensing stressors and half were evaluated strictly held-out, this suite is an author-designed synthetic stress test rather than an external community standard (such as Generalized Moving Peaks Benchmark, CEC Dynamic Suites, or Nevergrad noisy tracks). Evaluating on public community dynamic benchmarks is the natural next step.
4. **Black-box disclosure boundary:** Because `inZOR-100` is proprietary, this report discloses only the benchmark specification, protocol, and verified per-mission numerical outcomes (`summary.json`), not the optimizer source code.

---

## 6. Available Artifacts

- **Web Report:** [index.html](index.html)
- **Complete Per-Mission Numerical Dataset (360 Missions, JSON):** [summary.json](summary.json)
- **Figures:**
  - `figures/fig1_overall_ranking.png`
  - `figures/fig2_per_world_breakdown.png`
  - `figures/fig3_paired_stats_and_frontier.png`
