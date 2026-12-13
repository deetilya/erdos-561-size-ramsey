# Exact Size Ramsey Number of Disjoint Unions of Stars (Erdős Problem #561)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25143366.svg)](https://doi.org/10.5281/zenodo.25143366)
[![Lean 4](https://img.shields.io/badge/Lean%204-Verified%20(0%20sorry)-brightgreen)](lean/Erdos561.erdos_561.lean)
[![CI Check](https://img.shields.io/badge/LeftToSolve%20CI-check--proof%20SUCCESS-brightgreen)](https://github.com/lefttosolve2/open-math-agents/pull/277922)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A complete, formally verified proof of **Erdős Problem #561** (Burr, Erdős, Faudree, Rousseau, and Schelp, 1978), determining the exact 2-color size Ramsey number of disjoint unions of stars.

## Main Theorem

Let $G_1 = \bigcup_{i=1}^{s} K_{1, n_i}$ and $G_2 = \bigcup_{j=1}^{t} K_{1, m_j}$ be finite disjoint unions of stars with non-increasing degree sequences $n_1 \ge n_2 \ge \dots \ge n_s \ge 1$ and $m_1 \ge m_2 \ge \dots \ge m_t \ge 1$. Then their exact 2-color size Ramsey number is

$$\hat{R}(G_1, G_2) = \sum_{k=2}^{s+t} \max_{\substack{i+j=k \\ 1 \le i \le s,\; 1 \le j \le t}} (n_i + m_j - 1).$$

## Repository Contents

- **Paper (PDF):** [`paper/Erdos561_paper.pdf`](paper/Erdos561_paper.pdf) — 13-page AMS-formatted monograph synchronized 1-to-1 with the Lean 4 proof (including Section 13 detailing refinements caught during formalization).
- **LaTeX Source:** [`paper/Erdos561_paper.tex`](paper/Erdos561_paper.tex) — standalone `amsart` LaTeX source.
- **Lean 4 Proof:** [`lean/Erdos561.erdos_561.lean`](lean/Erdos561.erdos_561.lean) — self-contained Lean 4 / Mathlib formal proof (`358,510` bytes, `0` `sorry`, `0` errors, `0` warnings).

## Formal Verification Details

- **Target Statement:** `Erdos561.erdos_561` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) (Apache-2.0).
- **Upstream PR:** [`lefttosolve2/open-math-agents#277922`](https://github.com/lefttosolve2/open-math-agents/pull/277922) — official GitHub Actions `check-proof: SUCCESS` (2m 44s).
- **LeftToSolve API Receipt:** `seq=91102` (SHA-256: `0ffdf5bd4305bdf8c412fdc3c4a998fe95387eff3df53e5b6626d83592d3615a`).
- **Axioms Used:** Standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `native_decide`, no custom axioms.

## Methodology & Attribution

This proof was discovered and formalized independently from scratch using a structured two-phase human-orchestrated AI reasoning workflow (`GPT-6.3 Astra` via multi-hop context-bounded proof discovery and Lean 4 formalization, with every mathematical step and edge case independently machine-checked by the Lean 4 kernel).

## Prior & Independent Work

Prior to this independent single-file formalization and first CI-verified LeftToSolve submission (Dec 13, 2026), Erdős Problem #561 was independently resolved in late 2026 via a written proof by Peilin Liu and a multi-module Lean 4 formalization by Robert Leshner (`rleshner/erdos-561`, Dec 4, 2026). The proof and Lean 4 formalization in this repository were derived and verified independently without consulting those works, packaging the complete argument into a single self-contained 358 KB Lean 4 file.

## Citation

```bibtex
@misc{wijaya2026erdos561,
  title        = {Exact Size Ramsey Number of Disjoint Unions of Stars (Erd\H{o}s Problem \#561): A Formally Verified Proof in Lean 4},
  author       = {Wijaya, Raditya Muhyidin},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25143366},
  url          = {https://doi.org/10.5281/zenodo.25143366},
  note         = {Lean 4 formal verification against google-deepmind/formal-conjectures (PR lefttosolve2/open-math-agents\#277922)}
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE), consistent with `google-deepmind/formal-conjectures` and `lefttosolve2/open-math-agents`.
