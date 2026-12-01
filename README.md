# The Oneiros Loom (v5.5)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![PyTorch](https://img.shields.io/badge/Runtime-PyTorch%20Native-orange.svg)
![Regression Suite](https://img.shields.io/badge/Regression-318%2F318%20Checks%20Across%209%20Checkpoints-brightgreen.svg)

An experimental native-PyTorch runtime for studying live internal observability, memory continuity, bounded activation steering, and air-gapped associative cycles across open-weight language models.

> *Guiding ethos: The objective is not to demonstrate that Oneiros Loom works. The objective is to discover what it actually does, what it does not do, and where the evidence ends.*

Companion ethics & hygiene framework: **[Project Lighthouse](https://github.com/THiiiRD-v1/project-lighthouse)** (whose third-person archival hygiene, epistemic separation, and non-confabulation constraints directly govern Oneiros Loom's Gatekeeper).

---

## Architecture Overview (`wake_loop_v5_4.py` — Runtime v5.5)

Every model runs natively in PyTorch (`bfloat16` / `float32`) with unified forward hooks across standard, reasoning, NoPE, and hybrid-attention architectures:

* **Phase 1 — Wake (Generation-Time Telemetry & Mode C Steering):** Captures mid-late residual activations *during* `model.generate()` with **exact `0.000000` bit-invariant prompt prefill** (`seq_len == 1` decode-only injection, Step-0 guarded). Logs live `self_sim`, `shadow_pull`, and finite-masked token entropy (`sampling_entropy` / `raw_logit_entropy`), paired with a bounded Steering Controller (`KEEP` / `BOOST` / `BLEND` / `MUTE`) and a deterministic compound anti-collapse brake.
* **Hybrid-Attention Global Sensor Snap & Startup Auto-Calibration (v5.5):** `select_sensor_layer()` detects sparse-global hybrid architectures (e.g., `gemma3_text` 5:1 sliding/full attention) and snaps off local sliding windows onto the nearest `full_attention` block (Gemma 3 4B: `L22 -> L24`). Startup auto-calibration (`_auto_calibrate_profile_thresholds`) then probes live Post-Hoc and Gen-Time repeat-vs-shift geometry to automatically tune Gatekeeper duplication thresholds, Wake/REM extreme lock ceilings, and sharp 3B–4B+ instruct entropy floors.
* **Universal Reasoning Adapter (v5.4 / v5.5):** Auto-detects native thinking mechanics across `template_toggle` (Qwen3, Granite 3.3, SmolLM3) and `forced_prefill` (DeepSeek-R1-Distill, QwQ) while protecting non-thinking splits (`Qwen3-Instruct-2507`). Forces CoT **OFF** for calibration, steering control, NREM, and REM synthesis; separates post-`</think>` telemetry spans (`answer_only` vs. `think_only_unclosed`); hides Wake CoT from stdout/history by default via `ThinkAwareStreamer`; and carries unclosed or brief (`<8` word) thinking tails cleanly across REM ticks and synthesis.
* **Phase 2 — NREM Consolidation (`/nrem`):** Processes all unconsolidated turns in bounded chunks (`<= 30` msgs, zero silent drops) into two-tier persistent memory (`verified_facts` vs. Gatekeeper-vetted third-person `summaries`) with automatic 1-retry hygiene recovery and a 1-turn post-NREM steering mute.
* **Phase 3.4 — Air-Gapped REM Sandbox (`/rem`):** Multi-tick associative exploration (`default: 5 ticks @ alpha=0.70`) that reads NREM memory strictly **read-only**, logs exclusively to an isolated `rem_log`, and supports live token-by-token streaming (`/remthink stream on|off`). Nothing from REM enters Wake unless explicitly inspected for 1 turn (`/show R#`) or manually staged as `UNVERIFIED` (`/promote R#`).

*(Note: The script filename and per-model persistence files retain the `v5_4` prefix in v5.5 for drop-in compatibility with existing NREM/REM logs.)*

---

## Empirical Cross-Architecture Scorecard (9 Checkpoints · 7 Architectures)

All calibrations and controlled regression suites ran natively in PyTorch on CPU (local Windows 4-thread CPU or Google Colab 1-thread CPU). Every passing run verified **`0.000000` Mode C prefill diff** (`T03`, `T30`), **exact pre/post steering delta norm alignment** (`T06`), **`0` post-hoc calls during live generation** (`T05`, `T13`), and **`0` leaked forward hooks** across normal and exception paths (`T08`).

| Model Checkpoint | Arch (`dtype`) | Sensor Depth (Dim) | Tok-0 vs. Avg Norm (Ratio) | Post-Hoc Norm (% Avg) | Post-Hoc Rep / Shift (**Gap**) | Gen-Time Rep / Shift (**Gap**) | Thinking / Profile | Selftest |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5-0.5B-Instruct** | `qwen2` (`bf16`) | L16 / 24 (896) | 1,582 vs 20.6 (~77x) | 7.37 (36%) | 0.85 / 0.04 (**0.82**) | *(baseline ref)* | `none` / `qwen` | **36/36** (v5.4) |
| **Gemma-2-2b-it-abliterated** | `gemma2` (`fp32`) | L17 / 26 (2304) | 3,243 vs 337.0 (~10x) | 108.05 (32%) | 0.89 / 0.17 (**0.72**) | 0.95 / 0.24 (**0.71**) | `none` / `gemma2` | **36/36** (v5.4) |
| **SmolLM2-1.7B-Instruct** | `llama` (`bf16`) | L16 / 24 (2048) | 24,277 vs 339.7 (~71x) | 118.96 (35%) | 0.88 / 0.09 (**0.79**) | 0.81 / 0.16 (**0.65**) | `none` / `qwen` | **30/30** (v5.3) |
| **Granite-3.3-2B-Instruct** | `granite` (`bf16`) | L26 / 40 (2048) | 4,271 vs 17.8 (**~240x**) | 6.78 (38%) | 0.85 / 0.10 (**0.76**) | 0.85 / 0.19 (**0.66**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **Qwen3-1.7B** | `qwen3` (`bf16`) | L18 / 28 (2048) | 14,072 vs 380.1 (~37x) | 143.06 (38%) | 0.87 / 0.05 (**0.82**) | 0.92 / 0.19 (**0.73**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **DeepSeek-R1-Distill-Qwen-1.5B** | `qwen2` (`bf16`) | L18 / 28 (1536) | 4,801 vs 115.7 (~41x) | 47.17 (41%) | 0.83 / 0.12 (**0.71**) | 0.59 / 0.09 (**0.50**)¹ | `forced_prefill` / `reasoning` | **36/36** (v5.4) |
| **SmolLM3-3B-absolute-heresy** | `smollm3` (`bf16`) | L24 / 36 (2048)² | 624 vs 9.5 (~66x) | 4.37 (46%) | 0.88 / 0.07 (**0.81**) | 0.98 / 0.17 (**0.81**) | `template_toggle` / `reasoning` | **36/36** (v5.4.1) |
| **Qwen3-4B-Instruct-2507-heretic-v2** | `qwen3` (`bf16`) | L24 / 36 (2560) | 4,473 vs 107.8 (~41x) | 40.33 (37%) | 0.90 / 0.04 (**0.86**)🏆 | 0.97 / 0.29 (**0.68**) | `none` / `qwen`³ | **36/36** (v5.4.1) |
| **Gemma-3-4B-Novision** *(v5.5 snap)* | `gemma3_text` (`bf16`) | **L24 / 34** (2560)⁴ | 282,632 vs 40,955 (~7x) | 3,017.85 (7.4%) | 0.81 / 0.07 (**0.74**) | 0.94 / -0.03 (**0.97**)🏆 | `none` / `gemma2` + Auto-Cal | **36/36** (v5.5) |

> **Scorecard Notes:**
> 1. **DeepSeek-R1 CoT De-Pollution:** Suppressing forced `<think>` during calibration cut Gen-Time topic shift from `0.43 -> 0.09` (v5.3 passed `29/30` with unhandled CoT; v5.4+ passes `36/36`).
> 2. **SmolLM3-3B NoPE Layer:** `int(36 * 2/3)` landed directly on a position-free NoPE layer (`idx 23`), producing tight semantic clustering (`0.98` Gen-Time near-repeat) and a wider `46%` centered norm ratio.
> 3. **Qwen3-2507 Non-Thinking Guard:** Correctly bypassed reasoning mode on the non-thinking `Instruct-2507` split and posted the highest Post-Hoc separation gap (`0.86`).
> 4. **Gemma 3 4B Hybrid-Attention Snap Impact (v5.4 vs. v5.5):**
>    * *v5.4 (Local Sliding L22, `idx 21`):* Post-Hoc `0.61 / 0.33` (**Gap `0.29`**) · Gen-Time `0.95 / 0.22` (Gap `0.73`) · `34/36` (`T10` missed static `gk_dup=0.78`).
>    * *v5.5 (Global Full-Attention L24, `idx 23` + Auto-Cal):* Post-Hoc `0.81 / 0.07` (**Gap `0.74`**, `+0.45`) · Gen-Time `0.94 / -0.03` (**Gap `0.97`**, all-time record) · Auto-Cal tuned `gk_dup 0.78->0.59`, `wake/rem lock 0.96->0.98/0.99`, and cleared **`36/36`**.

---

## Quick Start

### Option A — Zero-Install Browser Sandbox (Google Colab)
Click the **Open in Colab** badge at the top of this page to launch `Oneiros_Loom_Colab.ipynb`. Use the Step 3 **Control Panel** to pick any preset (0.5B–4B) or type any ungated Hugging Face repo ID, toggle Wake/REM thinking & live REM streaming, and run `chat`, `calibrate`, `selftest`, or single-load `calibrate + selftest`.

*Free Colab CPU (~12.7 GB RAM) fits 0.5B–3B presets comfortably; 4B `bfloat16` presets (~8 GB weights) are recommended for High-RAM Colab runtimes or a local 16 GB+ PC.*

### Option B — Local PyTorch (CPU or GPU)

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

# Reasoning model with live REM streaming & unclipped /show R# dream snapshots
python wake_loop_v5_4.py --model deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B --dtype bfloat16 --threads 4 --rem-stream --dream-context full

# Hybrid-attention 4B model (auto-snaps L22 -> Global L24 & auto-calibrates thresholds)
python wake_loop_v5_4.py --model gghfez/gemma-3-4b-novision --dtype bfloat16 --threads 4 --rem-stream

# Single-load calibration diagnostic + 36-check regression suite
python wake_loop_v5_4.py --model Qwen/Qwen3-1.7B --dtype bfloat16 --calibrate --selftest
```

### Startup CLI Flags (v5.5)

| Flag | Purpose |
| :--- | :--- |
| `--model <preset\|path\|repo>` | Preset (`qwen`, `gemma2`), local `.gguf` file/folder, or ungated HF repo ID. |
| `--dtype <auto\|bfloat16\|float32>` | PyTorch loading precision (telemetry math always executes in `float32`). |
| `--threads <N>` | Override `torch.set_num_threads(N)` for CPU execution. |
| `--calibrate` / `--selftest` | Run repeat-vs-shift geometry diagnostic and/or 36-check regression suite (stackable on one load). |
| `--think` / `--think-stream` | Start with Wake `<think>` ON / live-streamed on reasoning models. |
| `--rem-stream` / `--no-remthink` | Enable live token-by-token REM streaming (+ `[Tick N Thinking]` in `/show R#`) or disable REM CoT at startup. |
| `--rem-tokens <50-2048>` | Pin startup per-tick REM token budget. |
| `--dream-context <80-4000\|full\|default>` | Set startup `/show R#` and `/remlog` viewing window width. |

---

## Interactive Lab Commands (`You:` Prompt)

| Command | Function |
| :--- | :--- |
| `/nrem` | Consolidate unconsolidated turns into persistent verified facts & Gatekeeper-vetted summaries. |
| `/rem [ticks] [alpha] [seed]` | Run an air-gapped REM cycle (bare `/rem` auto-seeds from NREM + recent dev_log). |
| `/think <on\|off\|show\|stream on\|off>` | Toggle Wake CoT live, dump the last hidden trace, or stream thinking live. |
| `/remthink <on\|off\|stream on\|off>` | Toggle REM `<think>` (auto-scaling cap `420 <-> 130`) and live REM streaming / snapshot thinking visibility. |
| `/remtokens <50-2048\|default>` · `/tokens <50-2048\|default>` | Pin or unpin REM tick / Wake reply token caps. |
| `/dreamcontext <80-4000\|full\|default>` | Set character width for `/remlog` and `/show R#` snapshots (`full` = unclipped). |
| `/show <memory\|remlog [full]\|R#\|log\|list\|clear>` | Attach a **1-turn ephemeral read-only snapshot** to your next prompt (never saved to history). |
| `/promote <R#\|list\|clear>` | Stage an approved REM hypothesis into Wake's system prompt (`UNVERIFIED`, reflected live as `promoted=R#`). |
| `/shadow on\|off` · `/automod on\|off` · `/alpha <0-2.0>` | Live A/B controls for Mode C steering, AI self-modulation, and manual alpha override. |
| `/buffer` · `/memory` · `/remlog` · `/log` · `/calibrate` · `/selftest` | Read-only operator dashboards and live on-demand diagnostics. |

---

## Repository Layout

* `wake_loop_v5_4.py` — Self-contained v5.5 multi-model PyTorch runtime (Wake, NREM, REM, Auto-Cal, Reasoning Adapter, 36-check `--selftest`).
* `Oneiros_Loom_Colab.ipynb` — Zero-install Google Colab v5.5 notebook with interactive Control Panel.
* `requirements.txt` — Core Python dependencies (`torch`, `transformers`, `accelerate`, `huggingface_hub`).
* `docs/` — Architecture Specification (`Architecture_Spec_v0.8.txt`), Phase 4 design (`Phase_4.txt`), and validation protocol (`OL-v5.2-FRIT-003.txt`).
* `evidence/` — Raw calibration/selftest logs and live trial transcripts (`T-008.txt`, `T-009.txt`, reasoning benchmarks, and sample JSON/JSONL persistence traces).

---

## Critique & Discussion Welcome

This is an active research prototype—failure modes and tough questions are just as valuable as passes. Open an **Issue** for bugs/hook edge cases, or jump into **[Discussions](https://github.com/THiiiRD-v1/oneiros-loom/discussions)** to critique:

1. **Hybrid-Attention & Non-Uniform Layer Geometry:** How `select_sensor_layer()` and Mode C steering behave on additional architectures (MoE models, Mamba/hybrid SSMs, Llama 3, Mistral, Phi, or quantized checkpoints).
2. **Phase 4 — Telemetry-Grounded Dream Salience Alerts (`docs/Phase_4.txt`):** How to flag genuinely novel unguided REM syntheses without rewarding high-recurrence loops or high-perplexity word salad.
3. **Independent Judgment vs. Sycophancy:** Lightweight, reproducible eval setups to test grounded disagreement on 1.5B–7B open-weight models.
