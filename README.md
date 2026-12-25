# Signal-Based Prospecting Engine

A Clay workflow that adds hiring activity and funding information to a company list, then uses those signals to help decide which accounts deserve a closer look.

The project focuses on U.S. software companies with 11–200 employees. It is a prospecting research workflow, not a system that detects confirmed buying intent.

## Why use signals?

Firmographic filters tell a GTM team what kind of company an account is. They do not always explain why the account might be worth contacting now.

For this project, I looked at two observable events:

- **Hiring activity:** open roles related to sales, business development, account management, demand generation, revenue operations and marketing.
- **Funding activity:** the latest funding information returned for a company.

These signals can provide useful context, but neither guarantees that a company is evaluating a product or service. The workflow keeps missing and incomplete results visible rather than treating them as negative evidence.

## Dataset

| Attribute | Scope |
|---|---|
| Geography | United States |
| Company category | Software Development / B2B SaaS-oriented |
| Employee band | 11–200 |
| Companies sourced | 200 |
| Hiring enrichment | 200 company rows |
| Funding enrichment | 30-company sample |
| Final filtered view | 3 Medium-priority companies |

## Workflow

```mermaid
flowchart TD
    A["Clay: find companies"] --> B["200 U.S. software companies"]
    B --> C["Keep raw source table"]
    C --> D["Clean names and normalize domains"]
    D --> E["Hiring enrichment: 200 rows"]
    D --> F["Funding enrichment: 30-row sample"]
    E --> G["Classify hiring results"]
    F --> H["Classify funding recency"]
    G --> I["Combine signal fields"]
    H --> I
    I --> J["Calculate signal score"]
    J --> K["Assign priority or Review"]
    K --> L["Filter prospect view"]
```

## How I ran it

### 1. Build the company list

I used Clay's company discovery workflow to source 200 U.S. software-development companies in the selected employee range. The original table was retained separately from the working table.

### 2. Clean company records

Company names were cleaned and website domains normalized. The normalized domain was used as the common key for matching company records to hiring and funding results. The duplicate-domain check returned no duplicates in the 200-row dataset.

### 3. Look for hiring activity

Hiring enrichment was run across all 200 company rows. The search used selected sales and go-to-market job-title keywords, U.S. location and a 30-day posting window.

The enrichment returned 39 matching job openings across 17 companies. A company with no returned match is not necessarily inactive; it only means the search did not return a matching role under those filters.

### 4. Add funding context

Funding enrichment was run on a 30-company sample because of the available credit budget. The returned latest funding date was classified as Recent Funding, Not Recent or Unknown.

The date cutoff is controlled by the Clay formula used in the workflow. It should be checked in the live table before the project is reproduced; this repository does not assign an unrecorded cutoff.

### 5. Combine the signals

The hiring and funding fields were combined into labels such as Both Signals, Hiring Only, Funding Only, No Signal and Needs Review.

Unknown or incomplete data remains Needs Review. It is not treated as No Signal.

### 6. Score and filter accounts

The workflow uses a simple score and priority field to make the result easier to filter in Clay. The operative formula and thresholds are in the Clay project; this documentation records the observed outputs rather than guessing at formula weights that were not captured.

## Observed output

The final filtered view contained three companies:

| Company | Combined signal | Score | Priority |
|---|---|---:|---|
| AmplifAI | Funding Only | 75 | Medium |
| Dapta | Funding Only | 75 | Medium |
| Recall.ai | Funding Only | 75 | Medium |

All three records were Medium priority. The final view did not contain High-priority accounts.

The result reflects the current enrichment coverage and filters, not a ranking of the full 200-company list with equal signal coverage.

## How to interpret the signals

| Result | What it tells us | What it does not prove |
|---|---|---|
| Hiring match | A matching job was returned under the configured search | That the company is buying |
| No hiring match | No matching job was returned under the search filters | That the company is not hiring |
| Recent funding | The provider returned a funding date classified as recent | That budget is available for a specific purchase |
| Unknown / Needs Review | The data is missing or incomplete | That the company has no signal |
| Lookup match | A related record was returned | That the record is accurate, current or commercially relevant |

## What this project demonstrates

- Sourcing and cleaning a company dataset in Clay.
- Enriching accounts with two different signal types.
- Working with company-level and job-opening-level records.
- Combining enrichment outputs into consistent labels.
- Keeping unknown data separate from a negative result.
- Limiting credit-heavy enrichment to a sample and documenting that coverage.

## Limitations

- Funding enrichment covered 30 of 200 companies.
- Hiring results depend on the selected job titles, U.S. location and 30-day search window.
- A missing job result is not proof that a company has no open roles.
- Funding dates and source quality should be checked before outreach.
- The score is a heuristic, not a validated prediction of purchase intent.
- No outreach, reply, meeting, pipeline or revenue outcomes were measured.

See [Validation and limitations](validation-and-limitations.md).

## Next improvements

1. Expand funding enrichment in batches after checking per-row credit cost.
2. Store source URLs, research timestamps and evidence excerpts for each signal.
3. Add freshness and evidence-quality fields before signals affect priority.
4. Add decision-maker discovery after account prioritization.
5. Revisit score weights only after the workflow has outcome data to compare against.

## Repository guide

- [Architecture diagrams](architecture.md)
- [Scoring methodology](scoring-methodology.md)
- [Data model](docs/data-model.md)
- [Validation and limitations](validation-and-limitations.md)
- [Carousel content](canva-carousel.md)

---

**Project 03 · GTM Engineering Portfolio**
