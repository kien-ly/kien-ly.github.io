---
title: "Serving Layer and Distributed Query Engines (Athena, Trino, Databricks SQL)"
description: "How to expose curated lakehouse tables to business users, BI tools, and applications using Amazon Athena, Trino, Databricks SQL Warehouses, and real-time OLAP engines—with architecture, storage optimization, and cost trade-offs."
url: "/interview-prep/learn/architecture/12-serving-layer-and-query-engines/"
hiddenInHomeList: true
showToc: true
weight: 12
---

# Serving Layer and Distributed Query Engines

> Building clean Bronze → Silver → Gold tables creates zero business value until **analysts, BI dashboards, APIs, and AI apps can query them fast, cheaply, and safely**. The serving layer is where data engineering meets the business.

---

## 1. Where the serving layer sits

The lakehouse stores curated Gold data as open tables (Delta Lake / Apache Iceberg / Parquet) on object storage (S3/ADLS/GCS). Different business consumers have very different latency, concurrency, and SQL requirements—so you pick the right **query engine** (or specialized serving store) per access pattern:

```mermaid
flowchart LR
    GOLD[("Gold Lakehouse Tables<br/>Delta / Iceberg / Parquet on S3")]
    CAT["Metadata Catalog<br/>Glue / Unity Catalog / Polaris"]

    GOLD --- CAT

    CAT --> ATH["Amazon Athena<br/>Serverless SQL (ad-hoc, light BI)"]
    CAT --> TRI["Trino / Presto<br/>Interactive MPP + Federated SQL"]
    CAT --> DBSQL["Databricks SQL Warehouse<br/>Photon + Caching + UC Governance"]
    GOLD -->|"export / stream"| OLAP["Real-Time OLAP<br/>ClickHouse / Pinot / Druid<br/>(sub-second, high QPS)"]
    GOLD -->|"sync / cache"| APPDB["Operational Store<br/>Postgres / Redis / DynamoDB<br/>(point lookups for APIs)"]

    ATH --> BI["BI & Analysts<br/>QuickSight, Tableau, Power BI, Superset"]
    TRI --> BI
    DBSQL --> BI
    DBSQL --> AI["AI / Semantic Layer<br/>Genie, Metric Views, Text-to-SQL"]
    OLAP --> PROD["Customer-Facing Analytics"]
    APPDB --> API["Backend Microservices / APIs"]
```

**Golden rule for interviews:**
> Never expose raw object storage directly to microservices for high-QPS point lookups, and never let 500 BI dashboards scan raw uncompacted Bronze JSON. Match the serving engine to the consumer's **latency, concurrency, freshness, and cost profile**.

---

## 2. Query Engine Deep Dive: Athena vs Trino vs Databricks SQL

### Amazon Athena
- **What it is:** AWS's fully serverless interactive SQL service built on **Trino** (engine v3), querying data directly in S3 using **AWS Glue Data Catalog** (and governed by **Lake Formation**).
- **Pricing model:** Pay-per-query (**$5 per TB scanned**), or **Provisioned Capacity** (DPU-hours) for predictable high-concurrency workloads.
- **Strengths:** Zero infrastructure to manage, instant startup, native support for Apache Iceberg, Delta Lake (read), Hudi, Parquet/ORC, and federated queries via Lambda connectors.
- **Watch-outs:**
  - Unpartitioned or uncompressed JSON/CSV scans explode bills immediately.
  - Concurrency limits (soft quotas on concurrent DDL/DML queries per account/workgroup).
  - No persistent local SSD disk cache across queries (though Athena caches exact query results in S3 and supports result reuse).
  - Cost governance requires **Athena Workgroups** with per-query data-scanned cutoffs (`bytes_scanned_cutoff_per_query`) and CloudWatch alerts.

### Trino (formerly PrestoSQL)
- **What it is:** Open-source, distributed **MPP (Massively Parallel Processing)** SQL query engine designed for fast interactive analytics and **federated queries**.
- **Architecture:**
  - **Coordinator:** parses SQL, generates logical/physical plan, schedules splits across workers, tracks metadata.
  - **Workers:** pull splits in parallel from connectors, execute pipelined in-memory operators, exchange intermediate data over HTTP.
  - **Connectors:** pluggable SPI connecting S3/Iceberg/Delta/Hive, PostgreSQL, MySQL, Kafka, Elasticsearch, Snowflake, BigQuery—allowing a single SQL query to join an Iceberg table in S3 with a live Postgres lookup table.
