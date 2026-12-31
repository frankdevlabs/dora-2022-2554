# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is defined once in [`tracker.yaml`](tracker.yaml); identity values in the
> static docs are filled from it by `python3 bootstrap.py`. **Do not run it again**: it takes no
> options and overwrites `STATUS.md` with the empty template.

## What this repo is

A personal, open **legislative tracker** — not a software project. It follows one EU file:
**2020/0266 (COD)**, the *Digital Operational Resilience Act (DORA)*, adopted as **Regulation (EU) 2022/2554** (OJ 27 December 2022, in force
16 January 2023, applies from 17 January 2025; proposal COM(2020) 595 final) and its implementation. Subject: digital operational resilience
of the financial sector. (These facts come from [`tracker.yaml`](tracker.yaml).)

**Profile:** post-adoption. The status pages describe who applies the law, not who negotiated it. Implementation is in
[`docs/pipeline.md`](docs/pipeline.md) (level 2 acts, guidelines, reports, planned steps) and
[`docs/netherlands.md`](docs/netherlands.md); the writing rules are in [`docs/reporting-standard.md`](docs/reporting-standard.md).

**Scope guard:** this repo tracks `2020/0266 (COD)` **only**. The authoritative scope is [`tracker.yaml`](tracker.yaml)
(`file_id` vs `keep_apart`). Keep these apart:

- `2025/0360 (COD)`, digital omnibus: own tracker. **Only** its Article 8, which changes Article 19 DORA, is followed here.
- `2025/0383 (COD)`, market integration package: **only** who supervises DORA at significant market infrastructures.
- `2023/0205 (COD)`, financial data access (FIDA): **only** the addition to Article 2(1) DORA; withdrawal announced.
- `2023/0210 (COD)` and `2023/0209 (COD)`, payment services: they refer to DORA but do not change it.
- NIS2 and the Dutch Cyberbeveiligingswet; critical entities (CER); the Cyber Resilience Act (own tracker); Cybersecurity Act 2: not here.

