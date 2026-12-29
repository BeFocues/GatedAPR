# GatedAPR: Public-Gated Mode Switching and Zero-Oracle Complexity Verification for LLM Code Repair

This repository is the official companion repository for **GatedAPR**, a two-stage black-box framework for repairing externally generated failing code drafts and verifying asymptotic performance under sparse public tests without hidden test oracles.

## Release Status

> **Note:** The manuscript is currently under preparation. At this stage, this repository hosts the project overview (`README.md`) only. The full replication package—including framework implementation, task manifests, pre-registration locks, dual-timeout evaluation scripts, and anonymized inference logs—will be published here and archived with a persistent Zenodo DOI upon formal release.

## Framework Overview

In automated program repair pipelines, large repair models frequently process externally generated failing drafts (e.g., from lightweight draft models or developer submissions) with access only to the problem specification, a small set of public examples, and execution feedback. GatedAPR addresses two coupled bottlenecks through two sequential, zero-oracle black-box stages:

1. **Stage 1 — GatedAPR-G1 (Public-Gated Single-Stream Mode Switching):** Executes in-place draft repair first to preserve valid algorithmic skeletons at low token cost. Only when the repaired candidate fails public tests does it discard the failing draft and error trace to perform a clean-slate rewrite, followed by public-test verification to prevent regressions.
2. **Stage 2 — GatedAPR-G2 (Zero-Oracle Complexity Triage & Multi-Mode Verification Guard):** Targets hidden asymptotic timeouts that pass small public tests. It synthesizes constraint-validated stress inputs, localizes runtime hotspots via periodic stack sampling to guide algorithmic redesign, and validates optimized candidates through a four-mode, three-state (`Accept` / `Reject` / `Inconclusive`) differential guard without relying on private test oracles.
3. **Optional Sparse-MoE Boundary Exploration:** Evaluates a lightweight offline static routing-lock mechanism for open-weight sparse Mixture-of-Experts models and characterizes its cross-hardware sensitivity boundary relative to the default black-box backbone.

## Benchmarks & Models Covered

- **Benchmark Source:** Public algorithmic programming tasks from [LiveCodeBench](https://livecodebench.github.io/) (AtCoder, LeetCode, Codeforces), organized into mutually disjoint diagnostic, blind, temporal post-cutoff, and prospective holdout cohorts.
- **Draft Generator:** `Qwen2.5-Coder-7B-Instruct`
- **Primary Repair Models:** `Qwen3-Coder-30B-A3B` (sparse MoE), `Qwen2.5-Coder-32B-Instruct` (dense), and `EXAONE-4.0-32B` (non-Qwen open-weight dense, post-cutoff evaluation).

## Planned Artifact Layout

```text
GatedAPR/
├── README.md            # Project overview and artifact guide (current)
├── src/                 # GatedAPR-G1 switching, GatedAPR-G2 triage & guard (planned release)
├── scripts/             # Dual-timeout evaluation and table/figure reproduction scripts (planned release)
├── manifests/           # Disjoint cohort task-ID manifests and pre-registration locks (planned release)
└── supplemental/        # Supplemental material and extended audit tables (planned release)
```

## License & Compliance

- Framework code and replication scripts will be released under an open academic license upon full artifact release.
- Benchmark tasks remain subject to the original LiveCodeBench license; third-party open-weight models (`Qwen`, `EXAONE-4.0-32B`) remain subject to their respective model licenses (including EXAONE 1.2-NC for non-commercial research).
