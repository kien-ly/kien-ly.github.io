---
title: "Slowly Changing Dimensions: Types 0 to 7"
description: "Every SCD type with examples, when to use each, SCD2 implementation with MERGE and dbt snapshots, and point-in-time joins."
url: "/interview-prep/learn/data-modeling/03-slowly-changing-dimensions/"
hiddenInHomeList: true
showToc: true
weight: 3
---

# Slowly Changing Dimensions: Types 0 to 7

> "Customer moved from Berlin to Munich. What happens to last year's sales by city?" That one question is what SCD types answer.

---

## 1. All types at a glance

Scenario: customer C-42 moves from **Berlin** to **Munich** on 2026-06-01.

| Type | Name | What happens | Last year's sales by city | Use when |
|---|---|---|---|---|
| **0** | Retain original | Never change (e.g. `original_signup_city`) | Berlin | Attribute is fixed by definition |
| **1** | Overwrite | `city = Munich` | **Munich** (history rewritten) | Corrections, attributes where history doesn't matter |
| **2** | Add new row | Close Berlin row, insert Munich row with new surrogate key | **Berlin** (facts point to the old version) | Need history "as it was" (most common) |
| **3** | Add column | `current_city = Munich`, `previous_city = Berlin` | Choice of either | Limited history (one prior value), e.g. sales territory realignment |
| **4** | History table | Current table (Munich) + separate history table | Via history table | Rapidly changing attributes; keep main dim small |
| **5** | Mini-dimension + type 1 outrigger | Mini-dim for volatile attributes, current key copied to base dim | Flexible | Large dims with volatile banded attributes |
| **6** | Hybrid 1+2+3 | SCD2 rows **plus** a `current_city` column overwritten on all rows | Both "as was" and "as is" easily | Analysts need both perspectives often |
| **7** | Dual keys | Fact stores both the surrogate key (as was) and the durable natural key (join to current view) | Both | Same as 6, with cleaner implementation |

## 2. SCD Type 2 in detail

```
customer_key | customer_id | city    | tier   | valid_from | valid_to   | is_current
-------------|-------------|---------|--------|------------|------------|-----------
101          | C-42        | Berlin  | silver | 2024-03-10 | 2026-06-01 | false
257          | C-42        | Munich  | silver | 2026-06-01 | 9999-12-31 | true
```

- **Surrogate key per version** (101, 257); natural key (C-42) repeats.
- Half-open intervals `[valid_from, valid_to)` avoid overlaps/gaps at boundaries.
- `valid_to = 9999-12-31` (not NULL) for current rows makes range predicates simple.
- Optional: `version_no`, `row_hash` (hash of tracked columns), `is_deleted`, audit columns.

### How facts use it

**At load time (preferred):** look up the version valid at the event time and store its surrogate key in the fact:

```sql
SELECT o.order_id, d.customer_key, o.amount
FROM staging_orders o
LEFT JOIN dim_customer d
  ON d.customer_id = o.customer_id
 AND o.order_ts >= d.valid_from AND o.order_ts < d.valid_to;
```

