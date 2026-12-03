---
title: "Databricks 3: Unity Catalog and Governance"
description: "The three-level namespace, metastores, managed vs external tables and volumes, storage credentials and external locations, privilege inheritance, row filters and column masks, tag-based ABAC, lineage, system tables, Delta Sharing and Lakehouse Federation."
url: "/interview-prep/learn/cloud/databricks-03-unity-catalog/"
hiddenInHomeList: true
showToc: true
weight: 3
---

# Databricks 3: Unity Catalog and Governance

Unity Catalog (UC) is Databricks' unified governance layer for data and AI assets: tables, views, volumes (files), functions, models and more. Expect questions on its object model, how permissions inherit, how to implement row/column security, and how to lay out catalogs for environments and domains.

---

## 1. Object model

```mermaid
flowchart TB
    MS["Metastore (one per region per account)"] --> C1[Catalog: prod_sales]
    MS --> C2[Catalog: dev_sales]
    MS --> EXT[Storage credentials & external locations]
    MS --> SH["Shares / recipients (Delta Sharing)"]
    MS --> CONN["Connections (Lakehouse Federation)"]
    C1 --> S1[Schema: silver]
    C1 --> S2[Schema: gold]
    S2 --> T[Tables & views<br/>managed / external / materialized views / streaming tables]
    S2 --> V[Volumes<br/>governed files]
    S2 --> F[Functions<br/>SQL/Python UDFs, row filters, masks]
    S2 --> M[Registered models<br/>MLflow]
```

- **Three-level namespace:** `catalog.schema.object` (e.g. `prod_sales.gold.fct_orders`).
- **Metastore:** the top-level container per region, attached to one or more workspaces. Data can be shared across all workspaces attached to it (subject to **workspace-catalog binding**, which can restrict a catalog to specific workspaces, e.g. prod data only from the prod workspace).
- **Securable objects** include catalogs, schemas, tables, views, volumes, functions, models, storage credentials, external locations, connections, shares and clean rooms.

**Typical catalog & table organization:**

```text
Metastore (e.g. prod-us-east-1)
├── prod_customer          <-- dedicated S3/ADLS managed storage bucket (blast-radius & compliance isolation)
│   ├── bronze             <-- raw source-mirrored tables: raw_crm_customers, raw_web_events
│   ├── silver             <-- conformed entities: ent_customer (SCD2), ent_address, quarantine_crm
│   ├── gold               <-- marts & serving: dim_customer, fct_orders, obt_customer_360, mv_daily_kpis
│   └── volumes            <-- governed raw files & docs: /Volumes/prod_customer/volumes/raw_pdfs/
├── prod_finance           <-- isolated catalog & KMS encryption key for SOX/PCI
│   ├── bronze / silver / gold
├── dev_customer           <-- bound ONLY to dev workspace (workspace-catalog binding)
└── sandbox                <-- personal / exploratory schemas with 30-day TTL
```

- **Catalog per environment × domain:** gives clean ownership, separate managed storage buckets/KMS keys per domain, and **workspace-catalog binding** so dev compute can never accidentally write to `prod_*` catalogs.
- **Schema per Medallion layer (or data product):** `bronze`, `silver`, `gold` (plus `gov` for shared masking/filter UDFs and `ml` for feature tables/models).
- **Consistent table naming & metadata:** prefix by role (`raw_`, `stg_`, `dim_`, `fct_`, `obt_`, `mv_`), attach table/column `COMMENT`s (crucial for governance and AI/Genie grounding), and classify sensitive columns with governed tags (`pii=email`, `hipaa=phi`).

---

## 2. Managed vs external, tables vs volumes

| | Managed table | External table |
|---|---|---|
| Storage location | UC-managed storage (configured per metastore, catalog or schema) | A path you specify in an external location |
| `DROP TABLE` | Deletes metadata **and** data (after a retention period allowing `UNDROP`) | Deletes metadata only; files remain |
| Optimisations | Predictive optimisation, automatic liquid clustering, faster metadata | You manage maintenance |
| Use when | Default for new tables | Data must stay in a specific location, shared with external systems, or migrated in place |

**Volumes** govern **non-tabular files** (CSVs to ingest, images, PDFs for RAG, ML artifacts) under the same namespace and permissions (`/Volumes/catalog/schema/volume/path`). They replace ad-hoc DBFS mounts, which are not governed and are deprecated for UC workloads.

