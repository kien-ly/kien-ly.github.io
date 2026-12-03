---
title: "Applied AI on the Lakehouse: Semantic Models, AWS EKS vs Databricks Apps, and Knowledge Base Lifecycle"
description: "Production architecture for a Lakehouse AI Chatbot: designing Semantic Models for accurate Text-to-SQL, deploying on AWS EKS vs Databricks Apps, and running the end-to-end Knowledge Base pipeline from OCR and chunking to incremental vector sync."
url: "/interview-prep/learn/architecture/13-lakehouse-ai-chatbot-architecture/"
hiddenInHomeList: true
showToc: true
weight: 13
---

# Applied AI on the Lakehouse: Semantic Models, Deployment & Knowledge Bases

> If you put a **Lakehouse AI Chatbot** on your resume, interviewers will probe three concrete engineering layers: (1) **how the AI understands your tables accurately (Semantic Model)**, (2) **how and where you deploy the service (AWS EKS vs Databricks Apps)**, and (3) **how unstructured documents flow from raw scans/PDFs into a fresh, accurate Knowledge Base (OCR → Chunking → Vector DB → Incremental Sync)**.

---

## 1. End-to-End Hybrid Lakehouse Chatbot Architecture

Real enterprise chatbots answer two fundamentally different kinds of questions:
- **Structured / analytical questions** (*"What was Q3 net revenue by region excluding cancelled orders?"*) → routed to **Semantic Model + Text-to-SQL** against governed Gold tables.
- **Unstructured / policy & document questions** (*"What is our refund policy for enterprise SLA breaches?"*) → routed to **Knowledge Base RAG** over parsed, chunked, and embedded documents.

```mermaid
flowchart TB
    U["User (Web UI / Slack / Teams)"] --> ALB["AWS ALB + WAF + OIDC SSO"]
    ALB --> EKS["AWS EKS Cluster (Chatbot Service)"]

    subgraph EKS_APP["Chatbot Orchestrator (FastAPI / LangGraph on EKS)"]
        ROUTER["Intent Router & Guardrails"]
        SQL_AGENT["Text-to-SQL Agent"]
        RAG_AGENT["RAG Retrieval Agent"]
        SYNTH["Answer Synthesizer + Citations"]
    end

    EKS --> ROUTER
    ROUTER -->|"Structured analytics"| SQL_AGENT
    ROUTER -->|"Docs / Policies"| RAG_AGENT

    SQL_AGENT -->|"1. Fetch definitions, joins, metrics"| SEM[("Semantic Model<br/>UC Metadata + Metric Views / YAML")]
    SQL_AGENT -->|"2. Validate + Execute via PrivateLink<br/>(User OAuth OBO / RBAC)"| DBSQL["Databricks SQL Warehouse<br/>(Unity Catalog RLS / Masks)"]

    RAG_AGENT -->|"Hybrid Search (BM25 + Vector)<br/>+ ACL Pre-Filter"| VDB[("Vector + Hybrid DB<br/>OpenSearch / pgvector / Vector Search")]

    DBSQL --> SYNTH
    VDB --> SYNTH
    SYNTH --> U
    SYNTH --> OBS[("Observability & Evals<br/>Traces, SQL audit, token cost, feedback")]
```

---

## 2. Semantic Model: Making the Lakehouse Understandable to AI

### Why raw DDL (`CREATE TABLE`) fails LLMs
Handing an LLM 300 raw table schemas causes predictable failures:
- **Cryptic column names:** `amt_1`, `flg_02`, `dt_eff` give no clue what is gross vs net revenue or active vs cancelled.
- **Metric drift & hallucinated formulas:** Without certified definitions, the LLM guesses `SUM(amount)` instead of `SUM(CASE WHEN status = 'PAID' AND is_test = FALSE THEN net_amount END)`.
- **Fan-out join traps:** Joining `fct_orders` to `fct_payments` (1:N) without knowing table grain silently doubles revenue.
- **Context overflow & schema noise:** Stuffing 300 tables and 6,000 columns into a prompt degrades retrieval accuracy and explodes token latency/cost.

