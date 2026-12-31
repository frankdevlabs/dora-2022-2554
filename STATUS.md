# Status snapshot — Digital Operational Resilience Act (Regulation (EU) 2022/2554)

| Field | Value |
|---|---|
| **Instruments** | **Digital Operational Resilience Act**, DORA (Reg (EU) [2022/2554](http://data.europa.eu/eli/reg/2022/2554/oj)), with Directive (EU) [2022/2556](http://data.europa.eu/eli/dir/2022/2556/oj) and twelve level 2 acts. Procedure 2020/0266(COD) — [adopted text](extracts/adopted/CLAUDE.md) |
| **Status** | **Adopted, in force and fully applicable.** What still moves: oversight of critical providers, changes through other acts, the review |
| **Legal basis** | Article 114 TFEU |
| **Applies / transposes from** | **17 January 2025**, for the regulation and the directive |
| **Latest live workstream** | Implementation: **12 of 12 level 2 acts final**, **0 consultations open**, **19 critical providers**, **1 pending change to the text** — [pipeline](docs/pipeline.md) · [what the act changed](docs/what-changed.md) |
| **As of** | **31 December 2026** (= `data/tracker-state.yaml` `last_run`) |

> Living snapshot — **not legal advice** ([`DISCLAIMER.md`](DISCLAIMER.md)). The act and the level 2 acts are sourced from the Official Journal,
> the pipeline from the European supervisors and the Commission, Dutch law from officielebekendmakingen.nl, DNB and the AFM. Guidelines are
> not binding. Extracts are working transcriptions — verify before relying on them.

## One-line status

DORA **applies since 17 January 2025** and all **12 level 2 acts** are final. The European supervisors oversee
**19 critical ICT providers**; their latest list is of **16 December 2026**. **One pending file would change the text**: the digital omnibus, on
the route of incident reports. The Commission must review the act by **17 January 2028**. History: [`TIMELINE.md`](TIMELINE.md).

## Where each institution stands

<!-- Post-adoption profile: the European supervisors (oversight, reports), the Commission (delegated and implementing acts, review),
     Council and Parliament (only the pending files that touch DORA), the Netherlands (act, supervisors, yearly requests).
     Format: docs/reporting-standard.md. Replace fields, do not append to them. -->

### European supervisors — EBA, EIOPA and ESMA: oversight of critical providers, standards, reports
- **Stage:** **Second oversight cycle.** 19 providers are designated; the EBA is Lead Overseer of all of them — [list](docs/provisions/ctpp-oversight.md#list).
- **Latest act:** Second list of critical providers (16 December 2026) — [EIOPA](https://www.eiopa.europa.eu/eba-eiopa-and-esma-designate-19-ict-third-party-providers-critical-based-their-2026-dora-designation-2026-12-16_en).
- **Owner:** Joint Committee and Oversight Forum.
- **Position:** Data-centre services fall under DORA; the Board of Appeal [agreed](extracts/implementation/BOA-D-2026-3_interxion.md#decision) on 30 November 2026.
- **Next:** In 2027: a new list, a report on oversight in 2026 and a second report on major incidents. No dates — [planned](docs/pipeline.md#planned).

### European Commission — delegated and implementing acts, review
- **Stage:** **All 12 level 2 acts are final**; no consultation is open — [pipeline](docs/pipeline.md#where-it-stands).
- **Latest act:** Correction of the rules on threat-led testing (26 November 2026) — [text](extracts/implementation/corrigenda.md#corrigendum-2026-11-26).
- **Owner:** DG FISMA.
- **Position:** No separate rules for accountants now; the question moves to the general review (letter of 9 January 2026) — [fault lines](docs/fault-lines.md#auditors).
- **Next:** Review and report by **17 January 2028** ([Article 58(1)](extracts/adopted/REG-2022-2554_final-provisions-art57-64.md#article-58-1)). No call for evidence yet.

### Council and Parliament — only pending files that touch DORA
- **Stage:** **Digital omnibus:** the Council has a mandate, Parliament does not. **Market integration package:** in trilogue since 17 December 2026.
- **Latest act:** Council mandate on the omnibus, ST 14756/26 (21 October 2026) — [text](extracts/proposals/ST-14756-2026_omnibus-art8.md#article-19-1).
- **Owner:** Omnibus: ITRE and LIBE. Market integration package: ECON.
- **Position:** The Council wants incident reports to run with the support of **national** entry points, not one EU entry point — [comparison](docs/provisions/incident-reporting.md#digital-omnibus).
- **Next:** Committee vote in Parliament on the omnibus. No date in this tracker.

### Netherlands — act, supervisors and yearly requests
- **Stage:** **Law complete** since 17 January 2025. The AFM and DNB supervise — [page](docs/netherlands.md).
- **Latest act:** DNB analysis of insurers and pension funds: both must strengthen their digital resilience (3 December 2026) — [findings](docs/netherlands.md#findings).
- **Owner:** Ministry of Finance; AFM and DNB.
- **Position:** Signed the non-paper against an EU entry point for incident reports (March 2026) — [text](https://zoek.officielebekendmakingen.nl/blg-1238934.pdf).
- **Next:** Register request of DNB, from **1 February 2027**; AFM in mid-March 2027.

### Advisory bodies & Member States

| Body | Latest act (date) | Position |
|---|---|---|
| **ECB** | [Opinion CON/2026/9](extracts/proposals/CON-2026-9_ecb-on-dora.md) (10 March 2026) | Leave DORA out of the digital omnibus; keep the review clause |
| **CEAOB** (audit supervisors) | Response (27 November 2025) | Majority: stronger rules for auditors, preferably in audit law — [fault lines](docs/fault-lines.md#auditors) |
| **FR, DE, IT, NL, ES, SE** | [Non-paper](https://zoek.officielebekendmakingen.nl/blg-1238934.pdf) (March 2026) | Against an EU entry point for incident reports |
| **Other Member States** | — | Not tracked per country |

## Next milestones to watch

- [ ] **1 February 2027** — DNB: register request opens — [Netherlands](docs/netherlands.md#register)
- [ ] **1 March 2027** — DNB: registers due — [Netherlands](docs/netherlands.md#register)
- [ ] **30 April 2027** — AFM: last day to correct registers — [Netherlands](docs/netherlands.md#register)
- [ ] **4 May 2027** — Commission: end of the six months in which it intends to withdraw FIDA — [scope](docs/provisions/scope-proportionality.md#fida)
- [ ] **17 January 2028** — Commission: review of DORA, with a proposal if needed ([Article 58(1)](extracts/adopted/REG-2022-2554_final-provisions-art57-64.md#article-58-1)) — [pipeline](docs/pipeline.md#planned)

No date: Parliament's vote on the omnibus, the outcome of the market integration trilogues, a possible court case by InterXion, the third list of
critical providers, the start of the EBA guidelines on non-ICT services and publication of the payment services regulation.

Resolved milestones are in [`TIMELINE.md`](TIMELINE.md); tracker findings are in [`docs/triage/`](docs/triage/).

## What changed in the latest text vs earlier reporting

**Rules before DORA → adopted act** (headline rows; "before" = EU rules for banks and payment firms):

| Provision | Current law | Adopted act |
|---|---|---|
| [Scope](docs/provisions/scope-proportionality.md) | [Guidelines](extracts/prior-law/GL-EBA-2019-04_ict-security-risk.md) for banks, investment and payment firms | 20 types of financial entity — [Art 2(1)](extracts/adopted/REG-2022-2554_general-provisions-art1-4.md#article-2-1) |
| [Incident reporting](docs/provisions/incident-reporting.md) | Payment firms only: ["without undue delay"](extracts/prior-law/DIR-2015-2366_psd2-art95-96.md#article-96-1) | All: 4 hours after classification and at most 24 hours after discovery, then 72 hours, then one month — [Art 19(4)](extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-4) |
| [Testing](docs/provisions/testing-tlpt.md) | Threat-led tests ["where necessary and appropriate"](extracts/prior-law/GL-EBA-2019-04_ict-security-risk.md#para-43) | Every three years for selected entities, on live systems — [Art 26(1)](extracts/adopted/REG-2022-2554_testing-art24-27.md#article-26-1) |
| [Register](docs/provisions/register-of-information.md) | [Outsourcing](extracts/prior-law/GL-EBA-2019-02_outsourcing.md#para-52) only | All ICT contracts, in an EU format — [Art 28(3)](extracts/adopted/REG-2022-2554_third-party-risk-art28-30.md#article-28-3) |
| [Contracts](docs/provisions/contracts-third-party-risk.md) | Minimum content for [critical or important functions](extracts/prior-law/GL-EBA-2019-02_outsourcing.md#para-75) | Minimum content for every ICT contract — [Art 30(2)](extracts/adopted/REG-2022-2554_third-party-risk-art28-30.md#article-30-2) |
| [Critical ICT providers](docs/provisions/ctpp-oversight.md) | No EU oversight | Direct oversight, penalty payments up to 1% of daily turnover — [Art 35(8)](extracts/adopted/REG-2022-2554_oversight-art31-44.md#article-35-8) |

**DORA → proposed change** (headline rows):

| Provision | DORA | Change |
|---|---|---|
| [Route of incident reports](docs/provisions/incident-reporting.md#digital-omnibus) | Directly to the supervisor | **Proposed:** through an [EU entry point](extracts/proposals/COM-2025-837_omnibus-art8.md#article-19-1) (Commission) or with a [national one](extracts/proposals/ST-14756-2026_omnibus-art8.md#article-19-1) (Council) |
| [Supervisor of the largest trading venues](docs/provisions/supervision-penalties.md#misp) | National authority | **Proposed:** ESMA; the text of DORA stays the same — [recital 42](extracts/proposals/ST-13779-2026_misp-dora.md#recital-42) |

**Full diff** (every tracked provision, with deep links): [`docs/what-changed.md`](docs/what-changed.md).