**Storage credentials and external locations:** a *storage credential* wraps a cloud identity (IAM role, managed identity, service account); an *external location* binds a credential to a storage path. Users never handle cloud keys; they're granted `READ FILES`/`WRITE FILES`/`CREATE EXTERNAL TABLE` on the location.

---

## 3. RBAC, Account-Level Groups, and Privilege Inheritance

- **Account-level groups synced via SCIM (not workspace-local groups):** Unity Catalog only enforces grants on **account-level** principals synced from your IdP (Okta, Microsoft Entra ID). Always grant privileges to **groups** or **service principals**—never to individual users—so onboarding/offboarding is automatic in the IdP.
- **Functional + Data-Access group pattern (least privilege):**

| Principal / Group | Catalog / Schema Scope | Typical UC Privileges | Notes |
|---|---|---|---|
| `sp-sales-prod-etl` (Service Principal) | `prod_sales.bronze`, `silver`, `gold` | `USE CATALOG`, `USE SCHEMA`, `SELECT`, `MODIFY`, `CREATE TABLE` | Runs production jobs; owns prod tables |
| `grp-sales-engineers` | `dev_sales.*` (write), `prod_sales.*` (read-only) | `ALL PRIVILEGES` on `dev_sales`; `SELECT` only on `prod_sales` | **No human `MODIFY` in prod**; all prod changes go through CI/CD |
| `grp-sales-analysts` | `prod_sales.gold` | `USE CATALOG`, `USE SCHEMA`, `SELECT` | Never granted access to `bronze` or raw PII |
| `grp-pii-approved` | Cross-domain attribute group | Checked inside Column Mask UDFs (`is_account_group_member`) | Separates *table access* from *PII unmasked visibility* |
| `grp-data-stewards` | Domain catalogs | `BROWSE`, `APPLY TAG`, `MANAGE` | Classifies PII, reviews lineage & audit logs |

- **Hierarchy & inheritance:** to read `prod_sales.gold.orders`, a user needs `USE CATALOG` on `prod_sales`, `USE SCHEMA` on `prod_sales.gold`, and `SELECT` on the table (or inherited from schema/catalog).
- Granting `SELECT` on a schema covers all current **and future** tables in it—powerful for clean domain gold schemas, dangerous if over-granted on mixed schemas.
- **Ownership:** assign object ownership to a **group or service principal**, never a human engineer (otherwise when that engineer leaves, access management breaks).
- Common privileges: `USE CATALOG`, `USE SCHEMA`, `SELECT`, `MODIFY`, `CREATE TABLE`, `CREATE SCHEMA`, `READ VOLUME`, `WRITE VOLUME`, `EXECUTE` (functions/models), `MANAGE` (grant without owning), `BROWSE` (discover metadata without reading data).

```sql
GRANT USE CATALOG ON CATALOG prod_sales TO `grp-sales-analysts`;
GRANT USE SCHEMA, SELECT ON SCHEMA prod_sales.gold TO `grp-sales-analysts`;
GRANT USE CATALOG, USE SCHEMA, SELECT, MODIFY, CREATE TABLE ON SCHEMA prod_sales.silver TO `sp-sales-prod-etl`;
```

---

## 4. Fine-grained access: row filters, column masks and ABAC

**Row filters and column masks** are SQL UDFs attached to tables, evaluated on every query with the caller's identity:

```sql
CREATE FUNCTION gov.filters.by_region(region STRING)
RETURN is_account_group_member('admins') OR region IN (SELECT region FROM gov.acl.user_regions WHERE user = current_user());

ALTER TABLE prod_sales.gold.orders SET ROW FILTER gov.filters.by_region ON (region);

CREATE FUNCTION gov.masks.email(email STRING)
RETURN CASE WHEN is_account_group_member('pii-readers') THEN email ELSE regexp_replace(email, '^.*@', '***@') END;

ALTER TABLE prod_sales.gold.customers ALTER COLUMN email SET MASK gov.masks.email;
```

