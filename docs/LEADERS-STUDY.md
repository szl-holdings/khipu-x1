# LEADERS-STUDY: khipu-x1 (tranche 7b, 2026-12-01)

Status: PROPOSE-ONLY research card. Study proposal only: not an approved plan, not an implementation; nothing here authorizes any change to this repository. Merge or close is an owner decision. Scope: public-surface study (GitHub + published standards). Detection rule: every technique carries a source + an applicability test; unverifiable claims are marked unverified and not adopted.

## Repository under study (measured 2026-12-01)

khipu-x1: FPGA-first governed LLM accelerator SOFTWARE reference (KIDS v0.1 descriptor draft, NumPy simulator, SHA3-256 receipt chain; on PyPI). Hardware UNAVAILABLE; FPGA part not selected at study time. Fresh docs listing 2026-12-01: no study of any name; zero open PRs at qualification.

## Domain leaders (accelerator kernels / receipts)

L1. FlashAttention-4 (asymmetric-hardware co-design, CuTe-DSL). Source: https://arxiv.org/abs/2603.05451 and https://tridao.me/blog/2026/flash4/ . Absorb candidate: backend-specialization with a portable reference fallback; signed benchmark receipts (device/clocks/dtype/shape/tolerances). Test: never receipt-attest speed as correctness; fail-closed to reference.
L2. ThunderKittens 2.0 (tile-level kernel DSL, cross-GPU portability). Source: https://hazyresearch.stanford.edu/blog/2026-02-19-tk-2 . Absorb candidate: TK-style tile abstraction as the portability reference for simulator-vs-hardware lanes. Test: one kernel, two backends, identical tolerances, one signed receipt per backend.
L3. DeepGEMM (clean BLAS kernel library). Source: https://github.com/deepseek-ai/DeepGEMM . Absorb candidate: benchmark baseline for estate kernel comparisons. Test: baseline runs MEASURED-only, tolerance-pinned.
L4. Cedar / cedar-spec (Lean formal model + differential randomized testing). Source: https://github.com/cedar-policy/ceder-spec and https://arxiv.org/abs/2407.01688 . Absorb candidate: differential testing for KIDS descriptor validation. Test: generated counterexamples must fail validation.

## UNAPPROVED absorb candidates (none approved by this card)

A1. Simulator-vs-hardware conformance vectors. A2. KIDS descriptor negative vectors. A3. Receipt-chain vectors for SHA3-256 chain classes. A4. Portability receipt sketch (one kernel, two backends).

## Honest gaps

Hardware UNAVAILABLE; FPGA not selected; simulator-only behavior at study time. No adversarial audit. Admin resistance UNVERIFIED. Energy/carbon: UNAVAILABLE (not measured). This study is UNSIGNED, not an authorization artifact, not Khipu, not a merge approval. Same-day observations can drift; re-verify before any use.

## Doctrine preserves

Fail-closed stays the default. Receipts are evidence, never authorization. MEASURED-only claims. Research pilot only; no obligation, no deadline.
