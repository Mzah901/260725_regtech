# Regulatory AI Labs

AI applied to Indonesian regulatory compliance, using public sources only
(peraturan.go.id, JDIH portals, Pasal.id, official gazettes, published court decisions).

- `CLAUDE.md` — working rules and guardrails for AI-assisted development
- `docs/PROJECT_CONTEXT.md` — goals, conventions, decisions
- `experiments/` — one log file per experiment (`YYYY-MM-DD-short-name.md`)
- `data/` — datasets built from public sources, each with a data dictionary
- `scripts/` — small Python scripts (run from the repo root)
- `site/` — page templates (the map template, the lab home page and the 404 page)
- `content/beyond-statutes/` — the Beyond Statutes notes, one Markdown file each. Start a file with a
  `---` header (`title`, `rank`, `tag`), write paragraphs, and link to another note with `[[Its title]]`.
  The build makes a page per note with its links and backlinks, and fills the home page's chapter list.
- `content/column/` — the Column: dated opinion posts, one Markdown file each, with a `---` header
  (`title`, `date` as YYYY-MM-DD, `tag`). Built to statuta.id/column/ with an RSS feed at /column/feed.xml.
- `.github/workflows/pages.yml` — publishes the website at https://statuta.id

## Experiments

| Date | Experiment | View | Files |
|---|---|---|---|
| 2026-11-26 | [UU 27/2026 old-to-new article map: wages (pilot)](experiments/2026-11-26-uu27-pengupahan-map.md) | [Map and column notes](data/penyandingan/uu27-2026/README.md) | `data/penyandingan/uu27-2026/` |
| 2026-11-22 | [GitHub as infrastructure for law-making (research note)](experiments/2026-11-22-github-legal-production.md) | [Research note with diagram](docs/github-legislation.md) | `docs/github-legislation.md`, `content/column/github-sebagai-ruang-legislasi.md` |
| 2026-11-14 | [Rules for scraping legal sources, with an index of public sources and APIs (memo)](experiments/2026-11-14-scraping-rules-memo.md) | [Memo and checklist](docs/scraping-rules.md), [source index](docs/public-sources-index.md) | `docs/scraping-rules.md`, `docs/public-sources-index.md` |
| 2026-11-14 | [Consolidated UU ITE (pilot)](experiments/2026-11-14-uu-ite-consolidation.md) | [Consolidated text](data/consolidation/uu-ite/uu-ite-konsolidasi.md) ([PDF](data/consolidation/uu-ite/uu-ite-konsolidasi.pdf)) | `data/consolidation/uu-ite/`, `scripts/consolidate.py` |
| 2026-10-11 | [Legal Industry Map (pilot)](experiments/2026-10-11-legal-industry-map.md) | [Interactive map](https://claude.ai/artifact/9iALtpMBCiDZXF4x5zytDw) | `data/legal_industry_map.csv`, `site/legal-industry-map.html` |

The interactive views are also live at https://statuta.id.

## How we work

AI agents run most of the work; only the owner can mark a result as reviewed.
Idea → sort → run → validate (owner only) → record → publish (a separate decision).
These steps started on 2 January 2027. Before that, a result could be published before the owner had checked it, so read each log's status line.
What this means for readers: https://statuta.id/how-we-work/ (source: `content/pages/how-we-work.md`).

## Website: https://statuta.id

`python3 scripts/build_map.py` builds the site into `public/` (not committed).
GitHub Actions runs the same script on every push to check that the build works.
Publishing to GitHub Pages stays off until the repo variable `PAGES_ENABLED` is set to `true`.
After that, every merge into the default branch goes live.

The domain is registered at Hostinger; Hostinger only handles DNS, GitHub Pages hosts the site.
Setup checklist:

1. Hostinger hPanel → Domains → statuta.id → DNS: remove the default parking `A` record for `@`
   and any `www` record, then add four `A` records for `@`:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and one `CNAME` record: `www` → `mzah901.github.io`.
2. Repo Settings → Pages → Source: **GitHub Actions**.
3. Repo Settings → Secrets and variables → Actions → Variables: `PAGES_ENABLED` = `true`.
4. After DNS has updated (up to 24 hours): Settings → Pages → tick **Enforce HTTPS**.
5. GitHub account Settings → Pages → **Verify** statuta.id, so no one else can claim the domain on GitHub.

**Experimental. Unverified unless marked as reviewed. Not legal advice, and not legal research to rely on.**
Each experiment log says whether the owner has checked it. Outputs show whether an approach works, not that its results are accurate.

Source regulation text is public domain under Pasal 42 UU No. 28 Tahun 2014 tentang Hak Cipta.

*Independent personal research. Not affiliated with or endorsed by any employer.*
No workplace materials are used in this repo: no documents, methodology, workflows, people, sources or other internal information.