- **Strengths:** Engine-agnostic open lakehouse serving (no vendor lock-in), sub-second to few-second interactive latency on well-laid-out Iceberg/Delta tables, high concurrency with autoscaling clusters (e.g. on EKS or Starburst), **Fault-Tolerant Execution** mode (spools intermediate exchanges to S3 for heavy ETL-like queries that would otherwise OOM).
- **Watch-outs:**
  - **In-memory by default:** huge multi-way joins or aggregations without Fault-Tolerant Execution can OOM workers.
  - **Operational overhead:** you must size, autoscale, upgrade, and tune memory pools, connectors, and RBAC (Ranger / OPA / Lake Formation / Unity Catalog Iceberg REST) unless using a managed service (Starburst Galaxy).

### Databricks SQL Warehouse (Serverless / Pro)
- **What it is:** Databricks' managed SQL serving compute running **Photon** (vectorized C++ engine) directly over Unity Catalog–governed Delta/Iceberg tables.
- **Strengths:** Multi-tier caching (**query result cache** + **NVMe SSD disk cache** + metadata cache), **Intelligent Workload Management (IWM)** that queues and routes queries cleanly, automatic horizontal scaling across clusters for BI concurrency spikes (e.g. Monday 9am), native **Unity Catalog** row filters/column masks/lineage, and **Materialized Views / Metric Views**.
- **Watch-outs:** DBU-based billing; tied to the Databricks platform (though Delta UniForm / Iceberg REST lets external engines like Trino/Athena read the same tables).

### Comparison Matrix

| Dimension | Amazon Athena | Self-Hosted Trino (e.g. EKS) | Databricks SQL Warehouse | ClickHouse / Pinot / Druid |
|---|---|---|---|---|
| **Ops model** | Fully serverless | Self-managed (or Starburst) | Managed / Serverless | Managed or self-managed |
| **Pricing** | $/TB scanned (or DPU capacity) | Cluster VM hours (EKS/EC2) | DBUs (auto-stop, autoscale) | Always-on cluster nodes |
| **Typical latency** | 2–30 s | 0.5–10 s | 0.3–10 s (warm cache: ms) | 10–300 ms |
| **Concurrency** | Low–medium (tens) | High (hundreds with scaling) | High (multi-cluster autoscale) | Very high (thousands QPS) |
| **Federated queries** | Via Lambda connectors | **Best-in-class** native SPI | Lakehouse Federation | Limited (ingests data first) |
| **Governance** | AWS Lake Formation + IAM | Ranger / OPA / Catalog auth | Unity Catalog (RBAC + ABAC) | Engine-specific RBAC |
| **Best use case** | Ad-hoc S3 SQL, low-QPS internal BI, zero-ops AWS shops | Open multi-engine lakehouse, federated SQL, high-volume BI at predictable cost | Databricks-centric BI, governed SQL, AI/BI & Genie | User-facing dashboards, real-time analytics APIs |

---

## 3. Preparing Data for the Serving Layer

Even the fastest query engine is slow if Gold tables are poorly structured. Five levers make Athena, Trino, and Databricks SQL 10×–100× faster and cheaper:

1. **Columnar format + compression:** Always serve **Parquet** (via Delta or Iceberg) with `ZSTD` or `Snappy` compression—never raw JSON/CSV. Column pruning cuts Athena scan cost by 80–95%.
2. **Target file sizing (128–512 MB):** Small files kill query planners (metadata listing + S3 GET latency dominates execution). Run scheduled compaction (`OPTIMIZE` in Delta/Iceberg).
3. **Partitioning & sorting / clustering:**
   - Partition by low-cardinality filter columns (`event_date`, `region`) where each partition is ≥ 1 GB.
   - Sort / Liquid Cluster / Z-order by high-cardinality filter & join keys (`customer_id`, `tenant_id`, `product_id`) so Parquet row-group **min/max statistics** skip 95%+ of row groups.
   - In Athena, use **Partition Projection** (or Iceberg hidden partitioning) so you never pay for `MSCK REPAIR TABLE` or Glue metadata bottlenecks.
4. **Pre-aggregations, Materialized Views & OBTs:**
   - Don't let an executive KPI dashboard scan 2 billion raw event rows on every filter click. Build daily/hourly **Gold aggregate tables**, **Materialized Views**, or dashboard-specific **One Big Tables (OBTs)** derived from your conformed Star Schema.
