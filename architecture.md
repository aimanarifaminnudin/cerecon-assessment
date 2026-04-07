# Architecture & Design Answers

---

## 2. Design a data platform that ingests structured and unstructured data, supports AI search and analytics use cases, and scales across multiple projects

The platform follows a three-layer medallion architecture with two serving paths — one for analytics, one for AI retrieval — built on a shared governed foundation.

### Storage layers

**Bronze**
Raw, immutable landing zone. Data arrives in its original format — no transformation. Every record is traceable back to its source, timestamp, and ingestion run. This layer is the safety net: if anything goes wrong downstream, you replay from here.

**Silver**
Cleaned, standardized, and enriched. Structured data gets validated and normalized. Documents get text extracted, metadata attached, and enriched with business context like project, source, document type, and ownership. This layer feeds both the analytics path and the AI preparation path.

**Gold**
Business-ready. Curated reporting datasets for analytics. Approved, chunked, and embedded document corpus for AI retrieval. Both outputs live here — just in different formats optimized for their purpose.

### Ingestion patterns

| Source type | Pattern |
|---|---|
| Structured (DBs, APIs) | Incremental with watermark; full reload as fallback |
| Semi-structured (JSON, forms) | Batch or event-driven; raw payload preserved |
| Unstructured (PDFs, emails) | File drop or API pull; original file preserved in Bronze |

### Multi-project isolation

Projects are isolated using a three-level namespace:

```
catalog.{domain}.{project}_{layer}
```

For example:

```
data_platform.finance.projecta_silver
data_platform.documents.projectb_bronze
data_platform.qa.projectc_gold
```

Each project gets:
* its own schemas in Silver and Gold
* a dedicated access group (no cross-project data access by default)
* its own pipeline configurations scoped to that project's sources

Platform infrastructure — compute, orchestration, catalog — is shared. Data ownership and access boundaries are not. New projects onboard by creating a new namespace and access group, not by modifying the shared platform.

### Serving paths

**Analytics path** → Gold structured datasets → SQL-based BI tools and dashboards

**AI path** → Gold chunked corpus → Vector index → Semantic search and RAG applications

Both paths read from the same governed Gold layer. The datasets are formatted differently, but the governance, lineage, and quality controls are the same.

---

## 3. Explain how you would integrate multiple APIs with different rate limits

The core idea is to treat each API as its own independent connector rather than pushing everything through one generic pattern.

Each connector gets its own config for:

* authentication method
* pagination strategy
* request throttling (requests per second or per minute)
* retry logic
* backoff strategy (exponential with jitter)
* checkpoint storage (last processed cursor, timestamp, or page token)

To handle rate limits safely:

* throttle requests per source, not globally
* read and respect rate-limit response headers where the API provides them
* separate extraction from downstream processing — the connector writes raw responses to Bronze, and processing happens independently downstream
* run each connector in isolation so a slow or restricted API doesn't block others

**Recovery design:** If an API is down for hours, the connector resumes from its last checkpoint once the source recovers. No data is reprocessed unnecessarily. If the checkpoint is missing or corrupt, the connector falls back to a configurable lookback window before requesting a full resync.

Monitoring for each connector:

* request volume and success rate
* throttling events (429s or equivalent)
* retry count per run
* extraction latency
* data completeness vs expected record count

---

## 4. Explain how you would handle incremental updates vs full reloads

### Incremental updates

Use when:

* the source provides a reliable watermark — timestamp, sequence number, version field, or event stream
* data volume is large enough that full reloads are expensive
* low-latency updates are needed

The pattern:
* track the last processed watermark per table or source
* ingest only new or changed records since that watermark
* apply merge or upsert logic into Silver and Gold
* handle soft deletes via flag fields where the source supports them

### Full reloads

Use when:

* the source has no change tracking
* the dataset is small enough that a full reload is cheap
* periodic reconciliation is required to catch drift between source and platform
* a schema change breaks incremental tracking

The pattern:
* load the full dataset into a staging area
* validate record counts, key fields, and schema structure
* **schema change handling:** before replacing the downstream table, diff the incoming schema against the existing one. Additive changes (new columns) are safe to apply automatically. Breaking changes (column removals, type changes) trigger a pipeline alert and require a manual review step before the load proceeds
* replace or rebuild downstream tables once validation passes

### Practical approach

Most production systems use both: incremental day-to-day, with a scheduled full reconciliation (weekly or monthly depending on source risk) to catch anything incremental processing missed.

---

## 5. Explain how you would monitor pipeline health

Monitoring covers four areas.

### Operational health

* job success and failure rates
* runtime duration vs baseline (alert on regressions)
* SLA compliance — did the data land by the expected time?
* retry counts and error rates
* backlog or queue depth

