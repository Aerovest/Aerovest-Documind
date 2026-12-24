# Changelog

All notable architectural decisions, dataset milestones, and specification updates for **Aerovest DocuMind (`AV-PROD-DOC-001`)** are documented in this file.

## [Unreleased]

### Commit 2 — Evaluation Benchmark & Extraction Requirements Specification
#### Added
- **Investor Question Bank & Evaluation Benchmark (`AV-DI-EVAL-001`)** ([docs/07-investor-question-bank-benchmark.md](docs/07-investor-question-bank-benchmark.md)):
  - Defined 50 investor questions across 10 categories, mandatory JSON answer contract, dataset rules, and acceptance targets.
- **Extraction Requirements Specification v1.0** ([docs/08-extraction-requirements-spec.md](docs/08-extraction-requirements-spec.md)):
  - Defined the **Evidence-Backed Assertion** as the central knowledge object.
  - Locked the **10 Intelligence Categories**, **Investor Situations (Cases A–J)**, and **P0 / P1 / P2** priority scope for Prototype 0.1.
  - Established **fact vs. claim** epistemic typing (`reported_actual`, `management_statement`, `forward_looking_target`, `external_fact`, `derived_metric`, `analytical_observation`).
  - Defined document-type-specific extraction strategy (Annual reports, Quarterly results, Investor presentations, Corporate announcements, Board outcomes, Credit ratings, BRSR).

#### Changed / Decisions
- **Problem-First Approach:** Following a problem-first sequence (`data → extraction requirements → Patram 1.5 outputs → knowledge model → database choice`) before committing to downstream infrastructure.
- **Raw PDF Storage & Integrity:** Raw filing PDFs remain local (`data/raw/`, excluded from Git via `.gitignore`) rather than committed to the repository.

### Commit 1 — Repository Initialization & First Approval Gate
#### Added
- Initialized `Aerovest-DOCIntilligence` as a standalone repository separate from `aerovest-app` (`AV-PROD-DOC-001`).
- Added `.gitignore` and [README.md](README.md).
- Added First Approval Gate documentation:
  - [docs/01-product-vision.md](docs/01-product-vision.md)
  - [docs/02-prd.md](docs/02-prd.md)
  - [docs/03-scope-and-prioritization.md](docs/03-scope-and-prioritization.md)
  - [docs/04-technical-architecture.md](docs/04-technical-architecture.md)
  - [docs/05-evaluation-methodology.md](docs/05-evaluation-methodology.md)
  - [docs/06-five-day-execution-plan.md](docs/06-five-day-execution-plan.md)
