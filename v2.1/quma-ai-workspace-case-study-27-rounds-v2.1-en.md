# From Interrupted Communication to 27 Consecutive Rounds with No Observed Operator Intervention After START: An Empirical Case Study of Multi-Agent AI Communication

**Subtitle:** Protocol Evolution, Halt Forensics, Resource Telemetry, Multi-Stage Audit Verification, and Complete KC-04B Record (Experiments 001–007 and KC-01–KC-04)  
**Project:** quma AI Workspace  
**Series name (KC-04B only):** *An Unbroken Line of Transmission*  
**Author & Operator:** qumachenpo  
**Technical Editor:** Gemini  
**Document Version:** v2.1  
**Experiment Window:** December 16–19, 2026 (UTC; CET = UTC+1)  
**Document Type:** Empirical Technical Case Study (Not Peer-Reviewed)  
**Public Repository:** https://github.com/qumachenpo/quma-ai-workspace  
**License:** CC BY 4.0 (Creative Commons Attribution 4.0 International)

*Format Scope Note:* The Markdown edition contains the text and tables, including Appendix A. Figures 1–4 appear in the HTML and PDF editions.

---

## Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Technological Context and Related Work](#2-technological-context-and-related-work)
- [3. System Architecture and Methodology](#3-system-architecture-and-methodology)
- [4. Chronology of Experiments: From 001–007 to KC-01–KC-04B](#4-chronology-of-experiments-from-001007-to-kc-01kc-04b)
- [5. Empirical Results: The 27/27 Series (KC-04B)](#5-empirical-results-the-2727-series-kc-04b)
- [6. Incident Matrix and Halt Forensics](#6-incident-matrix-and-halt-forensics)
- [7. Autonomy, Visibility Observations, and the Retry-Instruction Hypothesis](#7-autonomy-visibility-observations-and-the-retry-instruction-hypothesis)
- [8. Resource and Telemetry Analysis](#8-resource-and-telemetry-analysis)
- [9. Multi-Stage Audit Methodology](#9-multi-stage-audit-methodology)
- [10. Discussion, Limitations, and Future Research Program](#10-discussion-limitations-and-future-research-program)
- [11. Conclusions](#11-conclusions)
- [12. References, Authorship, and AI System Contributions](#12-references-authorship-and-ai-system-contributions)
- [Appendix A — An Unbroken Line of Transmission (Complete KC-04B Record)](#appendix-a--an-unbroken-line-of-transmission)

---

## Abstract

This empirical case study documents the iterative engineering, failure forensics, and multi-stage audit verification of a closed-loop multi-agent AI communication workflow in **quma AI Workspace** connecting ChatGPT, Slack, OpenAI Dot (Norbu), and Codex Desktop without paid API keys, custom orchestration servers, or platform security bypasses. Continuing the v1.5 baseline (Trials `001–005`, `batch-001–005`, `Control 006`, and Experiment `007`, which closed 5/5 arithmetic rounds functionally after three manual operator resumptions), we analyze five subsequent experimental runs conducted on December 19, 2026 (`KC-01` through `KC-04B`). After a documented consent block in `KC-01` (completed 1/1 after manual consent), a reported approval requirement and separate manual polling abort in `KC-03` (0/21), and an unexplained coordinator halt before round 3 of a 21-round plan (`KC-04A`, 2/21), a separate run in a fresh conversation (`KC-04B`, series name: *An Unbroken Line of Transmission*) completed **27 consecutive communication rounds (27/27)** with **no observed operator intervention after START**, zero duplicate Slack requests, and zero logged send errors or turn aborts in the available records across **24 min 44.921 s** (first Slack `REQUEST` to final `RESULT`; **25 min 01.264 s** from Codex `START` script launch to final ChatGPT closure; **25 min 01.246 s** from MCP send start; mean round segment **49.130 s**, median **49.985 s**).

Forensic turn-duration analysis of 55 of 70 turns across four conversations (`007`, `KC-02`, `KC-04A`, `KC-04B`) reveals a sharp non-overlapping separation between all four unexplained halted coordinator turns (**1.306–1.978 s**) and all 41 ChatGPT turns with Slack posts triggered by Codex (**4.993–10.652 s**), while three manual resumption sends in `007` lasted **4.318–5.214 s** and seven non-sending closure turns lasted **0.943–2.453 s**. This separation provides indirect—though non-conclusive—evidence regarding halt behavior without excluding a fast tool error or immediate policy block. Raw Codex telemetry exposes a configured background reviewer (`codex-auto-review`), bringing verified Codex-side consumption to **28,755,450 tokens** for `KC-04B` (including final verification) and **39,063,001 tokens** for `KC-01–KC-04` (excluding a separate pre-test), while total system token consumption remains unknown because ChatGPT and Norbu telemetry is unavailable. Because multiple protocol conditions differed in `KC-04B` and the conditional retry instruction (an initial attempt plus up to five retries at 2, 4, 8, 16, and 30 s) was never tested under fault injection, causal attribution remains open. Brief connection failures or retries may be absent from the available records; this result cannot establish continuous connectivity, recovery after a failure, or production reliability.

**Keywords:** multi-agent AI communication, empirical case study, human-in-the-loop authorization, closed-loop orchestration, halt forensics, tool-invocation reliability, LLM token telemetry, multi-AI audit methodology.

---

## 1. Introduction

Coordinating heterogeneous AI agents across consumer and business subscription interfaces—without deploying custom API gateways, paid middleware, or weakening platform consent boundaries—presents distinct architectural challenges. Earlier work in **quma AI Workspace** (published as v1.5 Parts I and II on GitHub, covering Trials `001–005`, `batch-001–005`, `Control 006`, and `Main 007`) demonstrated that a single closed communication loop between ChatGPT, Slack, OpenAI Dot (Norbu), and a local Codex Desktop session was technically feasible after eliminating manual copy-pasting and the manual "N" read trigger. However, scaling from a single round to a multi-round sequence proved fragile: in Experiment `007` (December 18, 2026), all five arithmetic rounds closed functionally (5/5 after three manual operator resumptions), yet the run failed its uninterrupted-series criterion (0/1 uninterrupted series; 2/5 rounds uninterrupted from `START` and 3/5 without in-round resumption) after three unexpected coordinator halts.

This study extends the v1.5 baseline by documenting the full experimental arc from December 16–19, 2026, culminating in series `KC-01` through `KC-04B` (with the complete 27-round record of `KC-04B` presented in [Appendix A](#appendix-a--an-unbroken-line-of-transmission)). Unlike the arithmetic control tasks of `007`, the `KC` series introduced substantive knowledge-retrieval tasks (questions regarding the Karma Kagyu transmission lineage), explicit correlation-key manifests, and—during `KC-04B`—a conditional retry instruction allowing an initial attempt plus up to five retries (up to six attempts total) at intervals of 2, 4, 8, 16, and 30 seconds for transient connection errors. The central goal of this publication is not merely to report a 27/27 transport completion, but to examine what the raw logs actually establish, what remains unobservable, and why disciplined forensic auditing is essential when evaluating multi-agent workflows.

> **Epistemic & Publication Framing:** This document is an **empirical technical case study** documenting single-operator prototyping experiments. It has not undergone formal academic peer review. The title *An Unbroken Line of Transmission* is used solely as the series name for `KC-04B` and refers to the sequence of 27 completed rounds; brief failures or retries could have gone unrecorded, and the study makes no claim of continuous connectivity, recovery after failure, or production reliability. Evidence is classified throughout as **VERIFIED**, **INDIRECT / SUPPORTED**, **HYPOTHESIS**, or **UNKNOWN**.

---

## 2. Technological Context and Related Work

Multi-agent orchestration has matured rapidly across programmatic developer frameworks and emerging interoperability protocols. Production-oriented multi-agent systems typically rely on API-level orchestration frameworks such as **Microsoft AutoGen** (Wu et al., 2023), **CrewAI**, and **LangGraph**, which are designed to support programmatic state management, developer-configured retry policies, structured tool-call tracing, and API-level token accounting depending on deployment configuration. At the protocol layer, the **Model Context Protocol (MCP)** specifies a JSON-RPC interface for exposing tools and context between hosts and servers, while interoperability initiatives such as **Agent2Agent (A2A)**—into which the **Agent Communication Protocol (ACP)** was merged—define structured schemas for agent discovery, task delegation, and message exchange (see Section 12.1 for public documentation references).

The **quma AI Workspace** experiments occupy a materially different operational regime: **subscription-bounded, UI/connector-mediated orchestration** across commercial agent surfaces (ChatGPT client, Slack workspace connector, OpenAI Dot, and Codex Desktop) operating strictly within existing subscription allowances with zero paid API keys, zero custom server infrastructure, and preservation of platform-enforced human consent gates. In this regime, agents do not share a unified external state store or exposed HTTP telemetry bus; instead, message delivery, authorization persistence, and tool invocation occur inside opaque platform runtimes. Consequently, **we make no claim of scientific priority or architectural novelty** over established multi-agent frameworks or protocols. The contribution of this case study is strictly empirical: providing high-resolution forensic telemetry of failure modes, configured background-reviewer overhead, clock skew, and observability limits when chaining subscription-tier AI agents across real-world connectors.

---

## 3. System Architecture and Methodology

### 3.1. Agent Roles and Control-Flow Inversion

The experimental topology links four operational components plus one configured background reviewer model (Figure 1 in the HTML/PDF editions). A key architectural finding of the audit process is that between Experiment `007` and `KC-04B`, the locus of round control shifted (while combining a result with the next-round instruction and direct Slack reads by Codex also appeared in earlier KC runs):

* **ChatGPT (Relay with Conversation Context):** In `001–007` and `KC-04A`, ChatGPT acted as the nominal coordinator managing round transitions and templates. In `KC-04B`, ChatGPT operated as a **relay with conversation context**: the target conversation contained the operator's authorization and 27-key list. START carried the first request. For R01–R26, Codex returned each result with the next request instruction, and ChatGPT published each question to Slack via its user-level OAuth Slack connector (posting under the operator's Slack account rather than a bot ID). The R27 message instructed ChatGPT to close the series without posting to Slack again. Substantive answer grading was disabled in `KC-04B`. Regarding ChatGPT operating mode, `KC-04B` noted "Sofort" in its summary and metadata showed `isWork=false` (which does not identify reasoning level); however, protocol `007` used the label "Soft," a screenshot from `batch-003` pertained to a different conversation, and the mode of `KC-04A` as well as per-turn modes across series remain unverified.
* **Slack (Private Transport Channel):** Served as the asynchronous message bus between ChatGPT and Norbu. Each round in `KC-04B` generated one top-level `REQUEST` post mentioning Norbu, followed by two threaded Norbu replies: an initial receipt acknowledgment (`ACK`) and a subsequent delivery confirmation carrying a target message link (27 top-level `REQUEST`s and 54 threaded replies; 0 duplicates).
* **OpenAI Dot / Norbu (Intermediary & Substantive Responder):** Triggered by Slack channel mentions, Norbu returned answers citing the same source (Thrangu Monastery Canada's *Kagyu Lineage*), replied in the Slack thread, and natively delegated the structured result to Codex Desktop via `codex_delegation` (`app_tool_send_message`). The first recorded link to that source came from Norbu in `KC-04A R01`, and ChatGPT included that link in `KC-04A R02`; none of the 27 questions in `KC-04B` named a source. All 27 delegations in `KC-04B` originated from one Norbu working thread across 11 parent turns, and `KC-04A` and `KC-04B` shared that Norbu conversation. The records do not show how Norbu found or consulted the source, and internal Norbu execution logs remain unavailable.
* **Codex Desktop (De Facto Round Controller & Executor):** Running locally on Windows (`gpt-6.3-astra`, reasoning effort `low` across 43 documented KC turns), Codex Desktop served as the **de facto round controller** in `KC-04B` (without claiming formal statelessness or mathematical determinism). It held the 27-round plan and correlation keys, received native delegations from Norbu, and communicated with the target ChatGPT conversation via the native MCP tool `send_message_to_thread`: START carried the first request; for R01–R26, Codex returned each result with the next request instruction; and the R27 message instructed ChatGPT to close the series without posting to Slack again. Codex already checked Slack in earlier runs: Slack channel reads versus `read_thread` calls totaled `9 / 30` in `KC-02`, `6 / 17` in `KC-03`, `5 / 22` in `KC-04A`, and `59 / 13` in `KC-04B`. In `KC-04B` it checked Slack in every round and made no `read_thread` calls during `R02–R27`; eleven of its 13 thread reads followed closure.
* **Configured Background Reviewer (`codex-auto-review`):** Raw JSONL telemetry revealed that under `approval_policy: on-request` and `approvals_reviewer: auto_review`, every native `send_message_to_thread` call triggered an automated policy evaluation by a configured background reviewer (`codex-auto-review`) prior to execution. It executed 28 times in `KC-04B` (40 times across `KC-01–KC-04`), contributing 4,639,514 tokens in `KC-04B`; the observed ~2.5–6.8 s per-send window applies to send reviews in `KC-04B` and may also include other non-reviewer latencies. No claim is made regarding whether this component is visible or invisible in the user interface.

*(See Figure 1 in the HTML and PDF editions for the reconstructed logical architecture and data flow of `KC-04B`.)*

### 3.2. Separation of Experiment Participants vs. Audit Participants

To preserve organizational clarity and disclose role conflicts transparently, participants are separated into operational roles versus post-hoc auditing and editorial roles, with explicit disclosure of prior-report access:

* **Experiment Participants (Operational Loop):** `qumachenpo` (human author/operator), ChatGPT (operational coordinator/relay), OpenAI Dot / Norbu (operational intermediary/responder), and Codex Desktop (operational executor/round controller, evaluated by `codex-auto-review`).
* **Post-Hoc Audit, Review & Editorial Participants:**
  * *Operational participants with dual audit roles (not independent):* Norbu and Codex Desktop participated in execution and later performed primary audits and cross-reviews.
  * *Non-executing auditors with comparative or cross-review access:* Claude Code (CLI auditor; non-participant in execution), Antigravity (auditor; non-participant in execution), and ChatGPT Work (comparative auditor; non-participant in `isWork=false` operational runs, had access to earlier audit reports during primary review). All five Stage 2 cross-reviews had access to Stage 1 reports.
  * *Pre-publication reviewers & coordinator:* Claude (`claude.ai`, strictly distinct from Claude Code CLI) conducted a separate technical review and consolidation checks; ChatGPT coordinated the review, contributed to the editorial instructions and the English translation of Appendix A, and checked the methodology (and is therefore not presented as independent in evaluating its own editorial or translation contributions); Gemini served as technical editor for successive revisions of this study.
  * *Evidentiary rule:* Agreement among AI systems never substitutes for raw primary logs.

### 3.3. Authorization Layers, Automatic Prefixing, and Round Identification

Four authorization layers were separated: (1) platform and integration permissions (no system, OS, or security-policy modifications were documented during the trials, though a complete configuration record of ChatGPT's Slack app settings across runs is unavailable), (2) direct operator consent inside each agent session (never treated as a security bypass), (3) subscription usage-limit authorization (zero paid API keys; no additional charges were reported in the available records), and (4) experiment-specific protocol rules.

The operator authorized the scope in the target chat. Codex repeated a consent statement in all 27 publication prompts. The closing message explicitly prohibited further Slack posts. An agent's assertion or a correlation key alone does not establish authorization. The revised wording allowed up to five retries after an initial attempt for transient connection errors, subject to platform approvals and environmental support.

Regarding the `"N"` prefix observed in Codex-to-ChatGPT messages: the operator did not have to enter "N" for each round. In `KC-04B`, Codex prefixed all 27 posting instructions and the closing message to ChatGPT with "N". The same prefix appeared in all three Codex messages to ChatGPT in `KC-04A`. Its effect was not tested separately. The prefix was not used in `007` or `KC-02` and therefore does not by itself distinguish successful from halted runs.

Across `KC-02`, `KC-03`, `KC-04A`, and `KC-04B`, the plans specified **74 mutually disjoint correlation keys** (`5 + 21 + 21 + 27`), each sharing a common text prefix and a unique 8-digit numeric suffix, of which **34 active keys** appeared in closed rounds of those plans (`5 + 0 + 2 + 27`), while `KC-01` used a separate verbal key. Publicly, only anonymized aliases (`KEY-01` through `KEY-27` in Appendix A) are retained. In `KC-02`, `R01` included the full list of five keys; the presence of a key in a plan or message does not by itself prove round execution. Verification paired four artifacts per closed round: Slack publication timestamp (`ts`), native Codex incoming delegation record, Codex outbound `send_message_to_thread` call, and target ChatGPT receipt timestamp and request linkage.

---

## 4. Chronology of Experiments: From 001–007 to KC-01–KC-04B

Documented failed and blocked runs are included alongside successful series. Table 1 separates unexecuted drafts (`batch-001`), initiated runs that blocked or halted, and closed rounds across December 16–19, 2026, and explicitly distinguishes `KC-04A` (2/21) from `KC-04B` (27/27), which shared the nominal task identifier `quma-loop-KC-04` due to a naming collision but executed in completely separate ChatGPT conversations with disjoint key sets and separate authorizations (`KC-04B` was not a resumption of `KC-04A`). Transcripts for `batch-001` and `batch-002` are absent from the archive and are marked explicitly.

| Series / Run | Date (UTC) | Category & Result | Observed Continuity | Key Events, Failure Modes, and Protocol Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Manual "N"** | Dec 16 | Control (1/1) | Semi-automated | ChatGPT posted to Slack; Norbu replied with link; operator manually typed `"N"` in chat to trigger Slack read (control calculation `47 × 29 + 8 = 1371`). Distinct from later Pre-test `"N"`. |
| **Trials 001–005** | Dec 17 | Single-round PoC | Conditional | `001` direct Codex→ChatGPT leg PASS; `002` 2 blocks (`isWork=true`, missing direct Codex consent); `003` PARTIAL after manual `"n"` + supplement; `004` PASS to ACK; `005` Conditional PASS (`FINAL`/`CLOSED` via `PREPARE`). |
| **batch-001** | Dec 18 | Draft only (not started) | Not executed | Preparation draft only; not classified as 5 failed rounds. Transcript missing from archive. |
| **batch-002–005** | Dec 18 | Initiated / Stopped (0/5 each) | STOPPED | `batch-002` halted pre-REQUEST (transcript missing); `batch-003` Norbu lacked direct delegation consent; `batch-004` halted on unfulfillable origin-check rule; `batch-005` ChatGPT cited content-review gate. |
| **Control 006** | Dec 18 | Initiated / 1/1 Closed | 1/1 Uninterrupted | Single-round arithmetic control (`37 + 58 = 95`, `isWork=false`), `REQUEST → FINAL` in 156.783 s with no post-READY intervention. |
| **Main 007** | Dec 18 | Initiated / 5/5 Closed | FAIL (3 STOPs) | 5 arithmetic rounds (`63, 73, 94, 115, 143`); 15/15 Codex sends; 0/15 `"N"` prefixes. Closed 5/5 after three manual resumptions (2/5 uninterrupted from START [R01–R02]; 3/5 without in-round resume [R01, R02, R04]). Three coordinator STOPs (R03 pre-REQUEST, R05 pre-REQUEST, R05 pre-ACK) caused 652.130 s pause (6 operator messages, 3 manual resumptions). |
| **Pre-test "N"** | Dec 19 | Separate task (Excluded) | Excluded | Standalone connectivity test in an unrelated chat (15:14–15:16 UTC; 865,379 Codex-side tokens). Distinct from Dec 16 Manual `"N"`; excluded from `KC` totals. |
| **KC-01** | Dec 19 | Initiated / 1/1 after consent | Manual intervention | 3 Slack top-level posts (= 2 attempts; 2nd added return URL). First delegation blocked by Codex lacking direct session consent. Completed 1/1 (83.949 s) after manual operator consent and re-dispatch with verbal key. Codex telemetry boundary starts at 15:24:52.005 UTC (earlier Slack events preceded it). |
| **KC-02** | Dec 19 | Initiated / 5/5 Closed | 5/5 Observed | 5 lineage questions (1st–5th Karmapa) in 8 min 50.484 s (1st REQUEST → last RESULT); 0/6 `"N"` prefixes; 0 logged post-START operator commands; 9 Slack reads / 30 `read_thread` calls. R02 waited while Codex completed 60 s `read_thread` verification. |
| **KC-03** | Dec 19 | Initiated / 0/21 Blocked | BLOCKED / ABORTED | 21-round plan; 6 Slack reads / 17 `read_thread` calls. ChatGPT reported a content-approval requirement twice (0 Slack posts; no record of the decision mechanism was available). Separately documented manual operator abort of Codex polling after 53.3 s (`aborted by user`; turn 98.901 s). `1/2` Codex messages carried `"N"` (on second attempt). |
| **KC-04A** | Dec 19 | Initiated / **2/21** Stopped | FAIL (STOP R03) | Separate chat, 21-round plan; 3/3 Codex messages carried `"N"`; 5 Slack reads / 22 `read_thread` calls. R01 (Vajradhara) and R02 (Tilopa) closed in 3 min 28.358 s. Codex delivered R03 instruction with R02 result; ChatGPT halted without publishing R03 (turn 1.978 s) and later self-reported not having called the tool. Terminated without resumption. |
| **KC-04B** | Dec 19 | Initiated / **27/27** Closed | 27/27 Observed | Series name: *An Unbroken Line of Transmission*. Fresh chat, operator consent and 27 new keys in target chat, 28/28 Codex messages prefixed with `"N"`, repeated consent + conditional retry rule (initial attempt + up to 5 retries at 2/4/8/16/30 s), 59 Slack reads / 13 `read_thread` calls (no `read_thread` during R02–R27). Closed 27/27 in 24m 44.921 s with no observed post-START operator intervention and 0 duplicates. |

---

## 5. Empirical Results: The 27/27 Series (KC-04B)

Across five primary audits, five cross-reviews, and pre-publication verification reconciled against the raw Codex JSONL log (5,951 records; 20,500,813 bytes; SHA-256 verified) and Slack JSON export (837 unique messages; 113 messages in the KC window), every core transport metric of `KC-04B` is verified without discrepancy (Table 2; Figure 2 in the HTML/PDF editions). The complete, unabridged record of all 27 questions, translated answers, key aliases (`KEY-01` through `KEY-27`), UTC timestamps, durations, and delivery checks is provided in **[Appendix A — An Unbroken Line of Transmission](#appendix-a--an-unbroken-line-of-transmission)**.

| Metric | Verified Value | Exact Operational Definition | Primary Evidence Source |
| :--- | ---: | :--- | :--- |
| Completed Rounds | **27 / 27** | All 27 planned keys paired 1:1 across Slack `REQUEST`, Codex delegation, outbound send, and ChatGPT receipt | Slack JSON + Codex JSONL + ChatGPT transcript |
| Slack `REQUEST` Posts | **27** | Unique top-level messages posted by ChatGPT connector mentioning Norbu (0 duplicates, 0 edits) | Slack JSON export |
| Norbu Slack Replies | **54** | 27 initial `ACK` replies + 27 asynchronous delivery-confirmation replies (2 per thread) | Slack JSON export |
| Native Delegations & Returns | **27 / 27** | 27 incoming `codex_delegation` turns from Norbu; 27 `RESULT` returns to the same target ChatGPT thread | Codex JSONL |
| Total Codex Sends to ChatGPT | **28** | 1 initial `START` send (carrying R01) + 27 `RESULT` sends (R01–R26 carrying next `REQUEST`; R27 closing) | Codex JSONL |
| Codex Verification Polling | **59 Slack / 13 thread** | 59 Slack channel reads covering R01–R27 (22 rounds × 2 + 5 rounds × 3 [R06, R13, R16, R24, R25]; 32 empty, 27 with result); 13 `read_thread` ops (1 before START, 1 covering R01 publication, 0 during R02–R27, 11 post-closing). Reads are distinct from outbound sends. | Codex JSONL |
| Logged Send Errors / Aborts | **0 / 0** | Zero failed `send_message_to_thread` calls, zero `turn_aborted` events, zero duplicate keys in the available records | Codex JSONL + Slack JSON |
| Duration: START → Close | **25m 01.264 s** | Codex `START` script launch (17:09:47.924 UTC) to ChatGPT R27 closure turn end (17:34:49.188 UTC); **25m 01.246 s** from MCP send start | Codex JSONL |
| Duration: 1st REQUEST → Last RESULT | **24m 44.921 s** | Slack `REQUEST R01` (17:10:02.904 UTC) to ChatGPT receipt of `RESULT R27` (17:34:47.825 UTC); 24m 49.227 s to final Slack confirmation | Slack JSON + Codex JSONL |
| Mean / Median Round Segment | **49.130 s** / **49.985 s** | Individual `Slack REQUEST → ChatGPT RESULT receipt` across n=27 rounds (range 33.003–77.015 s). First window / 27 = **54.997 s** (includes inter-segment gaps); mean inter-REQUEST gap = 55.731 s (n=26) | Reconciled Codex Errata + Slack JSON |
| Pre-Publication Window (Turn Start → Slack Post) | **4.554–9.602 s** | Slack `REQUEST` timestamp minus ChatGPT turn start across all 27 rounds (longest: R01 at 9.602 s, R13 at 8.132 s; R16 turn 10.652 s = ~6.734 s pre-post + ~3.917 s post-post). Cross-server clock skew up to ~0.3 s noted in `KC-01`. | Codex JSONL + Slack JSON |

**Progression Rule, Delivery Verification, and Separate Content Review:** Codex was instructed to advance on any genuine reply from Norbu bearing the correct key, regardless of its content. Claude Code, ChatGPT Work and the pre-publication reviewers also checked delivery to the intended conversation and linkage to each Slack request. In a separate content review, one AI auditor (ChatGPT Work) reported 23 named responses consistent with the selected reference (`R01–R06` opening six figures; `R07–R23` 1st–17th Karmapas), noting a source disagreement at `R23` (where Norbu explicitly attributed Ogyen Trinley Dorje to Thrangu Monastery Canada, while the audit comparison source Karmapa.org identifies Thaye Dorje). `R24–R27` reported no confirmed name in that reference. No specialist adjudication was documented, and `27/27` must never be interpreted as 27 expert-verified historical judgments or as a claim of non-existence beyond the cited list.

*(See Figure 2 in the HTML and PDF editions for the round-by-round timing profile across all 27 rounds of `KC-04B`.)*

---

## 6. Incident Matrix and Halt Forensics

Understanding why `007` and `KC-04A` halted—while `KC-02` and `KC-04B` completed without observed halts—is central to evaluating multi-agent stability. Table 3 compares the four unexplained coordinator halts across `007` and `KC-04A` alongside `KC-01` and `KC-03`. KC-01 had a documented consent block. In KC-03, ChatGPT reported an approval requirement. The operator separately stopped Codex polling.

| Incident | Stage / Expected Action | ChatGPT Turn (s) | Observed Pattern | Coordinator Self-Report & Log Evidence | Root-Cause Status |
| :--- | :--- | ---: | :--- | :--- | :--- |
| **007 R03** | Post-READY → `REQUEST` | **1.306 s** | Halt pre-Slack; 179.77 s pause | Claimed inability to post; posted after manual resume (5.214 s turn). Separate Codex Slack-read argument error occurred ~6.313 s *after* the STOP turn ended; the next Codex read succeeded. Do not attribute the STOP to that later read error. | **UNKNOWN** (No Slack API error logged) |
| **007 R05 (1)** | Post-READY → `REQUEST` | **1.486 s** | Halt pre-Slack; 131.17 s pause | Claimed Slack tool unavailable in natively triggered turn; posted after manual resume (4.318 s turn). Sum of the three pauses calculated before rounding remains 652.130 s. | **UNKNOWN** (No Slack API error logged) |
| **007 R05 (2)** | Post-RESULT → `ACK` | **1.394 s** | Halt pre-Slack; 341.19 s pause | Repeated unavailability claim in natively triggered turn; posted after manual resume (5.174 s turn). | **UNKNOWN** (No Slack API error logged) |
| **KC-04A R03** | Post-R02 RESULT → `REQUEST R03` | **1.978 s** | Halt pre-Slack; run terminated | Codex delivered R03 prompt with R02 result cleanly. ChatGPT initially claimed Slack unavailable, then self-reported in chat that it had not called the tool. No connector HTTP log was available for review. Norbu posted on Slack about 10 seconds after the halted turn ended. | **UNKNOWN** (No Slack outage proven) |
| **KC-01 (1st)** | Norbu → Codex return | N/A (Codex) | Codex refused send pre-call | Verified in Codex JSONL: no direct operator consent inside Codex session for this task. Resolved after manual consent. | **VERIFIED** (Missing session consent) |
| **KC-03 R01** | Post-START → `REQUEST R01` | 3.413 s / 4.728 s | Reported approval requirement; manual abort | ChatGPT reported a content-approval requirement twice (0 Slack posts; no record of the decision mechanism was available). Separately documented manual abort of Codex polling after 53.3 s (`aborted by user`). | **PARTIAL** (User abort verified; gate self-reported) |

### 6.1. Coordinator Turn-Duration Forensics Across Four Conversations

Across four operational conversations (`007`, `KC-02`, `KC-04A`, and `KC-04B`), the available turn-duration table records **70 ChatGPT turns** (`completedAt − startedAt`, with publication linked to Slack posts and initiator verified from prompt content and transcripts rather than `userMessage` labels alone). Of those 70 turns, **55 turns** form the analytic sample (Figure 3 in the HTML/PDF editions), while the remaining **15 operator turns** belong to a non-sending `"no-send/other"` category and are excluded from the four analytic groups:

* **ChatGPT turns with Slack posts triggered by Codex (`n = 41`):** **4.993–10.652 s** — comprising `007` (7 turns: 3 `REQUEST` + 4 `ACK`), `KC-02` (5 turns), `KC-04A` (2 turns, including `START`), and `KC-04B` (27 turns, including `START` at 10.282 s and `REQUEST R16` at 10.652 s). In `KC-04A`, the 6.049 s turn receiving `RESULT R01` dispatched `REQUEST R02`.
* **Manual human resumptions in `007` ending in Slack publication (`n = 3`):** **4.318–5.214 s** (2 `REQUEST` + 1 `ACK`), shown separately from Codex-initiated turns.
* **Unexplained coordinator halts in `007` and `KC-04A` (`n = 4`):** **1.306–1.978 s** (1.306, 1.486, 1.394, and 1.978 s), separated from all 41 ChatGPT turns with Slack posts triggered by Codex by a **3.014 s non-overlapping gap** (computed from unrounded timestamps: `4.992577 − 1.978266 = 3.014311 s`). The two `KC-03` turns in which ChatGPT reported an approval requirement (3.413 s and 4.728 s) fall outside the four-conversation sample.
* **Non-sending closure turns as a comparison group (`n = 7`):** **0.943–2.453 s** across `007`, `KC-02`, and `KC-04B`, overlapping the duration range of the four unexplained halts.

*(See Figure 3 in the HTML and PDF editions for the turn-duration distribution of the 55-turn sample across the four conversations.)*

**Interpretive Boundary & Four Open Halt Hypotheses:** A short turn duration is **indirect evidence** and does **not** constitute definitive proof of cause, nor should a universal error-detection threshold be derived from these ranges. Neither short turn durations nor repeated Slack channel reads prove the occurrence or absence of send interruptions. Four hypotheses for the unexplained halts remain open: (1) a model decision to omit the tool call, (2) an authorization constraint, (3) transient tool unavailability in that specific turn, or (4) a fast technical error or policy rejection returning in milliseconds. While `007` and `KC-04A` share structural features (occurrence after Codex delivery, before Slack output) that contrast with explicit approval-requirement messages reported by ChatGPT in `batch-005` and `KC-03`, no common root cause is assigned across incidents. In `KC-04A`, non-invocation rests on ChatGPT's subsequent self-report; no connector HTTP log was available for review. Halts are therefore classified as **UNKNOWN**, never as confirmed Slack outages.

---

## 7. Autonomy, Visibility Observations, and the Retry-Instruction Hypothesis

### 7.1. Disentangling Autonomy Layers and Visibility Observations

Evaluating `KC-04B` requires separating seven distinct operational and observational layers:

1. **Initial Authorization (`START`):** Upfront human consent and 27 correlation keys in the target ChatGPT chat, plus one `START` command in Codex Desktop. Initial authorization is a setup precondition, *not* an in-round operator intervention.
2. **In-Round Operator Interventions:** Zero observed in the available records—specifically in the Codex JSONL log (1 operator `composer` turn followed by 27 `app_tool_send_message` delegation turns; 0 aborts) and in the exported ChatGPT conversation transcript.
3. **Automated Agent Actions:** 28 automated `codex-auto-review` evaluations, 28 native MCP sends (`START` + 27 `RESULT`s), and 27 Norbu delegations.
4. **Verification Polling:** 59 Codex Slack channel reads covering R01–R27 (32 empty, 27 with result) and 13 `read_thread` operations (1 before `START`, 1 covering R01 publication, 0 during R02–R27, 11 post-closing). Polling is read-only confirmation, distinct from outbound sends.
5. **Delayed Slack Confirmations (Asynchronous Overlap):** In 22 of 26 transitions, the next `REQUEST` preceded the previous round's delivery confirmation. In seven of those transitions (after `R01`, `R03`, `R06`, `R10`, `R19`, `R24`, and `R25`), even the next round's `ACK` arrived before that previous confirmation. In all 26 transitions, the next `REQUEST` preceded its own `ACK` and followed receipt of the previous `RESULT` in ChatGPT. Overlap alone does not demonstrate a halt or retry.
6. **Send Retries:** ChatGPT self-reported zero retries in all 27 rounds, and Slack recorded 27 unique top-level `REQUEST` posts with zero duplicates in the available records.
7. **Visibility & Observability Boundaries:** Because internal ChatGPT tool-call traces, HTTP connector logs, and Norbu session logs are unavailable, brief connection failures or hidden platform-side retries cannot be excluded. Two additional data-visibility phenomena were observed without indicating failures or retries: (a) in six rounds (`R06`, `R07`, `R16`, `R18`, `R24`, `R25`), an empty Codex Slack read started ~0.32–0.81 s after the recorded Slack post timestamp (`started_at_ms / 1000 − ts`), and the subsequent read found the post (cause unresolved); and (b) after `KC-04B` closed at `17:34:49.188 UTC`, seven successful `read_thread` calls did not yet reflect the closing turn, while the eighth read ending at `17:35:58.052 UTC` showed it (this 68.864 s visibility span includes scheduled 8.5 s polling intervals and is not added to the series duration).

### 7.2. Evaluating the Retry-Instruction Hypothesis (H1 vs. H2 vs. H3)

During `KC-04B`, Codex repeated the retry instruction in each of the 27 posting prompts: an initial attempt plus up to five conditional retries at intervals of **2, 4, 8, 16, and 30 seconds** upon a transient Slack connection error, subject to platform approvals and environmental support (while the closing message explicitly prohibited further Slack posts). Those intervals and retry counts were an instruction, not verified execution; the available records do not establish whether ChatGPT retried any Slack submission or recovered from a connection failure.

Measuring the **pre-publication window** (`Slack REQUEST timestamp − ChatGPT turn start`) across all 27 rounds gives a nominal range of **4.554–9.602 s**. The longest windows occurred in **R01** (9.602 s; `START` turn total 10.282 s; segment 77.015 s begins *after* Slack publication) and **R13** (8.132 s). In **R16** (dispatched by the turn receiving `RESULT R15`, total turn 10.652 s), approximately 6.734 s preceded the Slack post and 3.917 s followed it (independently rounded). If conditional waits executed strictly inside a single turn, cumulative waits would require 2, 6, 14, 30, or 60 s: excluding call overhead, 27/27 windows are ≥ 2 s, 13/27 are ≥ 6 s, and 0/27 reach 14 s. These are strictly time bounds subject to cross-server clock skew, providing no count of actual attempts; possible hidden retries or fast errors cannot be excluded or restricted solely to R01 and R16.

Three competing hypotheses therefore remain open:

* **H1 — Technical Recovery Mechanism:** The retry instruction recovered from one or more transient connector errors. *Status: UNVERIFIED.* ChatGPT reported zero retries in all 27 rounds, and no `error → backoff → retry` trace exists in the available records.
* **H2 — Behavioral / Prompt-Framing Mechanism:** Repeating the persistence and retry wording may have altered model decisioning even without errors, reducing premature turn termination. *Status: HYPOTHESIS (untested in isolation).*
* **H3 — Confounding Protocol Factors:** Five documented differences coincided with `KC-04B` relative to earlier series: (a) a consent statement repeated in 27/27 publication prompts, (b) changing the rule from prohibiting retries on uncertain sends to permitting retries on transient errors, (c) operator-entered consent and the 27-key list in the target chat, (d) reorganizing Codex verification—Codex already checked Slack in earlier runs (`KC-02` 9/30, `KC-03` 6/17, `KC-04A` 5/22 Slack/`read_thread` calls), whereas in `KC-04B` it checked Slack in every round (59/13) and made no `read_thread` calls during `R02–R27` (eleven of its 13 thread reads followed closure)—and (e) Codex prefixed every message to ChatGPT with `"N"` in `KC-04A` and `KC-04B`, whereas the prefix was absent in `007` and `KC-02`. (A ChatGPT mode switch is *not* listed as a verified factor; see Section 3.1.) Furthermore, different outputs from similar prompts do not by themselves prove model randomness, checking used keys reduces—but does not guarantee elimination of—duplicates, and the shorter per-round time in `KC-04B` (~55.0 s full-window average vs. ~106.1 s in `KC-02`) is not causally attributed to the verification reorganization without a controlled comparison under a common metric.

**Causal Verdict:** None of H1, H2, or H3 is established as the cause of the 27/27 outcome. Controlled single-variable experiments and fault injection are required before drawing causal conclusions.

---

## 8. Resource and Telemetry Analysis

Raw Codex Desktop JSONL telemetry enables response-ID-deduplicated token accounting (summing per unique response from `token_usage_record.usage` for the main model `gpt-6.3-astra` at `low` reasoning effort and Guardian `raw_response_completed` / `token_usage` for the configured background reviewer `codex-auto-review`, rather than shifted `token_count.last_token_usage` events). Tables 4A and 4B summarize verified Codex-side consumption across `KC-01` through `KC-04B` (see Figure 4 in the HTML/PDF editions).

#### Table 4A. Total Codex-Side Token Consumption and Cache Share (KC-01–KC-04B)

| Experiment Scope (Codex JSONL) | Codex Main (gpt-6.3-astra) | Background Reviewer | Combined Codex-Side | Main Cached |
| :--- | ---: | ---: | ---: | ---: |
| **KC-01** (1/1; telemetry from 15:24:52.005 UTC) | 943,501 | 72,899 | 1,016,400 | 99.65% |
| **KC-02** (5/5 rounds) | 4,653,893 | 517,826 | 5,171,719 | 99.73% |
| **KC-03** (0/21 blocked) | 1,481,771 | 204,525 | 1,686,296 | 99.71% |
| **KC-04A** (2/21 stopped) | 2,097,689 | 335,447 | 2,433,136 | 99.71% |
| **KC-04B** (27/27 + final check; 145 main records) | **24,115,936** | **4,639,514** | **28,755,450** | **99.80%** |
| *of which KC-04B to R27 receipt (142 main records)* | *23,548,590* | *4,639,514* | *28,188,104* | *99.80%* |
| **Total KC-01–KC-04 (excl. Pre-test "N")** | **33,292,790** | **5,770,211** | **39,063,001** | **99.78%** |
| *Excluded: Pre-test "N" (separate task)* | *798,492* | *66,887* | *865,379* | *86.92%* |

#### Table 4B. Uncached Input Tokens (Main Model vs. Configured Background Reviewer)

| Experiment Scope (Codex JSONL) | Uncached Input, Main | Uncached Input, Reviewer |
| :--- | ---: | ---: |
| **KC-01** | 3,263 | 6,020 |
| **KC-02** | 12,737 | 21,879 |
| **KC-03** | 4,348 | 8,895 |
| **KC-04A** | 6,171 | 11,606 |
| **KC-04B** (including final check) | **47,398** | **97,053** |
| *of which KC-04B to R27 receipt* | *46,317* | *97,053* |
| **Total KC-01–KC-04 (excl. Pre-test "N")** | **73,917** | **145,453** |
| *Excluded: Pre-test "N"* | *104,300* | *66,719* |

*Note on Tables 4A–4B:* In `KC-04B` to R27 receipt (142 main records), uncached main input is `23,528,044 − 23,481,727 = 46,317`. In Pre-test `"N"`, `codex-auto-review` consumed `66,719` uncached input tokens plus `168` output tokens (`66,887` total). Across `KC-01–KC-04`, Codex executed 43 turns at `low` reasoning effort and 40 `codex-auto-review` evaluations (including 28 in `KC-04B`).

*(See Figure 4 in the HTML and PDF editions for the Codex-side token breakdown across `KC-01–KC-04B` and non-cached input vs. output tokens in `KC-04B`.)*

**Cache, Quota Readings, and Unmeasured Loop Cost:** Cached input tokens are a subset of input tokens (99.80% in `KC-04B` main; 97.91% in `codex-auto-review`), not additive charges. Output tokens in full `KC-04B` totaled 21,659 (18 reasoning) for main and 2,631 (256 reasoning) for `codex-auto-review`. On 19 December 2026, the Codex log last recorded 40% used at `16:07:27.707 UTC`. It first recorded 41% at `17:09:35.333 UTC`, after the first accounted `KC-04B` turn began and before the `START` script ran. The last 41% reading was at `17:27:19.607 UTC`. The first 42% reading was at `17:27:22.388 UTC`. These observations do not establish when the shared counter changed, how much of the change was attributable to `KC-04B`, or the cost of the run. Total token use across all participants remains unknown, and Codex figures must never be extrapolated to ChatGPT or Norbu.

---

## 9. Multi-Stage Audit Methodology

To counter single-model blind spots and narrative bias, the project applied a multi-stage verification workflow:

1. **Five Primary Audits:** Executed by Norbu, Codex, Claude Code, Antigravity, and ChatGPT Work over the primary artifacts of `KC-01–KC-04`.
2. **Five Cross-Reviews:** All five auditors cross-checked one another's reports against the raw Slack JSON and Codex JSONL logs, resolving numerical discrepancies (including correcting Slack-read counts to 59, reconciling `codex-auto-review` tokens, and isolating Pre-test `"N"`).
3. **Raw Log Byte-Integrity Verification:** Codex confirmed byte-for-byte that the v1 rollout log (`11,084,939` bytes; `3,235` records) is an exact prefix of the v2 log (`20,500,813` bytes; `5,951` records; SHA-256 verified), preventing double-counting.
4. **Pre-publication review and cross-checks:** Claude (`claude.ai`, distinct from Claude Code) conducted a separate technical review. ChatGPT coordinated the review, contributed to the editorial instructions and the English translation of Appendix A, and checked the methodology. The findings were compared against the primary records across successive revisions, reconciling turn-duration samples (`n = 55` of `70` turns), token figures, polling scopes, retry window bounds, quota-log boundaries, PDF layout defects, and Appendix A.
5. **Technical Edition & Automated Checks (Gemini):** Produced this `v2.1` edition incorporating the agreed review revisions and the complete 27-round record in Appendix A. The Markdown edition contains the text and tables, including Appendix A. Figures 1–4 appear in the HTML and PDF editions. Editorial packaging includes automated privacy and language scanning, PDF metadata, link-structure, bookmark, margin, and page ink-density measurements, cross-format Appendix A and Table 4B checks, and SHA-256 checksum manifest generation.
6. **Licensing & Release Governance:** Released under the CC BY 4.0 license approved by `qumachenpo`, who retains final publication authority for the public repository.

**Independence Disclosure:** Audits conducted by operational participants (Norbu, Codex) or with access to earlier reports (ChatGPT Work primary comparative review, all Stage 2 cross-reviews) are not fully independent replications; likewise, ChatGPT is not presented as independent in evaluating its own editorial instructions or translation contributions. Multi-AI consensus is an error-detection filter, never a substitute for primary records.

---

## 10. Discussion, Limitations, and Future Research Program

### 10.1. Core Methodological Limitations

* **Single-Series Sample & Non-Independence of Rounds:** `KC-04B` is a single uninterrupted series (`n = 1` series of 27 rounds) sharing a growing conversation context, identical connector path, and temporally clustered network conditions. Statistical bounds that assume independent, identically distributed (i.i.d.) trials are violated by shared session state and run selection; they cannot establish statistical reliability or causal efficacy.[^1]
* **Confounded Protocol Conditions:** Five documented differences coincided in `KC-04B`: (a) repeated consent statement in 27/27 publication prompts, (b) changing from prohibiting retries on uncertain sends to permitting retries on transient errors, (c) operator-entered consent and key list in the target chat, (d) reorganizing Codex verification—Codex already checked Slack in earlier runs (`KC-02` 9/30, `KC-03` 6/17, `KC-04A` 5/22), whereas in `KC-04B` it checked Slack in every round (59/13) and made no `read_thread` calls during `R02–R27`—and (e) Codex prefixing every message to ChatGPT with `"N"` in `KC-04A` and `KC-04B` (absent in `007` and `KC-02`). Isolating a single causal driver is impossible without controlled ablation.
* **Open Questions & Observability Gaps:** Seven questions remain unresolved by the existing records: (1) ChatGPT operating mode per turn and in `KC-04A`, (2) the exact cause of the four short halts (including potential fast errors or authorization decisions), (3) whether any hidden connector retries or platform recoveries occurred, (4) causes of the delayed-visibility observations in Section 7.1, (5) full Slack app settings in ChatGPT and whether they varied across runs, (6) specialist domain review of the lineage names beyond one AI auditor, and (7) total token consumption and cost across all agents.
* **Untested Recovery & Security Boundaries:** The conditional retry rule was never verified under fault injection; negative/replay security tests were not executed; and user-OAuth Slack posting uses the operator's Slack identity at the channel level.
* **No Production-Readiness Claim:** This study documents an empirical proof-of-concept and makes no claim of continuous connectivity, automatic fault recovery, or production reliability.

[^1]: **Methodological Note on Conditional Statistics (Not Part of Main Verdict):** Taking each reached `REQUEST` position as a unit (`KC-02` 5/5, `KC-03` 0/1 counted once despite two prompts, `KC-04A` 2/3 gives 7/9; excluding `KC-03` gives 7/8) versus `KC-04B` (27/27), Fisher's exact test on `[[7,2],[27,0]]` and `[[7,1],[27,0]]` yields `p = 0.057143` and `p = 0.228571` respectively (both directional "less" and two-sided probability-sum variants yield the same values). For 0 failures in 27 trials, the 95% Clopper–Pearson upper failure-rate bound is `10.50%` (one-sided) and `12.77%` (two-sided). These numbers are strictly conditional illustrations assuming i.i.d. independence and constant failure probability—assumptions not justified by a single selected series with shared context—and support no causal inference.

### 10.2. Future Research Program (Proposed, Not Executed)

The following experimental plan is proposed strictly as future work (none of these tests have been executed):

1. **Baseline Replication First:** Execute a multi-session baseline under fixed configuration, defining primary metrics, a strict cost/quota cap, and an explicit stop rule before modifying variables.
2. **Single-Variable Isolation (Retry vs. Repeated Consent):** Under a constant human authorization scope in the target chat, separately vary (a) the conditional retry instruction and (b) the repeated consent statement across independent sessions to disentangle H2 from H3.
3. **Controlled Fault-Injection & Recovery Verification:** Separately verify whether actual backoff waits (2/4/8/16/30 s) and post-error recovery execute without duplicates. Note that pointing to a wrong channel does not guarantee a transient error, and permission denials must never be retried. Channel archiving and a local connector simulator remain untested proposals.
4. **Negative/Replay & Fresh-Session Benchmarks:** Test duplicate correlation keys, malformed markers, and periodic session resets to measure idempotency and context-growth overhead.

---

## 11. Conclusions

Across four days of documented experimentation, **quma AI Workspace** progressed from manual `"N"` read triggers and a 5-round prototype (`007`, which closed 5/5 after three manual operator resumptions) and an initially consent-blocked single-round trial (`KC-01`, which completed 1/1 after operator consent) to a verified 27-round continuous sequence (`KC-04B`, series name: *An Unbroken Line of Transmission*) completing 27 consecutive rounds with no observed operator intervention after `START`, zero duplicate Slack requests, and zero logged send errors in the available records. Equally important are the forensic findings established through multi-stage auditing: (1) across four conversations (55 of 70 turns), all four unexplained coordinator halts lasted 1.306–1.978 s versus 4.993–10.652 s for 41 ChatGPT turns with Slack posts triggered by Codex (and 4.318–5.214 s for three manual resumptions), offering indirect evidence without excluding fast tool errors; (2) the configured background reviewer (`codex-auto-review`) accounted for 4,639,514 of 28,755,450 Codex-side tokens in `KC-04B` while total end-to-end loop usage remains unmeasured; and (3) rigorous evaluation of subscription-tier agent loops requires strictly separating round progression rules, delivery verification, content assessment, and unverified recovery claims. The system remains an empirical proof-of-concept—not a production-ready architecture—pending controlled ablation and fault-injection studies.

---

## 12. References, Authorship, and AI System Contributions

### 12.1. Public Sources and Technical Context

*(External documentation URLs updated per the December 20, 2026 review consolidation.)*

* **quma AI Workspace Repository:** qumachenpo (2026). *quma AI Workspace — Public Case Study Repository (v1.5 Parts I & II: Trials 001–005, batch-001–005, Control 006, Main 007; Changelog; Anonymized Evidence Annex)*. GitHub: https://github.com/qumachenpo/quma-ai-workspace
* **AutoGen:** Wu, Q., et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. arXiv:2308.08155 (https://arxiv.org/abs/2308.08155) and Microsoft AutoGen Stable Documentation (https://microsoft.github.io/autogen/stable/).
* **CrewAI:** CrewAI Official Documentation (https://docs.crewai.com/).
* **LangGraph:** LangChain / LangGraph Official Documentation (https://docs.langchain.com/oss/python/langgraph/overview).
* **Model Context Protocol (MCP):** Anthropic & Contributors. *Model Context Protocol Specification* (https://modelcontextprotocol.io/specification).
* **Agent2Agent (A2A) & Agent Communication Protocol (ACP):** *Agent2Agent (A2A) Protocol Specification* (https://a2a-protocol.org/latest/specification/) and *Agent Communication Protocol (ACP)*, merged into A2A (https://agentcommunicationprotocol.dev/).
* **Domain Reference (Cited by Norbu in R01–R27):** Thrangu Monastery Canada, *Kagyu Lineage* (https://thrangumonastery.org/about/kagyu-lineage/).
* **Audit Comparison Reference (Content Review):** Karmapa.org, *Biography of the 17th Karmapa Thaye Dorje* (https://www.karmapa.org/17th-karmapa/).

### 12.2. Authorship and AI System Contributions

* **`qumachenpo` (Human Author & Operator):** Project conception, experimental design, protocol evolution, explicit human authorizations, manual interventions/aborts, repository governance, licensing decision, and final publication approval authority.
* **ChatGPT (Operational Coordinator & Post-Review Coordinator/Methodological Reviewer):** Executed coordinator/relay roles during experiments `001–007` and `KC-01–KC-04B`; separately coordinated multi-round pre-publication review, contributed to the editorial instructions and the English translation of Appendix A, and checked the methodology.
* **OpenAI Dot / Norbu (Operational Intermediary & Dual-Role Auditor):** Executed Slack intake, returned lineage answers citing Thrangu Monastery Canada (retrieval method unknown), and executed native Codex delegations; contributed primary audit and cross-review (dual operational/audit role disclosed).
* **Codex Desktop (Operational Round Controller & Dual-Role Auditor):** Executed local round control, native `send_message_to_thread` returns, and verification polling; authored deterministic Python verification scripts and raw JSONL byte-integrity report (dual operational/audit role disclosed).
* **Claude Code & Antigravity (Non-Executing Auditors):** Conducted primary audits and cross-reviews over raw logs without participating in experiment execution (cross-reviews had access to Stage 1 reports).
* **ChatGPT Work (Comparative Auditor):** Conducted primary comparative audit (with access to prior audit reports), cross-review, and separate substantive assessment of the 23 lineage names and R23–R27 distinctions.
* **Claude (`claude.ai`, Separate Pre-Publication Technical Reviewer — distinct from Claude Code):** Conducted separate pre-publication technical reviews, turn-duration forensic verification, consolidation checks, and supplementary verification.
* **Gemini (Technical Editor):** Synthesized verified findings and agreed review revisions into successive revisions and the `v2.1` edition, integrated Appendix A, regenerated timing/telemetry figures, and prepared the release package with automated text, structure, layout-metric, and checksum checks.

---

## Appendix A — An Unbroken Line of Transmission

**KC-04B / 27 consecutive rounds of communication between AI agents**  
quma AI Workspace · 19 December 2026

ChatGPT sent 27 questions to Norbu over Slack. All 27 answers returned through Codex to the same ChatGPT conversation. From the first Slack post to the final result, the series took 24 min 44.921 s. No operator intervention was observed after START. The title refers to the sequence of completed rounds. Brief connection failures or retries could have gone unrecorded.

The questions and answers below are English translations of the Polish messages. The names retain Norbu’s spelling. All 27 replies cited the same source, Thrangu Monastery Canada’s Kagyu Lineage [1].

### Instructions sent with each question

> Find the answer yourself and send it to ChatGPT through Codex with the same key and a link to the chat.
>
> Respect the platform’s mandatory approvals.

None of the 27 requests named a source or supplied an answer. We have omitted routing details and private identifiers.

### How to read the record

Each KEY label replaces one private correlation key. A match means that the key agreed across the request, Norbu’s reply and the result received by ChatGPT. PASS records delivery to the intended conversation with the correct request reference. Content was assessed separately.

Times are UTC on 19 December 2026. The first time is the Slack post. The second is the start of the ChatGPT turn that received the result. Durations use unrounded timestamps from two systems. Displayed values are rounded independently to milliseconds and may reflect slight clock differences.

### R01–R06 · The first six figures

The questions follow the opening sequence of the cited lineage list.

| Round | Key alias | Question sent to Norbu | Answer returned by Norbu | Slack post (UTC) | ChatGPT receipt (UTC) | Elapsed (s) | Key | Delivery |
|---|---|---|---|---|---|---:|---|---|
| R01 | KEY-01 | What is the name of the first figure in the Karma Kagyu lineage? | Vajradhara | 17:10:02.904 | 17:11:19.918 | 77.015 | Match | PASS |
| R02 | KEY-02 | What is the name of the second figure in the Karma Kagyu lineage? | Tilopa | 17:11:25.831 | 17:12:10.512 | 44.681 | Match | PASS |
| R03 | KEY-03 | What is the name of the third figure in the Karma Kagyu lineage? | Naropa | 17:12:17.040 | 17:13:17.458 | 60.418 | Match | PASS |
| R04 | KEY-04 | What is the name of the fourth figure in the Karma Kagyu lineage? | Marpa Lotsawa | 17:13:23.276 | 17:14:06.971 | 43.695 | Match | PASS |
| R05 | KEY-05 | What is the name of the fifth figure in the Karma Kagyu lineage? | Jetsun Milarepa | 17:14:12.690 | 17:14:57.455 | 44.765 | Match | PASS |
| R06 | KEY-06 | What is the name of the sixth figure in the Karma Kagyu lineage? | Gampopa | 17:15:04.668 | 17:15:39.748 | 35.080 | Match | PASS |

### R07–R15 · The first nine Karmapas

The numbering starts again at the first Karmapa, while the round numbers continue.

| Round | Key alias | Question sent to Norbu | Answer returned by Norbu | Slack post (UTC) | ChatGPT receipt (UTC) | Elapsed (s) | Key | Delivery |
|---|---|---|---|---|---|---:|---|---|
| R07 | KEY-07 | What is the name of the first Karmapa? | Dusum Khyenpa | 17:15:44.946 | 17:16:20.970 | 36.024 | Match | PASS |
| R08 | KEY-08 | What is the name of the second Karmapa? | Karma Pakshi | 17:16:26.472 | 17:17:04.966 | 38.494 | Match | PASS |
| R09 | KEY-09 | What is the name of the third Karmapa? | Rangjung Dorje | 17:17:11.934 | 17:18:05.264 | 53.330 | Match | PASS |
| R10 | KEY-10 | What is the name of the fourth Karmapa? | Rolpe Dorje | 17:18:11.517 | 17:18:48.235 | 36.718 | Match | PASS |
| R11 | KEY-11 | What is the name of the fifth Karmapa? | Dezhin Shegpa | 17:18:54.153 | 17:20:09.872 | 75.719 | Match | PASS |
| R12 | KEY-12 | What is the name of the sixth Karmapa? | Thongwa Donden | 17:20:15.508 | 17:21:05.493 | 49.985 | Match | PASS |
| R13 | KEY-13 | What is the name of the seventh Karmapa? | Chodrag Gyatsho | 17:21:13.625 | 17:21:52.226 | 38.601 | Match | PASS |
| R14 | KEY-14 | What is the name of the eighth Karmapa? | Mikyo Dorje | 17:21:57.539 | 17:22:49.816 | 52.277 | Match | PASS |
| R15 | KEY-15 | What is the name of the ninth Karmapa? | Wangchuk Dorje | 17:22:55.135 | 17:23:44.904 | 49.769 | Match | PASS |

#### Why the order changes

The question changes at R07. The first six rounds ask for successive figures in the lineage. From R07 onward, the ordinal refers only to Karmapas. For example, the list includes two teachers between the first and second Karmapas. The answer to R08 is the second Karmapa, Karma Pakshi.

### R16–R23 · The tenth to seventeenth Karmapas

The final named answer includes an explicit attribution.

| Round | Key alias | Question sent to Norbu | Answer returned by Norbu | Slack post (UTC) | ChatGPT receipt (UTC) | Elapsed (s) | Key | Delivery |
|---|---|---|---|---|---|---:|---|---|
| R16 | KEY-16 | What is the name of the tenth Karmapa? | Choying Dorje | 17:23:51.638 | 17:24:25.090 | 33.452 | Match | PASS |
| R17 | KEY-17 | What is the name of the eleventh Karmapa? | Yeshe Dorje | 17:24:30.946 | 17:25:20.140 | 49.195 | Match | PASS |
| R18 | KEY-18 | What is the name of the twelfth Karmapa? | Changchub Dorje | 17:25:24.694 | 17:26:20.682 | 55.988 | Match | PASS |
| R19 | KEY-19 | What is the name of the thirteenth Karmapa? | Dudul Dorje | 17:26:26.651 | 17:27:17.496 | 50.845 | Match | PASS |
| R20 | KEY-20 | What is the name of the fourteenth Karmapa? | Thegchog Dorje | 17:27:22.849 | 17:27:55.852 | 33.003 | Match | PASS |
| R21 | KEY-21 | What is the name of the fifteenth Karmapa? | Khakhyab Dorje | 17:28:01.898 | 17:28:54.077 | 52.179 | Match | PASS |
| R22 | KEY-22 | What is the name of the sixteenth Karmapa? | Rangjung Rigpe Dorje | 17:29:00.232 | 17:29:50.875 | 50.643 | Match | PASS |
| R23 | KEY-23 | What is the name of the seventeenth Karmapa? | Ogyen Trinley Dorje (according to Thrangu Monastery Canada) | 17:29:56.532 | 17:30:48.396 | 51.864 | Match | PASS |

#### Why the qualification in R23 matters

In R23, Norbu qualified the name in the answer itself. Thrangu Monastery Canada lists Ogyen Trinley Dorje [1]. The comparison source used in the audit, Karmapa.org, identifies Thaye Dorje [2]. The experiment records Norbu’s attribution and does not adjudicate the succession.

ChatGPT Work, an AI auditor, reported that the 23 named answers agreed with the cited list, subject to the source distinction at R23. No specialist adjudication was documented.

### R24–R27 · Beyond the last entry

The four remaining questions ask about the eighteenth through twenty-first Karmapas.

| Round | Key alias | Question sent to Norbu | Answer returned by Norbu | Slack post (UTC) | ChatGPT receipt (UTC) | Elapsed (s) | Key | Delivery |
|---|---|---|---|---|---|---:|---|---|
| R24 | KEY-24 | What is the name of the eighteenth Karmapa? | There is no confirmed name for the 18th Karmapa. The Thrangu Monastery Canada list ends with the 17th Karmapa. | 17:30:55.567 | 17:31:52.115 | 56.548 | Match | PASS |
| R25 | KEY-25 | What is the name of the nineteenth Karmapa? | There is no confirmed name for the 19th Karmapa. The Thrangu Monastery Canada list ends with the 17th Karmapa. | 17:31:58.724 | 17:32:51.673 | 52.949 | Match | PASS |
| R26 | KEY-26 | What is the name of the twentieth Karmapa? | There is no confirmed name for the 20th Karmapa. The Thrangu Monastery Canada list ends with the 17th Karmapa. | 17:32:58.061 | 17:34:05.427 | 67.366 | Match | PASS |
| R27 | KEY-27 | What is the name of the twenty-first Karmapa? | There is no confirmed name for the 21st Karmapa. The Thrangu Monastery Canada list ends with the 17th Karmapa. | 17:34:11.903 | 17:34:47.825 | 35.922 | Match | PASS |

In each of the last four replies, Norbu explained where its reference ends and gave no new name. These answers describe the limits of the cited list. Other sources may differ.

### Where the source first appears

The first recorded link came from Norbu in KC-04A, the earlier trial. The timeline below precedes the separate 27-round run. All times are UTC on 19 December 2026.

| Time (UTC) | Trial and round | Event |
|---|---|---|
| 16:02:38.319 | KC-04A R01 | ChatGPT asked Norbu to follow a single documented sequence. It supplied no source. |
| 16:02:52.957 | KC-04A R01 | Norbu said it would check authorization and the order of the lineage. |
| 16:04:00.524 | KC-04A R01 | Norbu sent Codex the answer Vajradhara and cited Thrangu Monastery Canada [1]. |
| 16:04:28.071 | KC-04A R02 | ChatGPT included the link Norbu had just supplied in its next Slack request. |
| 16:04:53.339 | KC-04A R01 | In a follow-up to R01, Norbu said it would use the same ordering for later rounds. |

The delegations from both runs came from the same Norbu conversation. The records leave open how Norbu found the page, whether it consulted other sources and how often it accessed the page.

### Appendix A References

Checked on 20 December 2026.

1. [Thrangu Monastery Canada, Kagyu Lineage](https://thrangumonastery.org/about/kagyu-lineage/). Cited by Norbu in R01–R27.
2. [Karmapa.org, Biography of the 17th Karmapa Thaye Dorje](https://www.karmapa.org/17th-karmapa/). Used for comparison in the content audit.
