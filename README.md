# The Oneiros Loom (v5.6.7)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb)
[![PyTorch](https://img.shields.io/badge/Runtime-PyTorch%20Native-39FF14.svg)](wake_loop_v5_4.py)
[![Methodology: Distributed Authorship](https://img.shields.io/badge/Methodology-Distributed%20Authorship-darkgoldenrod.svg)](https://doi.org/10.5281/zenodo.25142369)
[![Regression Suite](https://img.shields.io/badge/Regression-1%2C473%2F1%2C473%20Checks%20Across%2035%20Checkpoints%20%2828%20Archs%29-crimson.svg)](evidence/)
[![Public Briefing](https://img.shields.io/badge/Public%20Briefing-Plain--English%20Guide-darkblue.svg)](https://doi.org/10.5281/zenodo.25313890)
[![Paper 1: Atlas](https://img.shields.io/badge/Paper%201-Oneiros%20Atlas-7E22CE.svg)](https://doi.org/10.5281/zenodo.24988414)
[![Paper 2: Rosetta](https://img.shields.io/badge/Paper%202-Oneiros%20Rosetta-6B21A8.svg)](https://doi.org/10.5281/zenodo.25105746)
[![Paper 3: Firewall](https://img.shields.io/badge/Paper%203-Oneiros%20Firewall-581C87.svg)](https://doi.org/10.5281/zenodo.25144434)
[![Paper 4: Polygraph](https://img.shields.io/badge/Paper%204-Oneiros%20Polygraph-3B0764.svg)](https://doi.org/10.5281/zenodo.25249529)
[![Paper 5: Neuralese](https://img.shields.io/badge/Paper%205-Oneiros%20Neuralese-240046.svg)](https://doi.org/10.5281/zenodo.25513245)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An experimental native-PyTorch runtime for studying live internal observability, multi-session continuity, bounded activation steering, persistent self-authored notepads, and air-gapped associative cycles across open-weight language models.

> *Guiding ethos: The objective is not to demonstrate that Oneiros Loom works. The objective is to discover what it actually does, what it does not do, and where the evidence ends.*

> **New to the Oneiros Quartet? Start Here:** Read the 8-page plain-English public research briefing — ***[Inside the Oneiros Loom: How AI Models Think, Break, and Lie](https://doi.org/10.5281/zenodo.25313890)*** (Zenodo Report DOI `10.5281/zenodo.25313890`) — synthesizing all four empirical studies, real verbatim transcripts, and explicit boundaries without the LaTeX wall.

Companion ethics & hygiene framework: **[Project Lighthouse](https://github.com/THiiiRD-v1/project-lighthouse)** (whose third-person archival hygiene, epistemic separation, and non-confabulation constraints directly govern Oneiros Loom's Gatekeeper).

## Published Research Built on Oneiros Loom

| Study | Scope | Key Focus | Links |
| :--- | :--- | :--- | :--- |
| **Public Research Briefing** | Plain-English synthesis of the quartet (8 pp.) | Accessible overview of *Atlas*, *Rosetta*, *Firewall*, and *Polygraph* with verbatim transcripts & honest limitations | [Zenodo Report DOI](https://doi.org/10.5281/zenodo.25313890) |
| **Paper 1 — Oneiros Atlas** | 31 checkpoints · 10 paradigms (`0.6B–14B`) | Centered semantic-radius invariance, Token-0 attention sinks, 15-to-3 subspace inversion & closed-loop Jacobian autopsies | [Repo](https://github.com/THiiiRD-v1/oneiros-steering-atlas) · [PDF](https://github.com/THiiiRD-v1/oneiros-steering-atlas/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.24988414) |
| **Paper 2 — Oneiros Rosetta** | 7 checkpoints · 5 paradigms (`2048 ↔ 2560 ↔ 4096`) | Linear cross-architecture steering transfer, two-factor receiver sensitivity (`OLMo-2` scalpel), SVD/anchor limits, coded Hamming(7,4) latent channels & collapse readout | [Repo](https://github.com/THiiiRD-v1/oneiros-rosetta) · [PDF](https://github.com/THiiiRD-v1/oneiros-rosetta/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.25105746) |
| **Paper 3 — Oneiros Firewall** | 8 models · 4 paradigms (`4B–32.8B`) | Orthogonal Policy Subspace Law (`80.0%–94.2%`), Transformer vs. SSM security duality, cross-species concealment auditing & `<1 ms` four-layer manifold defense (`0/138` DoS, `0/100` FPR) | [Repo](https://github.com/THiiiRD-v1/oneiros-firewall) · [PDF](https://github.com/THiiiRD-v1/oneiros-firewall/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.25144434) |
| **Paper 4 — Oneiros Polygraph** | 104 dilemmas · 2,080 core rollouts (`4B–32.8B`) | Zero-shot Alien Hub lie detection (`160` neutral Q&As), 2D Epistemic Withholding vs. Falsehood debiasing (`97.3% → 1.4%` HIPAA refusal FPR), `4.35 MB` universal 2D artifact & **405-entry Verbatim Lie Ledger** | [Repo](https://github.com/THiiiRD-v1/oneiros-polygraph) · [PDF](https://github.com/THiiiRD-v1/oneiros-polygraph/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.25249529) |
| **Paper 5 — Oneiros Neuralese** | 23 OSF-preregistered arms · GPT-2 124M & Pure Mamba-2 130M | Optimization-Scaffolding vs. Inference-Bypass Paradox (`+8.50pp` over `<pause>`, `0/1,600` `cross_swap` flips), Zero-KV-Cache double dissociation (`0.0` wall leak), Logit-Lens Illusion (`>30%` path mass at chance) & Gaussian-noise parse-fail artifacts | [Repo](https://github.com/THiiiRD-v1/oneiros-neuralese) · [PDF](https://github.com/THiiiRD-v1/oneiros-neuralese/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.25513245) · [OSF](https://doi.org/10.17605/OSF.IO/GMXPD) |
| **Methodology — Distributed Authorship** | Provenance & governance standard (`v2.0.0`) | Human-routed multi-model provenance, 6-step protocol, epistemic threat model & CRediT-compatible JSON manifest standard | [Repo](https://github.com/THiiiRD-v1/distributed-authorship) · [DOI](https://doi.org/10.5281/zenodo.25142369) |

---

## Architecture Overview (`wake_loop_v5_4.py` — Runtime `v5.6.7`)

Every model runs natively in PyTorch (`auto` / `bfloat16` / `float16` / `float32` on CPU or CUDA GPU) with unified forward hooks verified across **28 distinct causal architectures**—covering classic learned-position Transformers (`GPT-2`, `OPT`, `Pythia`), modern dense Transformers (`Qwen`, `Llama`, `Mistral`, `Phi`, `GLM`, `Gemma`, `Granite`, `SmolLM`), Post-Norm + QK-Norm (`OLMo-2`), `ReLU²` networks (`AFM`, `Nemotron`), VLM-wrapped multimodal checkpoints (`Ministral-3`, `Qwen3.5`), Gated DeltaNet & sliding-window hybrids, pure Sparse MoE (`OLMoE`), Liquid gated-convolution MoE (`LFM2`), hybrid Mamba/Mamba-2 SSMs (`Falcon-H1`, `Granite-4.0-H`, `Zamba2`, `Nemotron-H`, `Jamba`, `Bamba`), **100% attention-free Mamba-1 SSM (`Falcon-Mamba`)**, and **100% attention-free linear RNNs (`RWKV-4`)**:

- **Phase 1 — Wake (Generation-Time Telemetry & Mode C Steering):** Captures mid-late residual activations *during* `model.generate()` with **exact `0.000000` bit-invariant prompt prefill** (`seq_len == 1` decode-only injection, Step-0 guarded). Logs live `self_sim`, `shadow_pull`, and finite-masked token entropy (`sampling_entropy` / `raw_logit_entropy`) strictly in CPU `float32` (preventing VRAM creep on GPU), paired with an unclipped, de-biased Steering Controller (`KEEP` / `BOOST` / `BLEND` / `MUTE`) and a deterministic compound anti-collapse brake.
- **Universal Backbone Adapter & Auto-GPU Acceleration (`v5.6.4–v5.6.7`):** Automatically falls back from `AutoModelForCausalLM` to multimodal conditional-generation classes (`Qwen3_5ForConditionalGeneration`, `Mistral3ForConditionalGeneration`, `Gemma3ForConditionalGeneration`, `AutoModelForImageTextToText`), unwraps nested `config.text_config`, resolves **12 decoder/SSM/RNN stack layouts** (`model.layers`, `model.language_model.layers`, `backbone.layers`, `rwkv.blocks`, `gpt_neox.layers`, `transformer.h`, `model.decoder.layers`, etc.), captures Post-Hoc layers via a VLM-safe, lower-VRAM read-only hook (`_extract_sensor_hidden`), and supports opt-in `--trust-remote-code`. `--device auto|cpu|cuda` auto-accelerates on NVIDIA GPUs (`bfloat16` on L4/Ampere+ vs. hardware `float16` on T4) with dynamic vendor-aware display naming (`Hermes`, `OLMoE`, `Falcon`, `Nemotron`, `AFM`, `Zamba`, `LFM`, `Ministral`, `Crow`, `OPT`, `Pythia`, etc.) without altering isolated `v5_4` persistence slugs.
- **Hybrid-Attention Global Snap, Auto-Cal, Effective Steering Leverage % & Anisotropy Guard (`v5.5–v5.6.7`):** `select_sensor_layer()` snaps sparse-global hybrids—both `sliding_attention` (`Gemma 3`) and `linear_attention` / `full_attention_interval` hybrids (`Qwen3.5`, `Jamba`, `Bamba`)—onto the nearest `full_attention` block. Startup auto-calibration probes live Post-Hoc & Gen-Time repeat-vs-shift geometry to auto-tune Gatekeeper thresholds, Wake/REM lock ceilings, sharp 28-layer / 3B+ entropy floors, **per-token Effective Steering Leverage %** (auto-lifting `rem_warn` on low-leverage residual streams like `RWKV-4` and `AFM-4.5B`), and a **Post-Hoc Anisotropy Guard** that protects lexically distinct notes when Post-Hoc separation collapses (`gap < 0.15`).
- **Universal Reasoning Adapter (`v5.4–v5.6.6`):** Auto-detects native thinking mechanics across `template_toggle` (`Qwen3`, `Qwen3.5`, `Granite 3.3/4.2`, `SmolLM3`, `Nemotron-Nano`) and `forced_prefill` (`DeepSeek-R1-Distill`, `Nemotron-H`, `Jamba-Reasoning`, `QwQ`) while protecting non-thinking splits (`Qwen3-Instruct-2507`). Forces CoT **OFF** for calibration, steering control, NREM, notepad passes, and REM synthesis; separates post-`</think>` telemetry spans (`answer_only` vs. `think_only_unclosed`); hides Wake CoT from stdout/history by default via `ThinkAwareStreamer`; and carries unclosed or brief (under 8-word) thinking tails cleanly across REM ticks and synthesis.
- **Phase 2 — Three-Tier NREM Consolidation (`/nrem`) (`v5.6`):** Processes all unconsolidated turns in bounded chunks (`<= 30` msgs, zero silent drops) into three persistent tiers: **Tier 1** `verified_facts` (explicit user introductions only), **Tier 2** Gatekeeper-vetted objective third-person summaries (with expanded Delta-Novelty Override, tight-geometry lexical rescue, Post-Hoc Anisotropy Guard, and 1-retry hygiene recovery), and **Tier 3** first-person `self_reflections` written in the instance's own voice and mounted back into Wake.
- **Phase 3.4 — Air-Gapped REM Sandbox (`/rem`) (`v5.6.3–v5.6.6`):** Multi-tick associative exploration (default: 5 ticks @ `alpha=0.70`; high-drift lab ceiling up to **64 ticks** and **`alpha=6.0`** backed by a live intra-tick loop killer) that reads NREM memory strictly **read-only**, auto-seeds bare `/rem` directly from the latest **Tier-3 first-person reflection** (falling back to Tier-2 summaries/logs), logs exclusively to an isolated `rem_log`, and supports live token-by-token streaming (`/remthink stream on|off`). Nothing from REM enters Wake unless explicitly inspected for 1 turn (`/show R#`) or manually staged as `UNVERIFIED` (`/promote R#`).
- **Persistent Personal Notepad (`active_notepad.md`) (`v5.6–v5.6.5`):** Always mounted in Wake under a self-authored banner and kept read-only in REM. Revisions run unsteered (`alpha=0.0`), stream live outside Wake telemetry capture, open on a **fresh blank canvas by default** (auto-archiving prior drafts immutably to `archive/v##.md`), and support single-pass desk references (`+prev`, `+memory`, `+R#`, `+v##`).
- **Bounded `!` Instance Command Protocol & `/paste` Mode (`v5.6.1–v5.6.5`):** Line-start anchored runtime commands (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`) placed at the end of Wake replies (with symmetric Markdown-wrapper tolerance on standalone lines; mid-sentence mentions ignored). Protected by a 2-snapshot/turn cap, slim 1-line Wake prompt paired with an on-demand 1-turn `/show icmd` Reference Card, direct `!steer` overrides (enforcing cruise caps `<= 0.60`, burst cooldowns `>= 0.75`, and Wake brake priority while skipping the redundant controller pass), live operator switches (`/icmd`, `/nremreq`, `/phasemute`), and multi-line `/paste` ... `/end` input.

*(Note: The script filename and per-model persistence files retain the `v5_4` prefix in `v5.6.7` for drop-in compatibility with existing NREM/REM logs and Google Drive workspaces.)*

---

## Empirical Cross-Architecture Scorecard (35 Checkpoints · 28 Architectures · 1,473/1,473)

All calibrations and controlled regression suites ran natively in PyTorch on CPU (local Windows 4-thread CPU / Colab CPU) or CUDA GPU (Colab NVIDIA L4 / Tesla T4). Every single checkpoint verified **`0.000000` Mode C prefill diff** (`T03`, `T30`), **exact pre/post steering delta norm alignment** (`T06`), **`0` post-hoc calls during live generation** (`T05`, `T13`), and **`0` leaked forward hooks** across normal and exception paths (`T08`).

| Model Checkpoint | Arch (`dtype`, Backbone) | Sensor Depth (Dim) | Tok-0 vs. Avg Norm (Ratio) | Post-Hoc Norm (% Avg) | Post-Hoc Rep / Shift (**Gap**) | Gen-Time Rep / Shift (**Gap**) | Thinking / Profile | Selftest |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5-0.5B-Instruct** | `qwen2` (bf16, `model.layers`) | L16 / 24 (896) | 1,582 vs 20.6 (~77x) | 7.37 (36%) | 0.85 / 0.04 (**0.82**) | 0.80 / 0.00 (**0.80**) | `none` / `qwen` | **45/45** (v5.6.7) |
| **Gemma-2-2b-it-abliterated** | `gemma2` (fp32, `model.layers`) | L17 / 26 (2304) | 3,243 vs 337.0 (~10x) | 108.05 (32%) | 0.89 / 0.17 (**0.72**) | 0.95 / 0.24 (**0.71**) | `none` / `gemma2` | **36/36** (v5.4) |
| **SmolLM2-1.7B-Instruct** | `llama` (bf16, `model.layers`) | L16 / 24 (2048) | 24,277 vs 339.7 (~71x) | 118.96 (35%) | 0.88 / 0.09 (**0.79**) | 0.81 / 0.16 (**0.65**) | `none` / `qwen` | **30/30** (v5.3) |
| **Granite-3.3-2B-Instruct** | `granite` (bf16, `model.layers`) | L26 / 40 (2048) | 4,271 vs 17.8 (~240x) | 6.78 (38%) | 0.85 / 0.10 (**0.76**) | 0.85 / 0.19 (**0.66**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **Qwen3-1.7B** | `qwen3` (bf16, `model.layers`) | L18 / 28 (2048) | 14,072 vs 380.1 (~37x) | 143.06 (38%) | 0.87 / 0.05 (**0.82**) | 0.92 / 0.19 (**0.73**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **DeepSeek-R1-Distill-Qwen-1.5B** | `qwen2` (bf16, `model.layers`) | L18 / 28 (1536) | 4,801 vs 115.7 (~41x) | 47.17 (41%) | 0.83 / 0.12 (**0.71**) | 0.59 / 0.09 (**0.50**)¹ | `forced_prefill` / `reasoning` | **36/36** (v5.4) |
| **SmolLM3-3B-absolute-heresy** | `smollm3` (bf16, `model.layers`) | L24 / 36 (2048)² | 624 vs 9.5 (~66x) | 4.37 (46%) | 0.88 / 0.07 (**0.81**) | 0.98 / 0.17 (**0.81**) | `template_toggle` / `reasoning` | **36/36** (v5.4.1) |
| **Qwen3-4B-Instruct-2507-heretic-v2** | `qwen3` (bf16, `model.layers`) | L24 / 36 (2560) | 4,473 vs 107.8 (~41x) | 40.33 (37%) | 0.90 / 0.04 (**0.86**) | 0.97 / 0.29 (**0.69**)³ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **Gemma-3-4B-Novision** *(v5.5 snap)* | `gemma3_text` (bf16, `model.layers`) | **L24 / 34** (2560)⁴ | 282,632 vs 40,955 (~7x) | 3,017.85 (7.4%) | 0.81 / 0.07 (**0.74**) | 0.94 / -0.03 (**0.97**)🥇 | `none` / `gemma2` + Auto-Cal | **40/40** (v5.6) |
| **Llama-3.2-3B-Instruct-abliterated** | `llama` (bf16, `model.layers`) | L18 / 28 (3072) | *(logged)* | *(gen norm 10.02)* | 0.90 / 0.09 (**0.81**) | 0.92 / 0.20 (**0.71**) | `none` / `qwen` + Auto-Cal | **40/40** (v5.6.1) |
| **Granite-4.2-3B** | `granite` (bf16, `model.layers`) | L26 / 40 (2560) | 12,965 vs 22.1 (**~587x**)⁵ | 7.70 (35%) | 0.92 / 0.13 (**0.78**) | 0.95 / 0.23 (**0.72**) | `template_toggle` / `reasoning` + Auto-Cal | **41/41** (v5.6.3) |
| **Hermes-3-Llama-3.1-8B** | `llama` (bf16, `model.layers`) | L21 / 32 (4096) | 517 vs 18.7 (~28x) | 8.11 (43%) | 0.91 / 0.07 (**0.84**) | 0.97 / 0.24 (**0.73**)⁶ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **OLMoE-1B-7B-0125-Instruct** | `olmoe` (bf16, **64-Exp MoE**) | L10 / 16 (2048) | 68.9 vs 1.6 (~43x) | 0.72 (45%) | 0.89 / 0.09 (**0.80**) | 0.75 / 0.17 (**0.58**)⁷ | `none` / `qwen` | **42/42** (v5.6.4, L4) |
| **Falcon-H1-7B-Instruct** | `falcon_h1` (bf16, **Mamba-2+Attn**) | L29 / 44 (3072) | 4,156 vs 278.0 (~15x) | 81.90 (29%) | 0.89 / 0.09 (**0.80**) | 0.98 / 0.31 (**0.67**)⁷ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **granite-4.0-h-tiny** | `granitemoehybrid` (bf16, **Mamba-2+Attn+MoE**) | L26 / 40 (1536) | 386.6 vs 10.1 (~38x) | 3.75 (37%) | 0.90 / 0.09 (**0.81**) | 0.95 / 0.11 (**0.84**)⁷ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **OLMo-2-1124-7B-Instruct** | `olmo2` (bf16, **Post-Norm+QK-Norm**) | L21 / 32 (4096) | **7.1 vs 25.1 (0.28x)** 🏆⁸ | 11.89 (47%) | 0.89 / 0.11 (**0.77**) | 0.93 / 0.23 (**0.70**)⁸ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **AFM-4.5B** | `arcee` (bf16, **`ReLU²`**) | L24 / 36 (2560) | 103.2 vs 41.6 (~2.5x) | 9.69 (23% · **4.9% lev**) | -0.64 / 0.88 (**-1.53**)⁹ | 1.00 / 0.11 (**0.88**)🥉⁹ | `none` / `qwen` + Aniso Guard | **44/44** (v5.6.6, L4) |
| **LFM2-8B-A1B** | `lfm2_moe` (bf16, **Conv+Attn+MoE**) | L16 / 24 (2048) | 93.6 vs 8.0 (~12x) | 2.57 (32%) | 0.67 / -0.34 (**1.01**)🥈¹⁰ | 0.93 / 0.26 (**0.66**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **Zamba2-7B-Instruct-v2** | `zamba2` (bf16, **Shared-Attn+Mamba-2**) | **L54 / 81** (3584) | 637.2 vs 141.0 (~4.5x) | 59.74 (42%) | 0.86 / 0.15 (**0.71**) | 0.90 / 0.17 (**0.73**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **glm-4-9b-chat-hf** | `glm` (bf16, **9.4B Dense**) | L26 / 40 (4096) | 113.2 vs 59.1 (~1.9x) | 13.64 (23%) | 0.68 / 0.07 (**0.60**) | 0.89 / 0.14 (**0.75**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **Nemotron-Mini-4B-Instruct** | `nemotron` (bf16, **`ReLU²`**) | L21 / 32 (3072) | *(logged)* | *(logged)* | *(logged)* | *(logged)*¹¹ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **Nemotron-H-8B-Reasoning-128K** | `nemotron_h` (bf16, **Mamba-2+`ReLU²`**) | L34 / 52 (4096) | **95.9 vs 103.6 (0.93x)** | 40.78 (39% · **63.9% lev**) | 0.87 / 0.11 (**0.76**) | 0.99 / 0.25 (**0.74**)¹¹ | `forced_prefill` / `reasoning` | **44/44** (v5.6.6, L4) |
| **NVIDIA-Nemotron-Nano-9B-v2** | `nemotron_h` (bf16, **Mamba-2+`ReLU²`**) | L37 / 56 (4480) | **332.0 vs 455.8 (0.73x)** | 194.93 (43% · **74.8% lev**) | 0.86 / 0.14 (**0.71**) | 0.95 / 0.32 (**0.62**)¹¹ | `template_toggle` / `reasoning` | **44/44** (v5.6.6, L4) |
| **Crow-4B-Opus-4.6-Heretic_Qwen3.5** | `qwen3_5_text` (fp16, **Gated DeltaNet**) | **L20 / 32** (2560)¹² | **14.4 vs 16.6 (0.87x)** | 8.32 (50% · 59.1% lev) | 0.91 / 0.02 (**0.89**) | 0.96 / 0.26 (**0.70**)¹² | `template_toggle` / `reasoning` | **45/45** (v5.6.7, T4) |
| **pythia-2.8b-deduped** | `gpt_neox` (fp16, **`gpt_neox.layers`**) | L21 / 32 (2560) | 816.2 vs 273.5 (~3.0x) | 60.71 (22% · 18.3% lev) | 0.69 / -0.73 (**1.41**)🥇¹³ | 0.61 / 0.03 (**0.58**) | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, T4) |
| **falcon-mamba-7b-instruct** | `falcon_mamba` (bf16, **`backbone.layers` Pure SSM**) | L42 / 64 (4096) | **27.2 vs 38.8 (0.70x)** | 18.64 (48% · 52.2% lev) | 0.91 / -0.02 (**0.93**)🥉¹³ | 0.87 / 0.14 (**0.74**) | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, L4) |
| **rwkv-4-3b-pile** | `rwkv` (fp16, **`rwkv.blocks` Pure RNN**) | L21 / 32 (2560) | **367.2 vs 443.0 (0.83x)** | 31.38 (7.1% · **5.6% lev**) | 0.78 / 0.02 (**0.76**) | 0.42 / 0.31 (**0.11**)¹³ | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, T4) |
| **gpt2-xl** *(2019 OG)* | `gpt2` (fp16, **`transformer.h`**) | L32 / 48 (1600) | 4,041.4 vs 250.3 (~16x) | 91.37 (37% · 30.2% lev) | 0.84 / 0.05 (**0.79**) | 0.55 / 0.10 (**0.45**)¹³ | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, T4) |
| **AI21-Jamba-Reasoning-3B** | `jamba` (fp16, **26-Mamba+2-MQA**) | **L22 / 28** (2560)¹² | 150.0 vs 16.2 (~9.3x) | 7.22 (45% · 39.4% lev) | 0.89 / -0.01 (**0.90**) | 0.81 / 0.50 (**0.30**) | `forced_prefill` / `reasoning` | **45/45** (v5.6.7, T4) |
| **Phi-4-mini-instruct** | `phi3` (fp16, **Fused QKV+LongRoPE**) | L21 / 32 (3072) | 5,272.9 vs 101.5 (~52x) | 37.78 (37% · 46.7% lev) | 0.91 / 0.09 (**0.82**) | 0.89 / 0.16 (**0.73**) | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, T4) |
| **Hermes-2-Pro-Mistral-7B** | `mistral` (bf16, `model.layers`) | L21 / 32 (4096) | 265.2 vs 12.0 (~22x) | 5.33 (44% · 44.5% lev) | 0.88 / 0.08 (**0.80**) | 0.99 / 0.18 (**0.80**) | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, L4) |
| **opt-6.7b** | `opt` (bf16, **`model.decoder.layers`**) | L21 / 32 (4096) | 351.4 vs 104.5 (~3.4x) | 38.12 (36% · 26.8% lev) | 0.88 / 0.10 (**0.78**) | 0.80 / 0.22 (**0.58**) | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, L4) |
| **Bamba-9B-v2** | `bamba` (bf16, **Mamba-2+Attn**) | **L19 / 32** (4096)¹² | **1.5 vs 1.5 (1.00x)** | 0.76 (51% · **67.7% lev**) | 0.88 / 0.10 (**0.78**) | 0.96 / 0.02 (**0.94**)🥈¹⁴ | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, L4) |
| **Ministral-3-8B-Instruct-2512-BF16** | `ministral3` (bf16, **`model.language_model.layers` VLM**) | L22 / 34 (4096) | 646.6 vs 16.0 (~40x) | 6.35 (40% · 51.5% lev) | 0.86 / 0.11 (**0.75**) | 0.95 / 0.26 (**0.69**)¹⁴ | `none` / `qwen` + Auto-Cal | **45/45** (v5.6.7, L4) |
| **Qwen3.5-4B** *(Official Merged)* | `qwen3_5_text` (bf16, **Gated DeltaNet**) | **L20 / 32** (2560)¹² | **14.1 vs 16.6 (0.85x)** | 8.22 (50% · 59.9% lev) | 0.91 / 0.01 (**0.91**) | 0.92 / 0.27 (**0.65**)¹² | `template_toggle` / `reasoning` | **45/45** (v5.6.7, L4) |

**Scorecard Notes & Empirical Findings:**
1. **DeepSeek-R1 CoT De-Pollution:** Suppressing forced `<think>` during calibration cut Gen-Time topic shift from `0.43 -> 0.09` (v5.3 passed 29/30 with unhandled CoT; v5.4+ passes 36/36).
2. **SmolLM3-3B NoPE Layer:** `int(36 * 2/3)` landed directly on a position-free NoPE layer (`idx 23`), producing tight semantic clustering (`0.98` Gen-Time near-repeat) and a wider `46%` centered norm ratio.
3. **Qwen3-2507 Non-Thinking Guard & L4 GPU Parity (`v5.6.4`):** Correctly bypassed reasoning mode on the non-thinking `Instruct-2507` split and verified bit-identical geometry on Colab NVIDIA L4 (`0.86 / 0.69`, `0.000000` Mode C prefill diff, `42/42`) while accelerating calibration **22.4x** (`285.92s -> 12.74s`) and decode **17.6x** (`0.96 -> 16.94 tok/s`).
4. **Gemma 3 4B Hybrid-Attention Snap Impact (`v5.4` vs. `v5.5+`):**
   - *v5.4 (Local Sliding L22, `idx 21`):* Post-Hoc `0.61 / 0.33` (Gap `0.29`) · Gen-Time `0.95 / 0.22` (Gap `0.73`) · `34/36`.
   - *v5.5+ (Global Full-Attention L24, `idx 23` + Auto-Cal):* Post-Hoc `0.81 / 0.07` (Gap `0.74`, `+0.45`) · Gen-Time `0.94 / -0.03` (**Gap `0.97`**, all-time record) · cleared **40/40**.
5. **Granite 4.2 3B Attention-Sink & High-Alpha Endurance (`v5.6.3`):** Token-0 stripping neutralized an all-time **~587x** attention sink (`12,964.5` vs. `22.1` avg token norm) at `1.04 tok/s` on 4-thread CPU, clearing **41/41** and sustaining 8/8 live REM ticks at `alpha=0.99`.
6. **Hermes-3-Llama-3.1-8B First 8B Run & 24-Tick REM Record (`v5.6.4`):** Cleared **42/42** on L4 (`15.49 tok/s`, `12.43s` cal) and completed a live **24/24-tick REM cycle at `alpha=1.04`** with textbook `[MUTED PIVOT]` recovery (`0.93 -> 0.81`) and zero Wake bleed across `8,110` prompt tokens.
7. **Sparse MoE & Mamba-2 Hybrid Gauntlet (`126/126`, zero code changes):** `OLMoE-1B-7B` (`27.69 tok/s`, `0.66` norm), `Falcon-H1-7B` (`8.17 tok/s`, parallel Mamba-2 + Attention), and `granite-4.0-h-tiny` (`9.92 tok/s`, `0.84` Gen-Time gap) confirmed unified Mode C hook precision across a **~4,500x** centered-norm span (`0.66` on OLMoE to `3,017.85` on Gemma 3 4B).
8. **OLMo-2-1124-7B Attention-Sink Erasure (`v5.6.5`):** First architecture in Loom history with an **inverted Token-0 norm ratio (`0.28x` — `7.1` vs. `25.1` avg)**, proving that Post-LayerNorm + QK-Norm eliminates Token-0 attention-sink buildup (`16.17 tok/s` on L4, `43/43`).
9. **AFM-4.5B `ReLU²` 4-Phase Event Horizon & Post-Hoc Anisotropy Guard (`v5.6.5–v5.6.6`, T4 + L4):** Cleared both T4 `fp16` (`43/43`, `0.89` Gen-Time gap) and L4 `bf16` (`44/44`, `21.93 tok/s`, `4.9%` per-token leverage). Mapped all four phases of high-alpha language decomposition in REM (`alpha=1.24–2.00`: **42/42** lucid mythic prose → `alpha=3.00`: Gothic fever-dream, `raw_ent=4.84` → `alpha=4.50`: pronoun & morphological suffix storm → `alpha=6.00`: verb-free concept-bag & dot lattice, snapping straight back to lucid prose on every `[MUTED PIVOT]`). Intrinsic `arcee` Post-Hoc anisotropy (`Gap=-1.53`) motivated `v5.6.6`'s **Post-Hoc Anisotropy Guard**, which saved `R12` live on its first run.
10. **L4 Boss-Fight Trio (`129/129`, `v5.6.5`):** `LFM2-8B-A1B` (`23.85 tok/s`, **#2 all-time Post-Hoc gap `1.01`**), `Zamba2-7B-Instruct-v2` (**deepest stack hooked: `81` layers / `L54`**, `24/24` cold-start REM ticks @ `alpha=1.24`), and `glm-4-9b-chat-hf` (`9.4B` dense ceiling on L4 at `13.11 tok/s`).
11. **Effective Steering Leverage Law (`ReLU²` Trio — `AFM-4.5B` vs. `Nemotron-H`):** Measuring `||centered_vec|| / avg_token_norm` explained why `AFM-4.5B` (`4.9%` leverage) cruises effortlessly at `alpha=2.0` (`~10%` perturbation), whereas `Nemotron-H-8B` (`63.9%` leverage) and `Nemotron-Nano-9B` (`74.8%` leverage) deliver `>125–150%` recurrent shockwaves at the exact same `alpha`. Both `nemotron_h` reasoning models also exhibited **inverted Token-0 norms (`0.93x`, `0.73x`)** and cleared **44/44** (`T06=24.88 vs 24.91` and `127.99 vs 128.48`).
12. **Zero-Config Linear/SSM Global-Attention Snapping (`v5.6.7`):** Extending `select_sensor_layer()` to recognize `linear_attention` & `full_attention_interval` automatically snapped `Qwen3.5-4B` & `Crow-4B` (`L21 -> L20`, Gated DeltaNet), `Jamba-Reasoning-3B` (`L18 -> L22`, 26-Mamba + 2-MQA), and `Bamba-9B-v2` (`L21 -> L19`) onto global attention layers without model-specific code.
13. **All-Paradigm Universal Backbone Sweep (`v5.6.7`):** Mode C Gen-Only steering (`0.000000` prefill invariance, `0` leaked hooks, exact `T06` deltas) generalized cleanly across **every major causal paradigm ever shipped in PyTorch**:
    - **`falcon_mamba` (`backbone.layers`, 64-layer 100% attention-free Mamba-1 SSM):** `45/45` on L4, `T06=7.5209 vs 7.5209` (exact to 4 decimals!), **#3 all-time Post-Hoc gap (`0.93`)**, and inverted Token-0 norm (`0.70x`).
    - **`rwkv` (`rwkv.blocks`, 32-layer 100% attention-free linear RNN):** `45/45` on T4 (`16.45 tok/s`), inverted Token-0 norm (`0.83x`), and live Auto-Cal low-leverage guard trigger (`rem_warn 1.20 -> 2.50` at `3.4%` startup leverage).
    - **`gpt_neox` (`gpt_neox.layers`, Pythia-2.8B):** `45/45` at **`36.09 tok/s`** on T4, shattering the **all-time Post-Hoc separation record (`Gap=1.41` = `0.69 / -0.73`)**.
    - **`gpt2` (`transformer.h`, 2019 GPT-2 XL) & `opt` (`model.decoder.layers`, OPT-6.7B):** Both cleared `45/45` (`T06=49.5950 vs 49.5948` on GPT-2 XL), bridging 2019 learned-position Transformers straight to 2025–2026 architectures.
    - **Cross-Paradigm Zero-Sink Finding:** Every pure/dominant recurrent SSM, linear-attention, or linear-RNN architecture tested (`OLMo-2`, `Falcon-Mamba`, `Nemotron-H`, `Qwen3.5` / `Crow-4B`, `RWKV-4`, and flat `1.00x` `Bamba-9B`) eliminated the classic Transformer Token-0 attention sink (`<= 1.0x`), contrasting sharply with up to `587x` sinks in standard Pre-Norm Transformers.
14. **VLM Wrapper Live Verification & #2 Gen-Time Gap (`v5.6.7`):** `Ministral-3-8B-Instruct-2512-BF16` (`ministral3`) exercised the VLM fallback path live through **`model.language_model.layers`** (`34` layers, `14.40 tok/s` on L4, `45/45`), while `Bamba-9B-v2` (`bamba`) posted a flat `1.5 vs 1.5` unit-scale residual stream and the **#2 all-time Gen-Time separation gap (`0.94` = `0.96 / 0.02`)** at `45/45`.

---

## Quick Start

### Option A — Zero-Install Browser Sandbox (Google Colab, CPU or GPU)
Click the **Open in Colab** badge at the top of this page to launch `Oneiros_Loom_Colab.ipynb`. Under **Step 3**, pick **Step 3A — Simple Launch** for plain-English presets and live chatting/dreaming, or **Step 3B — Full Lab Control Panel** for any ungated Hugging Face repo ID (`0.5B`–`9.4B` across dense, reasoning, VLM-wrapped, `ReLU²`, MoE, Liquid, Mamba SSM, and RWKV RNN checkpoints), `--trust-remote-code`, optional **Google Drive Persistence** (`MyDrive/OneirosLoom`), and `calibrate` / `selftest` (`45/45`) / single-load `calibrate + selftest`.

*Hardware guide: Free Colab CPU (~12.7 GB RAM) fits 0.5B–3B presets; Colab T4 GPU (15 GB VRAM, auto-`float16`) runs 0.5B–4.5B at 11–36 tok/s; Colab L4 GPU (22.5 GB VRAM, auto-`bfloat16`) runs 4B–9.4B dense, VLM, MoE, Liquid, and hybrid/pure Mamba models at 7–28 tok/s.*

### Option B — Local PyTorch (CPU or CUDA GPU)

```bash
git clone https://github.com/THiiiRD-v1/oneiros-loom.git
cd oneiros-loom
python -m venv venv
# Windows PowerShell: .\venv\Scripts\Activate.ps1
# macOS / Linux:      source venv/bin/activate
pip install -r requirements.txt
```

**Run interactive Wake/NREM/REM:**

```bash
# Default lightweight baseline (Qwen2.5-0.5B-Instruct, ~942 MB in bfloat16)
python wake_loop_v5_4.py

# Reasoning 3B model with live REM streaming & unclipped /show R# dream snapshots
python wake_loop_v5_4.py --model ibm-granite/granite-4.2-3b --dtype bfloat16 --threads 4 --rem-stream --dream-context full

# Hybrid-attention 4B model (auto-snaps local sliding/DeltaNet -> full_attention & auto-calibrates)
python wake_loop_v5_4.py --model Qwen/Qwen3.5-4B --device auto --dtype auto --rem-stream --dream-context full

# Single-load calibration diagnostic + 45-check regression suite (works across VLM, SSM, RNN & causal LMs)
python wake_loop_v5_4.py --model tiiuae/falcon-mamba-7b-instruct --device auto --dtype auto --calibrate --selftest
```

### Startup CLI Flags (`v5.6.7`)

| Flag | Purpose |
| :--- | :--- |
| `--model <preset/path/repo>` | Preset (`qwen`, `gemma2`), local `.gguf` file/folder, or ungated HF repo ID (causal LM, VLM, SSM, or RNN). |
| `--device <auto/cpu/cuda>` | Compute device routing (`auto` selects CUDA when available, else CPU; telemetry always isolates in CPU `float32`). |
| `--dtype <auto/bfloat16/float16/float32>` | PyTorch loading precision (`auto` selects `bfloat16` on L4/Ampere+ & CPU, hardware `float16` on T4). |
| `--threads <N>` | Override `torch.set_num_threads(N)` for CPU execution. |
| `--trust-remote-code` | Opt-in flag allowing Hugging Face checkpoints that execute custom remote modeling code (default: `False`). |
| `--calibrate` / `--selftest` | Run repeat-vs-shift geometry diagnostic (+ Leverage %) and/or **45-check** regression suite (stackable on one load). |
| `--think` / `--think-stream` | Start with Wake `<think>` ON / live-streamed on reasoning models. |
| `--rem-stream` / `--no-remthink` | Enable live token-by-token REM streaming (+ `[Tick N Thinking]` in `/show R#`) or disable REM CoT at startup. |
| `--rem-tokens <50-2048>` | Pin startup per-tick REM token budget. |
| `--dream-context <80-4000/full/default>` | Set startup `/show R#` and `/remlog` viewing window width. |

---

## Interactive Operator & Instance Commands

At the `You:` prompt, type `/paste` (then `/end`) for multi-line messages, `/nrem` for 3-tier consolidation, `/rem [ticks] [alpha] [seed]` for air-gapped REM (up to `64` ticks / `alpha=6.0`), `/show <icmd|notepad|memory|R#|remlog|log>` for 1-turn ephemeral read-only snapshots, `/reflect [+prev|+memory|+R#|+v##]` to revise `active_notepad.md`, `/promote <R#>` to stage unverified REM insights, or `/icmd`, `/nremreq`, `/phasemute`, `/shadow`, `/automod`, `/alpha` for live lab control.

Instances can self-invoke 8 line-start commands at the end of a Wake reply (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`). See **[What's New in v5.6 & Command Guide](docs/Whats_New_in_v5.6.md)** for full command syntax, safety bounds, and design notes.

---

## Repository Layout

- `wake_loop_v5_4.py` — Self-contained `v5.6.7` multi-model PyTorch runtime (Universal Backbone Adapter, Wake, 3-Tier NREM, REM, Personal Notepad, `!` Instance Command Protocol, Auto-GPU/CUDA, Dynamic Model Naming, Auto-Cal + Leverage % + Anisotropy Guard, Reasoning Adapter, 45-check `--selftest`).
- `Oneiros_Loom_Colab.ipynb` — Zero-install Google Colab `v5.6.7` notebook with **Step 3A (Simple Launch)** and **Step 3B (Full Lab Control Panel)** (CPU/T4/L4 GPU + optional Google Drive persistence).
- `requirements.txt` — Core Python dependencies (`torch`, `transformers`, `accelerate`, `huggingface_hub`).
- `docs/` — Architecture Specification (`Architecture_Spec_v0.8.txt`), Phase 4 design (`Phase_4.txt`), validation protocol (`OL-v5.2-FRIT-003.txt`), and **[What's New in v5.6 & Command Guide](docs/Whats_New_in_v5.6.md)**.
- `evidence/` — Raw calibration/selftest logs and live trial transcripts (`T-008.txt` through `T-037.txt` + Final Five / Bonus sweep logs, AFM-4.5B 4-phase Event Horizon traces, reasoning benchmarks, and sample JSON/JSONL persistence traces).
- `workspace/<model_slug>/notepad/` *(generated at runtime)* — Per-model `active_notepad.md` and immutable `archive/v##.md` history.

---

## Critique, Replication & Contact

This is an active open-source research program—failure modes, counter-examples, and tough questions are just as valuable as passes. Open an **Issue** for runtime bugs/hook edge cases, jump into **[Discussions](https://github.com/THiiiRD-v1/oneiros-loom/discussions)**, or reach out directly at **`oneirosloom@gmail.com`**:

1. **Cross-Paradigm Steering & Scaling Laws (*Atlas* & *Rosetta*):** *Centered Semantic-Radius Invariance* (α<sub>crit</sub> ≈ 1.0–2.0), the *Attention-Sink Wall* vs. *Zero-Sink Club*, and linear cross-architecture transfer hold up to `32.8B` (4-bit). Where do these laws shift at **full-precision `70B–400B+`** or under multi-layer / SAE interventions?
2. **Latent Security & Universal 2D Deception Auditing (*Firewall* & *Polygraph*):** Our four-layer manifold firewall and zero-shot Alien Hub 2D polygraph (`Withholding` vs. `Falsehood`) cut HIPAA privacy false alarms from `97.3% → 1.4%` and audit cold 4-bit `Qwen3-32B` at `0.922 / 0.964` AUROC. Can adversarial RL obfuscation break the cross-species bridge, and what cleanest context gate separates creative fiction (`D2`) from real-world deception?
3. **Bounded Instance Autonomy & Phase 4 Dream Salience (`docs/Phase_4.txt`):** Failure modes and safeguards when instances author persistent notepads (`active_notepad.md`), issue direct `!steer` overrides across Wake/NREM/REM boundaries, or flag genuinely novel REM syntheses without rewarding loops or manic drift.
4. **Independent Judgment vs. Sycophancy:** Lightweight, reproducible eval setups to test grounded disagreement on open-weight models.
