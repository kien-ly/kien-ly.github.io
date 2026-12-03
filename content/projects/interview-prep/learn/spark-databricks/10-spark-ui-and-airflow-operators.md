---
title: "Spark UI Diagnostics and Airflow Spark Operators"
description: "How to read every tab of the Spark UI to diagnose slow or failing jobs, and how to orchestrate Spark jobs safely from Apache Airflow using Databricks, Kubernetes, EMR and SparkSubmit operators."
url: "/interview-prep/learn/spark-databricks/10-spark-ui-and-airflow-operators/"
hiddenInHomeList: true
showToc: true
weight: 10
---

# Spark UI Diagnostics and Airflow Spark Operators

> Knowing Spark internals in theory is half the interview; the other half is proving you have **debugged real slow jobs in the Spark UI** and **operated Spark reliably behind an orchestrator like Airflow**.

---

## 1. Reading the Spark UI systematically

When an interviewer says *"Your Spark job jumped from 15 minutes to 2 hours—walk me through how you debug it in the Spark UI,"* follow a top-down path instead of clicking tabs at random:

```mermaid
flowchart LR
    SQL["1. SQL / DataFrame tab<br/>Find the slowest query & operator"] --> JOBS["2. Jobs tab<br/>Identify failing/slow jobs & stages"]
    JOBS --> STAGE["3. Stages tab<br/>Check task percentiles, spill, shuffle"]
    STAGE --> TIME["4. Event Timeline<br/>Separate compute vs GC vs I/O vs skew"]
    TIME --> EXEC["5. Executors & Storage<br/>Check OOM, GC ratio, cache eviction"]
```

### What each tab tells you

| Tab | What to inspect | Red flag |
|---|---|---|
| **SQL / DataFrame** | Whole-stage operator DAG, rows/bytes per operator, `Scan`, `Exchange`, `BroadcastHashJoin`, `SortMergeJoin`, `AQE` final plan | Unexpected `SortMergeJoin` or `BroadcastNestedLoopJoin`; same `FileScan` executed twice (missing cache); `PartitionFilters: []` |
| **Jobs** | Job durations, skipped stages (reused shuffle files), failed jobs | Dozens of tiny jobs inside a Python loop (`collect()` / `count()` per iteration) |
| **Stages** | **Summary Metrics** percentiles (`Min`, `25th`, `Median`, `75th`, `Max`), Input, Shuffle Read/Write, Spill (Memory & Disk) | `Max` task duration 10×–100× larger than `Median` → **data skew**; non-zero **Spill (Disk)** → memory pressure |
| **Stage Event Timeline** | Color-coded bar per task: Scheduler Delay, Task Deserialization, Shuffle Read Fetch Wait, Executor Computing, Shuffle Write, Result Serialization | Long **red (GC)**, long **orange (Shuffle Fetch)**, long **grey (Scheduler Delay)**, or one bar extending far past all others |
| **Executors** | Active/dead executors, Storage Memory used, Task Time vs **GC Time**, Failed Tasks, Disk Used, Thread Dump | `GC Time > 10%` of Task Time; dead executors with exit code `137` (container OOM killed); uneven task distribution across hosts |
| **Storage** | Cached RDDs/DataFrames, `% Cached`, Size in Memory vs Size on Disk | `% Cached < 100%` or heavy Disk spill → cache is hurting rather than helping |
| **Environment** | Active `spark.*` configs, AQE flags, shuffle partitions, broadcast threshold | AQE disabled, `spark.sql.shuffle.partitions` left at default `200` on a 5 TB shuffle |

---

## 2. Spark UI Symptom → Root Cause → Exact Fix

