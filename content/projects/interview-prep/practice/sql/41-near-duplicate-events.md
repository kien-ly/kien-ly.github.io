---
title: "Remove Near-Duplicate Events Within 5 Seconds"
description: "Deduplicate double-fired client events: drop an event if the same user sent the same event type less than 5 seconds after the last kept one."
url: "/interview-prep/practice/sql/41-near-duplicate-events/"
hiddenInHomeList: true
showToc: true
difficulty: "hard"
weight: 41
---

# Remove Near-Duplicate Events Within 5 Seconds

**Difficulty:** Hard · **Topics:** deduplication, lag, event-time · **Asked at:** Segment, Amplitude, Meta, Snowflake

## Problem

Mobile clients sometimes fire the same event twice. Treat an event as a duplicate if the **same user** sent the **same event type** less than **5 seconds** after the **previous event of that type** (chained: a burst of clicks 2 s apart collapses into one). Return the kept events `event_id, user_id, event_type, ts`, ordered by event_id.

## Schema and sample data

```sql schema
CREATE TABLE events (event_id INTEGER, user_id INTEGER, event_type TEXT, ts TEXT);
INSERT INTO events VALUES
(1,1,'click','2026-05-01 10:00:00'),(2,1,'click','2026-05-01 10:00:02'),(3,1,'click','2026-05-01 10:00:04'),
(4,1,'click','2026-05-01 10:00:11'),(5,1,'view','2026-05-01 10:00:01'),(6,2,'click','2026-05-01 10:00:03'),
(7,2,'click','2026-05-01 10:00:08'),(8,2,'click','2026-05-01 10:00:12');
```

**ANSI SQL Standard Schema**

```sql
CREATE TABLE events (
  event_id INTEGER PRIMARY KEY,
  user_id INTEGER,
  event_type VARCHAR(50),
  ts TIMESTAMP
);

INSERT INTO events (event_id, user_id, event_type, ts) VALUES
  (1, 1, 'click', TIMESTAMP '2026-05-01 10:00:00'),
  (2, 1, 'click', TIMESTAMP '2026-05-01 10:00:02'),
  (3, 1, 'click', TIMESTAMP '2026-05-01 10:00:04'),
  (4, 1, 'click', TIMESTAMP '2026-05-01 10:00:11'),
  (5, 1, 'view',  TIMESTAMP '2026-05-01 10:00:01'),
  (6, 2, 'click', TIMESTAMP '2026-05-01 10:00:03'),
  (7, 2, 'click', TIMESTAMP '2026-05-01 10:00:08'),
  (8, 2, 'click', TIMESTAMP '2026-05-01 10:00:12');
```

## Expected output

<!-- expected:start -->
| event_id | user_id | event_type | ts |
|---|---|---|---|
| 1 | 1 | click | 2026-05-01 10:00:00 |
| 4 | 1 | click | 2026-05-01 10:00:11 |
| 5 | 1 | view | 2026-05-01 10:00:01 |
| 6 | 2 | click | 2026-05-01 10:00:03 |
| 7 | 2 | click | 2026-05-01 10:00:08 |
<!-- expected:end -->

## Hints

<details><summary>Hint 1</summary>

Compare each event with the previous event of the same (user, type) using LAG.

</details>

<details><summary>Hint 2</summary>

"Chained" bursts mean you compare with the previous event, not with the first kept event of the burst. This keeps it a simple LAG.

</details>

## Solution

```sql solution
WITH g AS (
  SELECT *,
         ROUND((julianday(ts) - julianday(LAG(ts) OVER (PARTITION BY user_id, event_type ORDER BY ts, event_id))) * 86400) AS gap_s
  FROM events
)
SELECT event_id, user_id, event_type, ts
FROM g
WHERE gap_s IS NULL OR gap_s >= 5
ORDER BY event_id;
```

**ANSI SQL Standard**

```sql
WITH lagged AS (
  SELECT event_id,
         user_id,
         event_type,
         ts,
         LAG(ts) OVER (
           PARTITION BY user_id, event_type
           ORDER BY ts ASC, event_id ASC
         ) AS prev_ts
  FROM events
)
SELECT event_id,
       user_id,
       event_type,
       ts
FROM lagged
WHERE prev_ts IS NULL
   OR ts >= prev_ts + INTERVAL '5' SECOND
ORDER BY event_id;
```

## Explanation

Events 1–3 are 2 s apart → only 1 is kept; event 4 is 7 s after event 3 → kept. User 2: 7 is exactly 5 s after 6 → kept (strict "< 5 s" rule); 8 is 4 s after 7 → dropped.