**Tag-based ABAC (attribute-based access control):** instead of attaching filters table by table, **governed tags** classify data (`pii=email`, `sensitivity=restricted`, `region`), and **policies** defined at catalog/schema level apply masks and filters to every column/table carrying the tag. Newly created tables are protected as soon as they're tagged, which is the scalable approach for thousands of tables. (ABAC rolled out recently; check availability in your workspace, and know the concept either way.)

**Dynamic views** (the custom-view pattern):

```sql
CREATE OR REPLACE VIEW prod_sales.gold.v_customers_secure AS
SELECT
  customer_id,
  CASE
    WHEN is_account_group_member('grp-pii-approved') THEN email
    ELSE regexp_replace(email, '^.*@', '***@')
  END AS email,
  region,
  tier
FROM prod_sales.silver.customers
WHERE is_account_group_member('global-admins')
   OR region IN (SELECT region FROM gov.acl.user_regions WHERE user_email = current_user());
```

### Data Masking Trade-Off: Built-in Column Masks (`SET MASK`) vs Custom Dynamic Views

Interviewers love asking *"On Databricks, do you implement Data Masking using built-in Column Masks (`SET MASK`) or by writing your own Dynamic Views?"*

| Dimension | Built-in Column Masks & Row Filters (`SET MASK` / `SET ROW FILTER`) | Custom Dynamic Views (`CREATE VIEW ... CASE WHEN`) |
|---|---|---|
| **Object sprawl** | **Zero extra objects:** users query the real table directly (`prod_sales.gold.customers`) | Doubles catalog objects (`customers` + `v_customers_secure` per table or persona) |
| **Bypass risk** | **Impossible to bypass:** enforced directly on the base table across SQL Warehouses, Spark, BI, and Genie | Must carefully revoke `SELECT` on the base table and grant only on the view—misconfiguration leaks raw data |
| **Maintenance & scaling** | Reusable SQL UDFs; scales cleanly to thousands of tables via **Tag-based ABAC** (`pii=email` → auto-masked) | Every schema change (new column) requires updating view DDL; hard to manage at 500+ tables |
| **Cross-column / complex logic** | Column mask receives the target column (plus optional extra constant/column args in newer DBRs); great for standard masking | **More flexible** when masking/filtering needs multi-table joins, aggregations, column hiding/renaming, or complex cross-column rules |
| **Compatibility / engine support** | Requires Unity Catalog + UC-enabled compute (Shared/Dedicated with UC, Serverless, SQL Warehouses); watch for limitations on Delta Sharing / CDF / Time Travel reads | Works broadly across legacy/external workflows and can expose a curated subset of columns cleanly |
| **Performance** | Inline SQL UDF evaluated natively by Catalyst/Photon; avoids wrapping extra view layers | Similar Catalyst inline performance for simple `CASE WHEN`, though complex subqueries inside views can hurt predicate pushdown |

**Recommended senior answer:**
> "Default to **Unity Catalog built-in Column Masks and Row Filters** (and **Tag-based ABAC** as table count grows) because protection lives directly on the base table with zero view sprawl and zero bypass risk. Use **Custom Dynamic Views** only when you intentionally need a reshaped consumption contract—such as hiding entire columns from a persona, renaming fields, or joining multiple tables before applying conditional masking."

---

## 5. Lineage, auditing and system tables

- **Lineage:** UC automatically captures table- and column-level lineage for queries run on UC-enabled compute (notebooks, jobs, pipelines, SQL), visible in Catalog Explorer and via APIs/system tables. Use it for impact analysis ("who breaks if I change this column?") and root cause analysis.
- **System tables** (`system.*` catalog) expose operational data as queryable Delta tables:
  - `system.access.audit` for audit logs: who accessed or changed what;
  - `system.access.table_lineage` / `column_lineage`;
  - `system.billing.usage` / `list_prices` for cost;
  - `system.compute.*` for clusters, warehouses and node utilisation;
  - `system.lakeflow.*` for job and pipeline runs;
  - `system.query.history` for SQL warehouse queries.

  These power cost dashboards, access reviews, SLA monitoring and anomaly detection.
- **Data quality monitoring:** Lakehouse Monitoring (data profiling and drift on tables and inference tables) integrates with UC.

---

## 6. Sharing and federation

