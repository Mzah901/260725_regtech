# Index of public legal sources and APIs (bahan hukum primer, sekunder, tersier)

**Status:** _Draft, not yet reviewed by the owner._ Checked on 15 December 2026. Method and limits: `experiments/2026-11-14-scraping-rules-memo.md` (section "Follow-up, 15 Dec 2026").
Experimental. Unverified unless marked as reviewed. Not legal advice, and not legal research to rely on.

Rules for collecting from these sites are in [`docs/scraping-rules.md`](scraping-rules.md); this index does not override them.

## How to read it

- **API**: a machine-readable interface. "Responds" means one test request on 15 Dec 2026 returned data or a clear API error (such as "key missing"). It is not permission.
- **Crawl?** is a first reading from robots.txt and from whether a bot wall answered the test request. Terms pages were not read unless stated.
  - **API**: use the API, within its limits.
  - **Go, politely**: robots.txt allows it and no bot wall was seen. One request at a time, a pause between requests, an honest user agent.
  - **By hand**: a bot wall (such as "Just a moment..."), a robots rule, or the site's own terms stand in the way. Read and download by hand only. Never automate past a challenge.
  - **Unknown**: the site did not answer the test.
- A "By hand" source is never handed to a different agent, model or user agent to get past the block (checklist item 8 in `docs/scraping-rules.md`).
- Text for citation always comes from an official source (rule in `docs/scraping-rules.md`). Independent and commercial indexes are for finding and cross-checking, not for quoting.

## 1. Bahan hukum primer (primary)

### 1a. Regulations: official indexes

