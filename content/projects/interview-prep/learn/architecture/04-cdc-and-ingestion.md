---
title: "Ingestion Patterns and Change Data Capture"
description: "Full loads, incremental watermarks, log-based CDC, the outbox pattern, file ingestion and API ingestion, with the trade-offs of each."
url: "/interview-prep/learn/architecture/04-cdc-and-ingestion/"
hiddenInHomeList: true
showToc: true
weight: 4
---

# Ingestion Patterns and Change Data Capture

![Log-based CDC](/interview-prep/assets/diagrams/cdc-pipeline.svg)

---

## 1. The ingestion pattern menu

| Pattern | How | Captures deletes? | Captures every change? | Source load | Complexity |
|---|---|---|---|---|---|
| **Full snapshot** | `SELECT *` every run | ✅ (by diff) | ❌ intermediate states | High | Low |
| **Incremental (high-watermark)** | `WHERE updated_at > :last_max` | ❌ | ❌ | Medium | Low |
| **Log-based CDC** | Read WAL/binlog (Debezium, DMS, Fivetran HVR, Datastream) | ✅ | ✅ in commit order | **Very low** | Medium–high |
| **Trigger-based CDC** | DB triggers write to an audit table | ✅ | ✅ | High (write amplification) | Medium |
| **Outbox** | App writes event to outbox table in same txn → CDC | ✅ (as events) | ✅ business events | Low | Medium |
| **Event streaming** | App publishes events directly to Kafka | n/a | ✅ | n/a | Dual-write risk |
| **File drop** | Partner drops CSV/JSON/Parquet in a bucket → AutoLoader | depends | depends | n/a | Low |
| **API pull** | Paginated REST/GraphQL with cursors | rarely | ❌ | Rate limits | Medium |

### Choosing

```mermaid
flowchart TD
    Q1{Source is an OLTP database<br/>you can read the log of?}
    Q1 -->|yes| Q2{Need deletes or every<br/>intermediate change?}
    Q2 -->|yes| CDC[Log-based CDC]
    Q2 -->|no, and table is small| SNAP[Full snapshot + diff]
    Q2 -->|no, large table, reliable updated_at| INC[Incremental watermark]
    Q1 -->|"no (SaaS)"| Q3{Has webhooks / change feed?}
    Q3 -->|yes| WH[Webhooks / change API → queue]
    Q3 -->|no| API[API pull with cursor + periodic full reconcile]
    Q1 -->|"files from partners"| FILES[Object storage + AutoLoader / Snowpipe]
    Q1 -->|"our own app"| OUT[Outbox pattern or events to Kafka]
```

---

## 2. Full Load vs Incremental Load: Trade-Offs and Implementation

| Dimension | Full Load (Full Snapshot) | Incremental Load (Watermark / CDC / File) |
|---|---|---|
| **How it works** | Extract the entire source table every run (`SELECT *`) and overwrite (or hash-diff into Silver) | Extract only new/changed rows since the last checkpoint (`updated_at > :watermark`, WAL/binlog CDC, or Auto Loader) |
| **Source DB impact** | High on large tables (full table scan every run) | Low (indexed range scan or zero-query log reading) |
| **Captures hard deletes?** | **Yes** (by anti-joining today's keys vs yesterday's keys) | Watermark: **No** · Log-based CDC: **Yes** |
| **Handles late/missed updates?** | **Yes** (self-heals every run) | Needs lookback window / overlap + idempotent `MERGE` |
| **Cost & latency at scale** | Scales linearly with total table size ($O(N)$) | Scales with change volume ($O(\Delta)$) |
| **When to actually pick it** | Small reference/lookup/dimension tables (< few million rows), sources with **no reliable `updated_at` or CDC**, or periodic reconciliation runs | Fact tables, event streams, large OLTP tables (10M+ rows), hourly/near-real-time SLAs |

### Full Load + Hash-Diff Pattern (Deriving Incremental Changes from Daily Full Snapshots)
When a vendor or legacy DB only sends a full dump daily, land the snapshot in Bronze and compute inserts/updates/deletes cleanly in Silver:

```sql
-- Compare today's full snapshot (s) against current Silver state (t)
MERGE INTO silver.dim_product t
USING (
  SELECT *, sha2(concat_ws('|', name, category, cast(price AS string)), 256) AS row_hash
  FROM bronze.products_snapshot
  WHERE snapshot_date = :run_date
) s
ON t.product_id = s.product_id
WHEN MATCHED AND t.row_hash <> s.row_hash THEN
  UPDATE SET t.name = s.name, t.category = s.category, t.price = s.price,
             t.row_hash = s.row_hash, t.is_deleted = false, t._updated_at = current_timestamp()
WHEN NOT MATCHED THEN
  INSERT (product_id, name, category, price, row_hash, is_deleted, _updated_at)
  VALUES (s.product_id, s.name, s.category, s.price, s.row_hash, false, current_timestamp())
WHEN NOT MATCHED BY SOURCE AND t.is_deleted = false THEN
  UPDATE SET t.is_deleted = true, t._updated_at = current_timestamp();
```