### Data quality health

* schema validation — does the incoming data match expected structure?
* null checks on required fields
* duplicate detection on key identifiers
* freshness checks — is the latest record timestamp within expected range?
* record volume anomalies — flag when counts drop or spike beyond normal variance

### Infrastructure health

* compute and memory pressure
* storage growth rate
* ingestion latency end-to-end
* external dependency failures (API timeouts, database connectivity)

### Business health

* dataset availability — is the Gold layer ready by the time business users need it?
* record counts by source and domain
* document ingestion success rate
* downstream data readiness flags

### Alerting and operational model

Each pipeline run logs a metadata record containing: run ID, source, start and end time, rows or files processed, status, and error details. Alerts are severity-tiered:

* **P1** — pipeline failure, SLA breach, or data quality check failure on a critical dataset → immediate alert, on-call response
* **P2** — elevated retry rate, latency regression, or volume anomaly → alert within 15 minutes, next business day response outside hours
* **P3** — warning-level quality flags, non-critical source delays → logged and reviewed in daily ops check

Dashboards show pipeline health in real time. Quality checks surface failures before data reaches Gold, so business users don't see broken data.

---

## 6. Describe access control model

The baseline is role-based access control with least privilege enforced at the catalog, schema, and table level.

### Role groups

| Role | Access |
|---|---|
| Platform admins | Full platform access, manage roles and policies |
| Data engineers | Read/write Bronze and Silver; read Gold; no production data in dev |
| Analysts | Read Gold only; no access to Bronze or raw documents |
| AI/ML engineers | Read Silver and Gold AI corpus; write to embeddings and indexes |
| Business users | Read Gold reporting datasets only |
| Service accounts | Scoped per pipeline; write only to their target layer |

### How isolation is enforced technically

Projects are isolated at the schema level using the namespace convention `catalog.{domain}.{project}_{layer}`. Access groups are assigned at the schema level, not the table level — this keeps permission management tractable as the number of tables grows.

For sensitive data:
* column-level masking on financial identifiers and PII
* row-level security where data needs to be scoped by project or team
* separate access group per project — an analyst on Project A cannot query Project B's schema by default

For AI workloads, additional controls apply to:
* raw documents in Bronze
* extracted text in Silver
* embeddings and vector indexes in Gold
* prompt logs and retrieval activity logs

Secrets and credentials live in a secrets manager, not in notebooks or code. Service accounts rotate credentials on a defined schedule.

---

## 7. Describe audit logging

Audit logs cover both platform activity and data access.

### What gets logged

* user and service account access to datasets and documents
* pipeline execution history — every run, every source, every outcome
* configuration and code changes
* permission changes — who changed what access, when
* data modifications — writes, overwrites, deletes
* API calls made by system identities
* AI-specific events — retrieval activity, document access during RAG, prompt execution metadata

### What each log record contains

* identity (user or service account)
* timestamp
* action performed
* resource affected (table, file, schema, index)
* environment (dev, staging, production)
* result status (success, failure, partial)
* correlation or request ID where available

### Tamper-resistance

Audit logs are written to append-only, write-once storage. No pipeline or user account has delete permissions on the audit log location. Log integrity is verified periodically by comparing checksums. This is enforced through storage-level permissions and retention locks — not just policy.

Logs are centrally stored, indexed for search, and retained according to the organization's data retention policy. They are the first place to look for troubleshooting, compliance investigations, or incident forensics.

---

## 8. Describe data lineage tracking

Lineage is tracked across three layers: source, transformation, and AI.

### Source lineage

Every record or file in Bronze carries metadata for:
* originating system
* source table, file path, or API endpoint
* ingestion timestamp
* run ID

### Transformation lineage

As data moves through Silver and Gold, each pipeline run appends:
* pipeline name and version
* transformation step applied
* business rules or enrichment logic used
* run ID (links back to the Bronze record)

### AI lineage

For documents moving into the AI path:
* source document → extracted text → chunking output → embedding → index entry
* each step carries the parent record's ID so you can trace any retrieved chunk back to the original file

### How lineage is captured

Lineage is captured automatically at two levels:

1. **Pipeline-level:** each pipeline writes a lineage record to a central metadata table at the start and end of each run, recording inputs, outputs, and transformation version
2. **Catalog-level:** table-level lineage is tracked in the data catalog by registering upstream and downstream dependencies when tables are created or updated

Every dataset in Silver and Gold carries these metadata fields at minimum:

* `_source_system`
* `_ingestion_ts`
* `_processing_ts`
* `_pipeline_version`
* `_run_id`

