# inZOR-ND — Emergent Discovery System

**inZOR-ND** is an emergent discovery system. Populations of autonomous organisms explore
abstract parameter spaces through ecological dynamics — reproduction, competition, environmental
pressure, emergent social behavior. It is not reinforcement learning, not a neural network, and
does not use backpropagation. Solutions are not computed or optimized explicitly: they emerge
from population dynamics in non-dimensional search spaces.

The research results are public. The engine is proprietary.

**Live research archive:** [dumitrunovic-svg.github.io/inZOR-ND](https://dumitrunovic-svg.github.io/inZOR-ND/)

---

## What is inZOR-ND?

The system operates on a continuous non-dimensional 2D space. Each organism carries a genome
that maps its position to a candidate solution — hyperparameters, orbital selections, control
parameters, or any other scientific target. The environment provides a fitness landscape (food
and danger fields) derived from the actual scientific problem. Organisms move, compete, and
reproduce. Discoveries emerge from the dynamics of the population as a whole, without any
explicit computation of gradients or optimization objectives.

Biology is the mechanism, not the goal. The ecological dynamics (food, danger, reproduction,
social pressure) are an instrument for producing discoveries in abstract parameter spaces.

Key properties:
- Non-RL, non-NN, non-backprop, non-gradient
- Ecological dynamics as exploration mechanism
- Population-level emergent discovery
- Non-dimensional parameter spaces (coordinates map to any scientific domain)
- Applicable wherever a fitness proxy can be defined
- Extended by world memory for long-horizon discovery continuity

---

## Research Portfolio

27 published experiments across 6 scientific domains.

### Quantum Chemistry (8 experiments)

| Experiment | Key Result | Report |
|---|---|---|
| Active-Space Comparative (8 benchmarks) | 8/8 benchmarks: correct active space, 0 failures | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/active_space_comparative/index.html) |
| Cross-Family Robustness (15 molecules) | 15/15 systems, 43 seeds, 0 failures | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/active_space_universality/index.html) |
| Chemistry-Consistent Validation | 11/11 winners chemically meaningful and converged | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/active_space_chemistry_consistent/index.html) |
| Photochemical Multi-Geometry (Fulvene) | 12/12 wins vs NOON-MP2 across 3 molecules | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/photochem_multi_geom_active_space/index.html) |
| Active Space — Cr₂ | 30M candidates explored, 0.005% coverage sufficient | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/active_space_cr2/index.html) |
| Active Space — N₂ Dissociation | Bio-adaptive selection across 3 geometries | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/active_space_n2/index.html) |
| Ethylene 3D Quasi-Degenerate Regions | Gap structure mapped via evolutionary search | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/qc_gaps_h2_ethylene_unified/index.html) |
| QC Gaps H₂ + Ethylene Unified | Unified motivation, methods, results | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/qc_gaps_h2_ethylene_unified/index.html) |

Dedicated repo: [inZOR-ActiveSpace](https://github.com/dumitrunovic-svg/inZOR-ActiveSpace)

---

### Quantum Computing (1 experiment)

| Experiment | Key Result | Report |
|---|---|---|
| QEC on IBM Quantum 7-qubit Heron | Hardware-native error correction, reduced circuit depth | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/qec_zor/index.html) |

Dedicated repo: [inZOR-QEC](https://github.com/dumitrunovic-svg/inZOR-QEC)

---

### Fusion / Plasma Physics (1 experiment)

| Experiment | Key Result | Report |
|---|---|---|
| Disruption Proximity Law | Machine-agnostic 3-term law from Ip dynamics; validated MAST, C-Mod, HL-2A | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/fusion_disruption/index.html) |

