# 4. Technical Architecture

## Logical Architecture

| Layer | Responsibility | Key Output |
|---|---|---|
| 1. Document intake | Validate file type, assign document identity, capture metadata. | Document record and page inventory. |
| 2. Patram reader | Render or provide each page as required and invoke Patram 1.5 for reading/parsing. | Raw page-level model output. |
| 3. Normalization | Convert model output into a stable schema without discarding provenance. | Canonical document elements. |
| 4. Indexing | Create searchable representations for text and structured elements. | Search index with source references. |
| 5. Retrieval | Interpret query, retrieve candidate chunks/elements, rank and de-duplicate evidence. | Ranked evidence set. |
| 6. Answer and verification | Compose answer only from evidence; validate citations and decide answer vs abstain. | Grounded answer or abstention. |
| 7. Evaluation and observability | Measure quality, failures, latency and reproducibility. | Evaluation report and run logs. |

## Canonical Representation
- Domain-agnostic: a document contains pages; pages contain ordered elements (paragraphs, headings, tables, figures, captions, formulas).
- Each element retains: `document_id`, `page_number`, `element_id`, `element_type`, `content`, `source_location` (where available), `extraction_status`, and `model_provenance`.
- Do not flatten tables into untraceable prose if a structured representation is available.

## Evidence Object
Every retrieved evidence object passed to the answer layer must carry:
- `document_id`, `document_title`, `page_number`, `element_id` (or `chunk_id`)
- `excerpt` or structured payload
- `retrieval_score`, `source_location`, `extraction_confidence` / `status`

## Retrieval Strategy
- Start with a transparent baseline: lexical retrieval over normalized text.
- Add semantic retrieval only if it improves measured recall or answer quality on the labelled evaluation set.
- Preserve table rows, headings, and page context; use metadata filters (entity, document type, reporting period, source document) where useful.

## Answer Contract
A response contains:
- `answer_status`: `answered` | `partially_answered` | `abstained` | `conflicting_evidence`
- `answer_text`: concise answer text
- `citations`: valid evidence references
- `supporting_evidence`: evidence objects
- `abstention_reason`: explicit reason when abstaining

## Aerovest Integration Boundary (Post-Hackathon)
DocuMind exposes structured, versioned outputs through a stable interface. `aerovest-app` application services decide what a document means in a financial domain and how it relates to a user's financial profile—keeping domain-specific schemas in an adapter, not in the core document engine.
