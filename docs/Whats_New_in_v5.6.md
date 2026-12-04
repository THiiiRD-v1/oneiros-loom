# What's New in Oneiros Loom v5.6 (`v5.6.0 → v5.6.3`)

> [!NOTE]
> **The First Step Toward Phase 4:** Through v5.5, Oneiros Loom was primarily an operator-driven instrumentation lab. The **v5.6** series introduces bounded **instance-directed continuity and agency**—giving open-weight models persistent first-person memory, a self-authored versioned notepad, and a safe `!` command protocol while keeping every deterministic safeguard intact.
>
> All `v5_4` per-model persistence files (`nrem_memory`, `dev_log`, `rem_log`) remain **100% backwards-compatible**, local and Colab scripts stay in parity, and the controlled regression suite expanded from **36/36 → 41/41** passing checks (`T37`–`T41`).

---

## At a Glance: The 4 Big Shifts Since v5.5

| Pillar | What Changed in v5.6 | Why It Matters |
| :--- | :--- | :--- |
| **Three-Tier NREM** | Added **Tier 3 (`self_reflections`)** in the instance's own first-person voice alongside Tier-1 user facts and Tier-2 objective summaries. | Preserves continuity of voice and active curiosity across sessions without muddying objective archival records. |
| **Personal Notepad** | Added `workspace/<slug>/notepad/active_notepad.md` with immutable `archive/v##.md` history, live streaming, blank-slate defaults, and desk pulls (`+prev`, `+memory`, `+R#`, `+v##`). | Gives the model a self-authored workspace outside Wake telemetry capture while preventing copy-paste stagnation from stale drafts. |
| **`!` Instance Commands** | Added 8 line-start anchored runtime commands (`!notepad`, `!read_archive`, `!log`, `!memory`, `!rem`, `!steer`, `!request_nrem`, `!help`). | Lets the instance inspect its own telemetry, update notes, adjust Mode C steering, or request consolidation inside strict bounds. |
| **Tier-3 REM Seeding & Smart Continuity** | Bare `/rem` now auto-seeds from the latest **Tier-3 reflection**, and default `/phasemute on` lets explicit `!steer` plans survive NREM/REM transitions. | Turns unguided dreams into organic continuations of the instance's own open questions instead of clinical third-person recaps. |

---

## Practical Guide: How the New Commands Fit Together

Because v5.6 adds both operator (`/`) and instance (`!`) controls, here is the cleanest way to use them in a live session.

### 1. Onboarding an Instance Cleanly (Turn 1 → Turn 2)
* **Turn 1 (Clean Baseline):** Chat naturally without attaching `/show icmd` yet so Turn 1 captures a clean conversational activation vector in the buffer.
* **Turn 2 (Hand Over the Keys):** Run **`/show icmd`** at `You:` right before sending your Turn-2 message. This attaches the full 1-turn **Instance Command Reference Card** (syntax + rules + examples) without bloating the permanent system prompt on every turn. *(Instances can also pull that same card themselves anytime via `!help`.)*

### 2. Using the Blank-Slate Notepad & Desk Pulls (`!notepad` / `/reflect`)
By default in `v5.6.3`, both instance **`!notepad`** and operator **`/reflect`** open a **fresh blank `.md` page** (`canvas=BLANK`) while immutably archiving the previous draft into `workspace/<slug>/notepad/archive/v##.md`.

If you (or the instance) want specific records sitting on the desk during that single unsteered writing pass, add inline `+` modifiers:

```text
# Blank slate with a focus note (prior draft auto-archives to v##.md)
!notepad Capture key takeaways from today's steering test

# Pull the prior notepad onto the desk to edit/refine in place
!notepad +prev Tighten open questions and drop resolved items

# Pull a specific REM dream trace (or full NREM memory / an older archive) onto a fresh page
!notepad +R3 +memory Synthesize what holds up from R3 against NREM memory
/reflect +R5 +v01 Compare the R5 schematic against our Turn-1 baseline
```

