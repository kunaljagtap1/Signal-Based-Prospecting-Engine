# Canva carousel content — Signal-Based Prospecting Engine

Suggested format: 8-slide LinkedIn carousel, 1080 × 1350 px, clean GTM / RevOps visual style. Use a consistent dark navy, white, and one accent color. Keep text large and concise.

## Slide 1 — Cover
**Signal-Based Prospecting Engine**
Turning hiring and funding data into a prioritized B2B SaaS prospect list.

Clay | GTM Engineering Portfolio Project 03

Visual: simple flow from company database → signals → prioritized prospects.

## Slide 2 — The problem
**A company list is not a prospecting strategy.**

A static list tells us who exists.
Signals help us understand which companies may be worth researching now.

Visual: split-screen — static company list vs. signal-enriched company list.

## Slide 3 — The approach
**Two signals. One workflow.**

- Hiring activity: sales and GTM-related openings.
- Funding information: latest funding data and funding date.
- Combined signal: a consistent label for prioritization.

Visual: two input streams joining into one signal engine.

## Slide 4 — Company discovery
**Started with 200 US B2B SaaS-oriented companies.**

- Software Development category
- US geography
- 11–200 employee bands
- Raw source table preserved
- Company names and domains normalized

Visual: 200-company dataset card with cleanup checklist.

## Slide 5 — Hiring signal
**Looked for go-to-market hiring activity.**

Role keywords included SDR, BDR, Account Executive, Sales Manager, Demand Generation, RevOps, and Marketing Manager.

The active-job search used US location and a 30-day posting window.

Visual: job-posting cards feeding a Hiring Signal label.

## Slide 6 — Funding signal
**Added funding context — within a controlled credit budget.**

Funding enrichment was run on 30 of the 200 companies.

Returned fields included total funding, last funding type, and latest funding date.

Visual: funding record card. Add a visible note: “30/200 companies enriched for funding.”

## Slide 7 — Prioritization
**From raw data to a usable shortlist.**

Combined signals were converted into a score and priority label.

Final filtered view:
- AmplifAI — 75 — Medium
- Dapta — 75 — Medium
- Recall.ai — 75 — Medium

Visual: compact three-row prospect table.

## Slide 8 — What I learned
**Good GTM systems make their limits visible.**

- Preserve raw data.
- Separate `Unknown` from `No Signal`.
- Track enrichment coverage.
- Treat scores as prioritization heuristics, not guarantees.

**Built in Clay. Documented as a GTM Engineering portfolio project.**

Visual: workflow diagram + GitHub repository link placeholder.

## Caption note

When publishing, state clearly that hiring enrichment covered 200 companies, while funding enrichment covered 30. Do not imply the three final prospects represent a complete ranking of all 200 companies.
