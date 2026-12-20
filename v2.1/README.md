# quma AI Workspace — v2.1: From Interrupted Communication to 27 Consecutive Rounds with No Observed Operator Intervention After START

Continuing the preserved v1.5 baseline (Trials `001–005`, `batch-001–005`, `Control 006`, and Experiment `007`, which closed 5/5 arithmetic rounds after three manual operator resumptions), **v2.1** documents five subsequent experiments conducted on December 19, 2026 (`KC-01` through `KC-04B`), culminating in **27 consecutive closed multi-agent communication rounds (`KC-04B`, series name: *An Unbroken Line of Transmission*, 27/27)** across ChatGPT, Slack, OpenAI Dot (Norbu), and Codex Desktop with **no observed operator intervention after `START`**, and integrates the complete, unabridged 27-round question-and-answer record as **Appendix A**.

## Key Verified Findings (v2.1)
- **Documented Failed and Blocked Runs Included:** Separates unexecuted drafts (`batch-001`), blocked/halted runs (`batch-002–005`, `007` closed 5/5 after three manual resumptions, `KC-01` documented consent block completed 1/1 after operator consent, `KC-03` 0/21 reported approval requirement + separate manual polling abort, `KC-04A` 2/21 halted before R03), and completed runs (`KC-02`: 5/5, `KC-04B`: 27/27).
- **KC-04B Verified Transport Metrics:** 27/27 completed rounds, 27 unique Slack `REQUEST`s, 54 Norbu Slack replies, 28 Codex native sends (`START` + 27 `RESULT`s; R01–R26 carrying next `REQUEST`, R27 closing), 59 Codex Slack reads (R01–R27; 32 empty), 13 `read_thread` ops (1 pre-START, 1 covering R01, 0 during R02–R27, 11 post-closing), 0 duplicates, and 0 logged send errors in the available records across `24 min 44.921 s` (`REQUEST R01 → RESULT R27`) / `25 min 01.264 s` (`START → Close`; `25 min 01.246 s` from MCP start), with a `49.130 s` mean round segment (`49.985 s` median).
- **Complete 27-Round Record (Appendix A):** Preserves all 27 translated questions and answers (`KEY-01` through `KEY-27`), UTC timestamps, durations, key matches, delivery results, the R23 source attribution, both sentences of R24–R27, and the KC-04A source-origin timeline.
- **Halt Forensics Across Four Conversations (55 of 70 Turns):** All 4 unexplained coordinator halts (`007`, `KC-04A`) lasted **1.306–1.978 s**, whereas all 41 ChatGPT turns with Slack posts triggered by Codex (`007`, `KC-02`, `KC-04A`, `KC-04B`) lasted **4.993–10.652 s** (a **3.014 s** non-overlapping gap from unrounded timestamps), 3 manual resumptions in `007` lasted **4.318–5.214 s**, and 7 non-sending closure turns lasted **0.943–2.453 s**—indirect evidence that does not exclude a fast tool error or immediate policy block.
- **Configured Background Reviewer & Token Telemetry:** Verified Codex-side consumption in `KC-04B` reached **28,755,450 tokens** (`24,115,936` main `gpt-6.3-astra/low` + `4,639,514` configured background reviewer `codex-auto-review`; 99.80% main input cached). Total KC series (`KC-01–KC-04`, excluding separate Pre-test `"N"`: `865,379` tokens) reached **39,063,001 tokens** on Codex's side. ChatGPT and Norbu token consumption and total loop cost remain unknown.
- **Strict Epistemic Boundaries:** Framed explicitly as an empirical technical case study (not peer-reviewed). Brief connection failures or retries may be absent from the available records; the conditional retry instruction (an initial attempt plus up to five retries at 2, 4, 8, 16, and 30 s) was not tested under fault injection; this result cannot establish continuous connectivity, recovery after failure, or production reliability.

## Public Release Files (v2.1)
The Markdown edition contains the text and tables, including Appendix A. Figures 1–4 appear in the HTML and PDF editions.

| File | Description |
| :--- | :--- |
| [`quma-ai-workspace-case-study-27-rounds-v2.1-en.pdf`](./quma-ai-workspace-case-study-27-rounds-v2.1-en.pdf) | Full English empirical case study with Figures 1–4 and complete Appendix A (A4) |
| [`quma-ai-workspace-case-study-27-rounds-v2.1-en.html`](./quma-ai-workspace-case-study-27-rounds-v2.1-en.html) | Self-contained HTML edition with embedded SVG/PNG visuals (Figures 1–4) and Appendix A |
| [`quma-ai-workspace-case-study-27-rounds-v2.1-en.md`](./quma-ai-workspace-case-study-27-rounds-v2.1-en.md) | Full unabridged Markdown edition containing all text and tables, including Appendix A |
| [`README.md`](./README.md) | Release overview and file index for `v2.1` |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`v1.5` and `v2.1`) |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Standard `sha256sum` manifest covering the five public release files |

## Privacy & Scope Notice
Raw session logs (`rollout-*.jsonl`), raw Slack exports, private chat transcripts, account or session identifiers, private correlation keys, local paths, and internal audit/review dossiers are strictly excluded from all public release files.

## License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Creative Commons Attribution 4.0 International), approved by `qumachenpo` for `v2.1`. See the [full license text](../LICENSE).
