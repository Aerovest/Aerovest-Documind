# 8. Extraction Requirements Specification (v1.0)

**Principle:** Do not approach this as "extract everything written in an annual report." Approach it as: *When an Aerovest user researches a company or holds its stock, what information would they reasonably expect Aerovest to understand, remember, connect, monitor, and explain?*

The filings are the evidence source. The actual product is the intelligence derived from them.

---

## 1. The 10 Intelligence Categories

1. **Financial performance and financial health** — Revenue, operating profit, EBITDA, margins, net profit, EPS, cash flow, debt, net debt, interest costs, capex, working capital, cash reserves, dividends, historical movement, and reasons for movement.
2. **Business segment intelligence** — Every business segment, products/services, revenue, EBITDA, margins, growth, assets, major investments, operating performance, and group contribution.
3. **Growth plans, capital expenditure and future projects** — New factories, retail/infra expansion, capacity additions, acquisitions, planned spending, project costs, expected completion dates, commissioning updates.
4. **Corporate structure and ownership** — Subsidiaries, associates, JVs, acquired/divested entities, ownership percentages, parent-subsidiary relationships, changes in control, material related-party relationships.
5. **Risks, vulnerabilities and dependencies** — Disclosed risks, causes, affected segments, potential consequences, mitigation plans, and whether the risk is new, increasing, recurring, or resolved (commodity, FX, interest rate, liquidity, competition, regulatory, cyber, environmental, supply-chain).
6. **Management, governance and accountability** — Directors, key executives, board changes, committee composition, auditor observations, qualifications, resignations, governance disclosures, remuneration, material related-party transactions.
7. **Material events and corporate actions** — Acquisitions, mergers, demergers, divestments, fund-raising, major contracts, regulatory approvals, litigation, settlements, buybacks, dividends, stock splits, and current status.
8. **Management commentary, strategy and outlook** — Stated priorities, growth expectations, demand/margin outlook, strategic shifts, expansion plans, competitive positioning, forward-looking statements.
9. **Operational, industry and sustainability indicators** — Production volumes, capacity utilisation, store count, subscriber numbers, customer/employee metrics, efficiency, emissions, energy, safety incidents.
10. **Changes, inconsistencies and important signals** — Cross-cutting: compare current disclosures against previous filings, revised figures, changes in management language, newly disclosed risks, missed targets, delayed projects, contradictory statements.

---

## 2. Investor Situations Aerovest Must Support (Cases A–J)

- **Case A (Existing shareholder):** Performance, earnings drivers, debt trend, segment profit contribution, key risks, YoY changes, what to watch next.
- **Case B (Prospective investor):** What the company does, how it makes money, growth drivers, financial health, biggest risks, segment dependency, management plans.
- **Case C (Post-purchase material event):** What happened, is it new, affected segment, materiality, prior disclosures, resolution status.
- **Case D (Understanding why numbers changed):** Linking financial movements (e.g., revenue up / profit down, EBITDA up / cash flow down) to segment drivers and management explanations.
- **Case E (Cross-company comparison):** Standardised metrics with compatible accounting basis, reporting period, unit, currency, and definitions.
- **Case F (Management promises vs. actuals):** Tracking announced targets/investments/timelines against subsequent commissioning, revenue, and revisions.
- **Case G (Segment deep-dive):** Segment-specific financials, operational indicators, expansion, investments, dependencies, risks.
- **Case H (Portfolio impact):** Connecting company, subsidiary, supplier/customer, and geographic exposure to user holdings (via `aerovest-app` adapter later).
- **Case I (Claim verification):** Verifying whether a claim is disclosed, exact source (document, page, table), actual vs. projection, and any contradicting filings.
- **Case J (Continuous monitoring):** New events, revised facts, evolving risks, project milestones, and target revisions between filings.

---

## 3. Core Knowledge Model: Evidence-Backed Assertion

The central object is **not** a document or a raw text chunk—it is an **evidence-backed assertion**.

Every extracted item must preserve:
- **Context:** Company, reporting period, period end, consolidation basis (`consolidated` | `standalone`), unit, currency.
- **Attribution / Assertion Type:** `reported_actual` | `management_statement` | `forward_looking_target` | `external_fact` | `derived_metric` | `analytical_observation`.
- **Provenance:** Source document ID, page/section, table/element ID, exact supporting text, extraction method (`patram` | `structured_xbrl`), verification status (`pending` | `verified` | `disputed`).
- **Relationships:** `belongs_to`, `reported_in`, `supersedes` / `compares_with`.

---

## 4. Document-Type Extraction Strategy

| Document Type | Primary Information Extracted |
|---|---|
| Annual report | Full company profile, financial performance, business segments, risks, strategy, governance |
| Quarterly financial results | Latest financial performance, changes, segment results |
| Investor presentation | Management outlook, projects, targets, strategic developments |
| Corporate announcements | Material events, acquisitions, approvals, changes, disclosures |
| Board meeting outcomes | Dividends, fundraising, appointments, corporate actions |
| Credit rating reports | Debt profile, liquidity, credit assessment, rating rationale |
| BRSR / sustainability report | Environmental, social, workforce, and sustainability indicators |

*Architectural note:* Where reliable structured XBRL/exchange data exists, use it as the numerical baseline and use Patram 1.5 for narrative disclosures, complex tables, context, events, and relationships—then reconcile the two.

---

## 5. Prioritisation

- **P0 (Essential — Hackathon):** Company & segment identification; financial facts & historical comparisons; business performance & management commentary; risks & mitigation; events & corporate developments; exact evidence & source provenance; accurate QA & abstention.
- **P1 (Differentiating):** Subsidiary & ownership relationships; project & investment tracking; management promises vs. actuals; changes across reporting periods; cross-document connections; contradiction & revision detection.
- **P2 (Future):** Cross-company comparisons; portfolio exposure mapping; continuous monitoring; sector-specific extensions; scenario analysis.
