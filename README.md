# Extending Faber's line count to Huczynska, Klawuhn and Paterson's mean non-hitting problem

**Authors:** Haobo Ma, Wenlin Zhang

Extending the line count of Faber (2005, Theorem 3(a)), we answer Open problem 3 of Huczynska, Klawuhn and Paterson (arXiv:2510.04675v2, §5, p. 34) by showing that the mean non-hitting index divided by q(q−1)/2 tends to 2/e for uniform (q+1)-sets and uniform functions. In any projective plane of order q, we condition on the numbers of other chosen points on the lines through a marked point. The function mean is the largest conditional mean. The second largest is smaller by (1−1/q)^(q−2), whereas the uniform subset mean falls short by q/(2e)+O(1).

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25850459](https://doi.org/10.5281/zenodo.25850459)
- Concept DOI: [https://doi.org/10.5281/zenodo.25850458](https://doi.org/10.5281/zenodo.25850458)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [huczynska-klawuhn-paterson-2025-open-problem-3](https://mathesis-omega-research.apps.chrono-ai.fun/papers/huczynska-klawuhn-paterson-2025-open-problem-3?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Extending Faber's line count to Huczynska, Klawuhn and Paterson's mean non-hitting problem. Mathesis, version 1. https://doi.org/10.5281/zenodo.25850459

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e547c1ae2d1f8e4e3530246986e203312d3d36f9/D5/S3/Geometry/FiniteGeometry/HKPOpenProblem3.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/e547c1ae2d1f8e4e3530246986e203312d3d36f9/D5/S3/Geometry/FiniteGeometry/HKPOpenProblem3.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
