# Architecture diagrams

## 1. End-to-end workflow

```mermaid
flowchart TD
    A[Clay Find Companies] --> B[200 US software-development companies]
    B --> C[Raw Table]
    C --> D[Company Discovery]
    D --> E[Normalize company name and domain]
    E --> F[Duplicate and completeness checks]
    F --> G[Hiring enrichment across 200 rows]
    F --> H[Funding enrichment across 30-row sample]
    G --> I[Hiring Signal labels]
    H --> J[Funding Signal labels]
    I --> K[Combined Signal]
    J --> K
    K --> L[Signal Score]
    L --> M[Priority Level]
    M --> N[Final Prospects view]
    N --> O[GitHub documentation]
```

## 2. Signal classification

```mermaid
flowchart TD
    A[Company record] --> B[Hiring enrichment result]
    A --> C[Funding enrichment result]
    B --> D{Matching job count?}
    C --> E{Funding date available and classifiable?}
    D -->|One or more matching jobs| F[Hiring signal: Yes]
    D -->|No matching jobs returned| G[Hiring signal: No]
    D -->|Missing or failed result| H[Hiring signal: Unknown]
    E -->|Classified as recent| I[Funding signal: Recent Funding]
    E -->|Classified as not recent| J[Funding signal: Not Recent]
    E -->|Missing or incomplete| K[Funding signal: Unknown]
    F --> L[Combine signals]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M[Both Signals / Hiring Only / Funding Only / No Signal / Needs Review]
```

## 3. Prioritization and output

```mermaid
flowchart TD
    A[Combined Signal] --> B{Signal data complete?}
    B -->|No| C[Review]
    B -->|Yes| D[Calculate Signal Score]
    D --> E{Priority threshold}
    E -->|High| F[High priority]
    E -->|Medium| G[Medium priority]
    E -->|Low| H[Low priority]
    F --> I[Final Prospects filter]
    G --> I
    H --> J[Not included in current High/Medium view]
    C --> K[Hold for manual validation]
```

## Architecture notes

- The Raw Table is retained as the original source snapshot.
- Company Discovery is the working table where cleanup, enrichment, and formulas are applied.
- Hiring enrichment was run across 200 rows.
- Funding enrichment was limited to 30 rows by the available credit budget.
- The final prospect view filters for High and Medium priority, but the observed final sample contained three Medium-priority records.
- The diagrams describe the implemented workflow at a logical level; they do not imply full funding coverage or guaranteed provider completeness.