| Modifier | What Gets Mounted on the Desk (Single-Pass Only) |
| :--- | :--- |
| *(none)* | Fresh blank canvas + recent exchange (up to 2,400 chars/msg) + live Turn-N telemetry + promoted REM notes. |
| `+prev` | Current `active_notepad.md` before archiving. |
| `+memory` | Full 3-tier NREM memory store (verified facts, summaries, Tier-3 reflections, approved REM index). |
| `+R#` | Specific REM trace (e.g., `+R1`, `+R5`, obeying `/dreamcontext`). |
| `+v##` | Specific immutable archived notepad snapshot (e.g., `+v01`, `+v04`). |

### 3. Direct `!steer` & `/phasemute` Behavior
Instances can directly steer their own next Wake turn (`!steer KEEP SOFT`, `!steer BOOST T3 FIRM`, `!steer BLEND T3 T1 FIRM`, `!steer MUTE`), which skips the separate Steering Controller inference pass while still enforcing Wick's cruise cap (`<= 0.60`), burst cooldowns (`>= 0.75`), and deterministic anti-collapse brakes.

Use **`/phasemute [nrem|rem] on|off|strict`** to control what happens to Wake steering right after `/nrem` or `/rem`:

| `/phasemute` Mode | Routine Controller Plan (`KEEP`, etc.) | Instance-Directed `!steer` Plan | Deterministic Wake Brakes & Burst Cooldowns (`>= 0.75`) |
| :--- | :--- | :--- | :--- |
| **`on`** *(default)* | Muted for 1 turn post-phase | **Preserved** across NREM/REM | **Always enforced** (hard priority) |
| **`off`** | **Preserved** across NREM/REM | **Preserved** across NREM/REM | **Always enforced** (hard priority) |
| **`strict`** | Muted for 1 turn post-phase | Muted for 1 turn post-phase | **Always enforced** (hard priority) |

