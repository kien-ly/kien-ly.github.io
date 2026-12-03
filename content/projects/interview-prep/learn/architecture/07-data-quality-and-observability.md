---
title: "Data Quality, Contracts and Observability"
description: "Quality dimensions, where to test, data contracts, write-audit-publish, anomaly detection, lineage and data SLOs."
url: "/interview-prep/learn/architecture/07-data-quality-and-observability/"
hiddenInHomeList: true
showToc: true
weight: 7
---

# Data Quality, Contracts and Observability

> "The pipeline is green but the numbers are wrong" is the most expensive class of data incident. Quality is designed in, not bolted on.

---

## 1. Quality dimensions

| Dimension | Question | Example check |
|---|---|---|
| **Completeness** | Is all the data here? | Row count vs expected / vs source; null rate of required columns |
| **Uniqueness** | Any duplicates? | `COUNT(*) = COUNT(DISTINCT order_id)` |
| **Validity** | Does it conform to rules? | `status IN (...)`, `amount >= 0`, regex on email |
| **Consistency** | Do related datasets agree? | Sum of order lines = order total; FK exists in dimension |
| **Accuracy** | Does it match reality? | Reconcile revenue to the finance ledger |
| **Timeliness / freshness** | Is it recent enough? | `max(event_ts) > now() - 1 hour` |

## 2. Where to check: shift left

```mermaid
flowchart LR
    P[Producer / source] -->|"contract tests in<br/>producer CI"| I[Ingestion]
    I -->|"schema validation,<br/>parse errors to DLQ"| B[(Bronze)]
    B -->|"expectations: types,<br/>keys, ranges → quarantine"| S[(Silver)]
    S -->|"business rules,<br/>reconciliation (WAP gate)"| G[(Gold)]
    G -->|"anomaly detection<br/>on metrics"| C[Consumers]
```

The earlier a problem is caught, the cheaper it is. A bad schema rejected in the producer's CI costs nothing; a wrong revenue number found by the CFO costs a lot.

## 3. Handling failures: three actions

| Action | When | Example |
|---|---|---|
| **Warn** (log + metric) | Soft rules, monitoring | `email` format invalid in 0.3% of rows |
| **Drop / quarantine** row | Row-level violations, pipeline must continue | Negative quantity → quarantine table with reason |
| **Fail / block publish** | Dataset-level violations that make output untrustworthy | 0 rows today, duplicate primary keys in gold |

```python
# Delta Live Tables / Lakeflow declarative pipelines
@dlt.table
@dlt.expect("valid_ts", "event_ts IS NOT NULL")                 # warn
@dlt.expect_or_drop("positive_qty", "quantity > 0")            # drop row
@dlt.expect_or_fail("unique_id", "order_id IS NOT NULL")       # fail update
def silver_orders(): ...
```

Quarantine table pattern: `rejected_rows(source_table, rule_name, payload, rejected_at, run_id)` → dashboard + replay after fix.

## 4. Data contracts

A **data contract** is an agreement between a producer and its consumers:

```yaml
# contracts/orders.v2.yaml
dataset: sales.orders
owner: team-checkout (oncall: #checkout-oncall)
version: 2.1.0
schema:
  - {name: order_id,    type: string,    required: true, unique: true}
  - {name: customer_id, type: string,    required: true}
  - {name: amount,      type: decimal(18,2), required: true, checks: [">= 0"]}
  - {name: currency,    type: string,    checks: ["in (EUR, USD, GBP)"]}
  - {name: created_at,  type: timestamp, required: true}
semantics:
  amount: "gross amount incl. VAT, in major currency units (12.50 = 12.50 EUR)"
sla:
  freshness: "< 15 minutes"
  availability: "99.9%"
evolution: "backward compatible changes only; breaking changes need v3 + 30-day overlap"
pii: [customer_id]
```

Enforcement points: schema registry compatibility, producer CI (contract tests), ingestion validation, dbt model contracts. **Breaking changes** → new version, overlap period, consumers migrate.

## 5. Write-Audit-Publish