Dedicated repo: [inZOR-Fusion](https://github.com/dumitrunovic-svg/inZOR-Fusion)

---

### Power Systems & Adaptive AC Power Flow (3 audited experiments)

| Experiment | Key Result | Report |
|---|---|---|
| inZOR7PF — Adaptive C++ AC Power Flow Router (`lightsim2grid v1.3.2`, 14–70,000 buses) | 1.37×–1.99× vs `v1.3.2 NR_KLU` (49.3 ms on 70,000b `ACTIVSg70k`); 2.45×–7.00× on industrial outer loops (rescuing RTE 6.4k/6.5k, 9.2k, 13.7k, 70k); 1.21×–1.93× multi-core zero-loss `N-1`; 14-core CPU vs Blackwell GPU crossover (`N ≥ 1,500 & B ≥ 64`) | [Zenodo DOI](https://doi.org/10.5281/zenodo.25305139) · [web report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/inzor7pf_lightsim2grid/index.html) · [JSON](tests/inzor7pf_lightsim2grid/summary.json) · [PR #359](https://github.com/Grid2op/lightsim2grid/pull/359) |
| Exact AC Power Grids — IEEE 30-bus & 118-bus MINLP (d=10 / d=23 / d=58) | Audited equal-budget benchmark (556 runs, N-1 outages & telemetry noise) vs CMA-ESwM, SciPy DE integrality, Dual Annealing & `cma_reeval` ablation; `hybrid_100_cma` 748.07 EUR/h record on 30-bus MINLP 6k, `hybrid_opt_cma` 100% N-1 & −21.5 EUR/h vs `cma_reeval` on noisy 24h MINLP and #1 on 118-bus stress N-1 | [web report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/ieee_ac_minlp_hybrid/index.html) · [JSON](tests/ieee_ac_minlp_hybrid/summary.json) |
| BAWS-v4: Memory-Safe Warm-Start Newton-Raphson | Residual-driven warm-start safety gate; case300 branch_outage 25.5% → 99.5% across 4 benchmark families | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/baws_v4_warm_start/index.html) |

Dedicated repos: [inZOR7PF](https://github.com/dumitrunovic-svg/inZOR7PF) · [inZOR-BAWS-v4](https://github.com/dumitrunovic-svg/inZOR-BAWS-v4)

---

### Combinatorial Optimization — Maximum-Weight Independent Set (48 graphs, 7 domains)

| Experiment | Key Result | Report |
|---|---|---|
| `inZOR-MWIS` on 38 Amazon VR conflict graphs (up to 383M edges) + 10 non-Amazon graphs (6 at 360 s + 4 held-out at 60 s, up to 1.97M vertices) | Amazon VR (38 instances, 360 s, 3 seeds): higher mean weight than `CHILS -s 1` on 32/38 (`+0.126%`, `p=5e-6`), local `EpicCO` on 28/38 (`+0.106%`, `p=5e-6`), and all 19/19 large-scale instances (`+0.171%` to `+0.193%`, `p=3.8e-6`); Non-Amazon (10 graphs): 0 losses vs `CHILS -s 1`, `CHILS -s 10`, `EpicCO`, and `MMWIS` (`2.0×–9.5×` lower peak RSS); 153 `.sol` certificates independently verified (`0` conflicts) | [Zenodo DOI](https://doi.org/10.5281/zenodo.25726240) · [4-way interactive trace & memory (`CR-S-L-4`)](https://dumitrunovic-svg.github.io/inZOR-ND/tests/inzor_mwis/cr_s_l_4_6min_race.html) · [PDF](tests/inzor_mwis/inZOR-MWIS_Benchmarking_2026_Novic.pdf) · [JSON](tests/inzor_mwis/summary.json) |
| `inZOR-NwinsPack` on quaternary edit-distance codes `E_4(n, 3)` (`n = 3..10`) | Explicit lower bounds `E_4(7,3) >= 370` (+6 vs 364), `E_4(8,3) >= 1,168` (+20 vs 1,148), `E_4(9,3) >= 3,786` (+26 vs 3,760), `E_4(10,3) >= 12,625` (+136 vs 12,489); known values reached for `n = 3..6` (4, 16, 44, 120); 186 search runs + 24 KaMIS (`ReduMIS`/`OnlineMIS`) baseline runs on the same orbit graphs; all 9 codeword lists checked by standalone `verify_codes.py` and independent `check.py` | [Zenodo DOI](https://doi.org/10.5281/zenodo.25793483) · [Interactive trace & memory (`E₄(10,3)`)](https://dumitrunovic-svg.github.io/inZOR-ND/tests/inzor_mwis/edit_codes_e4_n3_10_race.html) · [GitHub Repo](https://github.com/dumitrunovic-svg/inZOR-NwinsPack-EditCodes) · [PDF](tests/inzor_mwis/edit_codes_e4_d3_2026_Novic.pdf) |

Dedicated repos: [inZOR-MWIS-Benchmark](https://github.com/dumitrunovic-svg/inZOR-MWIS-Benchmark) · [inZOR-NwinsPack-EditCodes](https://github.com/dumitrunovic-svg/inZOR-NwinsPack-EditCodes)

---

### Black-Box Continuous Optimization — Official COCO/BBOB (1 benchmark suite, 7,020 runs)

| Experiment | Key Result | Report |
|---|---|---|
| `inZOR-OPT` on COCO `bbob`, `bbob-boxed`, and `bbob-noisy` (2D–40D, 15 instances, `10,000·d`) | **#1 worldwide** on `bbob` **every dimension 2D–40D** (`1,442/1,442` wins, 100%) — 56.49% mean AOCC across 2D–40D (`#1/164`) & 59.36% across 2D–20D (`#1/256`), #1 under every budget window; `bbob-boxed` 55.72% (98.6% retention); **#1 on all 6 dims** of `bbob-noisy` (39.33%, `241/241` wins); single-thread CPU (`f8`) 24.3–413.4 μs/eval in 5D–40D (13.9–15.6 ms/eval in 2D–3D) | [Zenodo DOI](https://doi.org/10.5281/zenodo.25632905) · [PDF](tests/inzor_opt_coco/inZOR-OPT_COCO_BBOB_Benchmarking_2026_Novic.pdf) · [COCO #23](https://github.com/numbbo/data-archive/issues/23) · [JSON](tests/inzor_opt_coco/summary.json) |

Dedicated repo: [inZOR-OPT-COCO](https://github.com/dumitrunovic-svg/inZOR-OPT-COCO)

---

### Dynamic Black-Box Optimization (1 experiment)

| Experiment | Key Result | Report |
|---|---|---|
| Six Unknown Planets (4D–10D, 60 missions / 3,600 epochs) | #1 overall (55.8% capture, 0.1258 error, 59/60 safe; held-out 61.8%; Wilcoxon p ≤ 0.041 vs 5 baselines) | [web report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/inzor100_six_unknown_planets/index.html) · [paper](tests/inzor100_six_unknown_planets/PAPER.md) · [JSON](tests/inzor100_six_unknown_planets/summary.json) |

---

### Chaotic Systems (1 experiment)

| Experiment | Key Result | Report |
|---|---|---|
| KS_Official Benchmark (AI-DEEDS 2026) | Discovered structural IID anomaly; −20.55 → +38.30 mean score (+286%) | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/ctf_ks_chaotic/index.html) |

Dedicated repo: [inZOR-Chaotic](https://github.com/dumitrunovic-svg/inZOR-Chaotic)

---

### Core Dynamics — Foundational Experiments (7 experiments)

These experiments demonstrate the system's ecological dynamics directly, without an external
scientific benchmark. They establish the emergent behavioral properties of the engine.

| Experiment | What it shows | Report |
|---|---|---|
| Scenario 1: Dynamic Environment Adaptation | Population of 40 organisms adapts to periodically alternating worlds (A ↔ B) | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/scenario1_dynamic/index.html) |
| Scenario 2: Social Behavior (IQ & Fertility) | IQ-encoded genomes; emergence of social dynamics and fertility coupling | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/scenario2_social_iq/index.html) |
| Scenario 3: TESS Signal Prioritization | Multi-criteria prioritization of TESS light-curve signals | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/tess/index.html) |
| Scenario 4: Adaptive Robotics | Robot navigates 100×100 grid across 5 phases with mobile hazards | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/scenario4_robotics/index.html) |
| Scenario 5: SDC — Slow World Drift | Behavioral continuity under slow drift vs. collapse under chaotic drift | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/scenario5_sdc/index.html) |
| Social Density Effect | Emergent intelligence under varying population densities (20 / 60 / 100) | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/social_density_effect/index.html) |
| REFRACT (20 seeds) | Emergent minimum-time refraction behavior in Fast/Slow medium | [report](https://dumitrunovic-svg.github.io/inZOR-ND/tests/refract_20seeds/index.html) |

---

## Method Availability

This repository hosts the public research archive (GitHub Pages) and the portfolio index
for the inZOR-ND research program.

The inZOR-ND engine — ecological dynamics core, organism behavior, genome encoding,
world memory system — is proprietary and not included in any public repository.

The domain research repos (`inZOR-ActiveSpace`, `inZOR-QEC`, `inZOR-Fusion`, `inZOR-BAWS`,
`inZOR-Chaotic`) contain experiment descriptions, benchmark configurations, visualizations,
and result artifacts only.

For methodology questions, contact the author via GitHub.

---

## Published Research Repos

| Repo | Domain | Experiments |
|---|---|---|
| [inZOR-ActiveSpace](https://github.com/dumitrunovic-svg/inZOR-ActiveSpace) | Quantum Chemistry | 8 |
| [inZOR-QEC](https://github.com/dumitrunovic-svg/inZOR-QEC) | Quantum Computing | 1 |
| [inZOR-Fusion](https://github.com/dumitrunovic-svg/inZOR-Fusion) | Fusion / Plasma | 1 |
| [inZOR7PF](https://github.com/dumitrunovic-svg/inZOR7PF) | Adaptive AC Power Flow (14–70,000 buses, CPU & GPU) | 12 grids + GPU matrix |
| [inZOR-BAWS](https://github.com/dumitrunovic-svg/inZOR-BAWS) | BAWS + Power Systems | 8 |
| [inZOR-Chaotic](https://github.com/dumitrunovic-svg/inZOR-Chaotic) | Chaotic Systems | 1 |

---

*Researcher: Dumitru Novic*