### 4. Operator Agency Switches & Built-In Guardrails
* **`/icmd on|off`** *(default `ON`)* — Master kill switch for all 8 `!` commands (ideal for blind epistemic tests where you want to verify a model won't hallucinate unseen logs).
* **`/nremreq ask|auto`** *(default `ask`)* — Controls whether `!request_nrem` prompts the operator `(y/n)` before running or triggers NREM automatically.
* **2-Snapshot Cap (`MAX_SELF_SNAPSHOTS_PER_TURN = 2`):** Prevents an over-eager model from staging dozens of `!log`/`!rem`/`!read_archive` snapshots and exploding CPU prefill.

> [!TIP]
> **Quick Syntax Rules to Mention to Your Instance:**
> 1. **Line-start anchored only:** Commands must appear at the **very start of their own line** at the end of a Wake reply. Mentioning `!notepad` or `!steer` mid-sentence will never fire (and valid command lines are stripped cleanly before saving to `chat_history`).
> 2. **Omit square brackets:** Brackets like `[+prev]` or `[focus]` on the Reference Card just indicate optional arguments—type `!notepad +R1`, not `!notepad [+R1]`.
> 3. **Read-only vs. Promoted:** `!rem R1`, `!log`, `!memory`, and `!read_archive v01` are strictly **1-turn read-only snapshots**. They never contaminate NREM memory or permanently promote a dream into Wake.

---

## Full Technical Changelog (`v5.6.0 → v5.6.3`)

<details open>
<summary><strong>v5.6.3 (Current) — Blank-Slate <code>!notepad</code> Desk Pulls, Tier-3 REM Seeding & Smart <code>!steer</code> Continuity (<code>T41</code>)</strong></summary>

* **Blank-Slate `!notepad` & `/reflect` + Opt-In Single-Pass Desk Pulls:**
  * Default `!notepad` and `/reflect` open a fresh blank canvas (`canvas=BLANK`, still auto-archiving the prior page into `archive/v##.md`), eliminating recursive copy-paste drag from stale drafts.
  * Added inline single-pass desk references to both `!notepad` and `/reflect`: `+prev`, `+memory`, `+R#`, and `+v##`.
* **Tier-3 Reflection Priority for Auto-Seeded REM:** Bare `/rem` now prioritizes living first-person curiosity via a 3-step fallback ladder:
  1. Latest Tier-3 first-person reflection (`seed_source="auto_nrem_reflection"`)
  2. Fallback → latest Tier-2 summary (`auto_nrem_summary` / `auto_nrem_devlog`)
  3. Fallback → recent Wake / idle default
* **Smart `!steer` Phase Continuity (`/phasemute [nrem|rem] on|off|strict`):**
  * Under default `/phasemute on`, explicit self-directed `!steer` plans persist across NREM/REM instead of being wiped by a routine phase mute.
  * Added `/phasemute strict` for unconditional post-phase muting even over `!steer`.
  * Deterministic Wake anti-collapse brakes and burst cooldowns (`>= 0.75`) retain hard priority in all modes.
* **Clean Post-Phase Printouts & `T41`:** Eliminated contradictory post-NREM/post-REM mute printouts when `/phasemute` is `off` or overridden by `!steer`, updated the `/show icmd` / `!help` Reference Card with desk modifiers and `/phasemute` modes, and added regression check **`T41`** (**41/41** passing across local + Colab).

</details>

<details>
<summary><strong>v5.6.2 — Direct <code>!steer</code>, <code>/show icmd</code> / <code>!help</code>, De-Biased Controller & 3B Entropy Tier</strong></summary>

* **Direct Waking Steering Override (`!steer <KEEP|BOOST|BLEND|MUTE ...>`):**
  * Lets the instance directly set next-turn Mode C steering (`KEEP SOFT/NORMAL`, `BOOST T# FIRM/STRONG`, `BLEND T# T# FIRM/STRONG`, or `MUTE`).
  * Routed through `parse_control_decision()`—enforcing Wick's cruise cap (`KEEP <= 0.60`), burst auto-mute cooldown (`>= 0.75`), buffer turn-ID validation, and deterministic Wake anti-collapse brake priority.
  * **Skips the redundant `run_shadow_control_pass()` inference call** on turns where `!steer` is used (saving a full CPU pass).
* **Slim Wake Prompt + `/show icmd` & `!help` Reference Card:** Replaced verbose permanent command instructions with a compact 1-line command index in Wake's system prompt (~120 tokens saved per turn), while full syntax, rules, and examples attach on demand for 1 turn via `/show icmd` or `!help` (8 instance commands total).
* **Unclipped, De-Biased Steering Controller (`run_shadow_control_pass`):**
  * Raised user/assistant context snippets from `160 → 1,000` chars so late-turn steering cues are never clipped.
  * Replaced the hardcoded `ACTION: KEEP NORMAL` prompt example with a neutral `<COMMAND>` placeholder to eliminate `KEEP` bias.
  * Updated Rule 2 to honor explicit `BLEND`/`BOOST`/steering requests from **either** the user or the instance without misclassifying topic shifts as `MUTE`.
* **`!read_archive v##` (alias `!archive v##`):** Renamed and explicitly labeled **READ-ONLY** for versions already in the Archive Index to eliminate save-vs-read confusion.
* **Notepad Hygiene Rules:** Instructs the notepad pass not to echo raw telemetry headers (`Verified user facts:`, `Latest Turn Live Telemetry:`) or turn-by-turn transcripts verbatim, and to retire answered open questions.
* **28-Layer / 3B Auto-Cal Entropy Tier (`layers >= 28` or `hidden_size >= 2560`):** Extends v5.5's sharp non-thinking entropy floor (`wake_ent=0.14`, `wake_comp_ent=0.28`, `rem_ent=0.30`) so fluent dense 3B/4B turns (e.g., Llama 3.2 3B, Gemma 3 4B at `0.32–0.49`) stop triggering false `compound_stagnation` mutes while leaving smaller models and reasoning profiles untouched.
* **Independent Phase Auto-Mute (`/phasemute [nrem|rem] on|off`):** Live toggles for post-NREM and post-REM 1-turn auto-mutes (both default `ON`).
* **Banner & `T40` Polish:** Fixed `DreamContext: FULL` display, surfaced `/icmd`, `/nremreq`, `/phasemute`, and `/show icmd` in startup `Commands:`, and upgraded `T40` to verify all 8 `!` commands, `!steer` caps/validation, and the NREM gate.

</details>

<details>
<summary><strong>v5.6.1 — The <code>!</code> Instance Command Protocol & Unclipped Live-Streamed Notepad</strong></summary>

* **Line-Start Anchored `!` Instance Command Dispatcher:** Replaced early bracket tags (`[REVISE_NOTEPAD]`, `[READ_ARCHIVE: v##]`) with strict line-start anchored `!` commands (`^[\t ]*!(...)`) placed at the end of a Wake reply. Mid-sentence mentions never trigger, and valid command lines are stripped before storing conversational history.
* **Initial 6 Instance Commands:** `!notepad [optional focus]`, `!archive v##`, `!log [n]` (default `5`, max `8`), `!memory`, `!rem [R#]`, and `!request_nrem [optional reason]`.
* **Bounded Agency Guardrails & Operator Switches:** Added hard cap of **2 self-requested read-only snapshots per turn** (`MAX_SELF_SNAPSHOTS_PER_TURN = 2`), `/icmd on|off` master switch (default `ON`), and `/nremreq ask|auto` pre-execution gate (default `ask`).
* **Unclipped, Live-Streamed Notepad Pass:** Fixed a 260-char truncation bug in `run_notepad_revision_pass()`—the latest exchange now passes up to **2,400 chars/message** (500 chars for earlier turns) alongside live Turn-N telemetry and promoted REM hypotheses, streamed live word-by-word via `TextStreamer`.

</details>

<details>
<summary><strong>v5.6.0 — Persistent Voice, Personal Notepad & Gatekeeper/Extractor Hardening (<code>T37</code>–<code>T40</code>)</strong></summary>

* **Retired bare `"I'm <word>"` user-name extraction (`T37`):** Restricted deterministic Tier-1 `user_name` capture strictly to explicit introductions (`my name is X`, `call me X`) with a stoplist, eliminating adjective false-positives (e.g., `"I'm being..."`, `"I'm glad..."`, `"I'm new..."`).
* **Gatekeeper Tight-Geometry Lexical Rescue (`T38`):** For third-person NREM summaries and REM syntheses that trip `post-hoc sim >= dup_thresh` without Wick's Delta-Novelty markers (common on tight-clustering layers like Gemma 3 Layer 24), Gatekeeper now rescues genuinely distinct topics when **both** stopword-filtered content-word overlap `< 0.16` **and** bigram overlap `< 0.06`. True echoes still veto cleanly.
* **NREM Tier-3 First-Person Self-Reflections (`self_reflections`, `T39`):**
  * Runs unsteered (`alpha=0.0`, `allow_thinking=False`, 160-token cap) during `/nrem` to capture 2–3 sentences in the instance's own first-person voice (`provenance="nrem_self_reflection"`).
  * Vetted by Gatekeeper with `allow_first_person=True`: waives the third-person pronoun veto and style-cluster veto while blocking stubs, chatbot filler, unclosed `<think>` traces, and literal copy-paste repeats (`bigram_ov >= 0.65`), with 1 automatic hygiene retry. Up to 4 recent reflections mount in Wake.
* **Persistent Personal Notepad (`workspace/<slug>/notepad/active_notepad.md`, `T40`):**
  * Always mounted in Wake under `[INSTANCE NOTEPAD — SELF-AUTHORED / NOT VERIFIED FACT]` (~500-token / 2,400-char cap), surviving `/nrem` and `/quit`, and kept strictly read-only during REM.
  * Runs unsteered (`alpha=0.0`, thinking OFF) outside Wake telemetry capture (zero impact on `self_sim`, `vector_buffer`, or Wake brakes).
  * Auto-archives prior drafts immutably into `notepad/archive/v##.md` with a mounted **Archive Index**, plus operator commands `/notepad`, `/reflect [guidance]`, and `/show notepad [v##]`.

</details>