"DORA" is also the San Francisco Declaration on Research Assessment and a set of software delivery metrics. Match on the full name or on
2022/2554. The Dutch text and the self-assessment tools are in a separate project, the [DORA explorer](https://dora.mrfrank.dev).

There is no build, no app, no test suite. The "code" is Markdown + YAML + three Python skill drivers.

## Three-layer architecture (the big picture)

The repo deliberately separates three layers so links stay stable as the file evolves:

| Layer | Folder | What it is | Mutability |
|---|---|---|---|
| **Primary sources** | `sources/` | Register of every official document; PDFs/DOCX committed (incl. LIMITE — see `NOTICE` §2) | append-only |
| **Operative-text extracts** | `extracts/` | Diffable plain-text transcriptions of the operative articles, one set per version | versioned |
| **Analysis** | `docs/` | Human-readable analysis linking *down* into the two layers above | living |

`extracts/adopted/` holds the **text in force** (`REG-2022-2554`, from the Official Journal), its corrections, and the accompanying directive
(`DIR-2022-2556`): quote from here. Rules: [`CLAUDE.md`](extracts/adopted/CLAUDE.md). The slices are listed in
[`tracker.yaml`](tracker.yaml) (`extract_slices`).
`extracts/implementation/` holds the **twelve level 2 acts**, their corrections and the Board of Appeal decision. Rules:
[`_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md).
`extracts/prior-law/` holds the **older EBA guidelines and PSD2 articles** that DORA replaced (selected paragraphs).
`extracts/proposals/` holds the parts of **pending proposals** that touch DORA, and the ECB opinion.
`extracts/transposition-nl/` holds the **Dutch act and decree**, in Dutch.
`extracts/council/` and `extracts/parliament/` hold only the transcription guides: the negotiation closed in 2022.

## Single sources of truth (don't hand-edit downstream copies)

- **`data/documents.yaml`** is the canonical document register. `sources/README.md` is its *rendered*
  table — edit the YAML, then update the table to match. Never edit the table alone.
- **`data/tracker-state.yaml`** is **auto-maintained by the daily tracker routine** (a scheduled remote
  agent that hashes watched source pages T1-*/T2-*/T3-*). The header says "Do not edit by hand" — respect it.
- **`data/positions.csv`** backs the institutional/provision comparison; keep it in sync with the
  `docs/provisions/*` and `docs/institutional-positions.md` prose.
- **`STATUS.md`** is the one-screen current snapshot (format spec: `docs/reporting-standard.md`);
  **`TIMELINE.md`** is the full sourced chronology. `STATUS.md`'s "What changed" table (headline subset) and
  its full counterpart **`docs/what-changed.md`** (every tracked provision, deep-linked to the operative
  extracts) are the authority on what DORA changed and what later acts change in DORA — consult them before
  you assert a rule.

## Adding a level 2 act, corrigendum or supervisory text (the live workflow)

Follow [`extracts/implementation/_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md). In short: register the
document, make the text version with `oj_extract.py` from the Official Journal XHTML, check it word for word, and link it from
[`docs/pipeline.md`](docs/pipeline.md) and the provision page. Guidelines, reports and statements of the European supervisors are registered
as PDF; they are not transcribed.

## Adding a Council compromise text (closed for this file)

DORA was adopted in 2022, so no new compromise text is expected. If a Council text on a proposal that amends DORA must be
transcribed, **use the `transcribe-council-extract` skill** and read `extracts/council/_TRANSCRIPTION_GUIDE.md` first.

Why this is non-trivial: the PDFs carry tracked changes (~~strikethrough~~ = deletion, **bold** = addition).
Plain `pdftotext`/`get_text()` **destroys that formatting** and merges old+new tokens (e.g. `9672 hours`
for "~~72~~ **96** hours"), silently producing *wrong legal text*. The skill's `pdf_changes.py` recovers
the markup from the PDF's structure; `render_pdf.py` page images are the cross-check (esp. for inline
single-number/short-word swaps, which `pdf_changes.py` can flip). Both must agree before committing.

Driver commands (run from repo root; `pip install pymupdf cffi` first — `cffi` is required):

```bash
# 1. Map every change (DELETED/NEW/AMENDED) before writing — the guardrail
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --all --mode summary
# 2. Extract consolidated + marked text to transcribe from
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --pages 2-16 --mode both
# 3. Visual cross-check (read the /tmp/*.png with the Read tool; start with the cover page)
python3 .claude/skills/transcribe-council-extract/render_pdf.py "<source.pdf>" --pages 1,18,19
# 4. Internal link + #anchor check (must end "0 broken") — mirrors the lychee CI
python3 .claude/skills/transcribe-council-extract/linkcheck.py .
```

Transcribe the **consolidated** result (changes applied, markup not reproduced), using the document's
**own** article/recital numbering (numbering shifts between versions — never copy a later version's numbers
onto an earlier text). Mark whole-provision deletions `[DELETED in ST <nnnn>/26]`, undecided source
brackets `[...]` preserved as-is, illegible passages `[illegible in source]`. Then branch
`extracts/st-<nnnn>-<yyyy>`, commit the file-set (not the `/tmp` PNGs), and PR to `main`.

## Adding an EP committee text (closed for this file)

Only two pending files matter: amendments to Article 8 of `2025/0360 (COD)`, and to the passages on DORA in `2025/0383 (COD)`. **Use
the `transcribe-parliament-extract` skill** and put the result in `extracts/proposals/`; rules live in
`extracts/parliament/_TRANSCRIPTION_GUIDE.md`.
Unlike Council texts there is no tracked-change redline to recover — transcribe the discrete amendments
as tabled (so `pdf_changes.py` does **not** apply). The **primary** read method is the **Read tool on
the committed PDF** (it renders the pages); `render_pdf.py` is an optional cross-check only if pymupdf is
available.

Two recurring traps:
- **Scope.** Check the interinstitutional reference on the cover page against `keep_apart` in `tracker.yaml`, and transcribe only the
  amendments to the articles named there.
- **doceo is WAF-blocked.** `www.europarl.europa.eu/doceo/...` returns HTTP 202 (AWS-WAF JS challenge)
  to all non-browser clients, for both `.pdf` and `.docx` — `curl`/WebFetch get 0 bytes. Confirm
  existence/metadata via the committee *documents* pages and OEIL, but obtain the operative text with the shared fetcher — `python3 $HOME/law-tracker/lib/fetch_blocked_doc.py "<doceo-url>" "sources/parliament/<DOC-ID>_<slug>_<date>.pdf"` (tiers curl-impersonate → headless Chromium and solves the AWS-WAF; setup in `~/law-tracker/lib/SETUP.md`) — commit it under `sources/parliament/`, then transcribe. If the fetcher fails, fall back to a manual browser download or a non-WAF mirror. If
  only metadata is confirmed, register metadata-only and set `pending_operative_text: true` — never
  assert per-provision content from a screenshot or a journalist's summary.

## Conventions

- **Relative links only** inside the repo — never `github.com/...` absolute URLs (they break on rename/fork/mirror).
- **Deep-link into `extracts/*.md#anchor`, not `sources/*.pdf#page`** — GitHub's PDF viewer can't anchor to a page.
- **Document naming:** `<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — stable number first, ISO
  date last, so chronological sort works (e.g. `REG-2022-2554_dora_2022-12-14.pdf`).
- **Link checking (CI):** `lychee` runs on push/PR/weekly via `.github/workflows/link-check.yml`, configured
  by `lychee.toml`. Internal links are checked strictly; some external hosts (consilium register, EUR-Lex,
  Oeil, LinkedIn) are excluded because they bot-block or 404 for unreleased LIMITE docs.

## Disclaimer

Personal project, **not legal advice**, not any employer's view (`DISCLAIMER.md`). Original commentary is
CC BY 4.0 (`LICENSE`); EU documents and third-party works are not (`NOTICE`). Extracts are working
transcriptions — verify against the authoritative source before relying on them.
