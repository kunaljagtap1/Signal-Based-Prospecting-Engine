# Validation and limitations

## Validation completed

- 200 company rows were sourced into the project.
- The imported Raw Table was preserved.
- Company names and domains were normalized in the working table.
- Normalized domains were checked for duplicates; no duplicate domains were identified in the 200-row check.
- Hiring enrichment completed across the 200-row company table.
- Funding enrichment was run on 30 rows.
- Signal labels, combined signal, score, and priority fields were created.
- The Final Prospects view was filtered to High and Medium priority.
- Three companies appeared in that final view: AmplifAI, Dapta, and Recall.ai.

## Final view snapshot

| Company | Combined signal | Score | Priority |
|---|---|---:|---|
| AmplifAI | Funding Only | 75 | Medium |
| Dapta | Funding Only | 75 | Medium |
| Recall.ai | Funding Only | 75 | Medium |

## Limitations to disclose

1. Funding enrichment coverage is 30/200 companies.
2. The final three are the results of the current enriched sample and filter, not the full 200-company universe.
3. Funding date classification depends on the formula configured in Clay and should be checked before using the label in live outreach.
4. Job opening results depend on the configured title keywords, US location, and 30-day posting window.
5. Provider data may be missing, stale, or mismatched. `Unknown` and `Needs Review` must remain separate from `No Signal`.
6. The score is a simple heuristic and has not been validated against conversion outcomes.

## Recommended next improvement

If additional credits become available, enrich the remaining funding records in controlled batches, validate funding dates, then rerun the final prioritization view. Do not run the full table without checking the per-row cost and credit balance first.
