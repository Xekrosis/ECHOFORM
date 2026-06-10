# ECHOFORM
Houses EchoForm related projects 

# Echoform Constraint Manifold Explorer

A lattice-based computational environment that tests a single question: **how much of physics
emerges from one constraint, imposed on a lattice, with no dynamics?**

The code imposes plaquette flatness on link fields over a torus and solves it with an
adynamic minimum-norm Newton step — no time variable, no action principle, no quantization
postulate, no metric. It then measures what falls out.

---

## Read this before reading anything else

**This code demonstrates that the framework is *viable*. It does not demonstrate that the
framework is *forced*.**

Every result below shows that a given physical structure (quantization, a causal speed,
the MOND scale, geodesic-like deflection) *can be reproduced* from the five assumptions
A1–A5. None of them shows that A1–A5 are the *unique* assumptions that do so, or that the
matched structure is the *ontology* rather than one consistent realization of it. The gap
between "this works" and "this is necessary" is the central open problem of the programme,
and it is not closed by anything in this repository.

If you take a single number from this repo — for example that the MOND acceleration scale
comes out as `π/2` in lattice units — and report it as "MOND derived from first principles,"
you will be overstating what the code shows. Please don't. The honest claim is narrower and
is stated next to each result.

This repository is governed by two internal protocols: the **Echoform Ethics Protocol
(EEP-1)** and the **Contradiction Recursion Law (0001-R)**. The practical consequence for a
reader is one rule: **negative results are reported with equal prominence to positive ones.**
See [`EPISTEMIC_STATUS.md`](EPISTEMIC_STATUS.md) for the full ledger, including the
falsifications.

---

## What the environment is

Five minimal assumptions, nothing else:

- **A1 — Lattice.** Finite graph, periodic boundaries (torus T²), sizes 4×4 to 20×20.
- **A2 — Link fields.** Real-valued (U(1)) or Lie-algebra-valued (SU(2), SU(3)) variables on directed edges.
- **A3 — Plaquette flatness.** `C_p(φ) = 0`. The only constraint imposed.
- **A4 — Adynamic solver.** `δφ = −Jᵀ(JJᵀ)⁻¹ C(φ)`. No evolution equation.
- **A5 — Periodic boundaries.** Torus topology yields well-defined winding sectors.

## What has come out of it (and at what status)

| Result | Honest claim | Status |
|---|---|---|
| Discrete winding numbers | Chern integers emerge from torus topology; MCMC / sector / Villain agree to 4 d.p. | Tier 1 |
| Finite causal bound | `v_max = 1/√2` (4×4), `→ 1` as `L → ∞`, for **local iterative** solvers | Tier 1, caveat below |
| MOND scale | `a₀ = π/2` in lattice units coincides with the constraint-singularity threshold | Tier 1 |
| SU(2) gauge structure | Newton convergence preserved on the group manifold; singular surface becomes S² ⊂ S³ | Tier 1 |
| Perihelion precession | ~97% of GR, from the constraint Jacobian alone | Tier 1 |
| Light deflection | GR/Newton ratio ≈ 2.008 (~99.6% of GR) | Tier 1 |
| Metric–Jacobian coincidence | `g_tt → 0` and `σ_min(J) → 0` coincide at `S_max = 4` | Tier 1 |
| SU(3) + Z₃ sector asymmetry | derived manifold dim = 128; sector costs unequal (CV ≈ 6.75%); a baryogenesis *candidate* | Tier 1 result, Tier 2 interpretation |

Three pre-validation hypotheses (H-0001-CCP, H-0002-FSC, H-0003-CMC) build on these results.
They are **Tier 2 — not validated** — and are documented as hypotheses, not findings, in
`EPISTEMIC_STATUS.md`. In particular the fine-structure-constant result (H-0002, `α⁻¹ = 137`)
is currently **retired in its current form**: it needs the SU(3) manifold dimension to be 136,
but the value the lattice actually derives is 128. See the 128-vs-136 note in
`EPISTEMIC_STATUS.md` for why — short version: 128 is what was derived, 136 is what the
coincidence needed.

## Known limitations (load-bearing — not footnotes)

- **The global solver is nonlocal.** The Lieb-Robinson causal bound only emerges for *local
  iterative* solvers. Whether the framework genuinely derives `c` from its adynamic global
  architecture is **unresolved**.
- **Results are 2D + geometric time.** Parts 6–7 use a 2D spatial lattice with a temporal
  constraint added geometrically. (3+1)D extension is required and not done.
- **Residual deviations from GR are unexplained from first principles** (~3% perihelion,
  ~0.4% deflection).
- **Some code and docs still carry dynamical language** ("accumulates," "evolves over time")
  that is inconsistent with the adynamical ontology the framework commits to. Reconciliation
  is in progress; treat such phrasing as legacy, not load-bearing.

## Install & run

```bash
git clone <repo-url>
cd echoform-lattice
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# entry points land in experiments/ — see experiments/README.md
```

## Citing

See [`CITATION.cff`](CITATION.cff). A Zenodo DOI will be minted on first release.

## License

Code under Apache-2.0 ([`LICENSE`](LICENSE)). Documentation, figures, and result tables under
CC-BY-4.0 ([`LICENSE-docs`](LICENSE-docs)).

## Acknowledgements

Developed by Devon Lyles (Echoform Research Initiative), in ongoing adversarial-rigor
collaboration with the cRBW framework (Coherence-Relational Blockworld) and a contributor
community. The foundational adynamical / NPRF framing follows Stuckey & Silberstein.
