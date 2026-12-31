# Digital Operational Resilience Act (DORA) Tracker — File 2020/0266 (COD)

A personal, open tracker for the EU **Digital Operational Resilience Act**, adopted as
[Regulation (EU) 2022/2554](http://data.europa.eu/eli/reg/2022/2554/oj). It sets rules for the digital resilience of the financial sector:
ICT risk management, incident reporting, testing, contracts with ICT providers and EU oversight of critical providers.
The tracker follows how the act is put into practice.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml). The act is adopted, so the pages follow the
> **post-adoption profile** in the [reporting standard](docs/reporting-standard.md): who applies the law, not who negotiated it.

> **Scope.** This repo tracks **one file only: `2020/0266 (COD)`** — Commission proposal **COM(2020) 595 final** of 2020-09-24, now
> Regulation (EU) 2022/2554 — its implementation, and changes to it by other acts.
> It is **not** NIS2 or the Dutch Cyberbeveiligingswet, the Cyber Resilience Act (`2022/0272`), the digital omnibus (`2025/0360`) or the
> market integration package (`2025/0383`). The Cyber Resilience Act and the digital omnibus have their own trackers.
> See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`).

**Current status (high level):** DORA **applies since 17 January 2025** and all **12 level 2 acts** are final. The European supervisors oversee
**19 critical ICT providers**; their latest list is of **16 December 2026**. **One pending file would change the text**: the digital omnibus, on
the route of incident reports. The Commission must review the act by **17 January 2028**. Snapshot: **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Plain text of the operative articles — [`adopted/`](extracts/adopted/) is the text in force, [`implementation/`](extracts/implementation/) the level 2 acts and the Board of Appeal decision, [`prior-law/`](extracts/prior-law/) the older guidelines and payment rules, [`proposals/`](extracts/proposals/) pending changes, [`transposition-nl/`](extracts/transposition-nl/) the Dutch act and decree | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/what-changed.md`](docs/what-changed.md)** — the rules before DORA against DORA, and DORA against later changes.
- **[`docs/pipeline.md`](docs/pipeline.md)** — level 2 acts, guidelines, reports and planned steps, per stage.
- **[`docs/netherlands.md`](docs/netherlands.md)** — the Dutch act, the supervisors, the yearly register request and fines.
- **[`docs/provisions/`](docs/provisions/)** — one page per subject.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — what is contested now, by whom and why it matters.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — positions of pension funds, insurers, banks, exchanges and providers.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — who implements the act, and how the institutions stand on pending changes.
- **[`docs/instruments/related-instruments.md`](docs/instruments/related-instruments.md)** — amended and related law.
- **[`docs/reporting-standard.md`](docs/reporting-standard.md)** — how the status pages are written.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch text of the law** — [DORA explorer](https://dora.mrfrank.dev), a separate project.
- **Dutch memo** (private; needs access) — [Memo DORA: stand van zaken 31 december 2026](https://claude.ai/artifact/PtX7dt2jgXfvxCfTkrsLB9).

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/adopted/REG-2022-2554_third-party-risk-art28-30.md#article-28-3`.
3. **Source PDFs are committed in `sources/`.** The register also records the authoritative URL of each document. See
   [`NOTICE`](NOTICE) §2. The markdown extracts in [`extracts/`](extracts/) are the *linkable* working copies — link
   `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `REG-2022-2554_dora_2022-12-14`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml),
regenerates the register row in [`sources/README.md`](sources/README.md). A draft or final implementing measure also gets a text
version; see the [guide](extracts/implementation/_TRANSCRIPTION_GUIDE.md).

---

## Reusing this template for another EU file

This repo was made from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
