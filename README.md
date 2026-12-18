# quma AI Workspace — AI agent communication case study

**Author:** qumachenpo  
**Release:** v1.5 (English)  
**Experiment dates:** December 16–18, 2026

This case study documents a supervised communication loop between ChatGPT, Slack, OpenAI Dot (Norbu), and Codex Desktop. The objective was to return task results and verified final reports to the same coordinator conversation without manual copy-pasting after scoped authorization.

## Results

Experiment 007 achieved functional closure in all five rounds, but full autonomy was not achieved.

| Metric | Observed result |
| --- | ---: |
| Closed rounds | 5/5 |
| Rounds without in-round intervention | 3/5 |
| Rounds uninterrupted from START | 2/5 |
| Native Codex deliveries | 15/15 |
| Automatic Slack posts in the original coordinator turn | 7/10 |
| Stops / manual resumptions | 3 / 3 |
| Operator messages after START | 6 |
| Fully autonomous five-round series | 0/1 |

The technical root cause of the three stops remains unknown. No Slack API failure was established. This is a limited proof of concept, not evidence of production reliability, replay resistance, or full autonomy.

## Documents

- **Part I — From Manual “N” to a Supervised Closed-Loop Agent Communication:** [PDF](part-1-manual-n-to-closed-loop-v1.5-en.pdf) · [HTML source](part-1-manual-n-to-closed-loop-v1.5-en.html)
- **Part II — Five Rounds with Three Resumptions:** [PDF](part-2-five-rounds-001-007-v1.5-en.pdf) · [HTML source](part-2-five-rounds-001-007-v1.5-en.html)
- [Anonymized Evidence Annex](anonymized-evidence-annex-v1.5.md) — chronology, pause-duration reconciliation, and observation-lag measurements.
- [Changelog](CHANGELOG-v1.5.md) — editorial history.
- [SHA-256 checksums](SHA256SUMS.txt) — integrity manifest for the six original English v1.5 documents.

## Evidence and limitations

AI-assisted reviews were performed separately using overlapping records; agreement between reviewers is not independent proof. Some reviewers assessed their own prior actions. The public annex includes the 15 ChatGPT Work observations (median 60.104 s). The Codex median of 63.580 s is auditor-reported; its individual measurements are not reproduced here. Observation lag includes polling cadence. Raw logs and private identifiers are excluded from this public release, so readers cannot independently reconstruct every result from this package alone.

## License and attribution

The author, qumachenpo, selected the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) for this English-language case-study release on December 18, 2026. See [LICENSE](LICENSE).

The six original documents are retained byte-for-byte to preserve their audited checksums. Historical statements within them that the license was proposed or awaiting approval are superseded by this release-level notice. This English-only package excludes the Polish documents and the earlier bilingual ZIP mentioned in the changelog.

Suggested citation: qumachenpo (2026), *quma AI Workspace — AI agent communication case study*, v1.5 (English), CC BY 4.0.

The license does not extend to unpublished source records, credentials, private project files, third-party trademarks, or software not included in this release. The case study does not imply endorsement by any named service provider.

## Feedback

Technical critiques, reproducibility suggestions, and methods for diagnosing interrupted agent loops are welcome through GitHub Issues, if enabled.
