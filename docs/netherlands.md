# Netherlands: act, supervisors and yearly requests

DORA works directly in the Netherlands. A Dutch act and a decree arrange who supervises, what is fined and how the accompanying directive is transposed.

<a id="where-it-stands"></a>
## Where it stands

- **Law:** complete. The Implementatiewet digitale operationele weerbaarheid ([Stb. 2024, 199](../extracts/transposition-nl/STB-2024-199_implementatiewet.md)) and the Uitvoeringsbesluit ([Stb. 2024, 379](../extracts/transposition-nl/STB-2024-379_uitvoeringsbesluit.md)) are in force since **17 January 2025**.
- **Supervisors:** the AFM and DNB; the ECB for significant banks.
- **Next:** the yearly register request. DNB: **1 February to 1 March 2027**. AFM: **mid-March 2027**, corrections until **30 April 2027**.
- **Pending:** no change to the Dutch act or decree is known.

<a id="supervisors"></a>
## Who supervises whom

| AFM | DNB |
|---|---|
| Crypto-asset service providers | Banks, unless the ECB is competent |
| Investment firms | Payment service providers and e-money institutions |
| Managers of investment funds and UCITS | Insurers |
| Trading venues and data reporting service providers | Premium pension institutions |
| Insurance advisers, intermediaries and authorised agents | Central counterparties and central securities depositories |
| Crowdfunding platforms, administrators of critical benchmarks | Issuers of asset-referenced tokens |

Text: [Annex 35, part 1](../extracts/transposition-nl/STB-2024-379_uitvoeringsbesluit.md#bijlage-35-1) (Dutch). Pension funds follow the pension laws; the same decree applies DORA to them.

<a id="reporting"></a>
## Reporting an incident

Report to the supervisor in the table above, within the [EU time limits](provisions/incident-reporting.md).

- **DNB:** through MijnDNB. Since April 2026 it checks each report automatically; a report with errors must be sent again ([DNB, 13 April 2026](https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q2/wijziging-proces-voor-rapportage-van-ernstige-ict-gerelateerde-incidenten/)).
- **AFM:** through its portal ([DORA page](https://www.afm.nl/nl-nl/sector/themas/belangrijke-europese-wet--en-regelgeving/dora)).
- **Numbers:** the AFM received 123 notices in 2025: 65 major incidents, 54 new contracts and 4 threats (`AFM-DORA-7` in the [register](../sources/README.md)).

<a id="register"></a>
## Register request 2027

| | DNB | AFM |
|---|---|---|
| Opens | 1 February 2027 | Request in mid-January, upload in mid-March 2027 |
| Closes | 1 March 2027 | Corrections until 30 April 2027 |
| Reference date | 31 December 2026 | 31 December 2026 |
| Format | xBRL-CSV, or the DNB Excel file | xBRL-CSV only |
| Not asked in 2027 | Pension sector, exempted payment and e-money institutions | — |

Sources: [DNB, 18 November 2026](https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q4/dora-uitvraag-dora-informatieregister-1ste-kwartaal-2027/) · [AFM, 30 November 2026](https://www.afm.nl/nl-nl/sector/actueel/2026/nov/sb-uitvraag-dora-informatieregister).

Quality is improving: the share of AFM registers that passed the European checks rose from 40% in 2025 to 94% in 2026. DNB still sees [room for improvement](https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q4/dnb-ziet-ruimte-voor-verdere-verbetering-van-dora-informatieregisters) (24 November 2026).

<a id="fines"></a>
## Fines

The decree gives each article a fine category; the amounts per category are in the Wet op het financieel toezicht and were not checked here.

| Category | Articles of DORA |
|---|---|
| 3 (highest) | Governance and risk management, incident reporting, testing, third-party risk, contracts |
| 2 | [Article 11(2) to (8)](../extracts/adopted/REG-2022-2554_ict-risk-management-art5-16.md#article-11-2), [13(2) to (7)](../extracts/adopted/REG-2022-2554_ict-risk-management-art5-16.md#article-13-2), 41, [42(3)](../extracts/adopted/REG-2022-2554_oversight-art31-44.md#article-42-3) and [(6)](../extracts/adopted/REG-2022-2554_oversight-art31-44.md#article-42-6) |
| 1 | [Article 11(9) and (10)](../extracts/adopted/REG-2022-2554_ict-risk-management-art5-16.md#article-11-9), [18(2)](../extracts/adopted/REG-2022-2554_incidents-art17-23.md#article-18-2), [45](../extracts/adopted/REG-2022-2554_information-sharing-art45.md#article-45) |

Text: [Annex 35, part 2](../extracts/transposition-nl/STB-2024-379_uitvoeringsbesluit.md#bijlage-35-2). The supervisor may publish a breach with the name of the entity ([part 3](../extracts/transposition-nl/STB-2024-379_uitvoeringsbesluit.md#bijlage-35-3)).

<a id="options"></a>
## National choices

| Option in DORA | Dutch choice |
|---|---|
| Leave out certain credit institutions ([Article 2(4)](../extracts/adopted/REG-2022-2554_general-provisions-art1-4.md#article-2-4)) | **Used** — [Annex 35, part 4](../extracts/transposition-nl/STB-2024-379_uitvoeringsbesluit.md#bijlage-35-4) |
| One authority for threat-led testing ([Article 26(9)](../extracts/adopted/REG-2022-2554_testing-art24-27.md#article-26-9)) | Not used |
| Criminal instead of administrative penalties ([Article 52(1)](../extracts/adopted/REG-2022-2554_competent-authorities-art46-56.md#article-52-1)) | Not used |

<a id="findings"></a>
## What the supervisors found

- **Pension funds** (DNB, 3 December 2026): 23% have shortcomings in the overview of their ICT landscape; 46% have fully outsourced critical ICT; 11% run systems without support ([source](https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q4/pensioensector-moet-digitale-operationele-weerbaarheid-verder-versterken/)).
- **Insurers** (DNB, 3 December 2026): 36% have the same shortcomings; 34% have an inadequate patch policy; 43% test continuity too little; 45% have fully outsourced critical ICT ([source](https://www.dnb.nl/nieuws-voor-de-sector/toezicht-2026/q4/verzekeringssector-moet-digitale-operationele-weerbaarheid-verder-versterken/)).
- **AFM entities** (August 2026): weak points are access security and patch management (`AFM-DORA-7`).

## Dutch text of DORA

The Dutch text of the regulation and the level 2 acts is in the [DORA explorer](https://dora.mrfrank.dev).

## History

- **2025-01-17:** act and decree in force (Stb. 2024, 357).
- **2024-11-25:** decree signed; published 3 December 2024.
- **2024-06-14:** act signed; published 28 June 2024. Bill 36482.
