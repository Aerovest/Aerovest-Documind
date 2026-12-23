# 2. Product Requirements Document (PRD)

## Release Definition
**Release:** Prototype 0.1  
The release is successful when a user can submit a permitted document collection, trigger Patram-based reading, ask a question that requires evidence from the collection, and receive either a supported answer with source references or a clear abstention.

## Core User Journey
1. Create a document collection for a defined subject or entity.
2. Add public or permitted PDF documents to the collection.
3. Process each page with **Patram 1.5** and retain the raw model output.
4. Normalize the output into a common, source-linked document representation.
5. Index retrievable text and structured elements while preserving document and page identity.
6. Ask a question across the collection.
7. Retrieve candidate evidence, rank it, and assemble a response grounded in the retrieved material.
8. Display the answer, evidence snippets, document names, page references, and any uncertainty.
9. Record the interaction and evaluation outcome for later review.

## Functional Requirements

| ID | Requirement | Priority | Acceptance Condition |
|---|---|---|---|
| FR-01 | Accept a collection of PDF documents. | P0 | A user can add multiple permitted PDFs to one collection. |
| FR-02 | Use Patram 1.5 to read each page. | P0 | Each processed page has a recorded Patram request and output. |
| FR-03 | Preserve document and page provenance. | P0 | Every indexed chunk or element maps to a document and page. |
| FR-04 | Represent document structure. | P0 | At minimum, retain page text and available headings/table or element output. |
| FR-05 | Retrieve evidence across documents. | P0 | A query can return relevant evidence from more than one document. |
| FR-06 | Generate evidence-grounded answers. | P0 | Each factual answer claim is supported by one or more retrieved evidence references. |
| FR-07 | Show citations and evidence. | P0 | User can identify source document and page for each cited item. |
| FR-08 | Abstain when evidence is insufficient. | P0 | System returns an explicit cannot-answer state for missing or conflicting evidence. |
| FR-09 | Expose retrieval results for inspection. | P1 | User can inspect retrieved snippets and ranking order. |
| FR-10 | Record processing and query metadata. | P1 | Logs include document ID, page, model version/config, query and result status. |
| FR-11 | Support repeatable evaluation. | P0 | One documented command runs the test set and prints metrics. |
| FR-12 | Compare against a baseline. | P0 | Evaluation reports baseline and proposed-system results on the same cases. |

## Non-Functional Requirements
- **Traceability:** Preserve source file identity, page number, extraction output, and evidence-to-answer links.
- **Reliability:** Do not silently fabricate missing values or citations. Make uncertainty explicit.
- **Reproducibility:** Pin model and configuration details; version datasets and evaluation scripts.
- **Modularity:** Keep document ingestion, reading, normalization, indexing, retrieval, answer generation, and evaluation separable.
- **Data handling:** Use only public, synthetic, or explicitly permitted documents for the hackathon.
- **Maintainability:** Use documented interfaces and a canonical document representation rather than domain-specific hardcoding.
- **Performance:** Measure end-to-end processing and query latency; report observed values rather than promising targets without evidence.