| Source | Holds | API | robots.txt | Crawl? |
|---|---|---|---|---|
| [peraturan.go.id](https://peraturan.go.id) (Kementerian Hukum) | Central and regional regulations, official PDFs, status and relations | None found | Allows all | Go, politely |
| [jdihn.go.id](https://jdihn.go.id) (JDIH Nasional, BPHN) | National index fed by member JDIH portals | `/api/` and `/search-api/` exist but are disallowed | Allows all bots (AI bots named) except those two paths | Go, politely, outside the API paths |
| [peraturan.bpk.go.id](https://peraturan.bpk.go.id) (BPK) | UU to Perda, with status notes (amended, repealed) | None found | Allows all except admin and account paths | By hand (bot challenge on parts of the site) |
| Ministry, agency and regional JDIH portals | Each body's own regulations | Varies | Varies | Check each portal; not surveyed |

### 1b. Court decisions

| Source | Holds | API | robots.txt | Crawl? |
|---|---|---|---|---|
| [mkri.id](https://www.mkri.id/perkara/persidangan/putusan) (Mahkamah Konstitusi) | Decisions filterable by case type (PUU, SKLN, ...), hearing transcripts (risalah) as PDFs | None found | No robots.txt (404) | By hand (the decision list answered with a bot challenge) |
| [s.mkri.id](https://s.mkri.id) (MK file host) | Decision PDFs, linked from mkri.id | None | Allows all | One PDF at a time, by link; no crawling of the list |
| [putusan3.mahkamahagung.go.id](https://putusan3.mahkamahagung.go.id) (Direktori Putusan MA) | Decisions of the MA and lower courts | None found | `Content-Signal: search=yes, ai-train=no, use=reference` | By hand (bot challenge; heavy personal data) |
| [jdih.mahkamahagung.go.id](https://jdih.mahkamahagung.go.id) (JDIH MA) | PERMA, SEMA and other MA rules | None found | Same Content-Signal as above | By hand |
| SIPP of each court (e.g. sipp.pn-jakartapusat.go.id) | Case-tracking records | None found | Same Content-Signal as MA | By hand (personal data) |
| [komisiyudisial.go.id](https://www.komisiyudisial.go.id) (Komisi Yudisial) | Decision analyses, reports | None found | Allows all | Go, politely |

### 1c. Independent and commercial indexes (primary material, reworked)

| Source | Holds | API | robots.txt | Crawl? |
|---|---|---|---|---|
| [datahukum.com](https://www.datahukum.com) (LeIP with The Asia Foundation, per a news report; launched December 2026) | Consolidated regulations with amendment history and status, MK follow-up regulations, case-law index (yurisprudensi), MA chamber agreements, colonial-era regulations | None found (`/api` returns 403) | Allows all, sitemap listed | Go, politely, once the terms are read |
| [pasal.id](https://pasal.id) | Statutes, MK decisions, relations between laws | MCP connector; `/api/v1` gives metadata and links with a free token (memo of 14 Nov) | Search, account and some API paths off-limits | API and MCP only; terms ban bulk extraction |
| [justisio.com](https://justisio.com) | Regulation hubs with status counts, consolidated regulations, AI search | `/api/` exists but is disallowed | Disallows `/api/`, `/dashboard/`, `/login` | By hand; terms not read |
| [hukumonline.com](https://www.hukumonline.com/pusatdata/) (Pusat Data) | Large regulation and decision collection; most is paid | None public | Allows all except some file types | By hand, login-free statute copies only (see conflict note) |

## 2. Bahan hukum sekunder (secondary)

| Source | Holds | API | robots.txt | Crawl? |
|---|---|---|---|---|
| [Jurnal Legislasi Indonesia](https://e-jurnal.peraturan.go.id/index.php/jli) (Kementerian Hukum) | Law journal articles | OAI-PMH responds (`/oai?verb=Identify`) | Not checked | API |
| Other OJS law journals (university and agency) | Articles | Most OJS sites have an OAI-PMH endpoint; test each one | Varies | API where it responds. Jurnal Konstitusi (MK) answered with a bot challenge |
| [DOAJ](https://doaj.org/api/) | Index of open-access journals and articles (96 journals match "hukum") | Responds, no key | Not checked | API |
| [Garuda](https://garuda.kemdikbud.go.id) and [SINTA](https://sinta.kemdikbud.go.id) (Kemdiktisaintek) | Indonesian journal index and ranking | None documented | Did not answer | Unknown |
| [OpenAlex](https://api.openalex.org), [Crossref](https://api.crossref.org), [Semantic Scholar](https://api.semanticscholar.org) | Global scholarly metadata | Respond; OpenAlex shares a small daily budget without a key, Semantic Scholar rate-limited (429) | n/a | API |
| Naskah akademik: [bphn.go.id](https://bphn.go.id), DPR ([dpr.go.id](https://www.dpr.go.id), berkas.dpr.go.id), agency JDIH "dokumen pembentukan" pages | Academic drafts of bills and regulations | None found; no single public index found | bphn.go.id and dpr.go.id refused the test (403) | By hand |
| [neliti.com](https://www.neliti.com) | Indonesian research repository | None found | Refused the test (403) | By hand |
| Open datasets: [ID_Regulations](https://huggingface.co/datasets/horelulus/ID_Regulations) and [ID_REG_Parsed](https://huggingface.co/datasets/horelulus/ID_REG_Parsed) (Apache-2.0), [ID_REG_DB_2511](https://huggingface.co/datasets/Azzindani/ID_REG_DB_2511) (CC-BY-4.0), [Indonesian legislation corpus](https://data.mendeley.com/datasets/8wpjvhh7g2) (Mendeley), [indo-law](https://github.com/ir-nlp-csui/indo-law) (UI, court decisions) | Scraped or parsed legal text built by others | Download | n/a | Download; accuracy and licence not checked |

## 3. Bahan hukum tersier (tertiary)

| Source | Holds | API | robots.txt | Crawl? |
|---|---|---|---|---|
| [KBBI Daring](https://kbbi.kemendikdasmen.go.id) (Badan Bahasa) | Official Indonesian dictionary | None found | Disallows all bots (`Disallow: /` for `*bot`) | By hand |
| [Wikipedia (id)](https://id.wikipedia.org/w/api.php) | Encyclopedia | MediaWiki API responds, no key | Crawling pages is restricted; use the API | API |
| [Hukumonline Kamus](https://www.hukumonline.com/kamus/) | Legal dictionary | None public | As above | By hand (see conflict note) |

## 4. Data and comparison APIs

| Source | API | Use in the lab |
|---|---|---|
| [BPS Web API](https://webapi.bps.go.id) | Responds; needs a free key and a domain code | Statistics for NA background and impact analysis |
| [Satu Data Indonesia](https://data.go.id) | The CKAN path (`/api/3/action/`) returned 404; current API not found | Government datasets |
| [World Bank API](https://api.worldbank.org/v2/) | Responds, no key. WGI Regulatory Quality is `GOV_WGI_RQ.EST` with `source=3` | Regulatory quality figures from the source |
| [legislation.gov.uk](https://www.legislation.gov.uk) | Responds; Atom and XML, no key | Model of official consolidated text with an API |
| [Federal Register](https://www.federalregister.gov/developers) (US) | Responds, no key | Model of a daily regulation feed |
| [GovInfo](https://api.govinfo.gov) and [Congress.gov](https://api.congress.gov) (US) | Respond; need a free key | Model of bill and law tracking |
| [EU Publications Office SPARQL](https://publications.europa.eu/webapi/rdf/sparql) | Endpoint page responds | EUR-Lex metadata, Akoma Ntoso context |
| [GitHub API](https://docs.github.com/rest) | Responds | Repo automation |

## Rules for using any key

API keys are secrets. Keep them in local environment variables, never in this repo (CLAUDE.md, Security Rules).

## Conflict note

The author works at Hukumonline, which sells a regulation database. It is listed because its login-free pages are public. No Hukumonline account, paid content or internal material is used by the lab.

Independent personal research. Not affiliated with or endorsed by any employer.
