# PolicyForge

**Execution-verified policy compilation and multi-architecture LLM post-training in [White Circle Halo 1.3.0](https://github.com/whitecircle/halo).**

[Interactive Benchmark Explorer](https://policyforges.lovable.app) · [Hugging Face Hub (`shreku`)](https://huggingface.co/shreku) · [Submission Branches (`shrreku/halo`)](https://github.com/shrreku/halo/branches) · [X Thread](https://x.com/shreyashh_s/status/2132383173707489483)

---

## Overview

When a written policy changes (refund windows, eligibility brackets, regulatory clauses), operators must determine which historical cases need reopening and which remain unchanged. Prompting an LLM per record is slow, expensive, and non-deterministic.

**PolicyForge** compiles each version of an amended written policy *once* into an executable restricted-Python `decide(case)` rule—without seeing evaluation cases—and executes both versions inside a deterministic sandbox (**C1**) on paired changed and unchanged cases (**B1**). Every candidate is evaluated offline under matched greedy decoding (`vllm`, `--no-prefix-caching`) across domain suites, a prospective sealed 24-AST benchmark (`fresh_blind_v5`), tool-calling retention (`Tool-Use-80`), and general capability retention (**B6**: `IFEval`, `GSM8K`, `MMLU-Pro`).

Across the **White Circle Halo Competition (December 2026)**, PolicyForge produced **7 finalized fine-tuning track submissions** spanning dense, MoE, hybrid Mamba-2+MoE, and looped-recurrence architectures, along with **8 public adapters, 9 public datasets, 2 HF Spaces, and scrubbed agent trajectories**.

---

## 7-Track Summary & Public Artifacts

All results below are taken directly from the finalized `competition/submission.yaml` manifests on [`shrreku/halo`](https://github.com/shrreku/halo/branches). Honest negatives and caveats are reported alongside gains.

| Track | Base Architecture | Method | Verified Matched Result (Base → Tuned) | Artifacts |
| --- | --- | --- | --- | --- |
| **`ft-meta`** | `Muse-Glimmer-30B` | 2-seed ATEM-native Halo SMPO (`r=64, α=128`) | Sealed `fresh_blind_v5` **0.8241 → 0.9054** (`+8.13 pp`, s101 `0.8830`), 3-seed `dev-hard` **0.4257 → 0.5071 / 0.6431** (`+14.94 pp` 2-seed mean), `real_statutes` **1.0000**, `Tool-Use-80` **0.9375 → 0.9875** (`0.0%` FAR, `100%` clarify), B6 improved 3/3 (`IFEval 42/42`, `GSM8K 190/200`, `MMLU-Pro 149–154/200`). *(Caveat: `screen_v2` dipped slightly; disclosed prompt control `Base+H-020` hit `0.9366` on v5.)* | [Branch](https://github.com/shrreku/halo/tree/sub/ft-meta) · [Adapter](https://huggingface.co/shreku/policyforge-muse-glimmer-30b-n3-clean) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-n3-clean-atem-native) · [Space](https://huggingface.co/spaces/shreku/policyforge-ft-meta-writeup) |
| **`ft-gemma`** | `Gemma-4-31B-it` (Dense) | Dense Attn+MLP On-Policy Halo SMPO (`r=32, α=64`) | `Tool-Use-80` **0.8875 → 0.9625** (`+7.50 pp`, McNemar `p=0.03125`), false-action rate **28.13% → 9.38%** (`-18.75 pp`), `dev` **1.0000**, `real_statutes` **1.0000**, `IFEval` **42/42**, `MMLU-Pro` **160 → 163/200**. *(Caveat: single seed `s303`; `dev-hard@2048` and `screen_v2` dipped.)* | [Branch](https://github.com/shrreku/halo/tree/sub/ft-gemma) · [Adapter](https://huggingface.co/shreku/policyforge-gemma4-31b-v94-r32) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-v94-onpolicy-gemma4) |
| **`ft-mistral`** | `Ministral-3-8B-Instruct-2512` | 2-seed H-018 Clean Halo SMPO (`r=64`) | 3-seed `dev-hard` **0.1012 → 0.2516** (`+15.04 pp`), `real_statutes` **0.6186 → 0.8464** (`+22.78 pp`), `screen_v2` **0.4219 → 0.4948** (`+7.29 pp`), B6 improved 3/3 (`IFEval 30→35`, `GSM8K 183→187`, `MMLU-Pro 115→118`). *(Caveat: `fresh_blind_v5` dipped `-4.81 pp`, though invalid rate dropped and `Base+H-020` degraded `-10.78 pp`.)* | [Branch](https://github.com/shrreku/halo/tree/sub/ft-mistral) · [Adapter](https://huggingface.co/shreku/policyforge-ministral-3-8b-h018) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-h018-control) · [Space](https://huggingface.co/spaces/shreku/policyforge-ft-mistral-writeup) |
| **`ft-hf`** | `Qwen3-4B-Instruct-2507` (+ `Qwen3.5-9B` ablation) | 2-seed LoRA Soup + Diff-KL-SMPO (Arm C) | 3-seed `dev` **0.8085 → 0.8956** (`+8.71 pp`), `real_statutes` **0.7505 → 0.8934** (`+14.29 pp`, `p=4.88e-4`), `dev-hard` **0.2401 → 0.2719**, `Tool-Use-80` **0.8375 → 0.9625** (`0.0%` FAR). Plus a 5-point `Qwen3.5-9B` causal CoT-suppression ablation (`+25` GSM8K recovered). *(Caveat: confirmatory eval found inherited regressions on `fresh_blind_hard_v4` and `PolicyCompiler@2048`.)* | [Branch](https://github.com/shrreku/halo/tree/sub/ft-hf) · [Adapter](https://huggingface.co/shreku/policyforge-qwen3-4b-expa-soup-arm-c) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-qwen3-4b-train-mix-410) |
| **`ft-gpt-oss`** | `GPT-OSS-20B` (Harmony) | 2-seed Harmony-native Halo SMPO (M1-3) | Rescued `Tool-Use-80` **0.3250 → 0.8625 / 0.8750** (`token-0` commentary calls `0/48 → 47–48/48`), lifted `dev-hard` **0.2443 → 0.3943** (`+15.00 pp`, `p=0.0125`; s101 `0.4125`), `dev` **0.9425** (`100%` exec), B6 macro **0.7800 → 0.8103**. Documented **17.71 pp** MXFP4 nondeterminism vs `0.00 pp` BF16. | [Branch](https://github.com/shrreku/halo/tree/sub/ft-gpt-oss) · [Adapter](https://huggingface.co/shreku/policyforge-gptoss-20b-m1-3-harmony) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-gptoss-m1-3-harmony-data) |
| **`ft-nemotron`** | `Nemotron-3.5-Lightning-30B-A3B` (Hybrid Mamba-2 + MoE) | Clean E1-SFT + Mamba-2 Freeze Ablation | `dev` **0.9056 → 0.9305** (`+2.49 pp`), `real_statutes` **0.7323 → 0.8047** (`+7.24 pp`), `dev-hard` **0.4000 → 0.4703** (`+7.03 pp`), B6 `+22.8 pp`. Controlled hybrid SSM ablation showed freezing Mamba-2 (`r=0`) cuts `anchor_jsd` **2.35×** and protects MMLU-Pro/IFEval (`37 → 41/42`). *(Caveat: single seed, clarification dipped.)* | [Branch](https://github.com/shrreku/halo/tree/sub/ft-nemotron) · [Adapter](https://huggingface.co/shreku/policyforge-nemotron-35-lightning-e1-sft) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-nemotron-e1-sft-clean) |
| **`ft-inkling`** | `Inkling-2-Mini` (`P=3` Looped-Recurrence) | Zero-SFT EGCA-CISPO v2 + BF16 Forensics | Honest negative on `dev-hard` (`0.7608 → 0.7052`) with `real_statutes` **1.0000**, `Tool-Use-80` **0.0% FAR**, `GSM8K` `+5` — reported alongside the **BF16 ULP merge-attenuation law** (`97.8%` pure-RL delta loss; **13.4×** retention fix `proj_ratio: 0.0662 → 0.8900`). | [Branch](https://github.com/shrreku/halo/tree/sub/ft-inkling) · [Adapter](https://huggingface.co/shreku/policyforge-inkling2-mini-egca-cispo-v2) · [Dataset](https://huggingface.co/datasets/shreku/policyforge-inkling-egca-v2-data) |

**Scrubbed Agent Trajectories:** [`shreku/policyforge-agent-trajectories`](https://huggingface.co/datasets/shreku/policyforge-agent-trajectories)

---

## Key Research & Engineering Discoveries

1. **BF16 ULP Merge Attenuation Law (`ft-inkling`):** Short pure-RL LoRA updates had **97.8%** of their norm absorbed when merged into BF16 weights (`proj_ratio = 0.0662`). Adjusting rank, step count, and EMA (`r=32, α=64, lr=3e-5, 120 steps, no EMA`) raised BF16 merge retention **13.4×** (`proj_ratio = 0.8900`, passing strict BF16 checks).
2. **Hybrid Mamba-2 Freeze Ablation (`ft-nemotron`):** On hybrid Mamba-2 + Attention + MoE weights, freezing Mamba-2 blocks (`r=0`) reduced `anchor_jsd` by **2.35×** and preserved general reasoning (`IFEval 37 → 41/42`).
3. **SMPO Identical-Preamble Gradient Cancellation (`ft-meta` / `ft-mistral`):** In preference losses (`log P(chosen) - log P(rejected)`), shared reasoning prefixes (`Clauses:`) across chosen and rejected pairs cancel to zero preference gradient—causing the model to autoregressively commit to the old schema prior before code generation starts. Diverging both reasoning prefix and code from token 1 was required to break over-denial priors.
4. **Native Tool-Channel Preservation (`ft-meta`, `ft-gemma`, `ft-gpt-oss`):** Stripping native reasoning/tool delimiters (`<|channel|>analysis`, `<|call|>`, ATEM `to=<tool>`) silently collapses tool calling (`0.90 → 0.325` / `0.438`). Including native-format positive tool calls and clarify/abstain contrasts restored or improved tool accuracy while cutting false-action rates to `0.0%` on `Muse-Glimmer-30B` and `Qwen3-4B`.
5. **Evaluation Determinism & Trainer Forensics:**
   - **vLLM V1 prefix caching:** Default `enable_prefix_caching=True` caused a **6.77 pt** greedy-decoding swing (`26/48` programs diverged) across slice orderings on LoRA evaluation; pinning `enable_prefix_caching=False` eliminated the drift.
   - **Silent chat-template truncation:** Default native system prompts (e.g., 543 tokens on `Ministral-3-8B`) silently truncated **11.5–12.1%** of preference pairs in text-mode trainers before raising `max_prompt_length`.
   - **MXFP4 vs. BF16 evaluation:** Quantized MXFP4 evaluation introduced **17.71 pp** nondeterminism vs. **0.00 pp** in BF16 on `GPT-OSS-20B`.

---

## Reproducing Any Track

Each finalized track lives on its own branch (`sub/ft-*`) of [`shrreku/halo`](https://github.com/shrreku/halo) anchored to Halo 1.3.0 (`d1828363`). Every submission includes a `competition/submission.yaml`, a `competition/SUBMISSION.md`, a 100% offline 3-seed evaluator (`HF_HUB_OFFLINE=1`, zero API keys), and CPU fixture verification:

```bash
git clone --branch sub/ft-meta --single-branch https://github.com/shrreku/halo.git policyforge-ft-meta
cd policyforge-ft-meta
cat competition/SUBMISSION.md
```

For full interactive program diffs, per-track controls, sealed blind evaluations, and sprint forensics, visit **[policyforges.lovable.app](https://policyforges.lovable.app)**.
