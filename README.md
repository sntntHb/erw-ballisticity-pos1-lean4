# ARXM-30113: Ballisticity of 1D Excited Random Walks under (IID), ($\mathrm{POS}_1$), and (WEL) (Lean 4)

[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234717-blue)](https://github.com/Okidoki9903/unsolved-science/pull/4717)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990832.svg)](https://doi.org/10.5281/zenodo.24990832)
[![Verify Lean 4](https://github.com/sntntHb/erw-ballisticity-pos1-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/erw-ballisticity-pos1-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and complete affirmative resolution of **Problem 5.3** from Elena Kosygina and Martin P. W. Zerner, *Excited random walks: results, methods, open problems*, Bull. Inst. Math. Acad. Sin. (N.S.) 8(1), 2013, pp. 105–157 ([arXiv:1204.1895v2](https://arxiv.org/abs/1204.1895v2), `source/KosyginaZerner.tex` line 1157).

> **Note on Scope:** Problem 3.9 (`source/KosyginaZerner.tex` line 832, nonreturn probability) is excluded from this repository.

## Problem Statement (Problem 5.3)

Can one replace in Theorem 5.2 (ballisticity for 1D excited random walks: $v < 0$ if $\delta < -2$, $v = 0$ if $\delta \in [-2, 2]$, $v > 0$ if $\delta > 2$) the bounded-stack assumption (BD) by the positive-cookie assumption ($\mathrm{POS}_1$)?

## Main Result (Answer: YES — Unconditionally)

Assuming only (IID), ($\mathrm{POS}_1$), and (WEL), with **no** tail-decay or moment assumption on cookie stack heights $M(z)$:

1. $v = 0$ whenever $\delta \in [0, 2]$,
2. $v > 0$ whenever $\delta \in (2, \infty]$.

### Proof Architecture
- **$\delta \in [0, 1]$:** Recurrence via (WEL) and Theorem 3.7 yields $v = 0$.
- **$\delta \in (2, \infty]$:** Monotone convergence gives an $M$-truncation $\omega^{(M)}$ with $\delta_M > 2$ preserving (IID), (BD), and (WEL), so Theorem 5.2 and monotonicity give $v \ge v_M > 0$ (`truncation_properties`, `partialSum_mono`).
- **$\delta \in (1, 2]$:** For every positive cookie stack $p \in [1/2, 1]^{\mathbb{N}}$ with $\Delta = \sum_{i \ge 1}(2p_i - 1) < \infty$ and every $x \ge 0$, we establish the universal linear and quadratic factorial moment bounds

  $$E[F_{x+1}] \ge x + 1 - \Delta, \qquad E[F_{x+1}(F_{x+1} - 1)] \ge x(x - 1) + 2x(2 - \Delta) + \max(0, 2 - 2\Delta)$$

  (`linear_drift_lower_bound`, `quadratic_factorial_lower_bound`). Averaging over $\mathbb{P}$ with $\delta \le 2$ shows $f(V_k) = V_k(V_k - 1)$ is a nonnegative submartingale with $c_1 = E_0[f(V_1)] > 0$ (`averaged_drift_and_submartingale`, `wel_strict_positivity`). Stopping at $\tau_K = \sigma^V \wedge T_K$ yields $E_0[A^V \mathbf{1}_{\{T_K < \sigma^V\}}] \ge c_1 / 2 > 0$ for all $K \ge 2$ (`area_lower_bound_from_y`, `submartingale_tail_contradiction`), forcing $E_0[A^V] = \infty$ and $v = 0$.

## Exported Theorems (`BallisticityPOS1.lean`)

All 9 exported theorems reside in [BallisticityPOS1.lean](BallisticityPOS1.lean) (1,006 lines, `Init`-only, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- `BallisticityPOS1.linear_drift_lower_bound`
- `BallisticityPOS1.quadratic_factorial_lower_bound`
- `BallisticityPOS1.quadratic_factorial_clean`
- `BallisticityPOS1.averaged_drift_and_submartingale`
- `BallisticityPOS1.wel_strict_positivity`
- `BallisticityPOS1.area_lower_bound_from_y`
- `BallisticityPOS1.submartingale_tail_contradiction`
- `BallisticityPOS1.truncation_properties`
- `BallisticityPOS1.partialSum_mono`

See [REPORT.md](REPORT.md) for the complete proofs and prior-art audit.

## Verification

```bash
lean BallisticityPOS1.lean
python3 verify_all.py
```
