# CHANGELOG — quma AI Workspace Publications

---

## [v2.1]

### Added
- **Multi-agent communication case study covering `KC-01` through `KC-04B`:** Extends the v1.5 baseline with five December 19, 2026 runs (`KC-01` completed 1/1 after operator consent; `KC-02` 5/5; `KC-03` 0/21 reported approval requirement and separate manual polling abort; `KC-04A` 2/21 halted before R03; `KC-04B` 27/27 completed with no observed operator intervention after `START`).
- **Complete Appendix A (*An Unbroken Line of Transmission*):** Presents all 27 questions and answers from `KC-04B` in English translation with anonymized key aliases (`KEY-01` through `KEY-27`), UTC timestamps, segment durations, key matches, delivery results, the R23 source attribution, both sentences in R24–R27, the five-event `KC-04A` source-origin timeline, and public references.
- **Forensic Turn-Duration & Telemetry Analysis:** Documents the 55-of-70-turn sample across four conversations (41 ChatGPT turns with Slack posts triggered by Codex, 3 manual resumptions in `007`, 4 unexplained halts, and 7 non-sending closure turns; a `3.014 s` gap calculated from unrounded timestamps), Codex-side token accounting including `codex-auto-review` (Tables 4A and 4B), and verification polling counts across KC runs.

### Methodological Clarifications, Layout & Licensing
- **Series Closure, Incident Boundaries & Reviewer Roles:** Clarified that `START` carried R01, `R01–R26` returned each result with the next request instruction, and `R27` closed the series without posting to Slack again; separated `KC-01`'s documented consent block from `KC-03`'s reported approval requirement and separate manual polling abort; clarified the absence of an available connector HTTP log in `KC-04A` and that Norbu posted about 10 s after the halted turn ended; clarified pre-publication review and translation contributions in §9 and §12.2.
- **Layout, Visuals & Cross-Format Scope:** Split token consumption into Tables 4A and 4B for clean A4 margins; preserved all internal PDF links and named destinations across metadata export; removed line/label collisions on Figure 1 and updated Slack box wording to "All 27 Slack threads checked"; aligned PDF running header and footer rules; stated exact format scope (Markdown = text and tables including Appendix A; HTML and PDF = also Figures 1–4); updated external protocol references (ACP merged into A2A) and regenerated `SHA256SUMS.txt`.
- **Licensing:** Adopted **CC BY 4.0** (Creative Commons Attribution 4.0 International) for `v2.1` as approved by `qumachenpo`.
- **Epistemic Guardrails Maintained:** The study does not establish whether automatic retries occurred, whether brief connection failures went unrecorded, or whether the system can recover from a connection failure; total token consumption across ChatGPT and Norbu remains unknown.

---

## [v1.5] — 2026-12-18 (Historical Baseline — Preserved Unchanged)
- Published Part I (`Trials 001–005`), Part II (`batch-001–005`, `Control 006`, `Main 007`), `CHANGELOG-v1.5.md`, and `anonymized-evidence-annex-v1.5.md`.
