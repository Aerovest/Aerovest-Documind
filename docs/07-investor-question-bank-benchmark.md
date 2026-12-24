# 7. Investor Question Bank & Evaluation Benchmark (`AV-DI-EVAL-001`)

**Document ID:** AV-DI-EVAL-001  
**Version:** 1.0  
**Classification:** Internal  
**Project:** Aerovest Document Intelligence  
**Status:** Proposed for implementation  
**Owner:** Product and Engineering  
**Primary extraction engine:** Patram 1.5  
**Benchmark size:** 50 questions

---

## 1. Purpose

The purpose of this benchmark is to establish a fixed set of realistic investor questions that the Aerovest Document Intelligence system must be able to answer using company filings and supporting documents.

The benchmark will be used to:

1. Define the actual intelligence expected from the system.
2. Identify the information that must be extracted from documents.
3. Validate Patram's document understanding capabilities.
4. Test cross-document information retrieval.
5. Evaluate entity and relationship extraction.
6. Verify numerical accuracy and contextual correctness.
7. Detect unsupported answers and hallucinations.
8. Test conflicting, missing and revised information.
9. Compare retrieval and storage architectures.
10. Measure system performance as the document corpus grows.

The benchmark is not intended to test whether the system can generate fluent answers. It is intended to test whether the system can retrieve the correct information, connect relevant disclosures, reason within the limits of available evidence and provide traceable answers.

## 2. Product Context

Aerovest users may interact with company intelligence in two primary situations:

- **Existing investor:** Already owns shares of a company and wants to understand its financial performance, business developments, risks and important changes.
- **Prospective investor:** Researching a company before investing and wants to understand its business model, financial health, growth opportunities, risks and management strategy.

### Expected System Behaviour

- Understanding questions expressed in natural language.
- Identifying the company, business segment, metric, event or reporting period involved.
- Retrieving relevant information from multiple documents.
- Connecting related entities, facts and events.
- Distinguishing actual results from projections and management statements.
- Comparing information across reporting periods.
- Identifying missing or conflicting information.
- Returning answers with supporting evidence.
- Abstaining when sufficient evidence is unavailable.

## 3. Benchmark Structure (50 Questions)

| Category | Question count |
|---|---:|
| 1. Company understanding and business model | 5 |
| 2. Financial performance and health | 8 |
| 3. Business segment intelligence | 5 |
| 4. Risks and vulnerabilities | 5 |
| 5. Growth, investments and projects | 5 |
| 6. Events and corporate actions | 5 |
| 7. Management commitments and outlook | 4 |
| 8. Historical changes and trends | 4 |
| 9. Cross-document and entity relationships | 4 |
| 10. Evidence verification and reliability | 5 |
| **Total** | **50** |

## 4. Investor Question Bank

### Category 1: Company Understanding and Business Model
- **Q01.** What does this company actually do?
- **Q02.** How does the company make money?
- **Q03.** What are the company's major business segments?
- **Q04.** Which subsidiaries, associates and joint ventures are associated with the company?
- **Q05.** Where does the company operate?

### Category 2: Financial Performance and Health
- **Q06.** What is the company's revenue, and how has it changed?
- **Q07.** Is the company's profitability improving?
- **Q08.** How is the company's operating cash flow?
- **Q09.** How much debt does the company have?
- **Q10.** Is the company's debt increasing or decreasing?
- **Q11.** Can the company comfortably meet its financial obligations?
- **Q12.** How much is the company investing in its business?
- **Q13.** How much money is being returned to shareholders?

### Category 3: Business Segment Intelligence
- **Q14.** Which business segment contributes the most revenue?
- **Q15.** Which business segment contributes the most operating profit?
- **Q16.** Which business segments are growing or declining?
- **Q17.** What operational indicators explain segment performance?
- **Q18.** Which business segments are becoming more important to the company?

### Category 4: Risks and Vulnerabilities
- **Q19.** What are the major risks disclosed by the company?
- **Q20.** What financial risks does the company face?
- **Q21.** Is the company exposed to regulatory or legal risks?
- **Q22.** What risks could affect the company's individual business segments?
- **Q23.** Have any previously disclosed risks changed?

