# Signal-Based Prospecting Engine

> A no-code GTM prospecting engine that combines hiring activity and funding recency to identify timely prospecting opportunities among U.S. B2B SaaS-oriented companies.

## Overview
Traditional company lists explain who an account is, but often not why it may be worth contacting now. This project adds two observable signals—relevant hiring activity and recent funding information—and converts returned enrichment into structured labels, scores and a reviewable prospect list.

## Business problem
GTM teams need a reason to prioritize an account beyond firmographic fit. Hiring for sales, marketing and revenue roles can indicate team investment; funding information can indicate a potential growth event. Neither signal guarantees buying intent, so the workflow keeps coverage limits and unknown states visible.

## Dataset and ICP

| Attribute | Scope |
|---|---|
| Geography | United States |
| Company size | 11–200 employees |
| Category | Software Development / B2B SaaS-oriented |
| Companies sourced | 200 |
| Hiring enrichment | 200 company rows |
| Funding enrichment | 30 company rows |
| Final filtered sample | 3 Medium-priority companies |

## Solution architecture

~~~mermaid
flowchart TD
 A["Clay company discovery"] --> B["200 U.S. software companies"]
 B --> C["Preserve raw table"]
 C --> D["Clean names and normalize domains"]
 D --> E["Hiring enrichment across 200 rows"]
 D --> F["Funding enrichment on 30-row sample"]
 E --> G["Hiring signal classification"]
 F --> H["Funding recency classification"]
 G --> I["Combined signal"]
 H --> I
 I --> J["Signal score"]
 J --> K["Priority level"]
 K --> L["Filtered prospect view"]
~~~

## GTM workflow
1. **Discover accounts:** source 200 U.S. software-development companies in the selected employee bands.
2. **Preserve source data:** retain the raw company table separately from the working table.
3. **Clean and QA:** clean company names, normalize domains and check duplicates. The 200-row duplicate check returned zero duplicate domains; a small number of records had missing domains.
4. **Research hiring:** search for active sales, business development, account executive, demand generation, revenue operations and marketing roles using selected U.S. and 30-day filters.
5. **Research funding:** enrich a 30-company sample because of credit constraints.
6. **Classify signals:** convert raw hiring and funding outputs into labels, including Unknown / Review when evidence is unavailable.
7. **Combine and score:** create combined-signal categories, calculate a score and assign priority.
8. **Review the final view:** inspect the High / Medium filtered output.

## Results

| Metric | Observed result |
|---|---:|
| Companies sourced | 200 |
| Hiring enrichment rows | 200 |
| Companies with at least one matching job | 17 |
| Matching job openings returned | 39 |
| Funding enrichment sample | 30 |
| Final filtered prospects | 3 |

The 39 returned openings were distributed as follows: 8 companies had 1 opening, 4 had 2, 2 had 3, 1 had 4, 1 had 6 and 1 had 7.

### Final filtered prospect sample

| Company | Combined signal | Score | Priority |
|---|---|---:|---|
| AmplifAI | Funding Only | 75 | Medium |
| Dapta | Funding Only | 75 | Medium |
| Recall.ai | Funding Only | 75 | Medium |

These three records are the results of the current enriched sample and filter. They are not proof that only three companies in the full 200-row universe have potential.

## Signal logic
- **Hiring signal:** selected role keywords, U.S. location and a 30-day posting window. A returned count of zero means no matching opening was returned under those filters; it does not prove the company has no open roles.
- **Funding signal:** funding enrichment was limited to 30 companies. The workflow classified the returned latest funding date relative to the project cutoff as Recent Funding, Not Recent or Unknown.
- **Score interpretation:** the implemented signal score used a 50-point base, added points for hiring signal strength and recent funding, and returned Review when funding status was Unknown. A Funding Only record scored 75 in the observed final sample.

## What this project demonstrates
Signal-led account research; multi-table company data operations; hiring and funding enrichment in Clay; conversion of enrichment into structured labels; combining signals into prioritization; credit-aware coverage and honest qualification boundaries.

## Limitations and assumptions
- Funding enrichment covered 30 of 200 companies.
- Hiring results depend on provider coverage, selected job-title keywords, U.S. location and 30-day window.
- A zero returned job count is not proof that a company is not hiring.
- Funding data should be checked against source records before outreach.
- Unknown / Needs Review must not be interpreted as No Signal.
- The three final prospects were all Medium priority, not High.
- No outreach, meetings, pipeline or revenue outcomes were measured.

## Tools
Clay for sourcing, enrichment, formulas and views; Mermaid for architecture; GitHub for documentation; Canva and LinkedIn for portfolio communication.

## Repository guide
- [Architecture](architecture.md)
- [Scoring methodology](scoring-methodology.md)
- [Validation and limitations](validation-and-limitations.md)
- [Carousel content](canva-carousel.md)
- [Data model](docs/data-model.md)

## Future improvements
1. Expand funding enrichment to a larger sample.
2. Add source URLs and research timestamps to signal records.
3. Add evidence-quality and freshness fields.
4. Add decision-maker discovery after account prioritization.
5. Revisit signal weights using observed outcomes once outreach data exists.

---
**Project:** GTM Engineering Portfolio — Project 03