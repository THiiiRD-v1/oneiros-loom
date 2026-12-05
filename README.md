# The Oneiros Loom (v5.6.4)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![PyTorch](https://img.shields.io/badge/Runtime-PyTorch%20Native%20(CPU%20%2F%20CUDA)-orange.svg)
![Regression Suite](https://img.shields.io/badge/Regression-415%2F415%20Checks%20Across%2011%20Checkpoints-brightgreen.svg)

An experimental native-PyTorch runtime for studying live internal observability, multi-session continuity, bounded activation steering, persistent self-authored notepads, and air-gapped associative cycles across open-weight language models.

> *Guiding ethos: The objective is not to demonstrate that Oneiros Loom works. The objective is to discover what it actually does, what it does not do, and where the evidence ends.*

Companion ethics & hygiene framework: **[Project Lighthouse](https://github.com/THiiiRD-v1/project-lighthouse)** (whose third-person archival hygiene, epistemic separation, and non-confabulation constraints directly govern Oneiros Loom's Gatekeeper).

---

## Architecture Overview (`wake_loop_v5_4.py` — Runtime v5.6.4)

Every model runs natively in PyTorch (`bfloat16` / `float16` / `float32`, CPU or CUDA GPU) with unified forward hooks across standard, reasoning, NoPE, and hybrid-attention architectures:

- **Auto-GPU / CUDA Acceleration (New in v5.6.4):** Automatically detects NVIDIA GPUs via `--device auto|cpu|cuda` (Colab **T4 / L4 / A100** or local CUDA GPUs) and falls back cleanly to CPU when no GPU is present. In `--dtype auto` mode, it automatically selects native `bfloat16` on L4/Ampere+ GPUs, hardware `float16` on T4 GPUs, and RAM-safe `bfloat16` on CPU—while keeping all captured telemetry activations, vector buffers, and cosine math isolated in CPU `float32` (zero VRAM creep, exact `0.000000` Mode C prefill invariance verified on live CUDA).
- **Phase 1 — Wake (Generation-Time Telemetry & Mode C Steering):** Captures mid-late residual activations *during* `model.generate()` with **exact `0.000000` bit-invariant prompt prefill** (`seq_len == 1` decode-only injection, Step-0 guarded). Logs live `self_sim`, `shadow_pull`, and finite-masked token entropy (`sampling_entropy` / `raw_logit_entropy`), paired with an unclipped, de-biased Steering Controller (`1,000`-char context snippets, neutral action template, honoring explicit `KEEP` / `BOOST` / `BLEND` / `MUTE` requests from either user or instance) and a deterministic compound anti-collapse brake.
- **Hybrid-Attention Global Sensor Snap & Startup Auto-Calibration (v5.5 / v5.6.2):** `select_sensor_layer()` detects sparse-global hybrid architectures (e.g., `gemma3_text` 5:1 sliding/full attention) and snaps off local sliding windows onto the nearest `full_attention` block (Gemma 3 4B: `L22 -> L24`). Startup auto-calibration (`_auto_calibrate_profile_thresholds`) probes live Post-Hoc and Gen-Time repeat-vs-shift geometry to tune Gatekeeper duplication thresholds, Wake/REM extreme lock ceilings, and sharp 28-layer / 3B–4B+ non-thinking entropy floors (`0.14` / `0.28` / `0.30`).
- **Universal Reasoning Adapter (v5.4 / v5.5):** Auto-detects native thinking mechanics across `template_toggle` (Qwen3, Granite 3.3 / 4.2, SmolLM3) and `forced_prefill` (DeepSeek-R1-Distill, QwQ) while protecting non-thinking splits (`Qwen3-Instruct-2507`). Forces CoT **OFF** for calibration, steering control, NREM, notepad passes, and REM synthesis; separates post-`</think>` telemetry spans (`answer_only` vs. `think_only_unclosed`); hides Wake CoT from stdout/history by default via `ThinkAwareStreamer`; and carries unclosed or brief (`<8` word) thinking tails cleanly across REM ticks and synthesis.
- **Phase 2 — Three-Tier NREM Consolidation (`/nrem`) (v5.6):** Processes all unconsolidated turns in bounded chunks (`<= 30` msgs, zero silent drops) into three-tier persistent memory:
  1. **Tier 1 (`verified_facts`):** Deterministic `user_verbatim` facts restricted to explicit introductions (`my name is...`, `call me...`—bare `"I'm <word>"` retired).
  2. **Tier 2 (`summaries`):** Objective third-person archival summaries vetted by Gatekeeper with Delta-Novelty Override, **tight-geometry lexical rescue** (approving genuinely distinct topics when `content_ov < 0.16` and `bigram_ov < 0.06` on tight-clustering layers), and automatic 1-retry hygiene recovery.
  3. **Tier 3 (`self_reflections`):** Unsteered first-person reflections (`provenance="nrem_self_reflection"`) vetted with `allow_first_person=True` (copy-paste guarded at `bigram_ov >= 0.65`) and mounted back into Wake so instances retain continuity in their own voice across sessions.
- **Phase 3.4 — Air-Gapped REM Sandbox (`/rem`) (v5.5 / v5.6.3):** Multi-tick associative exploration (`default: 5 ticks @ alpha=0.70`) that reads NREM memory strictly **read-only**, prioritizes the latest **Tier-3 first-person reflection** for bare `/rem` auto-seeding (`auto_nrem_reflection`, with Tier-2 summary/devlog fallback), supports live token-by-token streaming (`/remthink stream on|off`), and logs exclusively to an isolated `rem_log`. Nothing from REM enters Wake unless explicitly inspected for 1 turn (`/show R#`) or manually staged as `UNVERIFIED` (`/promote R#`).
- **Persistent Personal Notepad (`active_notepad.md`) (v5.6–v5.6.3):** Per-model self-authored Markdown page (`workspace/<slug>/notepad/active_notepad.md`, ~500-token / 2,400-char cap) always mounted in Wake under an explicit non-verified banner and kept read-only in REM. Revisions run unsteered (`alpha=0.0`, thinking OFF) and stream live completely outside Wake telemetry capture, open on a **fresh blank canvas by default** (`canvas=BLANK`, immutably archiving prior drafts to `archive/v##.md`), and support single-pass desk references (`+prev`, `+memory`, `+R#`, `+v##`).
- **Bounded `!` Instance Command Protocol & `/paste` Multi-Line Mode (v5.6.1–v5.6.4):** Line-start anchored runtime commands (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`) placed at the end of Wake replies—tolerating standalone Markdown-wrapped command lines (e.g., **`!steer ...`**) while still ignoring mid-sentence mentions. Protected by a 2-snapshot/turn cap, slim 1-line Wake prompt paired with an on-demand 1-turn `/show icmd` Reference Card, direct `!steer` overrides (enforcing cruise caps `<= 0.60`, burst cooldowns `>= 0.75`, and Wake brake priority while skipping the redundant controller pass), live operator switches (`/icmd`, `/nremreq`, `/phasemute`), and `/paste` ... `/end` multi-line prompt support.

*(Note: The script filename and per-model persistence files retain the `v5_4` prefix in v5.6.4 for drop-in compatibility with existing NREM/REM logs.)*

---

## Empirical Cross-Architecture Scorecard (11 Checkpoints · 7 Architectures)

Calibrations and controlled regression suites ran natively in PyTorch on CPU (local Windows 4-thread CPU or Google Colab CPU) and CUDA GPU (Colab NVIDIA L4 in v5.6.4). Every passing run verified **`0.000000` Mode C prefill diff** (`T03`, `T30`), **exact pre/post steering delta norm alignment** (`T06`), **`0` post-hoc calls during live generation** (`T05`, `T13`), and **`0` leaked forward hooks** across normal and exception paths (`T08`).

| Model Checkpoint | Arch (`dtype`) | Sensor Depth (Dim) | Tok-0 vs. Avg Norm (Ratio) | Post-Hoc Norm (% Avg) | Post-Hoc Rep / Shift (**Gap**) | Gen-Time Rep / Shift (**Gap**) | Thinking / Profile | Selftest |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5-0.5B-Instruct** | `qwen2` (`bf16`) | L16 / 24 (896) | 1,582 vs 20.6 (~77x) | 7.37 (36%) | 0.85 / 0.04 (**0.82**) | *(baseline ref)* | `none` / `qwen` | **42/42** (v5.6.4, CPU) |
| **Gemma-2-2b-it-abliterated** | `gemma2` (`fp32`) | L17 / 26 (2304) | 3,243 vs 337.0 (~10x) | 108.05 (32%) | 0.89 / 0.17 (**0.72**) | 0.95 / 0.24 (**0.71**) | `none` / `gemma2` | **36/36** (v5.4) |
| **SmolLM2-1.7B-Instruct** | `llama` (`bf16`) | L16 / 24 (2048) | 24,277 vs 339.7 (~71x) | 118.96 (35%) | 0.88 / 0.09 (**0.79**) | 0.81 / 0.16 (**0.65**) | `none` / `qwen` | **30/30** (v5.3) |
| **Granite-3.3-2B-Instruct** | `granite` (`bf16`) | L26 / 40 (2048) | 4,271 vs 17.8 (~240x) | 6.78 (38%) | 0.85 / 0.10 (**0.76**) | 0.85 / 0.19 (**0.66**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **Qwen3-1.7B** | `qwen3` (`bf16`) | L18 / 28 (2048) | 14,072 vs 380.1 (~37x) | 143.06 (38%) | 0.87 / 0.05 (**0.82**) | 0.92 / 0.19 (**0.73**) | `template_toggle` / `reasoning` | **36/36** (v5.4) |
| **DeepSeek-R1-Distill-Qwen-1.5B** | `qwen2` (`bf16`) | L18 / 28 (1536) | 4,801 vs 115.7 (~41x) | 47.17 (41%) | 0.83 / 0.12 (**0.71**) | 0.59 / 0.09 (**0.50**)¹ | `forced_prefill