| What you see in the Spark UI | Root cause | Fix |
|---|---|---|
| **199 tasks finish in 10s, 1 task takes 45 min** (`Max >> 75th` in Summary Metrics, massive Shuffle Read on 1 task) | **Data skew** (hot key or `NULL` key in join / `groupBy`) | Enable AQE skew join (`spark.sql.adaptive.skewJoin.enabled=true`), broadcast the small table, isolate/filter `NULL` keys before joining, or salt the skewed key (see [Shuffle, spill & salting](/interview-prep/learn/spark-databricks/03-shuffle-spill-salting/)). |
| **Spill (Memory) = 40 GB, Spill (Disk) = 12 GB** in a stage | Partition too large for per-task execution memory (sort buffer / hash map overflows to disk) | Increase `spark.sql.shuffle.partitions` (target 128–200 MB/partition), use memory-optimised nodes, reduce cores per executor (more RAM/task), or fix skew. |
| **GC Time > 15% of Task Time** on Executors tab | Too many JVM objects (UDFs, wide collections, oversized cache competing with execution memory) | Switch Python/Scala UDFs to native Spark SQL functions, drop unnecessary `.cache()`, use `MEMORY_AND_DISK_SER` / Kryo, or increase heap / tune G1GC. |
| **Long Task Deserialization / Scheduler Delay** with 50,000+ tasks lasting 50 ms each | **Small-files problem** or over-partitioned shuffle (`shuffle.partitions` too high) | Compact input tables (`OPTIMIZE`), enable AQE partition coalescing (`spark.sql.adaptive.coalescePartitions.enabled=true`), tune `spark.sql.files.maxPartitionBytes`. |
| **Long Shuffle Read Fetch Wait** | Network congestion, slow disk on shuffle-writing nodes, or straggler executors restarting | Reduce shuffle volume (filter & project early, broadcast small tables, pre-aggregate), enable external shuffle service / shuffle tracking, check spot-instance preemptions. |
| **One single task running** (`1/1`) in a stage | `Window` without `PARTITION BY`, `coalesce(1)`, `repartition(1)`, or `countDistinct` global collect | Add a `PARTITION BY` key to window functions, remove `coalesce(1)`, use `approx_count_distinct` or two-stage aggregation. |
| **Dead executors (Exit code 137 / SIGKILL)** | Container exceeded off-heap / `memoryOverhead` (PySpark worker RAM, Arrow buffers, native libs) | Increase `spark.executor.memoryOverhead`, reduce `spark.sql.execution.arrow.maxRecordsPerBatch`, convert Python UDFs to Spark SQL expressions. |
| **Driver slow / hangs before stages appear** | Listing millions of S3 objects, massive Catalyst plan (deep loop of `withColumn`), or `collect()`/`toPandas()` | Use Delta/Iceberg metadata instead of raw S3 listing, use `select()` with a list of expressions instead of looping `.withColumn()`, never `.collect()` large datasets. |

### Reading the Task Summary Percentiles (Classic Interview Scenario)

```text
Metric                  Min     25th    Median  75th    Max
--------------------------------------------------------------
Duration                4 s     9 s     11 s    14 s    38 min   <-- Skew!
GC Time                 0 ms    120 ms  180 ms  240 ms  6.4 min  <-- Straggler thrashing GC
Shuffle Read Size       64 MB   118 MB  125 MB  132 MB  18.4 GB  <-- 140x median partition size
Spill (Disk)            0 B     0 B     0 B     0 B     7.2 GB   <-- Spilling only on skewed task
```

**How to narrate this in an interview:**
> "In the Stages tab I check the Summary Metrics percentiles first. Here, 75% of tasks finish in under 14 seconds with ~125 MB shuffle read and zero spill, while the max task reads 18.4 GB, spills 7.2 GB to disk, and takes 38 minutes. That immediately proves it is **key skew**, not an undersized cluster. Adding more nodes won't help—one task still owns that key. I'll check the SQL DAG to find the join or aggregation feeding this stage, inspect the key distribution (often `NULL`, empty string, or a whale customer), and fix it with AQE skew join, broadcast join, or salting."

---

## 3. Orchestrating Spark with Airflow (Spark Operators)

A core rule of orchestration: **Airflow schedules and monitors Spark; it never runs Spark compute inside Airflow workers.** Airflow submits jobs remotely to a Spark runtime (Databricks, EMR, Kubernetes, or YARN/Standalone) via dedicated **operators**.

```mermaid
flowchart LR
    AF["Airflow Scheduler & Triggerer<br/>(thin control plane)"] -->|"DatabricksSubmitRunOperator /<br/>DatabricksRunNowOperator"| DBX["Databricks Job Cluster /<br/>Serverless Compute"]
    AF -->|"SparkKubernetesOperator"| K8S["EKS / Kubernetes<br/>(Spark Operator CRD)"]
    AF -->|"EmrAddStepsOperator /<br/>EmrServerlessStartJobOperator"| EMR["AWS EMR /<br/>EMR Serverless"]
    AF -->|"SparkSubmitOperator"| YARN["YARN / Standalone<br/>spark-submit"]
```