This makes impact analysis straightforward — if a source table changes schema, you can immediately see every downstream dataset and AI asset affected.

---

## 9. Describe the governance measures you would apply when deploying AI systems in an enterprise environment

AI systems need the standard data governance controls plus a set of additional ones specific to how models behave and how retrieval works.

### Data governance

* classify data by sensitivity before any AI use — not everything should be embeddable
* define an approved AI corpus — only data that has passed classification review goes into the vector index
* prevent restricted content from being embedded or exposed without explicit review
* apply retention and deletion policies to extracted text, embeddings, and AI outputs, not just raw source data

### Model and pipeline governance

* version everything: prompts, chunking logic, embedding models, retrieval configurations, and datasets
* document intended use, known limitations, and data assumptions for each AI component
* validate retrieval quality and output behavior before wider rollout — not just technical pipeline success

### Security and privacy

* restrict access to raw documents, extracted text, embeddings, and prompt/output logs
* mask or redact sensitive fields before content enters the AI pipeline
* control how external model APIs are called — what data is sent, under what conditions, and with what logging

### Monitoring and quality

* **Hallucination controls:** outputs are grounded checks — the retrieved context is stored alongside the response, so you can verify whether the answer is actually supported by the retrieved content. Confidence thresholds flag low-certainty responses for review
* track retrieval relevance over time — if the same queries start returning lower-quality chunks, that's a signal the index or chunking logic needs attention
* monitor for drift in output quality and log user feedback where available
* maintain full traceability from any AI output back to the source document and retrieval context

### Human oversight

* require human review for high-stakes use cases — anything touching finance, compliance, or operational decisions
* keep AI in an assistive role where the output influences but doesn't replace human judgment
* have a clear process for escalating or disabling an AI component if quality degrades

---

## 10. Design a data architecture that supports both analytics workloads and LLM-based applications (e.g. RAG, embeddings, semantic search)

The design uses a shared governed foundation with two separate consumption paths. Both paths read from the same Gold layer but consume data in different formats optimized for their purpose.

### Shared foundation

Bronze → Silver → Gold covers all data types — structured, semi-structured, and unstructured. Governance, lineage, access control, and quality checks apply here for both paths equally.

### Analytics path

Gold structured datasets → SQL-based BI tools → dashboards and reporting

Optimized for:
* consistent business definitions
* stable schema
* aggregation performance
* KPI tracking and trend analysis

### AI / LLM path

Gold AI corpus → chunking → embeddings → vector index → semantic search and RAG

Optimized for:
* retrievable units of content (chunks, not full documents)
* rich metadata for filtering and re-ranking (project, date, document type, source)
* hybrid retrieval combining keyword and semantic search
* traceability from retrieved chunk back to source document

### How structured data feeds the AI path

Financial summaries and QA results don't have to stay in the analytics path only. Structured data can be transformed into AI-readable context — for example, a project's financial status or QA pass rate can be summarized into a text representation, embedded, and made retrievable alongside document content. This lets an AI application answer questions that span both structured and unstructured data without needing to query two separate systems.

### Why separate the serving models

Analytics workloads need stable, consistent datasets where a schema change requires coordination. AI workloads need fast iteration on chunking strategies, embedding models, and retrieval configs. Separating the serving models means you can update the vector index without touching the reporting layer, and vice versa. The governance layer stays the same for both.

---

## 11. What trade-offs would you make between batch vs streaming ingestion

### Batch ingestion

Good fit for:
* scheduled financial reporting where hourly or daily freshness is acceptable
* historical document ingestion
* full reloads and reconciliation jobs

Advantages: simpler to build, easier to debug, easier to replay, lower cost.

Disadvantages: higher latency, not suitable when downstream systems need fast refresh.

### Streaming ingestion

Good fit for:
* operational data that needs to be searchable within minutes
* AI search indexes that need to reflect new documents quickly
* event-driven sources where data arrives continuously

Advantages: low latency, keeps downstream search indexes and operational views current.

Disadvantages: more complex state management, harder to debug, higher operational overhead, more expensive to run continuously.

### Practical trade-off

For this platform specifically:

| Data type | Recommended pattern | Reason |
|---|---|---|
| Financial data | Batch (daily or hourly) | Reporting doesn't need sub-minute freshness |
| Site QA data | Micro-batch (every 5–15 min) | Near-real-time without full streaming complexity |
| Project documents | Event-driven or near-real-time | New documents should be searchable quickly |

Micro-batch is the default middle ground — it gives most of the freshness benefit of streaming without the operational complexity. True streaming is reserved for cases where the latency requirement genuinely can't be met any other way.

---

## 12. What additional considerations are required when building pipelines that feed machine learning models or LLM applications, compared to traditional analytics pipelines