---

## 3. Incremental high-watermark extraction: and its traps

```sql
-- run parameter: :last_watermark (from state table), :run_upper = now() - interval 5 minutes
SELECT * FROM orders
WHERE updated_at >  :last_watermark
  AND updated_at <= :run_upper;
-- after successful load: last_watermark = :run_upper
```

Traps:
1. **Deletes are invisible.** Hard-deleted rows never show up. Need soft deletes or a periodic full key reconcile.
2. **`updated_at` not maintained** by every code path (bulk updates, manual fixes) → silent misses.
3. **Long-running transactions:** a row committed *after* your extraction but with an `updated_at` *before* your watermark is skipped forever. Mitigation: upper bound lagging `now()` by a safety margin, plus overlap windows with idempotent MERGE downstream.
4. **Clock/timezone issues** between app servers and DB.
5. **Intermediate states lost**: if status went `PAID → SHIPPED` between runs, you never see `PAID`.

---

### Handling Missing, Dropped, or Gap Records (Silent Data Loss)

Even when jobs report **green**, records silently go missing in production due to:
- Long-running source transactions committed *after* the watermark window closed.
- A partner skipping a file drop or uploading a truncated CSV.
- Silent `INNER JOIN` drops or bad filter predicates in Silver.
- Kafka producer retries timing out or a consumer committing offsets before a failed sink flush.

**How senior engineers detect and recover from missing/dropped data:**
1. **Control-table & manifest reconciliation:** Require upstream file drops to include a `_manifest.json` (file list + expected row count + checksum). Reject or alert if actual count ≠ manifest count.
2. **Source-to-target reconciliation checks:** Run automated hourly/daily SQL checks comparing `COUNT(*)`, `COUNT(DISTINCT pk)`, and key metric sums (`SUM(amount)`) between source (or Bronze) and Silver/Gold, plus **sequence-gap detection** (`MAX(seq_id) - MIN(seq_id) + 1 != COUNT(*)`) where monotonic IDs exist.
3. **Sliding lookback window (self-healing incremental):** Always re-extract an overlap window (e.g. `updated_at > :last_watermark - INTERVAL 2 HOURS` or last 3 days) into an idempotent `MERGE` so late-committed transactions are automatically picked up without manual intervention.
4. **Periodic full key-diff reconciliation:** For watermark/API sources that cannot emit deletes or might miss updates, run a weekly lightweight key+hash reconciliation (`SELECT id, updated_at` from source vs target) to detect and backfill any drifted keys.
5. **Quarantine/DLQ instead of silent drop:** Never silently filter out unparseable or invalid rows; route them to a quarantine table (`_rescued_data` / `silver_quarantine`) with `reason_code`, alert on volume spike, and replay them once fixed.

---

## 4. Log-based CDC in depth

### How it works
1. The DB writes every change to its transaction log (Postgres WAL, MySQL binlog, Oracle redo, SQL Server CDC tables).
2. A CDC connector (Debezium on Kafka Connect) registers as a replication client (Postgres: **replication slot** + `pgoutput` plugin) and streams changes.
3. Each change becomes an event with `before`, `after`, `op` (c/u/d/r), source position (LSN), transaction id, timestamp.
4. Events go to a Kafka topic per table, **keyed by primary key** → per-key ordering.

### Applying CDC to the lakehouse

```sql
-- silver current-state table (SCD1) from a micro-batch of CDC events
MERGE INTO silver.customers t
USING (
  SELECT * FROM cdc_batch
  QUALIFY ROW_NUMBER() OVER (PARTITION BY id ORDER BY lsn DESC) = 1   -- latest change per key in this batch
) s
ON t.id = s.id
WHEN MATCHED AND s.op = 'd'                 THEN DELETE
WHEN MATCHED AND s.lsn > t._lsn             THEN UPDATE SET *        -- ignore stale/out-of-order
WHEN NOT MATCHED AND s.op != 'd'            THEN INSERT *;
```

Databricks DLT / Lakeflow wraps this as `APPLY CHANGES INTO` / `AUTO CDC` with `SEQUENCE BY lsn` and `STORED AS SCD TYPE 2`.

### The hard parts (interview gold)

