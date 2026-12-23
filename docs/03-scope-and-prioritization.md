# 3. Scope and Feature Prioritization

## Priority Definitions
- **P0:** Essential for the hackathon demonstration and evaluation.
- **P1:** Valuable if the P0 path is stable.
- **Out of Scope:** Anything not listed is outside Prototype 0.1 unless the project owner approves a scope change.

## P0 Scope (Must-Have for Prototype 0.1)
- Multi-PDF collection ingestion (`FR-01`)
- Page-level reading via **Patram 1.5** with raw output retention (`FR-02`)
- Document and page provenance preservation (`FR-03`)
- Structure-preserving canonical representation (`FR-04`)
- Cross-document evidence retrieval (`FR-05`)
- Evidence-grounded answer generation (`FR-06`)
- Source citations and inspectable evidence (`FR-07`)
- Explicit abstention on missing/conflicting evidence (`FR-08`)
- One-command repeatable evaluation (`FR-11`) and baseline comparison (`FR-12`)

## P1 Scope (If P0 Is Stable)
- Inspectable retrieval snippets and ranking order (`FR-09`)
- Structured processing and query metadata logging (`FR-10`)

## Non-Goals / Explicitly Deferred
- Replacing Patram 1.5 or training a new foundation model.
- Building a general-purpose autonomous agent.
- Providing investment recommendations, legal conclusions, tax advice, or regulated financial advice.
- Connecting to live brokerage, bank, Account Aggregator, or private customer data.
- Supporting every language, file type, document domain, and deployment environment.
- Building a polished multi-tenant commercial SaaS product during the hackathon.
- Adding graph infrastructure merely for novelty.

## Data Governance Boundaries
- **Permitted:** Public (annual reports, exchange filings, investor presentations), Synthetic (clearly labeled), Permitted private (with explicit authorization).
- **Prohibited:** Real Aadhaar, PAN, bank records, medical records, or private customer data without permission.