### What a Semantic Model defines

A **Semantic Model** is a structured, version-controlled contract between your Gold tables and both BI tools and AI agents:

| Component | What it specifies | How it prevents AI mistakes |
|---|---|---|
| **Entities & Grain** | Primary keys, exact row meaning (`1 row = 1 order line`) | Stops the LLM from summing header-level fees across line items |
| **Table & Column Descriptions** | Clear business meaning, units (`USD`, `seconds`), time zone (`UTC`) | Removes guesswork on cryptic columns |
| **Certified Measures / Metrics** | Canonical SQL expressions (`net_revenue`, `active_patients`, `churn_rate`), default filters (`status != 'VOID'`) | Guarantees chatbot numbers match executive BI dashboards |
| **Join Paths & Cardinality** | Explicit allowed joins (`fct_orders.customer_key = dim_customer.customer_key`, `many_to_one`) | Prevents fan-out joins and wrong key joins (e.g. joining on non-unique natural key in SCD2) |
| **Synonyms & Business Glossary** | `"MRR" = "monthly recurring revenue"`, `"GMV"`, `"churned"` | Maps how business users actually talk to canonical schema fields |
| **Categorical Sample Values / Enums** | Top distinct values (`region IN ('EMEA', 'APAC', 'NA')`, `tier IN ('GOLD', 'SILVER')`) | Prevents `WHERE region = 'Europe'` returning 0 rows when data stores `'EMEA'` |
| **Verified Q&A / Golden SQL Examples** | Curated `(question, verified_sql)` pairs stored in a retrieval index | Few-shot grounding for complex business logic (cohorts, fiscal calendars) |

### Example Semantic Model Spec (YAML / Unity Catalog Metric View style)

```yaml
model: sales_orders
table: prod_sales.gold.fct_order_lines
grain: "One row per order line item"
description: "Completed and pending e-commerce order lines; excludes internal test orders."
default_filters:
  - "is_internal_test = false"
joins:
  - target: prod_sales.gold.dim_customer
    type: many_to_one
    on: "fct_order_lines.customer_key = dim_customer.customer_key"
    note: "Use customer_key for as-was segment; join dim_customer_current on customer_id for current segment."
dimensions:
  - name: order_date
    column: order_date
    type: date
    description: "UTC date the order was placed."
  - name: region
    column: dim_customer.region
    synonyms: ["geo", "territory", "market"]
    sample_values: ["NA", "EMEA", "APAC", "LATAM"]
measures:
  - name: net_revenue_usd
    synonyms: ["revenue", "net sales", "turnover"]
    sql: "SUM(CASE WHEN order_status = 'COMPLETED' THEN line_net_usd ELSE 0 END)"
    description: "Net revenue in USD after discounts and excluding cancelled/refunded orders."
```

### Guardrails in the Text-to-SQL Execution Loop
1. **Dynamic Schema Pruning (RAG over metadata):** Don't inject the whole catalog; embed table/metric descriptions and retrieve only the top 5–10 relevant semantic models + verified SQL examples for the user's question.
2. **AST / Read-Only Validation:** Parse generated SQL with `sqlglot`—reject any `DDL/DML` (`DROP`, `DELETE`, `UPDATE`), verify all referenced tables/columns exist in the allowed semantic layer, and enforce a `LIMIT` + query timeout.
3. **Dry-Run (`EXPLAIN`) + Self-Repair:** Run `EXPLAIN` against Databricks SQL; if a syntax or column error occurs, feed the exact error back to the LLM for up to 2–3 repair retries.
4. **Caller-Scoped Security (Never run as a superuser!):** Execute queries using **OAuth On-Behalf-Of (OBO)** or caller identity pass-through so **Unity Catalog RBAC, Row Filters, and Column Masks** enforce what that specific user is allowed to see.
5. **Transparency:** Return the executed SQL and metric definition alongside the natural-language answer so users can verify trust.