5. **Cross-engine table interoperability:**
   - If pipelines write **Delta Lake** in Databricks but another team queries via **Athena or Trino**, enable **Delta UniForm** (automatically emits Iceberg metadata alongside `_delta_log`) or use the native Delta/Iceberg connectors—**one copy of data, zero duplication**.

---

## 4. Serving Patterns Beyond BI

| Consumer | Anti-pattern | Production pattern |
|---|---|---|
| **Executive BI (Tableau, Power BI, QuickSight)** | Direct live query against Silver/Bronze tables | Gold Star Schema / Materialized Views + Semantic Layer + BI caching / extracts for static daily views |
| **Ad-hoc analysts & data scientists** | Unrestricted queries on production BI cluster | Dedicated workgroup / ad-hoc SQL warehouse with query timeouts, scan limits, and separate cost tags |
| **External customers / SaaS embedded analytics** | Pointing customer traffic directly at Athena/Databricks | Stream/export Gold aggregates to **ClickHouse / Pinot / Postgres** behind an API with tenant row-level isolation and Redis cache |
| **Backend microservices (e.g. "is user eligible?")** | Calling Athena/Trino synchronously on request path | Export serving table to **DynamoDB / Redis / Postgres (Lakebase)** via scheduled batch or streaming sink |
| **AI Chatbot / Text-to-SQL** | Letting LLM query 400 raw tables directly | Expose curated Gold views + **Semantic Model** (certified metrics, column descriptions, joins) executed with caller's RBAC identity |

---

## 5. Interview questions

<details><summary>[core] How do you expose processed lakehouse data to business users? Walk through the serving layer.</summary>

Curate domain-oriented Gold tables (Star Schema, pre-aggregated KPIs, or OBTs) stored as compacted Parquet in Delta/Iceberg, registered in a central catalog (Unity Catalog or AWS Glue/Lake Formation). Expose them through a query engine matched to the access pattern: **Athena** for zero-ops serverless ad-hoc SQL on AWS, **Trino** for high-concurrency open/federated SQL, or **Databricks SQL Warehouses** for Photon-accelerated BI with caching and Unity Catalog governance. Add a semantic layer for consistent KPI definitions, and for sub-second high-QPS APIs or user-facing analytics, export curated outputs to ClickHouse/Pinot or Postgres/Redis instead of hitting the lakehouse engine directly.
</details>

<details><summary>[senior] Amazon Athena vs Trino vs Databricks SQL Warehouse: when do you pick each?</summary>

Pick **Athena** for AWS-native teams wanting zero-ops serverless SQL with intermittent/ad-hoc usage where pay-per-TB-scanned is cheap (always pair with Parquet + partitioning + Workgroup scan limits). Pick **Trino** when you have sustained high query volume (where fixed cluster cost beats per-TB pricing), need **federated queries** across S3 + Postgres + Kafka + Elasticsearch, or want an open, vendor-neutral engine on EKS. Pick **Databricks SQL Warehouse** when you are already on Databricks and want Photon speed, SSD disk/result caching, multi-cluster BI autoscaling, and seamless Unity Catalog RBAC/RLS/ABAC without managing separate infrastructure.
</details>

<details><summary>[senior] Your team's Athena bill tripled this month and BI dashboards time out. How do you diagnose and fix it?</summary>

Inspect Athena query history (bytes scanned, execution time, top users/workgroups). Common causes: (1) scanning unpartitioned or uncompressed JSON/CSV instead of ZSTD Parquet, (2) missing partition predicates in dashboard SQL (e.g., `date_format(dt, ...)` disabling partition pruning), (3) thousands of small files inflating planning time, (4) repeated identical queries scanning raw detail tables. Fixes: convert to compacted Iceberg/Parquet (128–512 MB files), cluster/sort on common filter columns, build pre-aggregated Gold tables for dashboards, enable Athena Query Result Reuse, enforce per-query scan limits via Workgroups, and evaluate moving high-volume BI to Trino or Provisioned Capacity.
</details>

<details><summary>[senior] One team writes Delta Lake on Databricks, another team queries S3 using AWS Athena / Trino. How do you serve both without copying data?</summary>

Enable **Delta UniForm** (Universal Format) on the Delta tables so Databricks automatically generates lightweight Apache Iceberg metadata alongside `_delta_log` on every commit (same underlying Parquet files, zero data duplication), and expose the catalog via Iceberg REST / Glue catalog sync. Alternatively, use Trino's native Delta Lake connector or Athena's native Delta reader, while governing S3 access consistently through catalog credential vending or Lake Formation.
</details>
