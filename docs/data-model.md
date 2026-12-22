# Data Model — Signal-Based Prospecting Engine

## Core entities
- **Company:** account record with name, normalized domain, geography, employee band, industry and description.
- **Hiring signal:** one company may return multiple matching job openings. Each opening can include title, normalized title, location, employment type, posting date and job URL.
- **Funding signal:** company-level funding context such as total funding, latest funding type and latest funding date. Coverage was limited to a 30-company sample.
- **Combined signal and priority:** derived fields summarize hiring and funding information into a combined signal, numeric score and priority label.

~~~mermaid
erDiagram
 COMPANY ||--o{ JOB_OPENING : has
 COMPANY ||--o| FUNDING_SNAPSHOT : enriched_with
 COMPANY ||--o| PRIORITIZATION : receives
 COMPANY {
  string company_name
  string normalized_domain
  string country
  string employee_band
 }
 JOB_OPENING {
  string job_title
  string normalized_title
  string location
  string job_url
  date posted_at
 }
 FUNDING_SNAPSHOT {
  string latest_funding_type
  date latest_funding_date
  number total_funding_usd
 }
 PRIORITIZATION {
  string hiring_signal
  string funding_signal
  string combined_signal
  number signal_score
  string priority_level
 }
~~~

## Matching key
Normalized company domain is the intended common key across company, hiring and funding records.

## Important distinction
A lookup match confirms that a related record was found. It does not independently validate the accuracy, freshness or commercial significance of the enrichment content.