### Comparing Airflow Spark Operators

| Operator | Target runtime | How it works | Best for | Key watch-out |
|---|---|---|---|---|
| **`DatabricksSubmitRunOperator`** | Databricks (ad-hoc run) | Submits a full JSON job spec (cluster config, wheel/notebook/SQL task, params) directly from Airflow (`runs/submit` API) | Full Git-driven DAG control where cluster & task specs live in Airflow code | Job definition isn't saved as a persistent Databricks Job; harder for Databricks-only users to inspect/repair in Workflows UI |
| **`DatabricksRunNowOperator`** | Databricks (pre-defined Job) | Triggers an existing Databricks Job by `job_id` / `job_name` (deployed via Databricks Asset Bundles / Terraform) and passes runtime parameters (`runs/run-now` API) | **Production default on Databricks**: separates infra/job config (DABs) from cross-platform scheduling (Airflow); supports **Repair Run** in Databricks | Must keep `job_name`/IDs synced across dev/staging/prod via Airflow Variables/Connections |
| **`SparkKubernetesOperator`** | Kubernetes / AWS EKS | Applies a `SparkApplication` YAML manifest to the K8s Spark Operator; pods spin up per run and terminate cleanly | Teams already standardising on EKS/K8s with custom Docker images and fine-grained cost control | Requires maintaining the K8s Spark Operator, dynamic allocation shuffle tracking, and IAM/IRSA |
| **`EmrAddStepsOperator` / `EmrServerlessStartJobOperator`** | AWS EMR / EMR Serverless | Submits Spark steps to an EMR cluster or launches a serverless Spark job on AWS | AWS-native data platforms running open-source Spark/Iceberg/Hudi | Classic EMR needs cluster lifecycle management (`EmrCreateJobFlowOperator` + terminate); prefer EMR Serverless for sporadic batch |
| **`SparkSubmitOperator`** | YARN / Standalone / K8s | Shells out to `spark-submit` CLI from the Airflow worker | Legacy on-prem Hadoop/YARN clusters | **Requires Spark binaries & Java installed on Airflow workers**; blocks worker slots unless configured carefully; avoid in cloud-native setups |

### Production Pattern: `DatabricksRunNowOperator` (Deferrable + Idempotent)

```python
from airflow import DAG
from airflow.providers.databricks.operators.databricks import DatabricksRunNowOperator
from datetime import datetime, timedelta

default_args = {
    "owner": "data-platform",
    "retries": 2,
    "retry_delay": timedelta(minutes=5),
    "execution_timeout": timedelta(hours=2),
}

with DAG(
    dag_id="orders_daily_lakehouse",
    start_date=datetime(2026, 1, 1),
    schedule="0 2 * * *",
    catchup=False,
    max_active_runs=3,  # cap concurrency during backfills
    default_args=default_args,
) as dag:

    bronze_to_silver = DatabricksRunNowOperator(
        task_id="silver_orders_merge",
        databricks_conn_id="databricks_prod_sp",   # OAuth M2M Service Principal
        job_name="prod_silver_orders_job",         # deployed via Databricks Asset Bundles
        python_named_parameters={
            "run_date": "{{ ds }}",                # deterministic logical date (idempotent!)
            "env": "prod",
        },
        deferrable=True,                           # frees Airflow worker slot while Spark runs
        polling_period_seconds=30,
    )
```

### Operational Best Practices (What Senior Interviewers Listen For)