Beyond correctness and freshness, AI pipelines need a few extra layers of care.

### Data quality for model behavior

In analytics, a missing value in a non-key field is a warning. In an AI pipeline, poor OCR quality, noisy document text, or badly chunked content directly degrades output quality — even if the pipeline technically succeeds. Quality gates need to check content suitability, not just schema compliance.

### Versioning

You need to version everything that affects output:
* datasets used to build the index
* embedding models
* chunking logic and parameters
* prompts
* retrieval configurations

If an output changes and you don't know what version of any of these was used, you can't reproduce or debug it.

### Reproducibility

The system should be able to trace any generated output back to: the source document, the chunking version, the embedding model, the retrieval context returned, and the prompt version used. Without this, debugging regressions is guesswork.

### Text-specific preparation

Compared to structured pipelines, AI pipelines need extra work on:
* text extraction quality (especially for scanned or complex PDFs)
* OCR error handling
* chunking strategy (chunk size, overlap, splitting logic)
* metadata enrichment for filtering and re-ranking
* deduplication of near-identical content
* language detection and handling

### Evaluation

Analytics pipelines measure correctness and freshness. AI pipelines also need:
* retrieval relevance — are the right chunks being returned for a given query?
* response grounding — is the output actually supported by the retrieved content?
* hallucination risk monitoring
* drift detection over time as source content evolves

### Security

Extra considerations specific to AI:
* sensitive data must not enter the embedding pipeline without classification review
* documents from untrusted sources could contain adversarial content
* prompt injection risks — malicious content embedded in documents could try to manipulate the model
* output logs may contain retrieved sensitive content and need access controls applied

---

## 13. Design a data platform for project documents (PDFs, emails), financial data (structured), and site QA data (semi-structured) supporting traditional reporting and AI search / RAG

### Ingestion patterns

**Project documents (PDFs, emails)**
* ingest raw files into Bronze via file drop or API pull
* preserve original files — never transform in place
* extract text and metadata in the Silver processing step: sender, timestamps, document type, attachment relationships
* apply OCR only where documents are image-based or scanned
* skip OCR on text-native PDFs to avoid introducing extraction errors

**Financial data**
* incremental ingestion using watermark-based change tracking where the source supports it
* full reload with schema diffing for sources without change tracking
* validate schema, key identifiers, and financial control totals at Bronze before any processing proceeds

**Site QA data**
* ingest raw JSON, form payloads, or CSV files into Bronze
* preserve raw payload before any transformation
* standardize field names, types, and structure in Silver

### Storage layers

**Bronze — immutable raw landing**
* original files and records exactly as received
* partitioned by source system and ingestion date
* no transformation — this layer exists for replay, recovery, and audit
* quality check at this layer: file completeness, expected record count, schema presence

**Silver — cleaned and enriched**
* cleaned and validated financial records
* normalized QA structures with standardized field names
* enriched document text with project, source, document type, ownership, and timestamp metadata
* quality checks at this layer: null checks on required fields, duplicate detection on key identifiers, extraction success rate for documents, freshness validation

**Gold — business-ready and AI-ready**
* structured reporting datasets for financial and QA analytics
* curated AI corpus: approved document chunks with rich metadata
* structured data representations for AI context (e.g. project financial summaries as text, QA pass rates by project)
* quality checks at this layer: business rule validation, completeness of AI corpus, embedding generation success rate

### Governance

* role-based access by project and domain using the namespace convention `catalog.{domain}.{project}_{layer}`
* analysts read Gold only; engineers read/write Bronze and Silver; AI engineers access Silver and Gold AI corpus
* sensitive financial data has column-level masking applied in Silver
* raw documents in Bronze are restricted to platform engineers and authorized service accounts
* audit logging on all data access, pipeline runs, and AI retrieval activity
* lineage tracked from source file through each transformation step and into the AI index
* retention policies applied to Bronze files, extracted text, embeddings, and AI output logs

### AI / ML consumption

* chunk approved document text from Gold into retrievable units (typically 200–500 tokens with overlap)
* attach metadata to every chunk: project, source, document type, date, author where available
* generate embeddings from chunks
* store vectors in a retrieval index
* support hybrid retrieval — semantic search for conceptual queries, keyword search for exact references
* structured data (financial summaries, QA results) is transformed into text representations and embedded alongside document content, so AI applications can answer cross-domain questions without hitting two separate systems

### Analytics consumption

The Gold structured layer supports:
* financial dashboards and KPI tracking
* QA trend analysis by project and site
* operational reporting across projects
* ad hoc SQL queries by analysts

One governed platform, two consumption paths, clearly separated data at every layer.
