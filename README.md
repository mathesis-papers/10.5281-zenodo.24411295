# Mathar's inverse-quintic recurrence conjecture and extensions of Barry's cubic formulas

**Authors:** Haobo Ma, Wenlin Zhang

We prove R. J. Mathar's 'Conjecture D-finite with recurrence' in the third FORMULA line of OEIS A392976, revision 19 (January 31, 2026; conjecture dated January 29, 2026), and extend the cubic coefficient identities proved by Barry (2011, Theorem 3 and Example 7). The coefficients of the formal inverse of t((1-t^2)^2-t), divided by x, satisfy the stated six-term recurrence at every integer n >= 5. A change of variable reduces the assertion to an explicit polynomial identity. The same argument gives a nonzero homogeneous differential equation of order five; a trace argument lowers the existence bound to order four. Lagrange inversion gives an integer-exponent family containing the entry's binomial-sum formula and its three cross-referenced sequences, as well as all positive integral powers of their generating functions. Further corollaries cover the cubic entry's alternate sum, differential recurrence and derivative formulas.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24411296](https://doi.org/10.5281/zenodo.24411296)
- Concept DOI: [https://doi.org/10.5281/zenodo.24411295](https://doi.org/10.5281/zenodo.24411295)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [oeis-a392976-inverse-recurrence](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a392976-inverse-recurrence?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Mathar's inverse-quintic recurrence conjecture and extensions of Barry's cubic formulas. Mathesis, version 2. https://doi.org/10.5281/zenodo.24411296

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2b5b552e72596710282b713f6587c7020544535d/D5/S1/Recurrence/Algebraic/A392976InverseRecurrence.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
