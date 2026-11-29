# The Oneiros Loom

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]([https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb](https://colab.research.google.com/github/THiiiRD-v1/oneiros-loom/blob/main/Oneiros_Loom_Colab.ipynb))

**Oneiros Loom** is an experimental, open-weight PyTorch runtime for studying live internal observability, memory continuity, bounded activation steering, and air-gapped exploratory cycles across transformer language models.

> *Guiding ethos: The objective is not to demonstrate that Oneiros Loom works. The objective is to discover what it actually does, what it does not do, and where the evidence ends.*

Related project: **[Project Lighthouse](https://github.com/THiiiRD-v1/project-lighthouse)** (companion framework informing the Loom's Gatekeeper and boundary hygiene).

---

## Core Architecture (`wake_loop_v5_4.py`)

Every model runs natively in PyTorch (both Hugging Face checkpoints and local `.gguf` files via `transformers`) so read-only telemetry hooks and Mode C steering hooks attach identically at ~2/3 layer depth (`int(num_hidden_layers * 2 / 3)`):

* **Native Introspection (Single-Pass Generation-Time Capture):** Captures pre- and post-steering intermediate residual activations directly inside `model.generate()` with zero silent post-hoc fallbacks (`posthoc_calls == 0`), Token-0 attention-sink neutralization, dual baseline centering, and post-`</think>` telemetry span separation (`answer_only` vs. `think_only_unclosed`).
* **Mode C Gen-Only Steering & Compound Safety Rails:** Residual steering injects strictly during decode steps (`seq_len == 1`), keeping prompt prefill bit-invariant (`max_abs_diff = 0.000000`). A bounded post-turn Steering Controller (`KEEP` cruise cap `<= 0.60`; single-turn `BOOST`/`BLEND` bursts at `0.80`/`1.20` with mandatory 1-turn cooldown) runs underneath a deterministic Wake Compound Stagnation Brake.
* **Chunked Two-Tier NREM Consolidation (`/nrem`):** Consolidates unconsolidated history in `<= 30`-message chunks into `verified_facts` (`user_verbatim`) and Gatekeeper-vetted third-person `summaries` (`nrem_summary` / `nrem_summary_updated`) with automatic 1-retry hygiene recovery.
* **Air-Gapped REM Sandbox (`/rem`):** Runs bounded multi-tick associative cycles reading NREM memory and logs strictly read-only, writing exclusively to an isolated `rem_log` (`provenance="rem_experimental"`). Nothing enters Wake unless inspected via 1-turn ephemeral `/show` snapshots or staged explicitly via session-scoped `/promote <R#>`.
* **Universal Reasoning Adapter (v5.4):** Auto-detects `none`, `template_toggle` (Qwen3 `enable_thinking`, Granite 3.3 `thinking`), and `forced_prefill` (DeepSeek-R1-Distill, QwQ), routing CoT OFF for calibration/controller/NREM/synthesis, ON for REM ticks, and user-toggled for Wake (`/think on|off|show|stream`).

---

## Cross-Architecture Empirical Scorecard (`v5.4` — 180/180 Regression Sweep)

All calibrations and 36-check automated regression suites (`--calibrate` and `--selftest`) were executed natively on CPU across six transformer families, revealing **Universal Norm-Ratio Invariance** (~32%–41% centered topic norm relative to average token norm across a 21x raw norm spread) and neutralizing Token-0 attention sinks up to ~240x:

| Model (Arch) | Sensor Depth | Token-0 vs. Avg Norm | Post-Hoc Gap | Gen-Time Gap | Mode / Profile | `--selftest` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Qwen/Qwen2.5-0.5B-Instruct` (`qwen2`) | L16 / 24 | 1582 vs. 20.6 (~77x) | 0.82 | baseline ref | `none` / `qwen` | **36/36** |
| `gemma-2-2b-it-abliterated` (`gemma2`) | L17 / 26 | 3243 vs. 337.0 (~10x) | 0.72 | 0.71 | `none` / `gemma2` | **36/36** |
| `HuggingFaceTB/SmolLM2-1.7B-Instruct` (`llama`) | L16 / 24 | 24277 vs. 339.7 (~71x) | 0.79 | 0.65 | `none` / `qwen` | 30/30 (v5.3) |
| `ibm-granite/granite-3.3-2b-instruct` (`granite`) | L26 / 40 | 4271 vs. 17.8 (~240x) | 0.76 | 0.66 | `template_toggle` / `reasoning` | **36/36** |
| `Qwen/Qwen3-1.7B` (`qwen3`) | L18 / 28 | 14072 vs. 380.1 (~37x) | 0.82 | 0.73 | `template_toggle` / `reasoning` | **36/36** |
| `deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B` (`qwen2`) | L18 / 28 | 4801 vs. 115.7 (~41x) | 0.71 | 0.50 | `forced_prefill` / `reasoning` | **36/36** |

---

## Quick Start

### Option A: Zero-Install Browser Sandbox (Google Colab)
Click the **Open In Colab** badge at the top of this page to run `wake_loop_v5_4.py` on free Colab CPU with zero local setup.

### Option B: Run Locally (Python 3.10+)
```bash
python -m venv venv
# Windows PowerShell: .\venv\Scripts\Activate.ps1
# macOS / Linux:      source venv/bin/activate
pip install -r requirements.txt

# 1. Verify hooks, Mode C prefill invariance, and REM isolation (36 checks)
python wake_loop_v5_4.py --model qwen --selftest

# 2. Launch interactive loop (default: Qwen2.5-0.5B-Instruct)
python wake_loop_v5_4.py --model qwen --threads 4

# 3. Or run any ungated Hugging Face model or local .gguf file
python wake_loop_v5_4.py --model "Qwen/Qwen3-1.7B" --dtype bfloat16 --threads 4
python wake_loop_v5_4.py --model /path/to/your_model.gguf --dtype float32 --threads 4
```

### Key Interactive Commands
* `/nrem` — Run chunked two-tier NREM consolidation.
* `/rem [ticks] [alpha] [seed]` — Run an air-gapped REM cycle (use `/remtokens <n>` to adjust reasoning tick budget).
* `/show <memory|remlog|remlog full|R#|log>` — Attach a 1-turn read-only log snapshot to the next Wake turn.
* `/promote <R#|list|clear>` — Stage an approved REM hypothesis into Wake context (`UNVERIFIED`, reflected live as `promoted=` in `[INTERNAL_STATE]`).
* `/think <on|off|show|stream on|off>` — Toggle Wake CoT, inspect the last hidden trace, or stream thinking live.
* `/calibrate` · `/selftest` · `/shadow on|off` · `/automod on|off` · `/alpha <0-2.0>` · `/history <2-40>` · `/dreamcontext <80-4000|full|default>` · `/quit`

---

## Documentation & Empirical Evidence
* `docs/Architecture_Spec_v0.8.txt` — Master architectural specification (Phases 1–9, 6-family empirical record, Phase 4 synopsis).
* `docs/Phase_4.txt` — Detailed specification for **Phase 4: AI-Directed Development** (Dream REM vs. Focused REM, Dream Salience Alert, 4 orthogonal dimensions, independent judgment & constructive disagreement).
* `docs/OL-v5.2-FRIT-003.txt` — 40-step controlled validation protocol.
* `evidence/` — Full raw trial transcripts (`T-008.txt`, `T-009.txt`), reasoning calibration/selftest logs, and sample JSON/JSONL telemetry schemas.

---

## Critique & Discussion Welcome
This is an active research prototype. Bug reports, PyTorch/telemetry edge cases, and architectural critiques are welcome in **Issues** and **Discussions**—especially around:
1. Mode C steering dynamics and cross-architecture layer-depth sensitivity.
2. Telemetry-grounded **Dream Salience Alert** indicators without recurrence bias (Phase 4 Stage 3).
3. Evaluating genuine independent judgment vs. sycophancy or contrarian roleplay at small/mid parameter scales.