- **Delta Sharing:** an open protocol to share live tables, views, volumes and models without copying. **Databricks-to-Databricks** sharing uses UC on both sides (recipients see shares as catalogs); **open sharing** gives non-Databricks recipients token/OIDC-based access via connectors (pandas, Spark, Power BI…). Shares are read-only, auditable and revocable; partitions or views can limit what's shared.
- **Clean rooms:** privacy-safe collaboration where parties run approved code on combined data without seeing each other's raw data.
- **Lakehouse Federation:** query external databases (Postgres, MySQL, Snowflake, BigQuery, SQL Server…) through UC **connections** and **foreign catalogs**, with UC permissions and lineage, without ingesting first. This is good for exploration and migration; for heavy, repeated workloads, ingest instead.
- **Catalog federation / Iceberg REST:** UC exposes tables to external engines via open APIs (including the Iceberg REST catalog interface), so other engines can read UC-governed tables.

---

## 7. Design example: governance for a multi-domain enterprise

1. One metastore per region; workspaces for dev/test/prod bound to the matching catalogs.
2. Catalogs per domain × environment with separate managed storage locations; schemas per layer.
3. Groups synced from the IdP via SCIM; privileges only on groups; pipelines run as service principals; no human `MODIFY` in prod.
4. Governed tags for PII and sensitivity applied at ingestion; ABAC policies mask PII and filter by region for everyone except approved groups.
5. Domain gold schemas shared to other domains with `SELECT` grants or Delta Sharing; cross-domain consumption only via gold.
6. Audit and lineage system tables feed quarterly access reviews and a cost/usage dashboard.

See the full design in [Governed enterprise lakehouse](/interview-prep/practice/system-design/multi-domain-lakehouse/).

---

## Interview questions

<details><summary>What problem does Unity Catalog solve compared with the legacy Hive metastore?</summary>

The Hive metastore was per workspace, had coarse table ACLs that only applied on some cluster types, no lineage, no governance for files or ML models, and relied on mounts with shared credentials. Unity Catalog is account-level and multi-workspace: a three-level namespace, centralised fine-grained permissions (row filters, column masks, ABAC), governed files (volumes), models and functions, automatic lineage, audit logs and system tables, credential management via storage credentials and external locations, and open sharing/federation.
</details>

<details><summary>Managed vs external table: what happens on DROP, and which do you default to?</summary>

Dropping a managed table removes metadata and (after a retention window allowing UNDROP) the underlying data; dropping an external table removes only metadata. Default to managed tables: UC handles storage layout, predictive optimisation and automatic clustering. Use external tables when data must live at a specific path or be written by external systems.
</details>

<details><summary>How do permissions inherit in Unity Catalog? What does a user need to query a table?</summary>

Privileges granted on a catalog or schema apply to all current and future child objects. To query `c.s.t` a user needs `USE CATALOG` on c, `USE SCHEMA` on c.s, and `SELECT` on t (directly or inherited from s or c). Grants should target groups; owners (ideally groups/service principals) can grant privileges on their objects.
</details>

<details><summary>Implement 'analysts see only their region's rows and masked emails'.</summary>

Create a row-filter SQL function that checks the caller's group membership or a region-mapping table (`current_user()`, `is_account_group_member()`), and attach it with `ALTER TABLE … SET ROW FILTER … ON (region)`. Create a mask function returning the email only for a `pii-readers` group and attach it with `ALTER COLUMN email SET MASK`. At scale, tag the columns (`pii=email`, `region`) and define ABAC policies once at catalog/schema level so every tagged table is protected automatically.
</details>

<details><summary>How would you share curated data with an external partner who doesn't use Databricks?</summary>

Delta Sharing open sharing: create a share containing the relevant tables (or views limiting rows/columns), create a recipient with token or OIDC federation, and grant the share. The partner reads live data with pandas, Spark, Power BI or other connectors without copying; access is audited and revocable, and you can share specific partitions or table versions with history.
</details>

<details><summary>What are system tables, and give two uses.</summary>

Databricks-managed, queryable Delta tables in the `system` catalog covering audit logs, lineage, billing, compute, jobs/pipelines and query history. Uses: a cost dashboard and budgets per team from `system.billing.usage` joined with list prices and custom tags; security reviews detecting unusual access via `system.access.audit`; finding unused tables via lineage and access logs; and SLA monitoring of job durations from `system.lakeflow` tables.
</details>