---

## 3. Deployment & Infrastructure: AWS EKS vs Databricks Apps

When deploying a production Lakehouse Chatbot, a classic architecture interview question is:
> *"Why did you deploy your chatbot app on AWS EKS (Kubernetes) instead of Databricks Apps?"*

### AWS EKS Deployment Architecture

```mermaid
flowchart LR
    DEV["GitHub PR / CI"] -->|"Docker build + scan"| ECR["Amazon ECR"]
    DEV -->|"GitOps (ArgoCD / Helm)"| EKS

    subgraph AWS_VPC["AWS VPC (Private Subnets)"]
        ALB["ALB + AWS WAF<br/>TLS + OIDC Auth"] --> ING["EKS Ingress"]
        subgraph EKS["Amazon EKS (Managed Nodes / Karpenter)"]
            FE["Web UI Pods<br/>(Next.js / React)"]
            API["Chatbot API Pods<br/>(FastAPI + LangGraph)<br/>HPA / KEDA Autoscale"]
            WK["Async Ingestion Workers<br/>(OCR / Chunk / Embed)"]
        end
        IRSA["IAM Role for Service Accounts (IRSA)"] -.-> API
        SEC["AWS Secrets Manager<br/>(External Secrets Operator)"] -.-> API
        REDIS[("ElastiCache Redis<br/>Chat State & Cache")] --- API
        RDS[("RDS Postgres<br/>Chat History & Feedback")] --- API
    end

    API -->|"AWS PrivateLink<br/>OAuth M2M / User OBO"| DBX["Databricks SQL Warehouse<br/>& Unity Catalog"]
    API -->|"Private VPC Endpoint"| LLM["AWS Bedrock /<br/>Azure OpenAI / Model Serving"]
    API --> OBS["Prometheus / Grafana /<br/>OpenTelemetry / Langfuse"]
```

**Core EKS production details to mention:**
- **Zero static AWS keys:** Pods assume fine-grained AWS permissions via **IRSA (IAM Roles for Service Accounts)** / EKS Pod Identity; secrets sync from **AWS Secrets Manager** via External Secrets Operator.
- **Autoscaling & resilience:** **HPA / KEDA** scales API pods on CPU/request-concurrency and ingestion workers on SQS queue depth; **Karpenter** provisions right-sized Spot/On-Demand nodes; PodDisruptionBudgets + multi-AZ placement prevent downtime during deploys.
- **Private networking to Databricks:** Connect to Databricks SQL Warehouses over **AWS PrivateLink** (no public internet hops) with connection pooling and token pass-through (OAuth OBO) so Unity Catalog enforces per-user RBAC/RLS.
- **State externalized:** Stateless FastAPI/LangGraph pods; conversation memory, rate-limit counters, and semantic cache live in **Redis**, audit/chat history in **RDS Postgres** (or Delta inference tables).

### Decision Matrix: Why Choose AWS EKS Over Databricks Apps?

