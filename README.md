# Particle Swarm Optimization on the Rastrigin Function

> Implementing and tuning Particle Swarm Optimization on a hard multimodal benchmark, cutting convergence time by over 90% through principled parameter control.

**Author:** Muhammad Jahanzaib Awan
**Context:** MSc Artificial Intelligence — Evolutionary Computing module, De Montfort University (2025)

> ⚠️ **Portfolio repository.** Documents approach, methodology, and results of a graded academic project. Full solution code is intentionally **not** published. Available on request for recruiters.

---

## Problem

Optimize the **Rastrigin function** — a highly multimodal benchmark riddled with local minima — using Particle Swarm Optimization, then study how PSO's control parameters affect convergence speed.

## Experiments

| Configuration | Iterations to converge | Improvement |
|---------------|:---:|:---:|
| **A — Baseline** | 173 | — |
| **B — Tuned inertia (w = 0.8)** | 24 | **86.1%** |
| **C — Tuned inertia + velocity damping** | 16 | **90.8%** |

Results validated over multiple independent runs with summary statistics — a ~10× speed-up.

## What it shows

- Correct **inertia weight** balances exploration vs exploitation — the single biggest lever.
- Adding **velocity damping** further stabilises late-stage convergence.
- Disciplined, statistically-backed parameter studies, not one lucky run.

## Skills demonstrated

`MATLAB` · `Particle Swarm Optimization` · `Metaheuristics` · `Hyperparameter tuning` · `Empirical evaluation`

---

© 2026 Muhammad Jahanzaib Awan. All rights reserved. See [LICENSE](LICENSE).
