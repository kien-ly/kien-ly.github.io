---
title: "Data Architecture: Learning Path"
description: "Lakehouse, streaming, CDC, storage formats, orchestration, quality, governance, AI data architecture and data mesh."
url: "/interview-prep/learn/architecture/"
hiddenInHomeList: true
showToc: true
weight: 0
---

# Data Architecture: Learning Path

| # | Module | Key ideas |
|---|---|---|
| 1 | [Lakehouse and medallion](/interview-prep/learn/architecture/01-lakehouse-and-medallion/) | Warehouse vs lake vs lakehouse, layer contracts, anti-patterns |
| 2 | [Batch vs streaming, Lambda vs Kappa](/interview-prep/learn/architecture/02-batch-vs-streaming/) | Choosing latency tiers, the lakehouse hybrid |
| 3 | [Streaming deep dive](/interview-prep/learn/architecture/03-streaming-deep-dive/) | Kafka, windows, watermarks, state, joins, exactly-once |
| 4 | [Ingestion and CDC](/interview-prep/learn/architecture/04-cdc-and-ingestion/) | Watermark extraction, Debezium, outbox, AutoLoader, APIs |
| 5 | [Storage and table formats](/interview-prep/learn/architecture/05-storage-and-table-formats/) | Parquet, Delta vs Iceberg vs Hudi, small files, clustering |
| 6 | [Orchestration and backfills](/interview-prep/learn/architecture/06-orchestration-and-backfills/) | DAG design, Airflow vs Dagster, dbt in prod, safe backfills |
| 7 | [Data quality and observability](/interview-prep/learn/architecture/07-data-quality-and-observability/) | Contracts, WAP, anomaly detection, data SLOs |
| 8 | [Governance, security, privacy](/interview-prep/learn/architecture/08-governance-security-privacy/) | RBAC/ABAC, masks, PII, GDPR deletion |
| 9 | [AI data architecture](/interview-prep/learn/architecture/09-ai-data-architecture/) | RAG pipelines, vector stores, evals, feature stores, agents |
| 10 | [Data mesh and platform](/interview-prep/learn/architecture/10-data-mesh-and-platform/) | Domains, data products, self-serve platform, FinOps |
| 11 | [The big picture](/interview-prep/learn/architecture/11-the-big-picture/) | Explain how lakehouse, medallion, mesh, contracts, quality, observability, catalog and the semantic layer fit into one platform, and walk through it in 2 minutes |
| 12 | [Serving layer and query engines](/interview-prep/learn/architecture/12-serving-layer-and-query-engines/) | Exposing Gold tables to business via Amazon Athena, Trino, Databricks SQL Warehouses, real-time OLAP, and cross-engine interoperability |
| 13 | [Lakehouse AI chatbot architecture](/interview-prep/learn/architecture/13-lakehouse-ai-chatbot-architecture/) | Semantic models for Text-to-SQL, deploying on AWS EKS vs Databricks Apps, and Knowledge Base OCR-to-vector incremental sync |

Hero diagrams live in [`assets/diagrams`](/interview-prep/assets/diagrams/).
