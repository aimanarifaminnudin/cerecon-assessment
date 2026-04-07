# Cerecon Data Engineer Assessment

**Candidate:** Aiman Arif

---

## Overview

This repo covers the design for an enterprise data platform that handles:

* Structured, semi-structured, and unstructured data ingestion
* Traditional analytics and business reporting
* AI search, embeddings, and retrieval-augmented generation (RAG)
* Multi-project and multi-domain scalability

The focus here is on architectural thinking, design decisions, and real engineering trade-offs — not a production-ready implementation.

---

## Problem Context

The platform needs to ingest and process three types of data:

* **Project documents** — PDFs, emails, unstructured content
* **Financial data** — structured datasets from operational systems
* **Site QA data** — semi-structured data like forms, logs, or JSON payloads

And it needs to support:

* Business reporting and dashboards
* AI-driven search and retrieval (semantic search, RAG)
* Scalable operation across multiple projects and teams

---

## Architecture Summary

The platform uses a three-layer medallion architecture with two serving paths:

```
Sources → Ingestion → Bronze → Silver → Gold → Analytics / BI
                                      → AI Prep → Vector Index → AI Apps
```

| Layer | Purpose |
|---|---|
| **Bronze** | Immutable raw landing — original format, full traceability |
| **Silver** | Cleaned, standardized, enriched — analytics and AI-ready |
| **Gold** | Business-ready datasets for reporting and curated AI corpus |

Governance and monitoring run across all layers, not as bolt-ons.

---

## Key Design Principles

* **Separation of concerns** — ingestion, storage, processing, and serving are independent
* **Incremental-first** — only process what changed; full reloads are the exception
* **Vendor-neutral** — no lock-in to specific tools or cloud services
* **Governance by design** — access control, lineage, and audit are built in from the start
* **Dual-path serving** — analytics and AI workloads share the same governed foundation but are served differently

---

## Multi-Project Isolation

Projects are isolated using a three-level namespace convention:

```
catalog.{domain}.{project}_{layer}
```

For example:

```
data_platform.finance.projecta_silver
data_platform.documents.projectb_bronze
```

Each project gets its own schemas, access groups, and pipeline configurations. The platform infrastructure is shared; the data boundaries are not.

---

## Real-World Experience

In my current role, I designed and shipped a real-time incremental CDC pipeline that migrates transactional data from RDS MySQL into a Databricks lakehouse.

Key outcomes:

* Replaced ~$3,000/month RDS read replica infrastructure with a lakehouse solution targeting under $1,500/month
* Near real-time ingestion with sub-5-minute latency across ~200 source tables
* Initial backfill of 17.5M rows via RDS snapshot export
* Medallion architecture (Bronze → Silver → Gold) supporting both reporting and future AI use cases

This submission applies the same architectural principles in a vendor-neutral format.

---

## Repository Structure

```
├── README.md          # This file — overview and design principles
├── architecture.md    # Detailed answers to all assessment questions
└── diagrams/          # Architecture diagram showing full data flow
```

## How to Review

1. Start here for context and design principles
2. Open `architecture.md` for detailed answers to each question
3. Check the diagram for the full visual data flow including governance and monitoring layers

---

## What This Submission Covers

**Intentionally included:**

* Technical depth on each design question
* Clear reasoning behind trade-offs
* Practical, real-world-grounded decisions

**Intentionally excluded:**

* Tool-specific configurations
* Production implementation code
* Cloud-provider-specific setup

---