| Decision Factor | AWS EKS (Kubernetes) | Databricks Apps |
|---|---|---|
| **Cost optimization** | **High control:** share existing EKS cluster capacity, use EC2 Savings Plans / Spot nodes, scale individual microservices tightly to pod CPU/RAM requests, no extra per-app DBU compute overhead | Billed per app compute instance in DBUs; running multiple always-on production apps with high availability and staging environments adds recurring DBU spend |
| **AWS tech stack alignment** | **Native fit:** shares existing AWS VPC, ALB/WAF, Route 53, IAM/IRSA, Secrets Manager, Bedrock, OpenSearch, RDS, Redis, CloudWatch, Terraform, and ArgoCD/GitHub Actions CI/CD | Separate deployment model and app runtime outside your standard AWS platform tooling and observability stack |
| **Architecture & runtime flexibility** | Full control: multi-container microservices, custom sidecars (Envoy, OTel collector), WebSockets/SSE streaming at scale, custom OCR/GPU worker pools, custom networking/egress rules | Constrained to single-app container model, fixed compute tiers, limited port/networking customization, not suited for complex multi-service backends or heavy OCR worker queues |
| **Vendor lock-in & multi-source** | Cloud-native portable containers; cleanly integrates non-Databricks sources (Bedrock, OpenSearch, internal REST APIs, RDS) | Tightly coupled to Databricks workspace lifecycle and Databricks auth |
| **Operational overhead** | Higher (requires platform/K8s expertise, cluster upgrades, Helm/Terraform)—*low marginal cost if the company already runs EKS* | **Very low:** one-command deploy (`databricks apps deploy`), built-in Databricks SSO & UC identity pass-through |

**Crisp interview answer:**
> "We chose **AWS EKS** over **Databricks Apps** for three concrete reasons: **(1) Cost optimization**—we already operated shared EKS clusters with Savings Plans and Karpenter autoscaling, so hosting our stateless API, UI, and async OCR workers as pods was significantly cheaper than running dedicated always-on Databricks App compute; **(2) AWS tech-stack alignment**—our WAF/ALB, OIDC SSO, Secrets Manager, Redis/RDS, Bedrock, and GitOps CI/CD (Terraform + ArgoCD) all lived on AWS; and **(3) Architectural flexibility**—the chatbot needed SSE streaming, Redis session state, background ingestion workers, and multi-system connectivity beyond Databricks. I *would* pick **Databricks Apps** for rapid internal data apps, prototypes, or small teams without Kubernetes infrastructure that only need a thin UI over Unity Catalog."

---

## 4. Knowledge Base Lifecycle: OCR → Chunking → Vector DB → Incremental Sync

Unstructured enterprise knowledge (scanned PDFs, invoices, SOPs, clinical forms, slides, Confluence pages) fails in RAG most often at **document parsing/OCR** and **stale index updates**, not at the LLM prompt.

```mermaid
flowchart LR
    SRC["Source Docs<br/>S3 / SharePoint / Volumes"] --> DETECT["1. Change Detection<br/>Event / Crawl + SHA-256 Hash"]
    DETECT -->|"Unchanged"| SKIP["Skip"]
    DETECT -->|"Deleted"| TOMB["Delete chunks &<br/>vectors by doc_id"]
    DETECT -->|"New / Modified"| ROUTE{"2. Native text<br/>or Scan/Image?"}

    ROUTE -->|"Native PDF / HTML / Docx"| PARSE["Layout-Aware Parser<br/>(Docling / Unstructured / PyMuPDF)"]
    ROUTE -->|"Scanned PDF / Image / Complex Tables"| OCR["OCR / VLM Extraction<br/>(Textract / Doc Intelligence /<br/>PaddleOCR / Vision LLM)"]

    PARSE --> CLEAN["3. Normalize to Markdown<br/>Preserve tables, headers, page_num<br/>+ PII Redaction"]
    OCR --> CLEAN

    CLEAN --> CHUNK["4. Structure-Aware Chunking<br/>+ Metadata & ACLs<br/>chunk_id = hash(doc_id, idx, text)"]
    CHUNK --> DIFF["5. Chunk-Level Diff<br/>vs Silver Chunks Table"]
    DIFF -->|"Only changed chunks"| EMB["6. Batch Embed<br/>(rate-limited, retry, DLQ)"]
    EMB --> SILVER[("Silver Delta Table<br/>(Source of Truth)")]
    TOMB --> SILVER
    SILVER -->|"Delta Sync / Atomic Upsert"| VDB[("Vector + BM25 Index<br/>(Rebuildable Serving Store)")]
```

