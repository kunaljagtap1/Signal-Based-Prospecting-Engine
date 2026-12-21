# Signal-Based Prospecting Engine

A no-code GTM prospecting workflow built in Clay to identify US-based B2B SaaS companies and prioritize them using two buying signals: **hiring activity** and **funding information**.

## Project objective

Build a repeatable company-prospecting workflow that:
1. Sources a focused company list.
2. Preserves the original source data.
3. Cleans and checks company records.
4. enriches a subset of companies with hiring and funding information.
5. Converts raw enrichment outputs into usable signal labels.
6. Combines signals into a prioritization score and a filtered prospect list.

## Tools

- **Clay** — company sourcing, data cleanup, enrichment, formulas, and table views.
- **GitHub** — project documentation and portfolio presentation.
- **Canva** — project carousel.
- **LinkedIn** — project announcement.

## Dataset and scope

| Item | Result |
|---|---:|
| Company records sourced | 200 |
| Target geography | United States |
| Target company size | 11–200 employees (11–50 and 51–200 bands) |
| Target category | Software Development / B2B SaaS-oriented companies |
| Hiring enrichment | 200 company rows |
| Funding enrichment | 30 company rows |
| Final filtered prospects | 3 |
| Final prospects' priority | Medium |

The company list was sourced using Clay's company discovery workflow. The original imported dataset was retained in a separate **Raw table**. Enrichment and formulas were performed in the **Company Discovery** table.

## Workflow summary

1. **Company discovery:** sourced 200 US software-development companies in the selected employee-size bands.
2. **Raw-data preservation:** retained the imported source table unchanged as the baseline.
3. **Data cleanup:** normalized company names and domains, then checked normalized domains for duplicates. No duplicate domains were found in the 200-row check. A small number of records had missing domain values and were retained rather than silently deleted.
4. **Hiring signals:** ran the active-job-openings enrichment across the 200-company table using sales, business development, demand generation, revenue operations, and marketing-related job-title keywords. The returned job count and job details were converted into hiring signal labels.
5. **Funding signals:** ran the company-latest-funding enrichment on a 30-row sample due to credit limits. Selected outputs included company name, total funding, last funding type, and latest funding date. A formula-based funding label classified records as `Recent Funding`, `Not Recent`, or `Unknown`.
6. **Signal combination:** combined hiring and funding labels into categories such as `Hiring Only`, `Funding Only`, `Both Signals`, `No Signal`, and `Needs Review`.
7. **Scoring and prioritization:** created a signal score and priority level from the combined signal. The observed output included a score of 75 for `Funding Only` and 50 for `No Signal`; unknown/incomplete signal data was marked `Review`.
8. **Final prospects:** created a filtered table for High and Medium priority. Three records appeared in the final view: AmplifAI, Dapta, and Recall.ai. Each had `Funding Only`, a score of 75, and `Medium` priority.

## Final prospect sample

| Company | Combined signal | Signal score | Priority |
|---|---|---:|---|
| AmplifAI | Funding Only | 75 | Medium |
| Dapta | Funding Only | 75 | Medium |
| Recall.ai | Funding Only | 75 | Medium |

## Important data limitations

- Funding enrichment was run on **30 of the 200 companies**, not the full dataset. The final three prospects are therefore the results of the enriched sample and current filter, not a complete ranking of all 200 companies.
- A funding enrichment result being returned does not by itself prove that a company raised money recently. The workflow used the returned funding date and a formula label; verify dates and source records before outreach.
- `Unknown` / `Needs Review` means the required signal information was unavailable or incomplete. It must not be treated as `No Signal`.
- A job count of zero means no matching job opening was returned under the selected keywords, US location, and 30-day posting window. It does not prove the company has no open roles at all.
- The final table contains three Medium-priority companies. Do not describe them as High-priority leads or claim that the workflow found only three qualifying companies in the full 200-row dataset.

## Repository structure

```text
signal-based-prospecting-engine/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── scoring-methodology.md
│   └── validation-and-limitations.md
└── assets/
    ├── canva-carousel.md
    ├── linkedin-announcement.md
    └── screenshots/
        └── README.md
```

## What this project demonstrates

- No-code GTM data operations in Clay.
- Company sourcing and ICP-oriented filtering.
- Data normalization and deduplication checks.
- Hiring and funding signal enrichment.
- Formula-based signal classification.
- Signal combination and lead prioritization.
- Responsible documentation of enrichment coverage and data limitations.

## Reproduction notes

Use a fresh Clay workbook and reproduce the same company filters and enrichment settings. Provider coverage, job postings, funding records, and credit costs may change over time. Preserve a raw source table, verify the actual enrichment cost before running, and enrich only the number of rows your credit budget supports.
