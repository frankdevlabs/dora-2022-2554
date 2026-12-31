# Incident reporting (Articles 17 to 23)

**Tracked because:** it is the only part of DORA that a pending proposal would change: the digital omnibus.

## Where it stands

- **DORA:** financial entities report major ICT incidents to their own supervisor since **17 January 2025**.
- **Commission:** the classification rules, time limits and forms are final — [2024/1772](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md), [2025/301](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md), [2025/302](../../extracts/implementation/IR-2025-302_incident-forms-art20_final.md).
- **Digital omnibus:** the Commission wants reports to run through one EU entry point; the Council prefers national entry points; Parliament has no position yet — [below](#digital-omnibus).
- **European supervisors:** counted **3,383 major incidents** in 2025 — [figures](#figures).
- **Netherlands:** report to DNB or AFM — [route](../netherlands.md#reporting).

## Current law

Only payment service providers had an EU duty to report operational and security incidents: "without undue delay" ([Article 96(1) PSD2](../../extracts/prior-law/DIR-2015-2366_psd2-art95-96.md#article-96-1)). That duty gave way to DORA — [Directive (EU) 2022/2556, Article 7](../../extracts/adopted/DIR-2022-2556_sectoral-amendments.md#article-7). DORA also covers payment-related incidents of these firms ([Article 23](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-23)).

## Adopted text

> "Financial entities shall report major ICT-related incidents to the relevant competent authority as referred to in Article 46 in accordance with paragraph 4 of this Article."

Text: [Article 19(1)](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-1).

| Step | Time limit | Text |
|---|---|---|
| Initial notification | Within 4 hours after the incident is classified as major, and at most 24 hours after becoming aware of it | [2025/301, Article 5(1)](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md#article-5-1) |
| Intermediate report | Within 72 hours after the initial notification | [same](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md#article-5-1) |
| Final report | At most one month after the last intermediate report | [same](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md#article-5-1) |

If a deadline falls on a weekend or bank holiday, an entity may report by noon on the next working day ([2025/301, Article 5(4)](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md#article-5-4)). Banks, central counterparties, trading venues and entities that are essential or important under NIS2 may do that only for the final report ([Article 5(5)](../../extracts/implementation/DR-2025-301_incident-reports-art20_final.md#article-5-5)).

### When is an incident major?

It must affect critical services **and** meet one of two conditions ([2024/1772, Article 8(1)](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md#article-8-1)):

- successful, malicious and unauthorised access that may lead to data losses ([2024/1772, Article 9(5)](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md#article-9-5)), or
- at least two of the six thresholds below.

| Criterion | Threshold |
|---|---|
| Clients, counterparts, transactions (one of these is enough) | More than 10% of the clients of the service or more than 100,000; more than 30% of counterparts; more than 10% of the daily transactions; or clients marked as relevant |
| Reputation | Media attention, repeated complaints, breach of rules or likely loss of clients |
| Duration | Longer than 24 hours, or more than 2 hours of downtime for critical or important functions |
| Spread | Two or more Member States |
| Data | Losses that harm business objectives or compliance |
| Costs | More than EUR 100,000 |

Text: [2024/1772, Article 9](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md#article-9) and, for reputation, [Article 2](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md#article-2). Smaller incidents with the same cause that happen at least twice in six months count as one; this does not apply to microenterprises and entities under the simplified framework ([2024/1772, Article 8(2)](../../extracts/implementation/DR-2024-1772_incident-classification-art18_final.md#article-8-2)).

- **Clients:** must be told without undue delay if their financial interests are affected ([Article 19(3)](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-3)).
- **Cyber threats:** reporting is voluntary ([Article 19(2)](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-2)).
- **Significant banks:** report to the national supervisor, which passes the report to the ECB ([Article 19(1)](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-1)).
- **Outsourcing:** a provider may send the report; the entity stays responsible ([Article 19(5)](../../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-19-5)).

<a id="digital-omnibus"></a>

## Proposed change: the digital omnibus

| | DORA | Commission, 19 November 2025 | Council, 21 October 2026 |
|---|---|---|---|
| Route | Directly to the supervisor | ["via the single-entry point"](../../extracts/proposals/COM-2025-837_omnibus-art8.md#article-19-1) | ["with the support of the national entry point"](../../extracts/proposals/ST-14756-2026_omnibus-art8.md#article-19-1) |
| Threat notifications | Directly to the supervisor | [Same entry point](../../extracts/proposals/COM-2025-837_omnibus-art8.md#article-19-2) | [Same national entry point](../../extracts/proposals/ST-14756-2026_omnibus-art8.md#article-19-2) |
| Start after entry into force | — | [18 months, or 24](../../extracts/proposals/COM-2025-837_omnibus-art8.md#application) | [30 months](../../extracts/proposals/ST-14756-2026_omnibus-art8.md#application) |

Who receives the report, what it contains and the time limits do not change. The ECB wants DORA left out ([opinion](../../extracts/proposals/CON-2026-9_ecb-on-dora.md)). The file is followed in the [digital omnibus tracker](https://github.com/frankdevlabs/digital-omnibus-2025-0360).

<a id="figures"></a>

## Figures for 2025

From the first annual report of the European supervisors (3 June 2026, [register](../../sources/README.md): `JC-2026-16`):

- **3,383** major incidents, on average 0.18 per entity
- more than 60% at credit institutions, 16% at payment institutions
- almost one third came from a third party; about one third crossed borders
- two thirds caused no or minor disruption
- about 15% had no final report by 5 February 2026 and are left out of part of the analysis

2025 was the first year, so there is no earlier figure to compare with.

## Status

In force. Changes to the route are under negotiation; nothing changes before the omnibus is adopted and its transition has passed.

## Open questions

- Does Parliament keep DORA in the omnibus? The committees have not voted.
- Will there be one EU hub for reports? The supervisors call it feasible, five years or more after January 2025 (`JC-2024-108` in the [register](../../sources/README.md)). There is no legal basis for one.
- Should reporting cyber threats become mandatory? The review must look at it ([Article 58(1), point (b)](../../extracts/adopted/REG-2022-2554_final-provisions-art57-64.md#article-58-1)).

## History

- **2026-10-21:** Council mandate on the digital omnibus.
- **2026-09-16:** European supervisors publish operational instructions for filling in the reports.
- **2026-06-03:** first annual report on major incidents.
- **2025-11-19:** Commission proposes the digital omnibus.
- **2025-02-20:** time limits and forms published.
