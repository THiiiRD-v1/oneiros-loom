# The Oneiros Loom (v5.6.5)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PyTorch](https://img.shields.io/badge/Runtime-PyTorch%20Native-orange.svg)](wake_loop_v5_4.py)
[![Regression Suite](https://img.shields.io/badge/Regression-799%2F799%20Checks%20Across%2020%20Checkpoints-brightgreen.svg)](evidence/)

An experimental native-PyTorch runtime for studying live internal observability, multi-session continuity, bounded activation steering, persistent self-authored notepads, and air-gapped associative cycles across open-weight language models.

> *Guiding ethos: The objective is not to demonstrate that Oneiros Loom works. The objective is to discover what it actually does, what it does not do, and where the evidence ends.*

Companion ethics & hygiene framework: **[Project Lighthouse](https://github.com/THiiiRD-v1/project-lighthouse)** (whose third-person archival hygiene, epistemic separation, and non-confabulation constraints directly govern Oneiros Loom's Gatekeeper).

---

## Architecture Overview (`wake_loop_v5_4.py` — Runtime `v5.6.5`)

Every model runs natively in PyTorch (`auto` / `bfloat16` / `float16` / `float32` on CPU or CUDA GPU) with unified forward hooks across dense Transformers, reasoning models, NoPE layers, hybrid-attention stacks, Post-Norm + QK-Norm, `ReLU²`, pure Sparse MoE, Liquid gated-convolution MoE, and hybrid Mamba-2 SSM architectures:

- **Phase 1 — Wake (Generation-Time Telemetry & Mode C Steering):** Captures mid-late residual activations *during* `model.generate()` with **exact `0.000000` bit-invariant prompt prefill** (`seq_len == 1` decode-only injection, Step-0 guarded). Logs live `self_sim`, `shadow_pull`, and finite-masked token entropy (`sampling_entropy` / `raw_logit_entropy`) strictly in CPU `float32` (preventing VRAM creep on GPU), paired with an unclipped, de-biased Steering Controller (`KEEP` / `BOOST` / `BLEND` / `MUTE`) and a deterministic compound anti-collapse brake.
- **Auto-GPU / CUDA Routing & Dynamic Model Identity (`v5.6.4–v5.6.5`):** `--device auto|cpu|cuda` automatically accelerates on NVIDIA GPUs (auto-selecting native `bfloat16` on L4/Ampere+ vs. hardware `float16` on T4) while falling back cleanly to CPU. Dynamic model-aware display name resolution (`infer_assistant_display_name()`) extracts the active model's identity from any HF repo ID, local GGUF, or `config.model_type` (`Hermes`, `OLMoE`, `Falcon`, `Granite`, `OLMo`, `AFM`, `LFM`, `Zamba`, `GLM`, etc.) without altering isolated `v5_4` persistence slugs.
- **Hybrid-Attention Global Sensor Snap & Startup Auto-Calibration (`v5.5–v5.6.2`):** `select_sensor_layer()` detects sparse-global hybrid architectures (e.g., `gemma3_text` 5:1 sliding/full attention) and snaps off local sliding windows onto the nearest `full_attention` block (Gemma 3 4B: `L22 -> L24`). Startup auto-calibration (`_auto_calibrate_profile_thresholds`) probes live Post-Hoc and Gen-Time repeat-vs-shift geometry to automatically tune Gatekeeper duplication thresholds, Wake/REM extreme lock ceilings, and sharp 28-layer / 3B+ entropy floors.
- **Universal Reasoning Adapter (`v5.4–v5.5`):** Auto-detects native thinking mechanics across `template_toggle` (Qwen3, Granite 3.3 / 4.2, SmolLM3) and `forced_prefill` (DeepSeek-R1-Distill, QwQ) while protecting non-thinking splits (`Qwen3-Instruct-2507`). Forces CoT **OFF** for calibration, steering control, NREM, notepad passes, and REM synthesis; separates post-`</think>` telemetry spans (`answer_only` vs. `think_only_unclosed`); hides Wake CoT from stdout/history by default via `ThinkAwareStreamer`; and carries unclosed or brief (<8 word) thinking tails cleanly across REM ticks and synthesis.
- **Phase 2 — Three-Tier NREM Consolidation (`/nrem`) (`v5.6`):** Processes all unconsolidated turns in bounded chunks (`<= 30` msgs, zero silent drops) into three persistent tiers: **Tier 1** `verified_facts` (explicit user introductions only), **Tier 2** Gatekeeper-vetted objective third-person summaries (with expanded Delta-Novelty Override, tight-geometry lexical rescue, and 1-retry hygiene recovery), and **Tier 3** first-person `self_reflections` written in the instance's own voice and mounted back into Wake.
- **Phase 3.4 — Air-Gapped REM Sandbox (`/rem`) (`v5.6.3`):** Multi-tick associative exploration (default: 5 ticks @ `alpha=0.70`, max 42) that reads NREM memory strictly **read-only**, auto-seeds bare `/rem` directly from the latest **Tier-3 first-person reflection** (falling back to Tier-2 summaries/logs), logs exclusively to an isolated `rem_log`, and supports live token-by-token streaming (`/remthink stream on|off`). Nothing from REM enters Wake unless explicitly inspected for 1 turn (`/show R#`) or manually staged as `UNVERIFIED` (`/promote R#`).
- **Persistent Personal Notepad (`active_notepad.md`) (`v5.6–v5.6.3`):** Always mounted in Wake under a self-authored banner and kept read-only in REM. Revisions run unsteered (`alpha=0.0`), stream live outside Wake telemetry capture, open on a **fresh blank canvas by default** (auto-archiving prior drafts immutably to `archive/v##.md`), and support single-pass desk references (`+prev`, `+memory`, `+R#`, `+v##`).
- **Bounded `!` Instance Command Protocol & `/paste` Mode (`v5.6.1–v5.6.4`):** Line-start anchored runtime commands (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`) placed at the end of Wake replies (with symmetric Markdown-wrapper tolerance on standalone lines; mid-sentence mentions ignored). Protected by a 2-snapshot/turn cap, slim 1-line Wake prompt paired with an on-demand 1-turn `/show icmd` Reference Card, direct `!steer` overrides (enforcing cruise caps `<= 0.60`, burst cooldowns `>= 0.75`, and Wake brake priority while skipping the redundant controller pass), live operator switches (`/icmd`, `/nremreq`, `/phasemute`), and multi-line `/paste` ... `/end` input.

*(Note: The script filename and per-model persistence files retain the `v5_4` prefix in `v5.6.5` for drop-in compatibility with existing NREM/REM logs and Google Drive workspaces.)*

---

## Empirical Cross-Architecture Scorecard (20 Checkpoints · 15 Architectures)

All calibrations and controlled regression suites ran natively in PyTorch on CPU (local Windows 4-thread CPU / Colab CPU) or CUDA GPU (Colab NVIDIA L4 / Tesla T4). Every passing run verified **`0.000000` Mode C prefill diff** (`T03`, `T30`), **exact pre/post steering delta norm alignment** (`T06`), **`0` post-hoc calls during live generation** (`T05`, `T13`), and **`0` leaked forward hooks** across normal and exception paths (`T08`).

| Model Checkpoint | Arch (`dtype`) | Sensor Depth (Dim) | Tok-0 vs. Avg Norm (Ratio) | Post-Hoc Norm (% Avg) | Post-Hoc Rep / Shift (**Gap**) | Gen-Time Rep / Shift (**Gap**) | Thinking / Profile | Selftest |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5-0.5B-Instruct** | `qwen2` (bf16) | L16 / 24 (896) | 1,582 vs 20.6 (~77x) | 7.37 (36%) | 0.85 / 0.04 (**0.82**) | *(baseline ref)* | `none` / `qwen` | **43/43** (v5.6.5) |
| **Gemma-2-2b-it-abliterated** | `gemma2` (fp32) | L17 / 26 (2304) | 3,243 vs 337.0 (~10x) | 108.05 (32%) | 0.89 / 0.17 (**0.72**) | 0.95 / 0.24 (**0.71**) | `none` / `gemma2` | **36/36** (v5.4) |
| **SmolLM2-1.7B-Instruct** | `llama` (bf16) | L16 / 24 (2048) | 24,277 vs 339.7 (~71x) | 118.96 (35%) | 0.88 / 0.09 (**0.79**) | 0.81 / 0.16 (**0.65**) | `none` / `qwen` | **30/30** (v5.3) |
| **Granite-3.3-2B-Instruct** | `granite` (bf16) | L26 / 40 (2048) | 4,271 vs 17.8 (~240x) | 6.78 (38%) | 0.85 / 0.10 (**0.76**) | 0.85 / 0.19 (**0.66**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **Qwen3-1.7B** | `qwen3` (bf16) | L18 / 28 (2048) | 14,072 vs 380.1 (~37x) | 143.06 (38%) | 0.87 / 0.05 (**0.82**) | 0.92 / 0.19 (**0.73**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **DeepSeek-R1-Distill-Qwen-1.5B** | `qwen2` (bf16) | L18 / 28 (1536) | 4,801 vs 115.7 (~41x) | 47.17 (41%) | 0.83 / 0.12 (**0.71**) | 0.59 / 0.09 (**0.50**)¹ | `forced_prefill` / `reasoning` | **36/36** (v5.4) |
| **SmolLM3-3B-absolute-heresy** | `smollm3` (bf16) | L24 / 36 (2048)² | 624 vs 9.5 (~66x) | 4.37 (46%) | 0.88 / 0.07 (**0.81**) | 0.98 / 0.17 (**0.81**) | `template_toggle` / `reasoning` | **36/36** (v5.4.1) |
| **Qwen3-4B-Instruct-2507-heretic-v2** | `qwen3` (bf16) | L24 / 36 (2560) | 4,473 vs 107.8 (~41x) | 40.33 (37%) | 0.90 / 0.04 (**0.86**)🥈 | 0.97 / 0.29 (**0.69**)³ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **Gemma-3-4B-Novision** *(v5.5 snap)* | `gemma3_text` (bf16) | **L24 / 34** (2560)⁴ | 282,632 vs 40,955 (~7x) | 3,017.85 (7.4%) | 0.81 / 0.07 (**0.74**) | 0.94 / -0.03 (**0.97**)🏆 | `none` / `gemma2` + Auto-Cal | **40/40** (v5.6) |
| **Llama-3.2-3B-Instruct-abliterated** | `llama` (bf16) | L18 / 28 (3072) | *(logged)* | *(gen norm 10.02)* | 0.90 / 0.09 (**0.81**) | 0.92 / 0.20 (**0.71**) | `none` / `qwen` + Auto-Cal | **40/40** (v5.6.1) |
| **Granite-4.2-3B** | `granite` (bf16) | L26 / 40 (2560) | 12,965 vs 22.1 (**~587x**)⁵ | 7.70 (35%) | 0.92 / 0.13 (**0.78**) | 0.95 / 0.23 (**0.72**) | `template_toggle` / `reasoning` + Auto-Cal | **41/41** (v5.6.3) |
| **Hermes-3-Llama-3.1-8B** | `llama` (bf16) | L21 / 32 (4096) | 517 vs 18.7 (~28x) | 8.11 (43%) | 0.91 / 0.07 (**0.84**) | 0.97 / 0.24 (**0.73**)⁶ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **OLMoE-1B-7B-0125-Instruct** | `olmoe` (bf16, **64-Exp MoE**) | L10 / 16 (2048) | 68.9 vs 1.6 (~43x) | 0.72 (45%) | 0.89 / 0.09 (**0.80**) | 0.75 / 0.17 (**0.58**)⁷ | `none` / `qwen` | **42/42** (v5.6.4, L4) |
| **Falcon-H1-7B-Instruct** | `falcon_h1` (bf16, **Mamba-2+Attn**) | L29 / 44 (3072) | 4,156 vs 278.0 (~15x) | 81.90 (29%) | 0.89 / 0.09 (**0.80**) | 0.98 / 0.31 (**0.67**)⁷ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **granite-4.0-h-tiny** | `granitemoehybrid` (bf16, **Mamba-2+Attn+MoE**) | L26 / 40 (1536) | 386.6 vs 10.1 (~38x) | 3.75 (37%) | 0.90 / 0.09 (**0.81**) | 0.95 / 0.11 (**0.84**)🥉⁷ | `none` / `qwen` + Auto-Cal | **42/42** (v5.6.4, L4) |
| **OLMo-2-1124-7B-Instruct** | `olmo2` (bf16, **Post-Norm+QK-Norm**) | L21 / 32 (4096) | **7.1 vs 25.1 (0.28x)** 🏆⁸ | 11.89 (47%) | 0.89 / 0.11 (**0.77**) | 0.93 / 0.23 (**0.70**)⁸ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **AFM-4.5B** | `arcee` (fp16, **`ReLU²`**) | L24 / 36 (2560) | 104.6 vs 42.0 (~2.5x) | 9.93 (24%) | -0.69 / 0.88 (**-1.57**)⁹ | 1.00 / 0.11 (**0.89**)🥈⁹ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, T4) |
| **LFM2-8B-A1B** | `lfm2_moe` (bf16, **Conv+Attn+MoE**) | L16 / 24 (2048) | 93.6 vs 8.0 (~12x) | 2.57 (32%) | 0.67 / -0.34 (**1.01**)🏆¹⁰ | 0.93 / 0.26 (**0.66**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **Zamba2-7B-Instruct-v2** | `zamba2` (bf16, **Shared-Attn+Mamba-2**) | **L54 / 81** (3584) | 637.2 vs 141.0 (~4.5x) | 59.74 (42%) | 0.86 / 0.15 (**0.71**) | 0.90 / 0.17 (**0.73**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |
| **glm-4-9b-chat-hf** | `glm` (bf16, **9.4B Dense**) | L26 / 40 (4096) | 113.2 vs 59.1 (~1.9x) | 13.64 (23%) | 0.68 / 0.07 (**0.60**) | 0.89 / 0.14 (**0.75**)¹⁰ | `none` / `qwen` + Auto-Cal | **43/43** (v5.6.5, L4) |

**Scorecard Notes:**
1. **DeepSeek-R1 CoT De-Pollution:** Suppressing forced `<think>` during calibration cut Gen-Time topic shift from `0.43 -> 0.09` (v5.3 passed 29/30 with unhandled CoT; v5.4+ passes 36/36).
2. **SmolLM3-3B NoPE Layer:** `int(36 * 2/3)` landed directly on a position-free NoPE layer (`idx 23`), producing tight semantic clustering (`0.98` Gen-Time near-repeat) and a wider `46%` centered norm ratio.
3. **Qwen3-2507 Non-Thinking Guard & L4 GPU Parity (`v5.6.4`):** Correctly bypassed reasoning mode on the non-thinking `Instruct-2507` split and posted the highest dense-Transformer Post-Hoc separation gap (`0.86`). Verified bit-identical geometry on Colab NVIDIA L4 (`0.86 / 0.69`, `0.000000` Mode C prefill diff, `42/42`) while accelerating calibration **22.4x** (`285.92s -> 12.74s`) and decode **17.6x** (`0.96 -> 16.94 tok/s`).
4. **Gemma 3 4B Hybrid-Attention Snap Impact (`v5.4` vs. `v5.5+`):**
  - *v5.4 (Local Sliding L22, `idx 21`):* Post-Hoc `0.61 / 0.33` (**Gap `0.29`**) · Gen-Time `0.95 / 0.22` (Gap `0.73`) · `34/36` (`T10` missed static `gk_dup=0.78`).
  - *v5.5+ (Global Full-Attention L24, `idx 23` + Auto-Cal):* Post-Hoc `0.81 / 0.07` (**Gap `0.74`**, `+0.45`) · Gen-Time `0.94 / -0.03` (**Gap `0.97`**, all-time record) · Auto-Cal tuned `gk_dup 0.78->0.59`, wake/rem lock `0.96->0.98/0.99`, and cleared **40/40** on v5.6.
5. **Granite 4.2 3B Attention-Sink & High-Alpha Endurance (`v5.6.3`):** Token-0 stripping neutralized a new all-time **~587x** attention sink (`12,964.5` vs. `22.1` avg token norm) with near-identical Post-Hoc/Gen-Time storm norms (`7.70` vs. `7.66`, `35%` of avg norm) at `1.04 tok/s` on 4-thread CPU, clearing **41/41** and sustaining 8/8 live REM ticks at `alpha=0.99` (7 consecutive `[DEEP-DIVE]`s, zero halts).
6. **Hermes-3-Llama-3.1-8B First 8B Run & 24-Tick REM Record (`v5.6.4`):** Cleared **42/42** on L4 (`15.49 tok/s`, `12.43s` cal) and completed a live **24/24-tick REM cycle at `alpha=1.04`** (triggered a textbook Tick-11 → Tick-12 `[MUTED PIVOT]` recovery from `0.93 -> 0.81`, sustained peak `samp_ent=1.75` without Wake bleed across `8,110` prompt tokens, and persisted multi-session memory across Google Drive).
7. **Exotic Architecture Gauntlet — Sparse MoE & Hybrid Mamba-2 SSM (`126/126`, zero code changes):**
  - **`OLMoE-1B-7B` (`olmoe`, 64-expert Sparse MoE):** Blazing **`27.69 tok/s`** on L4 (`6.88s` cal). Top-8 sparse expert routing kept Gen-Time near-repeat looser (`0.75`, `samp_ent=1.06`) while scaling `T06` cleanly at a tiny `0.66` centered norm (`0.8008` obs vs. `0.8000` exp).
  - **`Falcon-H1-7B` (`falcon_h1`, Parallel Mamba-2 + Attention):** Deep 44-layer hybrid SSM (`8.17 tok/s` on L4) showed ultra-sticky recurrent Gen-Time clustering (`0.98` repeat) while maintaining `0.000000` prefill invariance and exact `T06` steering (`37.49` obs vs. `37.62` exp).
  - **`granite-4.0-h-tiny` (`granitemoehybrid`, Sequential Mamba-2 + Attention + 64-Expert MoE):** Cleared **42/42** at **`9.92 tok/s`** and posted the **#3 highest Gen-Time separation gap overall (`0.84` = `0.95 / 0.11`, #1 among SSM/MoE hybrids)**, confirming unified Mode C hook precision across a **~4,500x** cross-architecture centered-norm range (`0.66` on OLMoE to `3,017.85` on Gemma 3 4B).
8. **OLMo-2-1124-7B Post-LayerNorm + QK-Norm Attention-Sink Erasure (`v5.6.5`):** First architecture in Oneiros Loom history with an **inverted Token-0 norm ratio (`0.28x` — `7.1` vs. `25.1` avg)**, confirming that Post-Norm + QK-Norm prevents Token-0 sink buildup while yielding a clean `47%` centered signal ratio (`16.17 tok/s` on L4, `43/43`). Stayed fully lucid under live Wake `BOOST(T1, FIRM=0.80)` (`raw_ent=1.69`, `samp_ent=0.53`, `overlap=0.02`) and executed autonomous `!notepad +prev` + `!request_nrem` consolidation.
9. **AFM-4.5B `ReLU²` Ultra-High-Alpha Endurance & Post-Hoc Anisotropy (`v5.6.5`, T4 + L4):** First `arcee` (`ReLU²`) checkpoint tested—cleared **43/43** on Tesla T4 `float16` (`21.67 tok/s`, `T06=0.7998` vs. `0.8000` exp), set the **#2 all-time Gen-Time separation gap (`0.89` = `1.00 / 0.11`)**, and became the **first model to clear the maxed-out `42 @ 2.0` REM challenge** (`42/42` ticks at `alpha=2.00`, `0` stagnation pivots, `raw_ent=1.82–2.82`, `overlap=0.00–0.12`, plus `131` earlier ticks across `R1`–`R6` up to `alpha=1.84`). Simultaneously uncovered an intrinsic `arcee` Post-Hoc prefill anisotropy (`Gap=-1.57` on short bare text and `sim=1.00` clustering on Gatekeeper summaries across both T4 `fp16` and L4 `bf16`), motivating an Auto-Cal Post-Hoc Anisotropy Guard in the next patch.
10. **L4 Boss-Fight Trio — Liquid Conv-MoE, 81-Layer Shared-Attention SSM & 9.4B Ceiling (`129/129`, `v5.6.5`):**
  - **`LFM2-8B-A1B` (`lfm2_moe`, Gated-Conv + Attention + MoE):** Screaming **`23.85 tok/s`** on L4 (`43/43`, `T06=1.0388` vs. `1.0357` exp); shattered the **all-time Post-Hoc separation record (`Gap=1.01` = `0.67 / -0.34`)** with Auto-Cal tuning `gk_dup 0.75 -> 0.45`.
  - **`Zamba2-7B-Instruct-v2` (`zamba2`, Shared-Weight Attention + Mamba-2):** Deepest stack hooked to date (**`81` layers, `L54` sensor**, `7.16 tok/s`, `43/43`, `0` leaked hooks); completed **`24/24` cold-start REM ticks at `alpha=1.24`** (`delta=111–137`, `0` stagnation pivots).
  - **`glm-4-9b-chat-hf` (`glm`, 9.4B Dense):** Verified the 9.4B dense ceiling on a single 24 GB L4 (`13.11 tok/s`, `43/43`, Auto-Cal `gk_dup 0.75 -> 0.50`, `T06=7.5577` vs. `7.5716` exp).

---

## Quick Start

### Option A — Zero-Install Browser Sandbox (Google Colab, CPU or GPU)
Click the **Open in Colab** badge at the top of this page to launch `Oneiros_Loom_Colab.ipynb`. Use the Step 3 **Control Panel** to pick any preset (`0.5B`–`9B`, including dense, reasoning, `ReLU²`, MoE, Liquid, and Mamba-2 hybrid checkpoints) or type any ungated Hugging Face repo ID, optionally toggle **Google Drive Persistence** (`MyDrive/OneirosLoom`) to retain memories/notepads across disconnects, and run `chat`, `calibrate`, `selftest` (`43/43`), or single-load `calibrate + selftest`.

*Hardware guide: Free Colab CPU (~12.7 GB RAM) fits 0.5B–3B presets; Colab T4 GPU (15 GB VRAM, auto-`float16`) comfortably runs 0.5B–4.5B; Colab L4 GPU (22.5 GB VRAM, auto-`bfloat16`) runs 4B–9.4B dense, MoE, Liquid, and hybrid Mamba-2 models at 7–28 tok/s.*

### Option B — Local PyTorch (CPU or CUDA GPU)
```bash
git clone [https://github.com/THiiiRD-v1/oneiros-loom.git](https://github.com/THiiiRD-v1/oneiros-loom.git)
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

# Hybrid-attention 4B model (auto-snaps L22 -> Global L24 & auto-calibrates thresholds)
python wake_loop_v5_4.py --model gghfez/gemma-3-4b-novision --dtype bfloat16 --threads 4 --rem-stream --dream-context full

# Single-load calibration diagnostic + 43-check regression suite (auto-selects CUDA if available)
python wake_loop_v5_4.py --model allenai/OLMoE-1B-7B-0125-Instruct --device auto --dtype auto --calibrate --selftest
```

### Startup CLI Flags (`v5.6.5`)
| Flag | Purpose |
| :--- | :--- |
| `--model <preset\|path\|repo>` | Preset (`qwen`, `gemma2`), local `.gguf` file/folder, or ungated HF repo ID. |
| `--device <auto\|cpu\|cuda>` | Compute device routing (`auto` selects CUDA when available, else CPU; telemetry always isolates in CPU `float32`). |
| `--dtype <auto\|bfloat16\|float16\|float32>` | PyTorch loading precision (`auto` selects `bfloat16` on L4/Ampere+ & CPU, hardware `float16` on T4). |
| `--threads <N>` | Override `torch.set_num_threads(N)` for CPU execution. |
| `--calibrate` / `--selftest` | Run repeat-vs-shift geometry diagnostic and/or **43-check** regression suite (stackable on one load). |
| `--think` / `--think-stream` | Start with Wake `<think>` ON / live-streamed on reasoning models. |
| `--rem-stream` / `--no-remthink` | Enable live token-by-token REM streaming (+ `[Tick N Thinking]` in `/show R#`) or disable REM CoT at startup. |
| `--rem-tokens <50-2048>` | Pin startup per-tick REM token budget. |
| `--dream-context <80-4000\|full\|default>` | Set startup `/show R#` and `/remlog` viewing window width. |

---

## Interactive Operator & Instance Commands

At the `You:` prompt, type `/paste` (then `/end`) for multi-line messages, `/nrem` for 3-tier consolidation, `/rem [ticks] [alpha] [seed]` for air-gapped REM, `/show <icmd|notepad|memory|R#|remlog|log>` for 1-turn ephemeral read-only snapshots, `/reflect [+prev|+memory|+R#|+v##]` to revise `active_notepad.md`, `/promote <R#>` to stage unverified REM insights, or `/icmd`, `/nremreq`, `/phasemute`, `/shadow`, `/automod`, `/alpha` for live lab control.

Instances can self-invoke 8 line-start commands at the end of a Wake reply (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`). See **[What's New in v5.6 & Command Guide](docs/Whats_New_in_v5.6.md)** for full command syntax, safety bounds, and design notes.

---

## Repository Layout
- `wake_loop_v5_4.py` — Self-contained `v5.6.5` multi-model PyTorch runtime (Wake, 3-Tier NREM, REM, Personal Notepad, `!` Instance Command Protocol, Auto-GPU/CUDA, Dynamic Model Naming, Auto-Cal, Reasoning Adapter, 43-check `--selftest`).
- `Oneiros_Loom_Colab.ipynb` — Zero-install Google Colab `v5.6.5` notebook with interactive Control Panel (CPU/T4/L4 GPU + optional Google Drive persistence).
- `requirements.txt` — Core Python dependencies (`torch`, `transformers`, `accelerate`, `huggingface_hub`).
- `docs/` — Architecture Specification (`Architecture_Spec_v0.8.txt`), Phase 4 design (`Phase_4.txt`), validation protocol (`OL-v5.2-FRIT-003.txt`), and **[What's New in v5.6 & Command Guide](docs/Whats_New_in_v5.6.md)**.
- `evidence/` — Raw calibration/selftest logs and live trial transcripts (`T-008.txt`, `T-009.txt`, `T-028.txt`, `T-032.txt`, `T-033.txt`, reasoning benchmarks, exotic MoE/Mamba-2/Liquid/`ReLU²` gauntlet logs, and sample JSON/JSONL persistence traces).
- `workspace/<model_slug>/notepad/` *(generated at runtime)* — Per-model `active_notepad.md` and immutable `archive/v##.md` history.

---

## Critique & Discussion Welcome
This is an active research prototype—failure modes and tough questions are just as valuable as passes. Open an **Issue** for bugs/hook edge cases, or jump into **[Discussions](https://github.com/THiiiRD-v1/oneiros-loom/discussions)** to critique:
1. **Non-Uniform Geometry, `ReLU²` Anisotropy & Hybrid SSM/MoE Steering:** Across 15 architectures (`olmoe`, `falcon_h1`, `granitemoehybrid`, `olmo2`, `arcee`, `lfm2_moe`, `zamba2`, `glm`), all pass `42–43/43` out of the box—yet `arcee` (`ReLU²`) showed maxed-out `42 @ 2.0` Gen-Time stability alongside collapsed Post-Hoc cosines (`-1.57` / `1.00`). How does `ReLU²` anisotropy generalize across other families (`nemotron` / `nemotron_h`), and how does high-alpha steering interact with recurrent SSM state persistence and sparse router flips?
2. **Bounded Instance Autonomy & Self-Directed Steering:** Failure modes and safeguards when instances author persistent notepads (`active_notepad.md`) and issue direct `!steer` overrides across Wake/NREM/REM boundaries.
3. **Phase 4 — Telemetry-Grounded Dream Salience Alerts (`docs/Phase_4.txt`):** How to flag genuinely novel unguided REM syntheses without rewarding high-recurrence loops, manic high-entropy drift, or low-temp synthesis over-sanitization.
4. **Independent Judgment vs. Sycophancy:** Lightweight, reproducible eval setups to test grounded disagreement on 1.5B–9B open-weight models.