Then "sales by city as it was" is a simple equi-join on `customer_key`. "Sales by **current** city" joins through `customer_id` to `is_current = true` (that's type 7).

### Implementing SCD2 with MERGE (Delta / Snowflake / BigQuery)

The trick: stage each changed key **twice**: one row to close the old version (matched by key) and one row to insert the new version (with a NULL merge key so it never matches).

```sql
MERGE INTO dim_customer t
USING (
  -- rows that update/close existing current versions
  SELECT s.customer_id AS merge_key, s.* FROM staged s
  UNION ALL
  -- rows that insert new versions for changed customers (merge_key NULL never matches)
  SELECT NULL AS merge_key, s.*
  FROM staged s JOIN dim_customer t
    ON s.customer_id = t.customer_id AND t.is_current AND s.row_hash <> t.row_hash
) s
ON t.customer_id = s.merge_key AND t.is_current
WHEN MATCHED AND t.row_hash <> s.row_hash THEN
  UPDATE SET t.is_current = false, t.valid_to = s.effective_ts
WHEN NOT MATCHED THEN
  INSERT (customer_key, customer_id, city, tier, row_hash, valid_from, valid_to, is_current)
  VALUES (xxhash64(s.customer_id, s.effective_ts), s.customer_id, s.city, s.tier, s.row_hash,
          s.effective_ts, TIMESTAMP '9999-12-31', true);
```

Brand-new customers fall into `NOT MATCHED` via the first branch (no current row to match). Unchanged customers match with equal hashes and do nothing.

### dbt snapshots

```sql
{% snapshot customers_snapshot %}
{{ config(target_schema='snapshots', unique_key='customer_id',
          strategy='check', check_cols=['city', 'tier'], invalidate_hard_deletes=True) }}
SELECT * FROM {{ source('crm', 'customers') }}
{% endsnapshot %}
```
`strategy='timestamp'` (uses `updated_at`) is cheaper and more reliable when the source maintains it; `check` compares columns.

### Databricks DLT / Lakeflow

```sql
CREATE FLOW customers_scd2 AS AUTO CDC INTO silver.dim_customer
FROM STREAM(bronze.customers_cdc)
KEYS (customer_id) SEQUENCE BY lsn
APPLY AS DELETE WHEN op = 'd'
STORED AS SCD TYPE 2
TRACK HISTORY ON city, tier;
```

## 3. SCD Type 4: History Table (and Rapidly Changing Attributes)

When a large dimension has attributes that change frequently (e.g. a customer's `credit_score_band`, `loyalty_points_tier`, or `active_plan_status` changing weekly on 50M customers), pure SCD Type 2 bloats the main dimension table into hundreds of millions of rows and slows down every "current state" lookup.

**SCD Type 4** splits the entity into **two tables**:
1. **Current / Base table (`dim_customer`):** 1 row per natural key, always overwritten in place (SCD1 semantics). Tiny, fast joins for operational & "as-is" queries.
2. **History table (`dim_customer_history`):** append/versioned table with `[valid_from, valid_to)` intervals storing every historical state for audit and point-in-time joins.

```mermaid
flowchart LR
    SRC["Staged Changes"] --> CUR["dim_customer (Current)<br/>1 row per customer_id<br/>Fast 'as-is' lookups"]
    SRC -->|"Only on tracked attribute change"| HIST["dim_customer_history<br/>Full [valid_from, valid_to) history<br/>Point-in-time & audit queries"]
```

```sql
-- Step 1: Close previous open interval & append new version in history table
MERGE INTO dim_customer_history h
USING (
  SELECT customer_id AS merge_key, s.* FROM staged_changes s
  UNION ALL
  SELECT NULL AS merge_key, s.*
  FROM staged_changes s
  JOIN dim_customer_history h
    ON s.customer_id = h.customer_id AND h.is_current = true AND s.row_hash <> h.row_hash
) s
ON h.customer_id = s.merge_key AND h.is_current = true
WHEN MATCHED AND h.row_hash <> s.row_hash THEN
  UPDATE SET h.valid_to = s.effective_ts, h.is_current = false
WHEN NOT MATCHED THEN
  INSERT (customer_key, customer_id, city, tier, row_hash, valid_from, valid_to, is_current)
  VALUES (xxhash64(s.customer_id, s.effective_ts), s.customer_id, s.city, s.tier, s.row_hash,
          s.effective_ts, TIMESTAMP '9999-12-31', true);

-- Step 2: Upsert current-state table (1 row per customer_id)
MERGE INTO dim_customer c
USING staged_changes s
ON c.customer_id = s.customer_id
WHEN MATCHED THEN UPDATE SET c.city = s.city, c.tier = s.tier, c.updated_at = s.effective_ts
WHEN NOT MATCHED THEN INSERT (customer_id, city, tier, updated_at)
  VALUES (s.customer_id, s.city, s.tier, s.effective_ts);
```

| Aspect | SCD Type 2 | SCD Type 4 (History Table) |
|---|---|---|
| **Current-state query speed** | Must filter `is_current = true` on a bloated table | Instant 1:1 lookup on a compact base table |
| **Historical / as-was joins** | Direct equi-join on `customer_key` from fact | Join fact to `dim_customer_history` (or mini-dimension key) |
| **Write complexity** | Single table MERGE | Must update **two tables** atomically (keep them in sync) |
| **Best for** | Standard analytics dimensions (moderate change rate) | High-churn attributes, large dims where 95% of queries want current state + strict audit table |

---

## 4. Backfilling SCD Type 2 (Full Rebuild & Mid-Timeline Restatement)

Interviewer favorite: *"We discovered a bug (or received late historical records from 3 months ago) for an SCD Type 2 table. How do you backfill it safely?"*

There are **two distinct scenarios**—state both clearly:

### Scenario A: Full Historical Rebuild from Bronze Snapshots / CDC (Preferred when feasible)
If you retain raw immutable Bronze snapshots or CDC events, **rebuilding the full SCD2 timeline into a shadow table** is far cleaner and less error-prone than surgical patching:

```sql
-- Rebuild SCD2 cleanly from ordered Bronze snapshots/CDC, collapsing consecutive identical states
WITH ordered AS (
  SELECT
    customer_id,
    city,
    tier,
    sha2(concat_ws('|', coalesce(city, ''), coalesce(tier, '')), 256) AS row_hash,
    effective_ts,
    LAG(sha2(concat_ws('|', coalesce(city, ''), coalesce(tier, '')), 256))
      OVER (PARTITION BY customer_id ORDER BY effective_ts, source_seq) AS prev_hash
  FROM bronze.customers_history
),
changes_only AS (
  -- Keep only the first row and rows where tracked attributes actually changed
  SELECT * FROM ordered
  WHERE prev_hash IS NULL OR row_hash <> prev_hash
)
SELECT
  xxhash64(customer_id, effective_ts) AS customer_key,   -- deterministic surrogate key!
  customer_id,
  city,
  tier,
  row_hash,
  effective_ts AS valid_from,
  COALESCE(
    LEAD(effective_ts) OVER (PARTITION BY customer_id ORDER BY effective_ts),
    TIMESTAMP '9999-12-31'
  ) AS valid_to,
  LEAD(effective_ts) OVER (PARTITION BY customer_id ORDER BY effective_ts) IS NULL AS is_current
FROM changes_only;
```

**Why this pattern works:**
1. **Collapsing consecutive identical states** (`prev_hash IS NULL OR row_hash <> prev_hash`) prevents duplicate consecutive versions when daily snapshots haven't changed.
2. **Deterministic surrogate keys** (`xxhash64(customer_id, valid_from)`) ensure unchanged historical versions keep the **exact same surrogate key**, avoiding unnecessary downstream fact breakage.
3. **Write-Audit-Publish:** write into `silver.dim_customer_shadow`, verify **no overlapping intervals, no gaps, and exactly one `is_current = true` per natural key**, then swap atomically (`CREATE OR REPLACE TABLE` / Delta clone / view swap).

### Scenario B: Mid-Timeline / Late-Arriving Backfill (Interval Splitting)
When rebuilding the whole table is too expensive (e.g., 500M rows, only 200 keys received backdated changes from 3 months ago):

```text
BEFORE (for customer C-42):
  v1: [2025-01-01, 2026-06-01)  Berlin
  v2: [2026-06-01, 9999-12-31)  Munich

LATE ARRIVING RECORD: effective_ts = 2025-09-15, city = Hamburg

AFTER (split v1 at 2025-09-15):
  v1:   [2025-01-01, 2025-09-15)  Berlin   <-- valid_to shortened
  v1.5: [2025-09-15, 2026-06-01)  Hamburg  <-- inserted between v1 and v2
  v2:   [2026-06-01, 9999-12-31)  Munich   <-- unchanged (or re-evaluated if untracked attrs carried forward)
```

**Safe execution steps for targeted backfill:**
1. **Isolate affected keys only:** extract all existing SCD2 versions for `affected_customer_ids`, union with the backdated records, and run the exact same `LAG`/`LEAD` state-collapse SQL above **scoped only to those keys**—then `DELETE` + `INSERT` (or `MERGE`) those keys inside a single Delta ACID transaction.
2. **Watch for attribute carry-forward:** if the late event only updates `city` (partial payload) while `tier` changed on `2026-01-01`, you must preserve `tier` accurately across the split interval rather than nulling or reverting it.
3. **Downstream fact re-keying:** any fact table rows for `affected_customer_ids` with `event_ts` inside `[2025-09-15, 2026-06-01)` still hold the old surrogate key (`v1`). Either re-run those fact partitions with the point-in-time join (`order_ts >= valid_from AND order_ts < valid_to`), or document whether your SLA is "as-was at load time" vs "restated on backfill".
4. **Validation assertions before publish:**
   - Zero overlapping ranges: `valid_from < next_valid_from` and `valid_to = next_valid_from` per key.
   - Exactly one `is_current = true` row per active key.
   - Row count & key count parity check.

---

## 5. Edge cases interviewers love

| Case | Handling |
|---|---|
| Multiple changes for the same key in one batch | Process in order (window by key ordered by effective time; LEAD for valid_to) or you'll lose intermediate versions |
| Late-arriving change (effective date in the past) | Must **split** an existing version: insert the new version and adjust `valid_to` of the prior one, and possibly re-key affected facts. Painful, so mention it and the cost |
| Change in an untracked column | SCD1 update in place on all versions, or ignore |
| NULL handling in change detection | `NULL <> 'x'` is UNKNOWN → use null-safe comparison (`IS DISTINCT FROM`, `<=>`) or hash of coalesced values |
| Hard deletes in source | Close the current row (`valid_to = delete time`, `is_deleted = true`) |
| Re-running the same load | Must be idempotent: unchanged hashes → no new versions |
| Dimension explodes (attribute changes daily) | Move volatile attributes to a mini-dimension (type 4/5) or a periodic snapshot fact |

## 6. SCD2 vs snapshots vs time travel

| Approach | Pros | Cons |
|---|---|---|
| SCD2 dimension | Compact, explicit history, point-in-time joins | Logic complexity, late changes are painful |
| Daily full snapshots (`dim_customer_daily`) | Trivial logic, easy point-in-time | Storage grows linearly (fine with columnar compression for small dims), only daily granularity |
| Table time travel (Delta/Iceberg) | Free | Retention-limited (VACUUM), not a modelling tool. Use for recovery/audit, not business history |

## 7. Interview questions

<details><summary>When would you use SCD Type 4 instead of SCD Type 2?</summary>

Use SCD Type 4 when a large dimension has rapidly changing attributes (e.g., credit score band, loyalty tier) and most queries only need the current state. Keeping a compact 1-row-per-entity current table makes everyday joins fast, while a separate history table preserves full `[valid_from, valid_to)` history for audit and point-in-time analysis. The trade-off is maintaining two tables atomically on every load.
</details>

<details><summary>How do you backfill an SCD Type 2 dimension when historical records arrive late or a bug is fixed?</summary>

Two approaches: (1) **Full shadow rebuild (preferred when Bronze history exists):** union all ordered Bronze snapshots/CDC events, collapse consecutive unchanged rows using `LAG(row_hash)`, compute `[valid_from, valid_to)` with `LEAD(effective_ts)`, generate deterministic surrogate keys `hash(natural_key, valid_from)`, validate zero overlaps/gaps and exactly one `is_current=true` per key, and atomically swap. (2) **Targeted key-scoped rebuild (for huge tables with few affected keys):** pull existing versions + late rows for only the affected keys, recompute their timeline with the same `LAG`/`LEAD` logic, replace those keys in a single ACID transaction, and re-key affected downstream fact partitions for the impacted time window.
</details>

<details><summary>Why do SCD2 dimensions need surrogate keys?</summary>

The natural key repeats across versions, so it can't be a primary key. Facts must reference a specific version, which only a surrogate (version-level) key can do. Surrogates also insulate the warehouse from source key changes and collisions across sources.
</details>

<details><summary>An analyst asks for "revenue by customer's current segment" and "revenue by segment at time of purchase". How does your model support both?</summary>

Facts store the version surrogate key (as-was via direct join). For as-is, either a type 6 `current_segment` column on every version, or type 7: join through the durable natural key to the current row (`is_current = true`), often exposed as a `dim_customer_current` view.
</details>

<details><summary>How do you make SCD2 loads idempotent?</summary>

Compare a hash of tracked attributes with the current version; insert a new version only when it differs; derive valid_from from source effective time (not load time) so re-runs produce the same rows; deterministic surrogate keys (hash of natural key + valid_from).
</details>
