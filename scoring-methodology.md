# Signal scoring methodology

## Purpose

The scoring layer converts hiring and funding enrichment outputs into a simple prioritization field that can be filtered in Clay. It is a lightweight prospecting heuristic, not a validated prediction of purchase intent.

## Signal inputs

### Hiring signal

The active-job-openings enrichment was configured with sales and go-to-market role keywords, including:
- Sales Development Representative
- Business Development Representative
- Account Executive
- Sales Manager
- Demand Generation
- Revenue Operations
- Marketing Manager

The search was limited to US locations and job postings within the configured 30-day window.

Interpretation:
- `Yes`: at least one matching opening was returned.
- `No`: no matching opening was returned under the configured search criteria.
- `Unknown`: the enrichment result was missing or could not be classified.

### Funding signal

The company-latest-funding enrichment returned funding information such as total funding, last funding type, and latest funding date. The funding signal formula classified the date as:
- `Recent Funding`
- `Not Recent`
- `Unknown`

Funding enrichment was run on 30 companies only. The date cutoff should be documented from the actual Clay formula in the workbook if the project is reproduced or extended; this repository does not invent a cutoff that was not recorded in the project notes.

## Combined signal

The two signal labels were combined into categories:
- `Both Signals`
- `Hiring Only`
- `Funding Only`
- `No Signal`
- `Needs Review`

`Needs Review` is used when signal data is unknown or incomplete. It is intentionally distinct from `No Signal`.

## Score and priority

Observed outputs in the final table:
- `Funding Only` → score **75** → **Medium**
- `No Signal` → score **50** → **Low**
- Unknown / incomplete combined signal → **Review**

The final three displayed prospects each had:
- Combined Signal: `Funding Only`
- Signal Score: `75`
- Priority Level: `Medium`

The project workbook contains the operative Clay formulas. This document records the observed scoring behavior rather than reconstructing unverified formula weights or thresholds.

## Responsible interpretation

- The score is a prioritization aid, not a probability of conversion.
- A missing enrichment result is not evidence that a company has no signal.
- A job-search miss only means no matching job was found under the configured titles, geography, and recency window.
- Funding signals should be manually checked against the actual funding date and reliable public evidence before outreach.
- Because funding enrichment covered only 30/200 companies, do not compare enriched and unenriched records as if they had equal signal coverage.
