# GitHub as infrastructure for law-making (research note + column)

**Date:** 2026-11-22
**Status:** Research note owner-reviewed 2026-12-16 (no sample recorded). The column post is still a draft. Built with Claude Code.

**Output:**
- [`docs/github-legislation.md`](../docs/github-legislation.md): research note with a problem table, a solvability rating, foreign examples, a Mermaid diagram (bagan) and critiques
- [`content/column/github-sebagai-ruang-legislasi.md`](../content/column/github-sebagai-ruang-legislasi.md): the same argument as a short column post

## Question / hypothesis

Could a TAP MPR, or law-making in general, be produced and harmonised on GitHub? Which documented problems in Indonesian law-making would a Git workflow actually solve?

Hypothesis: Git can't confer legal validity, but it can solve the *text* problems (versioning, consolidation, transparency of drafts) and support harmonisation and participation. It can't solve the *political* ones (planning, off-the-record bargaining).

## Method

1. Checked the legal frame in Pasal.id: UU 12/2011 Pasal 46–47 (who coordinates harmonisation) and PP 71/2019 Pasal 20–21 (where public systems must store data).
2. Searched the web for the latest data on regulatory quality: PSHK 2025, Ministry of Law harmonisation figures, World Bank WGI.
3. Searched for foreign examples of Git and legislation (DC, EU LEOS, US House, Spain, Germany, France) and recorded for each one whether it is official or civic.
4. Rated each problem as Solves, Supports or Doesn't touch, and drew the workflow as a Mermaid diagram.
5. (Local follow-up, 2026-11-22) Read the owner's 2024 De Jure article on RIA+ and the Naskah Akademik, added it as problem P9 and mapped its five recommendations onto Git (section 2b). Checked Pasal 47 UU 12/2011 against UU 15/2019 and corrected the citation.

## Sources used

Listed in full at the end of [`docs/github-legislation.md`](../docs/github-legislation.md#sources), grouped as 01 Official / 02 Research and civil society / 03 Foreign examples.
No employer material was used. The owner's local folder "02 Konsolidasi dan Hukumonline" was not used and should stay out of this repo (guardrails 1–2).

## Tools and models

Claude Code (cloud session) with Claude Opus 5.5, the Pasal.id MCP connector and web search. Page fetches to pshk.or.id and kompas.id failed (host not reachable from the session), so those figures come from search-result summaries.

## Result

- **Hypothesis supported.** Two problems are solvable through Git: no official consolidated text (P7), and opaque drafting (P3, but only if publication is mandated). Four it can only support: harmonisation bottleneck, disharmony, participation, hyper-regulation. Two it doesn't touch: Prolegnas planning, and regulatory-quality perception.
- The owner's "branch per fraksi, merged by Baleg" idea fits UU 12/2011 Pasal 46 ayat (2) and Pasal 47 ayat (3) (the latter as amended by UU 15/2019). It needs a split between a `rancangan` branch (merged by Baleg) and `main` (moved only after plenary approval and promulgation).
- Every *official* foreign example keeps validity with the legislature and uses Git for text. The EU self-hosts, which answers the sovereignty problem raised by PP 71/2019 Pasal 20 ayat (2).

## Known limitations and error notes

- PSHK 2025 numbers (87.5%, 71.4%, 9 of 52) come from press summaries, not the PSHK PDF. They need checking.
- The newest PSHK regulation count found (42,996) dates from around 2019–2020.
- WGI figures are from a secondary aggregator, and the World Bank revised the series in December 2025.
- The owner's 2024 De Jure article is now used (P9, section 2b, one paragraph in the column). Its data covers 2018–2022 only. The column's voice still hasn't been reviewed by the owner.
- Pasal 47 ayat (3) UU 12/2011 was first cited in its original wording; UU 15/2019 changed it. Fixed. Other amendments to UU 12/2011 were not checked beyond Pasal 46–47.
- Second check, 15 Dec 2026 (model, not the owner): Pasal 46 ayat (2), Pasal 47 ayat (3) as amended by UU 15/2019, Pasal 96 UU 13/2022 and Pasal 20 PP 71/2019 match the Pasal.id text; Pasal 9 Perpres 87/2014 matches too. The Penjelasan of Pasal 7 ayat (1) huruf b UU 12/2011 is cut off in Pasal.id and stays Unknown. UU 13/2022 was not checked for changes to Pasal 46–47. The Pasal.id text of these laws is machine-parsed, not checked against the official PDF.

## What the owner reviewed and approved

The owner marked the research note as reviewed on 2026-12-16. No sample size or error count was recorded, so take this as the owner's approval, not as a measured check. The column post still says that its figures have to be checked against the original sources.