**Clarify the semantics:** "chained" (compare with the previous event) versus "windowed from the first kept event" (compare with the last *kept* event). The second can't be expressed with LAG alone because whether an event is kept depends on earlier decisions; it needs recursion or procedural/stateful processing. In streaming, prefer deduplicating on a client-generated `event_id` (exact) and use time-based dedup only when no id exists.

---

## Non-Chained Case (Compare Against Last Kept Event)

In the **non-chained** (fixed cooldown / debounce) variant, an event is treated as a duplicate if the **same user** sent the **same event type** less than **5 seconds** after the **last *kept* event** of that type — rather than comparing against dropped duplicates in between.

### Why Chained vs Non-Chained Differ

Consider User 1 firing clicks every 2–3 seconds (`10:00:00`, `:02`, `:04`, `:06`, `:09`, `:11`):

| event_id | ts | Chained (`LAG` prev raw event) | Non-Chained (vs `last_kept_ts`) |
|---|---|---|---|
| 1 | `10:00:00` | **Keep** (first event) | **Keep** (`last_kept = 10:00:00`) |
| 2 | `10:00:02` | Drop (+2 s from `:00` < 5 s) | Drop (+2 s from `:00` < 5 s) |
| 3 | `10:00:04` | Drop (+2 s from `:02` < 5 s) | Drop (+4 s from `:00` < 5 s) |
| 4 | `10:00:06` | Drop (+2 s from `:04` < 5 s) | **Keep** (+6 s from `:00` ≥ 5 s → `last_kept = 10:00:06`) |
| 5 | `10:00:09` | Drop (+3 s from `:06` < 5 s) | Drop (+3 s from `:06` < 5 s) |
| 6 | `10:00:11` | Drop (+2 s from `:09` < 5 s) | **Keep** (+5 s from `:06` ≥ 5 s → `last_kept = 10:00:11`) |

### Schema and sample data (Non-Chained)

```sql
CREATE TABLE events (event_id INTEGER, user_id INTEGER, event_type TEXT, ts TEXT);
INSERT INTO events VALUES
(1,1,'click','2026-05-01 10:00:00'),(2,1,'click','2026-05-01 10:00:02'),(3,1,'click','2026-05-01 10:00:04'),
(4,1,'click','2026-05-01 10:00:06'),(5,1,'click','2026-05-01 10:00:09'),(6,1,'click','2026-05-01 10:00:11'),
(7,1,'view','2026-05-01 10:00:01'),(8,2,'click','2026-05-01 10:00:03'),
(9,2,'click','2026-05-01 10:00:08'),(10,2,'click','2026-05-01 10:00:12');
```

**ANSI SQL Standard Schema**

```sql
CREATE TABLE events (
  event_id INTEGER PRIMARY KEY,
  user_id INTEGER,
  event_type VARCHAR(50),
  ts TIMESTAMP
);

INSERT INTO events (event_id, user_id, event_type, ts) VALUES
  (1,  1, 'click', TIMESTAMP '2026-05-01 10:00:00'),
  (2,  1, 'click', TIMESTAMP '2026-05-01 10:00:02'),
  (3,  1, 'click', TIMESTAMP '2026-05-01 10:00:04'),
  (4,  1, 'click', TIMESTAMP '2026-05-01 10:00:06'),
  (5,  1, 'click', TIMESTAMP '2026-05-01 10:00:09'),
  (6,  1, 'click', TIMESTAMP '2026-05-01 10:00:11'),
  (7,  1, 'view',  TIMESTAMP '2026-05-01 10:00:01'),
  (8,  2, 'click', TIMESTAMP '2026-05-01 10:00:03'),
  (9,  2, 'click', TIMESTAMP '2026-05-01 10:00:08'),
  (10, 2, 'click', TIMESTAMP '2026-05-01 10:00:12');
```

### Expected output (Non-Chained)

| event_id | user_id | event_type | ts |
|---|---|---|---|
| 1 | 1 | click | 2026-05-01 10:00:00 |
| 4 | 1 | click | 2026-05-01 10:00:06 |
| 6 | 1 | click | 2026-05-01 10:00:11 |
| 7 | 1 | view | 2026-05-01 10:00:01 |
| 8 | 2 | click | 2026-05-01 10:00:03 |
| 9 | 2 | click | 2026-05-01 10:00:08 |

## Solution (Non-Chained)