### Category 5: Growth, Investments and Projects
- **Q24.** What are the company's major growth plans?
- **Q25.** What major investment projects are underway?
- **Q26.** What acquisitions or strategic investments has the company made?
- **Q27.** Are there delays or changes in major projects?
- **Q28.** Where is the company allocating its capital?

### Category 6: Events and Corporate Actions
- **Q29.** What major events have happened to the company?
- **Q30.** Has the company announced any major merger, acquisition or divestment?
- **Q31.** Have there been important management or board changes?
- **Q32.** What major shareholder-related corporate actions have occurred?
- **Q33.** What is the current status of a previously announced event?

### Category 7: Management Commitments and Outlook
- **Q34.** What has management identified as the company's future growth drivers?
- **Q35.** What targets or commitments has management disclosed?
- **Q36.** Have previously announced targets been achieved?
- **Q37.** Has management changed its outlook or strategy?

### Category 8: Historical Changes and Trends
- **Q38.** What are the most important changes since the previous annual report?
- **Q39.** Which financial metrics have changed significantly?
- **Q40.** Which business segments have changed their relative contribution over time?
- **Q41.** What previously disclosed projects, risks or events remain unresolved?

### Category 9: Cross-Document and Entity Relationships
- **Q42.** How is a particular subsidiary connected to the parent company?
- **Q43.** Which business segment is affected by a particular corporate event?
- **Q44.** Can a previous announcement be connected to a later financial or operational outcome?
- **Q45.** How has the company's corporate structure changed over time?

### Category 10: Evidence Verification and Reliability
- **Q46.** Where exactly does a reported financial figure come from?
- **Q47.** Is a particular statement an actual result or a management projection?
- **Q48.** Are there conflicting or revised financial disclosures?
- **Q49.** Does the available evidence support a particular investor claim?
- **Q50.** Can the system answer when information is missing?

*(Full per-question extraction, retrieval, expected answer, and validation specifications are defined in `AV-DI-EVAL-001`.)*

## 5. Mandatory Answer Contract

Permitted answer statuses: `answered` | `partially_answered` | `abstained` | `conflicting_evidence`

```json
{
  "question_id": "Q06",
  "status": "answered",
  "answer": "The company's revenue increased compared with the previous reporting period.",
  "facts": [
    {
      "metric": "revenue_from_operations",
      "value": 0,
      "unit": "INR crore",
      "period": "FY 2024-25",
      "basis": "consolidated",
      "assertion_type": "reported_actual"
    }
  ],
  "evidence": [
    {
      "document_id": "DOC001",
      "page": 0,
      "element_id": "TABLE001",
      "evidence_type": "table",
      "supporting_text": "Exact supporting evidence"
    }
  ],
  "limitations": [],
  "conflicts": []
}
```

## 6. Benchmark Dataset & Acceptance Criteria

- **Initial companies:** Reliance Industries, Infosys, Hindustan Unilever (HUL).
- **Stages:** Stage 1 (1 annual report/company = 3), Stage 2 (2 annual reports/company = 6), Stage 3 (+ quarterly results, investor presentations, corporate announcements, XBRL).
- **Initial engineering targets:** Entity F1 >= 90%, Financial fact accuracy >= 95%, Numerical/unit accuracy >= 95%, Relationship F1 >= 85%, Retrieval Recall@5 >= 90%, Citation precision >= 95%, Answer correctness >= 90%, Unsupported claim rate <= 2%, Unanswerable abstention >= 90%.

## 7. Implementation Deliverables

- `data/evaluation/questions.json` — All 50 questions and metadata
- `data/evaluation/ground_truth.json` — Verified reference answers, facts, and evidence locations
- `data/evaluation/document_register.json` — Complete list of source documents
- `artifacts/evaluation/results.json` — System answers, retrieved evidence, expected answers, and metric results
- `docs/evaluation/benchmark_report.md` — Overall and category-wise performance, failures, and recommended improvements