See [reliability patterns](/interview-prep/learn/system-design/04-reliability-patterns/#5-write-audit-publish-wap). Essential for gold tables that feed finance, executives, or ML training.

## 6. Observability: monitoring data, not just jobs

```mermaid
flowchart TB
    subgraph Signals
        F[Freshness]
        V[Volume]
        SC[Schema changes]
        D[Distribution: nulls, ranges, cardinality]
        L[Lineage]
    end
    Signals --> AD[Anomaly detection<br/>vs seasonal baseline]
    AD --> AL[Alert with blast radius<br/>from lineage]
    AL --> RCA[Root cause: upstream change?<br/>code deploy? source outage?]
```

- **Static thresholds** for known rules; **seasonal baselines** (same weekday, last 4 weeks) for volumes and distributions. Monday volume differs from Sunday.
- **Lineage** (OpenLineage, Unity Catalog, dbt docs) answers "who is affected?" and "where did this come from?"
- Tools: Monte Carlo, Bigeye, Elementary (dbt), Soda, Great Expectations, Databricks Lakehouse Monitoring, custom SQL checks.

### Data SLOs
> "gold.daily_revenue is complete and correct by 07:00 UTC on 99% of days, measured over a rolling 30 days."

Track an **error budget**: if missed too often, prioritise reliability work over features.

## 7. Building a lightweight DQ framework (what to say if asked to design one)

```mermaid
flowchart LR
    CFG["Rules as config (YAML)<br/>table, column, rule, severity"] --> ENG["Rule engine<br/>generates SQL per rule"]
    ENG --> RUN["Run after each load<br/>(orchestrator task)"]
    RUN --> RES[("dq_results<br/>table, rule, passed, failed_rows,<br/>run_id, ts")]
    RES --> DASH[Dashboard + trends]
    RES --> GATE{"Severity = blocker<br/>and failed?"}
    GATE -->|yes| BLOCK[Block publish + page owner]
    GATE -->|no| OK[Publish]
```

- Rules as code/config, versioned in git, reviewed.
- Generic rules (not_null, unique, range, regex, referential, freshness, volume anomaly) + custom SQL.
- Results stored as data → trends, SLA reporting, per-domain scorecards.
- Profiling job suggests rules for new tables.

## 8. Incident Management: Detecting Failures Before Business Knows

When an interviewer asks *"Walk me through your incident management workflow when a pipeline breaks,"* they want to see **proactive detection before stakeholders notice**, disciplined containment/debugging, and **safe backfill**.

```mermaid
flowchart LR
    DETECT["1. Proactive Detection<br/>SLA timer / Freshness / Volume /<br/>WAP gate fails BEFORE 8am BI"] --> TRIAGE["2. Contain & Communicate<br/>Pause downstream, RESTORE last good,<br/>post status in #data-alerts"]
    TRIAGE --> DEBUG["3. Debug via Lineage<br/>Check logs, Spark UI, recent PRs,<br/>upstream schema/source diff"]
    DEBUG --> FIX["4. Fix & Safe Backfill<br/>PR fix -> shadow test -> idempotent<br/>backfill -> reconcile vs source"]
    FIX --> POST["5. Blameless Postmortem<br/>Root cause + new DQ test /<br/>contract / runbook update"]
```

### How to detect & alert BEFORE business opens their dashboard
1. **Deadline / SLA miss alerts ahead of business hours:** If executive BI is opened at 08:00, set pipeline completion SLO at 06:00 and alert on-call at 06:15 (gives nearly 2 hours of buffer to recover before anyone checks a chart).
2. **Pre-publish Write-Audit-Publish (WAP) circuit-breakers:** Never publish bad data first and alert later. Run row-count, primary-key uniqueness, null-rate, and source-reconciliation checks on staging/branch outputs; on blocker failure, **keep yesterday's good Gold table visible** and page the on-call engineer.
3. **Upstream freshness & volume sensors:** Alert immediately when landing/Bronze files are late or drop > 30% vs the 4-week same-weekday baseline—long before downstream Gold jobs run.
4. **Silent-bug detection (green job, wrong data):** Monitor metric distributions (e.g. daily revenue sum, distinct customers, join match rate) and quarantine row rates so silent logic bugs page engineers before Finance spots them.

### Step-by-Step Debug, Fix, and Safe Backfill Playbook
1. **Contain blast radius first:** Pause downstream Reverse ETL / finance exports so corrupt rows don't leave the lakehouse. If corrupt data already published to Gold, immediately **`RESTORE TABLE ... TO VERSION AS OF <last_good>`** (Delta/Iceberg time travel) to restore a trusted state while investigating.
2. **Proactive stakeholder update:** Post a short message in the shared channel (*"Investigating a delay in `gold.daily_revenue`; dashboard shows yesterday's verified data; next update in 30 min"*).
3. **Isolate root cause with lineage:** Walk upstream (Gold → Silver → Bronze → Source). Check: (a) recent git commits/deploys, (b) upstream schema or API payload changes, (c) Spark UI / job logs for OOM/skew/timeouts, (d) quarantine table / `_rescued_data`.
4. **Fix via normal CI/CD (no hot-patching prod notebooks):** Submit a PR with a regression test covering the exact bug, validate on staging/shadow table.
5. **Backfill safely:** Re-run only impacted partitions using the idempotent daily job (`replaceWhere` / `MERGE`), throttle concurrency so normal hourly jobs aren't starved, run **reconciliation queries** (row counts, sums, sample diffs against source), swap/publish atomically, trigger dependent downstream models in lineage order, and notify stakeholders once restated.
6. **Blameless postmortem:** Record timeline, detection gap (*"Why didn't our alerts catch this earlier?"*), root cause, and permanent action items (new DQ assertion, producer contract, or runbook step).

---

## 9. Interview questions

<details><summary>Revenue on the dashboard dropped 30% overnight. Walk me through it.</summary>

1. Is it real or data? Check freshness (did today's load complete?), volume vs baseline per source, recent deploys, schema changes. 2. Use lineage to walk upstream from the gold table: which input shows the anomaly first? 3. Typical culprits: partial load (one region missing), duplicate removal bug, join fan-out/fan-in (a dimension lost rows → inner join drops facts), currency/timezone change, upstream filter. 4. Communicate early ("investigating, numbers may be wrong"), fix, backfill, add a check that would have caught it (e.g. per-region volume anomaly, reconciliation to source totals).
</details>

<details><summary>How do you test data pipelines in CI?</summary>

Unit tests for transformation functions with small fixture DataFrames (pytest + local Spark/DuckDB); dbt tests on a CI schema built with slim CI; contract tests for schemas; integration tests on a sampled/anonymised dataset; data diff between PR build and prod for changed models (e.g. row counts, column-level diffs). Plus linting (sqlfluff, ruff).
</details>

<details><summary>Should a data quality failure stop the pipeline?</summary>

Depends on severity and consumer impact. Row-level issues → quarantine and continue. Dataset-level issues on critical outputs (finance, regulatory, ML training) → block publish, keep last-good version, page the owner. Being explicit about severity levels per rule is the key design decision.
</details>