### Stage 1: OCR & Layout-Aware Parsing
- **Triage first (cost & latency control):** Detect whether each PDF page has an embedded text layer (`pdfplumber` / `PyMuPDF`) before paying for OCR. Route only scanned pages, images, or complex multi-column/table layouts to OCR.
- **OCR engine choices:**
  - **Managed Cloud OCR (AWS Textract, Azure Document Intelligence, Google Document AI):** strong table/key-value extraction, bounding boxes, per-word confidence scores, compliance (HIPAA/SOC2).
  - **Open-source layout OCR (PaddleOCR, Surya, Docling, Tesseract + LayoutParser):** zero per-page API fees on GPU/CPU workers in EKS, full data residency.
  - **Multimodal Vision LLMs (Claude/Gemini/GPT vision):** highest accuracy on messy handwritten notes, dense charts, and nested financial/medical tables—use selectively as a **confidence-gated fallback** when standard OCR confidence drops below threshold (e.g. `< 0.85`).
- **Preserve structure as Markdown:** Don't flatten tables into comma-less text blobs or repeat page headers/footers in every chunk. Convert tables to Markdown/HTML tables, strip watermarks/page-number boilerplate, and keep `page_number`, `section_hierarchy`, and `ocr_confidence` as metadata.
- **Store raw + parsed outputs in Bronze/Silver:** Save raw files in Unity Catalog Volumes/S3 and extracted Markdown in Delta so you can re-chunk or switch embedding models without re-paying for OCR.

### Stage 2: Chunking Strategy
| Strategy | How it works | When to use |
|---|---|---|
| **Structure / Header-Aware** | Split on Markdown headings (`H1/H2/H3`), keep tables and code blocks intact, prepend `doc_title > section_path` to each chunk | Technical docs, SOPs, policies, manuals (best default) |
| **Recursive Character / Token** | Split hierarchically (`\n\n` → `\n` → `. `) to 300–800 tokens with 10–20% overlap | General prose when structure is weak |
| **Parent–Child (Small-to-Big)** | Index small 200-token child chunks for sharp retrieval precision, return the 1,000-token parent section to the LLM | Long regulatory/legal/clinical documents where context spans paragraphs |
| **Semantic Chunking** | Split where cosine similarity between adjacent sentence embeddings drops sharply | Unstructured transcripts or call notes without headings |

### Stage 3: Vector & Hybrid Database Storage
- **Always use Hybrid Search (Dense Vector + Sparse BM25)** merged with **Reciprocal Rank Fusion (RRF)** + cross-encoder reranking. Dense vectors handle meaning (*"pto carryover"* ↔ *"vacation policy"*); BM25 nails exact identifiers (ICD-10 codes, SKU numbers, error codes, policy IDs).
- **Mandatory chunk metadata:** `doc_id`, `chunk_id`, `doc_version`, `content_hash`, `source_uri`, `page_number`, `section_path`, `updated_at`, `acl_groups`, `embedding_model_version`, `is_active`.
- **Source of truth separation:** Keep parsed chunks, metadata, and vectors in a **versioned Delta/Postgres table**; treat the vector index (OpenSearch, pgvector, Qdrant, Databricks Vector Search) as a **derived, rebuildable serving layer**.

### Stage 4: Update & Sync Mechanism When Source Data Changes
1. **Change detection:** Combine event-driven triggers (S3 EventBridge / SharePoint webhooks) for low latency with a scheduled reconciliation crawl (comparing `etag` / `last_modified` / `SHA-256 content_hash`) to catch missed events and hard deletes.
2. **Idempotent chunk-level diffing:** When a 100-page manual has a typo fixed on page 42:
   - Re-parse and re-chunk → compute deterministic `chunk_id = sha256(doc_id + section_path + normalized_text)`.
   - Diff new `chunk_id`s against existing `chunk_id`s for that `doc_id`.
   - **Skip** unchanged chunks (saves 95%+ of embedding API cost), **embed & upsert** only new/modified chunks, and **delete** removed `chunk_id`s so stale versions never outrank new ones.