```sql
WITH RECURSIVE numbered AS (
  SELECT event_id, user_id, event_type, ts,
         ROW_NUMBER() OVER (PARTITION BY user_id, event_type ORDER BY ts, event_id) AS rn
  FROM events
),
walk(event_id, user_id, event_type, ts, rn, last_kept_ts, is_kept) AS (
  SELECT event_id, user_id, event_type, ts, rn, ts, 1
  FROM numbered
  WHERE rn = 1
  UNION ALL
  SELECT n.event_id, n.user_id, n.event_type, n.ts, n.rn,
         CASE
           WHEN ROUND((julianday(n.ts) - julianday(w.last_kept_ts)) * 86400) >= 5 THEN n.ts
           ELSE w.last_kept_ts
         END,
         CASE
           WHEN ROUND((julianday(n.ts) - julianday(w.last_kept_ts)) * 86400) >= 5 THEN 1
           ELSE 0
         END
  FROM walk w
  JOIN numbered n
    ON n.user_id = w.user_id
   AND n.event_type = w.event_type
   AND n.rn = w.rn + 1
)
SELECT event_id, user_id, event_type, ts
FROM walk
WHERE is_kept = 1
ORDER BY event_id;
```

**ANSI SQL Standard**

```sql
-- Approach 1: ANSI SQL:1999 Recursive CTE carrying last_kept_ts state row by row
WITH RECURSIVE numbered AS (
  SELECT event_id,
         user_id,
         event_type,
         ts,
         ROW_NUMBER() OVER (
           PARTITION BY user_id, event_type
           ORDER BY ts ASC, event_id ASC
         ) AS rn
  FROM events
),
walk (event_id, user_id, event_type, ts, rn, last_kept_ts, is_kept) AS (
  SELECT event_id,
         user_id,
         event_type,
         ts,
         rn,
         ts,
         1
  FROM numbered
  WHERE rn = 1
  UNION ALL
  SELECT n.event_id,
         n.user_id,
         n.event_type,
         n.ts,
         n.rn,
         CASE
           WHEN n.ts >= w.last_kept_ts + INTERVAL '5' SECOND THEN n.ts
           ELSE w.last_kept_ts
         END,
         CASE
           WHEN n.ts >= w.last_kept_ts + INTERVAL '5' SECOND THEN 1
           ELSE 0
         END
  FROM walk AS w
  INNER JOIN numbered AS n
    ON n.user_id = w.user_id
   AND n.event_type = w.event_type
   AND n.rn = w.rn + 1
)
SELECT event_id,
       user_id,
       event_type,
       ts
FROM walk
WHERE is_kept = 1
ORDER BY event_id;

-- Approach 2: ANSI SQL:2016 Row Pattern Recognition (MATCH_RECOGNIZE — single-pass O(N))
SELECT event_id,
       user_id,
       event_type,
       ts
FROM events
MATCH_RECOGNIZE (
  PARTITION BY user_id, event_type
  ORDER BY ts ASC, event_id ASC
  MEASURES
    FIRST(kept.event_id) AS event_id,
    FIRST(kept.ts)       AS ts
  ONE ROW PER MATCH
  AFTER MATCH SKIP PAST LAST ROW
  PATTERN (kept dup*)
  DEFINE
    dup AS dup.ts < FIRST(kept.ts) + INTERVAL '5' SECOND
)
ORDER BY event_id;
```

## Explanation (Non-Chained)

- **Why `LAG` is not enough:** Whether row $k$ is kept depends on whether row $k - 1$ was kept or dropped (`last_kept_ts`), forming a stateful recurrence that plain window functions cannot express.
- **How `WITH RECURSIVE` works:** First, `numbered` indexes events `1..N` within each `(user_id, event_type)` partition. The anchor selects `rn = 1` as kept (`last_kept_ts = ts`), and each recursive step joins `rn + 1`: if `n.ts >= w.last_kept_ts + INTERVAL '5' SECOND`, the event is kept and advances `last_kept_ts`; otherwise it is marked `is_kept = 0` and carries the previous `last_kept_ts` unchanged.
- **At scale:** Recursive CTEs execute `max(N)` sequential iterations (fine for short user sessions, expensive for power users with thousands of events). Engines supporting **ISO/ANSI SQL:2016 `MATCH_RECOGNIZE`** (Snowflake, Trino, Flink SQL, Oracle) evaluate `PATTERN (kept dup*)` in a single streaming pass; in Spark/Flink pipelines, use stateful processing (`flatMapGroupsWithState` / `KeyedProcessFunction` storing `lastKeptTs` per key).
