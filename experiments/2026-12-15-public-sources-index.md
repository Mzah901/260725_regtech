# Index of public legal sources and APIs

**Date:** 2026-12-15
**Status:** _Draft, not yet reviewed by the owner._ Built with Claude Code (Claude Opus 5.5).
Experimental. Unverified unless marked as reviewed. Not legal advice, and not legal research to rely on.

**Output:** [`docs/public-sources-index.md`](../docs/public-sources-index.md)

## Question / hypothesis

Which public sources of bahan hukum primer, sekunder and tersier can the lab find, read or harvest, and which of them offer a machine-readable interface (API) or allow polite crawling?
Hypothesis: the key Indonesian legal sources (regulations, court decisions) have no public API and are often behind bot walls, while scholarly, statistics and foreign legislation sources do have APIs.

## Method

1. Listed candidates from memory and from the owner's suggestions (datahukum.com, peraturan.go.id, peraturan.bpk.go.id, justisio, Hukumonline public pages, MA and MK decisions).
2. Sent one GET request to each candidate API endpoint or listing page, one second apart, with a plain user agent. Recorded the HTTP status and the start of the reply (data, API error, or a bot challenge page).
3. Read robots.txt for each site that answered.
4. Web search for each independent index, for MK and naskah akademik sources, for journal harvesting (OAI-PMH) and for open datasets of Indonesian legal text.
5. Reused the findings of the scraping memo (`docs/scraping-rules.md`, 14 Nov 2026) for Pasal.id, MA and BPK.
6. Gave each source a first "Crawl?" reading: API, Go politely, By hand, or Unknown.

## Sources used

The sites and endpoints linked in `docs/public-sources-index.md`. The datahukum.com operators and launch date come from a news search result (DDTC News), not from the site.

## Tools and models

Claude Code (desktop) with Claude Opus 5.5, `curl` for the test requests, web search. No new code.

## Result

- **Hypothesis supported.** No official Indonesian regulation or decision index offers a public API. JDIHN and Justisio have API paths but disallow them in robots.txt.
- **Court decisions are the hardest.** The MK decision list and Jurnal Konstitusi answered with a bot challenge; MA (Direktori Putusan, JDIH MA, court SIPP) sets `ai-train=no, use=reference` and sits behind a challenge. All are "by hand" for now.
- **Polite crawling looks possible** for peraturan.go.id, JDIHN (outside its API paths), Komisi Yudisial and datahukum.com (terms still unread).
- **APIs that responded:** Jurnal Legislasi Indonesia (OAI-PMH), DOAJ, OpenAlex, Crossref, Semantic Scholar (rate-limited), Wikipedia, BPS (key needed), World Bank, legislation.gov.uk, Federal Register, GovInfo and Congress.gov (key needed), GitHub.
- The Satu Data Indonesia CKAN path returned 404; KBBI Daring disallows all bots; BPHN, DPR and Neliti refused the test request (403); Garuda and SINTA did not answer.
- No single public index of naskah akademik was found.
- Four open datasets of Indonesian legal text were found on Hugging Face, Mendeley and GitHub.

## Known limitations and error notes

- A responding endpoint or an open robots.txt is not permission. Terms pages were not read for datahukum.com, Justisio, JDIHN (TLS error in November), the journal portals or the foreign APIs.
- A 403 or no reply from a plain `curl` request may be a bot filter, not a closed site. Those rows say what happened, not what a browser would see.
- Coverage, accuracy and licence of the open datasets were not checked.
- The first draft of the list (from memory) said Satu Data runs CKAN and gave a wrong World Bank indicator code. Both were caught by the test requests and corrected.
- Not exhaustive: ministry and regional JDIH portals, and university repositories, were not surveyed.

## Conflict-of-interest disclosure

The author works at Hukumonline, which sells a regulation database and is listed in the index. Only its login-free public pages are referenced.

## What the owner reviewed

Nothing yet.
