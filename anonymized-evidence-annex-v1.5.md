# Anonymized Evidence Annex — Experiment 007 (v1.5)

- **Project:** quma AI Workspace
- **Operator:** qumachenpo
- **Proposed License:** CC BY 4.0 (pending final approval by qumachenpo)

## 1. Round-by-Round Chronology (UTC) — VERIFIED
| Round | Task | READY Received | REQUEST Slack | RESULT Received | ACK Slack | FINAL Received | CLOSED End | Resumes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R01 | 24+39=63 | 01:51:33.324 | 01:51:37.900 | 01:52:50.366 | 01:52:54.979 | 01:54:13.784 | 01:54:14.931 | 0 |
| R02 | 46+27=73 | 01:55:32.257 | 01:55:37.008 | 01:57:10.644 | 01:57:16.312 | 01:58:31.268 | 01:58:32.212 | 0 |
| R03 | 58+36=94 | 01:59:42.976 | 02:02:48.763 | 02:04:06.842 | 02:04:12.020 | 02:05:29.418 | 02:05:31.144 | 1 (REQ) |
| R04 | 67+48=115 | 02:06:41.382 | 02:06:46.374 | 02:08:39.194 | 02:08:44.357 | 02:10:00.613 | 02:10:02.337 | 0 |
| R05 | 89+54=143 | 02:11:16.547 | 02:13:32.979 | 02:14:49.754 | 02:20:36.698 | 02:21:55.209 | 02:21:57.662 | 2 (REQ+ACK) |

## 2. Pause-Duration Reconciliation (652.130 s vs. 664.980 s) — VERIFIED
| Stop Event | STOP Reply End (UTC) | Decision Turn Start (UTC) | STOP -> Decision (s) | Slack Post (UTC) | Decision -> Post (s) | STOP -> Post (s) |
| :--- | :--- | :--- | ---: | :--- | ---: | ---: |
| R03 pre-REQUEST | 01:59:44.281 | 02:02:44.051 | 179.770 | 02:02:48.763 | 4.712 | 184.482 |
| R05 pre-REQUEST | 02:11:18.032 | 02:13:29.207 | 131.175 | 02:13:32.979 | 3.772 | 134.947 |
| R05 pre-ACK | 02:14:51.147 | 02:20:32.333 | 341.186 | 02:20:36.698 | 4.365 | 345.551 |
| **Total (full precision)** | — | — | **652.130** | — | **12.850** | **664.980** |

Independent 3-decimal rounding of resume-to-Slack legs yields `4.712 + 3.773 + 4.366 = 12.851 s`; truncation yields `4.712 + 3.772 + 4.365 = 12.849 s`. Full-precision total is `12.850 s`.

## 3. 15 Observations for `read_thread` Medians
- **ChatGPT Work definition** (`reply_end` to first match, **VERIFIED** from control table): median = `60.104 s` (`60.104478 s`), min = `55.642 s`, max = `69.737 s`.
- **Codex definition** (`target_start` to first match, **REPORTED_BY_AUDITOR**): median = `63.580 s` (reported range `60.635–74.968 s`). Individual 15 Codex lag values are omitted from this annex because raw external rollout logs were not re-exported in this session.

| Round | Input | Work Lag (s) |
| :--- | :--- | ---: |
| R01 | READY | 55.642 |
| R01 | RESULT | 58.649 |
| R01 | FINAL | 61.663 |
| R02 | READY | 69.737 |
| R02 | RESULT | 57.278 |
| R02 | FINAL | 61.490 |
| R03 | READY | 60.104 |
| R03 | RESULT | 58.029 |
| R03 | FINAL | 59.755 |
| R04 | READY | 59.312 |
| R04 | RESULT | 58.766 |
| R04 | FINAL | 60.791 |
| R05 | READY | 62.741 |
| R05 | RESULT | 60.410 |
| R05 | FINAL | 62.053 |