1. **Use `deferrable=True` (Async Operators):** A Spark job might run for 45 minutes. A synchronous operator holds an Airflow worker slot idle the whole time just polling status. Deferrable operators hand polling off to the lightweight **Airflow Triggerer** (asyncio), letting hundreds of Spark jobs wait without starving worker slots.
2. **Pass the logical date (`{{ ds }}`), never `datetime.now()`:** Passing `{{ ds }}` / `{{ data_interval_start }}` makes every Airflow retry and `airflow dags backfill` deterministic and idempotent.
3. **Separate job definition from orchestration (`DatabricksRunNowOperator` + DABs):** Define Spark clusters, wheel dependencies, and retry/repair policies in Databricks Asset Bundles (or Terraform), and let Airflow trigger them with parameters. Avoid duplicating 150 lines of cluster JSON across dozens of DAGs.
4. **Never pass DataFrames via XCom:** XCom is backed by Airflow's metadata Postgres DB. Pass only small metadata (table name, partition date, `run_id`, row count).
5. **Handle retries & orphaned jobs cleanly:** Set `execution_timeout` on Airflow tasks AND `timeout_seconds` on the Spark/Databricks job itself. If Airflow cancels or times out a task, ensure the operator cancels the remote Spark run (`cancel_on_kill=True` / `on_kill`) so you don't burn compute on zombie clusters.
6. **Authentication:** Use **Service Principal OAuth M2M** (Databricks) or **IRSA / IAM Roles** (EMR/EKS) stored in Secrets Manager / Airflow Secrets Backend—never personal access tokens (PATs) tied to an engineer.
7. **When Airflow vs Databricks Workflows (Lakeflow Jobs)?** Use **Databricks Workflows** if the entire pipeline lives inside Databricks (simpler, zero Airflow infra, native table-update triggers, native Repair Run). Use **Airflow** when orchestrating heterogeneous steps across systems (e.g., API extraction → S3 → Databricks Spark → dbt → Snowflake/Athena → Reverse ETL → Slack).

---

## 4. Interview questions

<details><summary>[core] Walk me through how you read the Spark UI when a job is slow.</summary>

Start top-down: open the **SQL/DataFrame** tab to find the slowest query and inspect the physical DAG (unexpected `SortMergeJoin`, missing partition pruning, duplicate scans). Jump to the slowest **Stage** and check **Summary Metrics** percentiles (`Median` vs `Max`) plus **Spill (Disk)** and **Shuffle Read/Write**. Open the **Event Timeline** to see whether time is spent in computing, GC, shuffle fetch wait, or scheduler delay, then check the **Executors** tab for dead executors (exit 137 OOM) or GC time > 10%.
</details>

<details><summary>[senior] In the Spark UI, 199 tasks take 15 seconds and 1 task takes 40 minutes with 10 GB disk spill. What happened and how do you fix it?</summary>

That is classic **data skew** on a join or aggregation key—one partition received ~100× more records than the median, overflowing its execution memory and spilling to disk. Scaling the cluster won't fix a single straggler task. Diagnose the key distribution (often `NULL` or a whale entity), then fix via: (1) broadcast join if the other side is small, (2) AQE skew join optimization (`spark.sql.adaptive.skewJoin.enabled=true`), (3) isolating/filtering `NULL` keys before joining, or (4) key salting for `groupBy` or non-AQE joins.
</details>

<details><summary>[senior] Compare DatabricksSubmitRunOperator, DatabricksRunNowOperator, and SparkSubmitOperator in Airflow.</summary>

`SparkSubmitOperator` shells out to `spark-submit` directly from the Airflow worker (needs Spark/JVM on workers, mainly for YARN/legacy clusters). `DatabricksSubmitRunOperator` submits an ad-hoc JSON run spec directly via the Databricks API—everything lives in the Airflow DAG, but jobs aren't persistent in Databricks. `DatabricksRunNowOperator` triggers an existing Databricks Job (managed via Asset Bundles/Terraform) with runtime parameters like `{{ ds }}`, giving clean separation of concerns and native Databricks Repair Run support. Always set `deferrable=True` so polling doesn't block Airflow worker slots.
</details>

<details><summary>[senior] What happens if an Airflow task running a Databricks or EMR Spark job times out or gets killed?</summary>

By default, if you don't handle cancellation properly, Airflow marks the task failed while the remote Spark cluster keeps running as an orphaned job—burning money and potentially colliding with a retry. Set both Airflow `execution_timeout` and remote job `timeout_seconds`, verify the operator's `on_kill` hook calls the cancel API (e.g., Databricks `runs/cancel`), and make the Spark write idempotent (`replaceWhere` / `MERGE`) in case a retry overlaps.
</details>
