# Wine Fermentation: Spatial & Thermal Kinetic Monte Carlo

Capstone project (AUA, Spring 2026) extending classical wine fermentation kinetics beyond the
standard well-mixed, constant-temperature assumption. We model fermentation with a **Lattice
Kinetic Monte Carlo (LKMC)** framework that captures spatial inhomogeneity (yeast clustering,
local reaction/diffusion) and thermal coupling (Arrhenius-scaled rates, exothermic heat release).

**Authors:** Ani Mikayelyan, Vahe Jraghatspanyan
**Supervisor:** Dr. Varazdat Stepanyan — Zaven P. and Sonia Akian College of Science and Engineering, American University of Armenia

Full writeup: [`capstone_report.pdf`](./capstone_report.pdf)

## Overview

Traditional fermentation models treat the tank as perfectly mixed and isothermal. Neither
assumption holds in practice: yeast and substrate concentrations vary spatially, and the
fermentation reaction is exothermic, producing temperature gradients that feed back into the
reaction kinetics. This project builds up three progressively more realistic models of the same
underlying reaction network and compares their behavior:

1. **Well-mixed stochastic baseline** (`well_mixed_gillespie.ipynb`)
   Gillespie / Stochastic Simulation Algorithm (SSA) applied to a Michaelis–Menten reaction
   scheme (yeast + sugar → complex → ethanol + ATP, plus an ATP-driven yeast growth step).
   Validated against the analytical ODE solution (conservation laws, QSSA, steady states).

2. **Spatial LKMC** (`spatial_lkmc.ipynb`)
   The same reaction network on a 10×10 periodic 2D lattice. Each cell tracks its own local
   molecule counts; species diffuse stochastically between neighboring cells and react locally.
   Yeast is seeded at a single random site to model realistic, imperfect inoculation.

3. **Spatial LKMC with thermal coupling** (`spatial_lkmc_thermal.ipynb`)
   Adds a local temperature field per cell. Reaction rates scale with temperature via the
   Arrhenius equation, the exothermic catalytic step releases heat, and heat is transported
   between cells via the same diffusion mechanism as the molecules (with energy conservation).

### Key results

| Model | Completion time | Peak [ES] timing | Max ΔT |
|---|---|---|---|
| Well-mixed baseline | ≈ 380 | Synchronized with sugar midpoint | 0 °C (isothermal) |
| Spatial LKMC | ≈ 350 | Earlier than sugar midpoint (local yeast clustering) | 0 °C (isothermal) |
| Spatial LKMC + Thermal | ≈ 300 | Very early, near sugar exhaustion | +8 °C |

Yeast clustering alone speeds up fermentation relative to the well-mixed case — a consequence of
Jensen's inequality applied to the concave Michaelis-Menten rate law. Adding exothermic heat
release creates a self-reinforcing thermal feedback loop (heat → faster kinetics → more heat)
that accelerates fermentation further and removes the initial lag phase in yeast growth.

## Repository contents

```
.
├── well_mixed_gillespie.ipynb   # Well-mixed Gillespie/SSA baseline + validation
├── spatial_lkmc.ipynb           # Spatial LKMC on a 2D grid (isothermal)
├── spatial_lkmc_thermal.ipynb   # Spatial LKMC with Arrhenius thermal coupling
├── capstone_report.pdf          # Full written report (methodology, derivations, results)
└── requirements.txt
```

## Methodology summary

The reaction network (Michaelis–Menten kinetics extended with a yeast reproduction step):

```
E + S   -> ES            (k1)
ES      -> E + S         (k-1)
ES      -> E + P + ATP   (k2, exothermic)
E+S+ATP -> 2E             (k_growth)
```

where `E` = yeast, `S` = sugar, `ES` = yeast–sugar complex, `P` = ethanol, `ATP` = energy carrier.

- **Well-mixed model:** propensities `a_i` computed from global counts; next reaction time drawn
  from an exponential distribution, reaction type chosen proportionally to propensity (standard
  Gillespie SSA).
- **Spatial model:** each of the 100 grid cells maintains its own `[S, E, ES, P, ATP]` counts;
  diffusion is modeled as an additional set of "reactions" (hops to the 4 neighboring cells, with
  periodic boundary conditions), giving 24 possible events per cell and 2,400 total events on a
  10×10 grid. Events are selected via cumulative rate summation and binary search.
- **Thermal model:** adds a 6th channel (local temperature) per cell. Rate constants are rescaled
  per-cell using the Arrhenius equation; each firing of the exothermic step raises local
  temperature according to the local thermal mass; heat is transported between cells alongside
  molecular diffusion using an energy-conservation update.

See `capstone_report.pdf` for the full derivations (conservation laws, quasi-steady-state
approximation, analytical steady states) and the complete discussion of results.

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

Each notebook is self-contained: run all cells top to bottom to reproduce the simulation and
figures. The core simulation loops are JIT-compiled with [Numba](https://numba.pydata.org/) for
performance, since each run executes hundreds of thousands of stochastic events.

## Future work

- Add a temperature-dependent yeast mortality term to capture stuck/killed fermentations at high temperature.
- Extend the lattice to 3D with realistic tank geometry.
- Validate against controlled real-world fermentation data.