3. **Hard deletes & tombstones:** When a source document is deleted or archived, soft-delete/remove all rows for `doc_id` in the Silver chunks table and propagate deletes to the vector index immediately (also satisfies GDPR / compliance retention).
4. **ACL-only updates without re-embedding:** Store `acl_groups` in metadata; when a user's folder permissions change, update metadata in-place without re-running OCR or embeddings.
5. **Zero-downtime embedding model or chunking upgrades:** Build `index_v2` in parallel from the stored Markdown/Silver table, evaluate `recall@k` and faithfulness on the golden dataset, then perform an **atomic alias swap** (blue/green) with instant rollback if metrics regress.

---

## 5. Interview questions

<details><summary>[senior] What is a Semantic Model in a Lakehouse AI Chatbot, and why can't the LLM just read raw table schemas?</summary>

A Semantic Model is a governed metadata layer defining business entities, table grains, certified metric SQL formulas, allowed join paths/cardinalities, column descriptions, synonyms, and sample enum values. Raw DDL fails LLMs because column names are ambiguous (`amt_1`), KPI logic isn't in DDL (leading to inconsistent revenue numbers), unknown grains cause fan-out joins, and large catalogs overflow context. Pairing a Semantic Model with metadata RAG, SQL AST/`EXPLAIN` validation, and caller-scoped Unity Catalog OBO execution makes Text-to-SQL accurate, auditable, and secure.
</details>

<details><summary>[senior] Why deploy an AI Chatbot on AWS EKS instead of Databricks Apps?</summary>

Choose **AWS EKS** when you need (1) **cost optimization** by consolidating workloads onto existing EKS clusters with Spot/Savings Plans and granular pod autoscaling, (2) **AWS stack alignment** (existing VPC, ALB/WAF, OIDC, IAM/IRSA, Secrets Manager, Redis/RDS, Bedrock, OpenSearch, Terraform/ArgoCD), and (3) **architectural flexibility** (multi-service architecture, SSE/WebSockets, async OCR worker queues, avoiding platform lock-in), while connecting privately to Databricks SQL Warehouses via PrivateLink + OAuth OBO. Choose **Databricks Apps** for fast, low-ops internal data apps tightly scoped to Databricks with small teams lacking K8s platform ops.
</details>

<details><summary>[senior] Walk through the Knowledge Base document lifecycle from scanned PDFs to fresh answers when source files change.</summary>

(1) **Detect & triage:** catch new/modified/deleted files via S3 events + reconciliation hash; route native text PDFs to a layout-aware parser and scanned/complex pages to OCR (Textract/Document Intelligence/PaddleOCR) with a VLM fallback for low-confidence tables. (2) **Normalize & chunk:** output clean Markdown preserving headers/tables/page numbers, redact PII, apply structure-aware or parent-child chunking with deterministic `chunk_id`s and ACL metadata. (3) **Store & index:** persist chunks in a Silver Delta source-of-truth table and sync to a Hybrid Vector + BM25 index with ACL pre-filtering. (4) **Incremental sync:** on edits, diff `chunk_id`s to re-embed only changed chunks and delete obsolete ones; on deletes, purge by `doc_id`; on embedding upgrades, run blue/green index builds with alias swap.
</details>

<details><summary>[senior] How do you ensure a Chatbot deployed on AWS EKS still respects Unity Catalog row filters and column masks?</summary>

Never execute user queries with a single shared admin Service Principal. Authenticate the user at the EKS Ingress/API via corporate OIDC/SSO (Okta/Entra ID), obtain a scoped user token via **OAuth On-Behalf-Of (OBO)** (or federation token exchange), and pass that caller identity to the Databricks SQL Warehouse over AWS PrivateLink. Unity Catalog evaluates `current_user()` and `is_account_group_member()` identically to BI tools, enforcing row filters, column masks, and full audit logging in `system.access.audit`.
</details>
