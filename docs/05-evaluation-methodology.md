# 5. Evaluation Methodology

## Evaluation Objective
Prove that the system retrieves and answers questions across a document collection more reliably than a clearly defined baseline, while exposing unsupported or ambiguous cases rather than silently guessing.

## Dataset
A labelled evaluation set built from public company documents (annual reports, quarterly results, investor presentations, exchange disclosures where licensing and access terms permit). Each test case records:
- `question`
- `expected_answer` or answer criteria
- `supporting_refs` (document/page references)
- `answer_present` (boolean)
- `expected_abstention` (boolean)

## Test Categories
- Single-document fact retrieval
- Cross-document retrieval and comparison
- Time-series or period comparison using tables
- Questions requiring a heading or section context
- Questions where the answer is absent
- Ambiguous questions with multiple plausible values or dates
- Conflicting statements across documents
- Unreadable or incomplete evidence

## Metrics

| Metric | What It Measures |
|---|---|
| Evidence Recall@k | Whether the labelled supporting evidence appears in the top-k retrieved items. |
| Evidence Precision@k | How much of the retrieved evidence is relevant. |
| Answer correctness | Whether the response satisfies the labelled answer criteria. |
| Citation precision | Whether cited pages actually support the associated claims. |
| Abstention precision / recall | Whether the system abstains appropriately on unanswerable cases and answers answerable ones. |
| Unsupported-claim rate | Share of factual claims without valid supporting evidence. |
| Latency | Observed document processing and query response time. |
| Cost per page / query | Observed compute or API cost under the documented test setup. |

## Baselines and Reproducibility
- Run the **baseline** (lexical retrieval + constrained answer prompt over retrieved text) and **proposed system** on the exact same documents and labelled questions.
- Report model version, prompts/configuration, corpus version, evaluation-set version, hardware/runtime context, and all metric definitions.
- Provide **one reproducible evaluation command** that prints the results. Do not tune on the held-out evaluation set.