| Problem | Solution |
|---|---|
| **Initial load** of a 2 TB table | Consistent snapshot at LSN X, then stream from X (Debezium does this; incremental snapshots avoid long locks). Overlap is safe because MERGE is idempotent on (pk, lsn). |
| **Ordering** across partitions | Only per key is guaranteed. Multi-table transactional consistency needs `txId` grouping or accepting eventual consistency. |
| **Out-of-order / duplicate delivery** | Order by LSN not timestamp; `WHEN MATCHED AND s.lsn > t._lsn`. |
| **Schema changes** in the source | Schema registry with compatibility rules; Delta `mergeSchema` for additive changes; contract for breaking ones. |
| **Replication slot lag** | If the connector is down, Postgres retains WAL → **source disk fills up** → production outage. Alert on slot lag; set `max_slot_wal_keep_size`. |
| **Deletes** | `op='d'` + tombstone; decide hard vs soft delete in silver; GDPR deletion must propagate to gold and backups. |
| **TOAST / unchanged large columns** (Postgres) | Debezium may emit placeholders for unchanged large values → use `REPLICA IDENTITY FULL` or coalesce with the existing value. |
| **High-churn tables** | Compaction in Kafka; batch MERGE intervals of 1–5 min to avoid tiny commits. |

---

## 5. File ingestion (AutoLoader pattern)

```python
(spark.readStream.format("cloudFiles")
   .option("cloudFiles.format", "json")
   .option("cloudFiles.schemaLocation", "/schemas/partner_orders")
   .option("cloudFiles.schemaEvolutionMode", "addNewColumns")   # or rescue
   .option("cloudFiles.useNotifications", "true")                # queue-based discovery at scale
   .load("s3://landing/partner/orders/")
   .select("*", "_metadata.file_path", "_metadata.file_modification_time")
   .writeStream
   .option("checkpointLocation", "/chk/bronze_partner_orders")
   .trigger(availableNow=True)
   .toTable("bronze.partner_orders"))
```

Key points:
- **Incremental discovery**: directory listing (simple) vs file notifications (SQS/Event Grid, scales to millions of files).
- **Exactly-once file processing**: discovered files are tracked in the checkpoint (RocksDB) so each file is ingested once.
- **Schema inference + evolution**: unknown columns go to `_rescued_data` instead of failing or being lost.
- **Late/re-delivered files** with the same name: decide whether overwrite means re-ingest (`cloudFiles.allowOverwrites`).
- Partners send garbage: validate in silver, keep the original file path for traceability.

---

## 6. API ingestion

- **Cursor / since-token pagination** over offset pagination (offsets shift when data changes).
- Respect **rate limits** (token bucket, `Retry-After`), exponential backoff with jitter.
- Store **raw responses** in bronze (JSON) before parsing; APIs change without notice.
- Many APIs don't expose deletes → schedule a **periodic full key reconciliation**.
- Make each extraction window idempotent (`[start, end)` per run, overwrite that window).

---

## 7. Streaming ingestion from apps (events)

- Collect via an edge/collector service (validates, enriches with server timestamp, batches) → Kafka. Don't let millions of mobile clients connect to Kafka directly.
- Events carry `event_id` (UUID, client-generated, for dedup), `event_ts` (client), `received_ts` (server), `schema_version`.
- Mobile clients buffer offline → **late events up to days**; partition raw by `received_date`, model by `event_date`.

---

## 8. Interview questions

<details><summary>Why is log-based CDC preferred over querying updated_at?</summary>

Captures deletes and every intermediate change in commit order, doesn't depend on application discipline around updated_at, and puts negligible load on the source (reads the log instead of scanning tables). Costs: more infrastructure (Kafka Connect, registry), DB permissions/config (replication slots, binlog row format), and operational risk like WAL retention.
</details>

<details><summary>Debezium was down for 6 hours. What happens and how do you recover?</summary>

Postgres retained WAL for the slot (watch disk!). On restart Debezium resumes from its last committed LSN and replays 6 hours of changes; downstream MERGE by (pk, lsn) is idempotent, so consumers just catch up. Lag alerts should have fired. If the slot was dropped or WAL removed, you need a new snapshot (incremental snapshot) and reconcile.
</details>

<details><summary>How do you build SCD2 history from a CDC stream?</summary>

For each key, order changes by LSN; each change closes the current row (`valid_to = change_ts, is_current = false`) and inserts a new row (`valid_from = change_ts, valid_to = '9999-12-31', is_current = true`). Within a micro-batch you must handle multiple changes per key in order (window over LSN with LEAD to compute valid_to). Only track changes in columns that matter (hash of tracked columns) to avoid noise. Or use DLT `APPLY CHANGES ... STORED AS SCD TYPE 2`.
</details>

<details><summary>What's the dual-write problem and how does the outbox pattern solve it?</summary>

An app that writes to its DB and publishes to Kafka can fail between the two, leaving them inconsistent. With the outbox pattern, the app writes the business change and an event row to an outbox table in one local transaction; CDC reads the outbox and publishes it. The event is published if and only if the transaction committed, in commit order.
</details>
