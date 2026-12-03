---
title: "Model a Healthcare Clinical & Claims Lakehouse Domain"
description: "Design a HIPAA-compliant healthcare data model covering patients, providers, clinical encounters, multi-diagnosis ICD-10 bridges, insurance claims adjustments, SCD2 coverage history, and Medallion + PHI layer separation."
url: "/interview-prep/practice/data-modeling/11-healthcare-clinical-claims/"
hiddenInHomeList: true
showToc: true
difficulty: "hard"
weight: 11
---

# Model a Healthcare Clinical & Claims Domain

## Prompt

"Design the analytical data model and lakehouse layers for a healthcare provider network & payer platform. We receive EHR (Electronic Health Record) clinical encounters, multi-code diagnoses, prescriptions, and insurance claims/adjudications that can be adjusted or denied weeks later. The model must support clinical analytics, claims reimbursement reporting, and strict HIPAA PHI governance."

---

## 1. Business Questions to Support

1. **Readmission rate:** What percentage of inpatient discharges are readmitted within 30 days, sliced by primary diagnosis and facility?
2. **Claims & revenue cycle:** What is total billed vs allowed vs paid amount by payer plan **as of the date of service**, including late claim adjustments and denials?
3. **Diagnosis comorbidity:** What is the average encounter cost for encounters carrying ICD-10 code `E11.9` (Type 2 Diabetes) as *any* diagnosis (primary or secondary)?
4. **Provider utilization:** How many unique patients and encounters did each provider handle per month, broken down by specialty at the time of the encounter?
5. **HIPAA compliance:** Analysts need to slice outcomes by age band and ZIP-3 region without seeing direct PHI (patient name, SSN, DOB, MRN), while care-coordination teams need unmasked views for assigned facilities only.

---

## 2. Layer Separation (Medallion + HIPAA PHI Isolation)

Healthcare domains require **architectural separation of PHI** rather than ad-hoc column filtering:

```mermaid
flowchart LR
    EHR["EHR / HL7 / FHIR<br/>(Encounters, Labs, Dx)"] --> BR
    CLM["EDI X12 837/835<br/>(Claims & Remittances)"] --> BR
    ELIG["Payer Eligibility<br/>(Member Coverage)"] --> BR

    BR[("Bronze (Restricted)<br/>Raw immutable files + PHI<br/>No human analyst access")] --> SLV[("Silver (Conformed + PHI Vault)<br/>De-duped entities, SCD2 history<br/>PHI isolated in dim_patient_phi")]
    SLV --> GLD[("Gold (De-Identified Star Schema)<br/>Surrogate patient_key, age_band, zip3<br/>fct_encounters, fct_claim_lines")]
    GLD --> SEC["Serving Layer (Unity Catalog)<br/>Row filters by facility + Column masks<br/>Metric views & BI / AI Chatbot"]
```

- **Bronze:** Raw FHIR JSON / HL7 / X12 EDI payloads stored as-is with ingestion metadata (`_source_system`, `_ingested_at`, `_file_path`) in a restricted catalog with dedicated KMS encryption.
- **Silver:** Cleansed, deduplicated clinical and claims entities with **PHI split vertically**: direct identifiers (`mrn`, `full_name`, `dob`, `ssn`, `address`) stay in `silver.patient_phi_vault`, while clinical tables reference only a deterministic pseudonymous `patient_token`.
- **Gold:** Conformed Kimball Star Schema containing **zero direct PHI** (only `age_band`, `gender`, `zip3`, `payer_plan_key`) so analysts and BI dashboards operate safely by default. Authorized clinical users join or query masked views governed by Unity Catalog RBAC + Row Filters.

---

## 3. Processes and Grains

| Fact Table | Type | Declared Grain | Why this grain? |
|---|---|---|---|
| **`fct_encounters`** | Accumulating snapshot / Transaction | **1 row per clinical encounter** (visit/admission) | Tracks admission → discharge → coding milestones, length of stay, and 30-day readmission flags |
| **`fct_claim_lines`** | Transaction (append + adjustment ledger) | **1 row per claim service line version / ledger event** | Claims are adjudicated, partially paid, denied, and adjusted weeks later; ledger events preserve full financial auditability while allowing net sums |
| **`bridge_encounter_diagnosis`** | Bridge table (M:N) | **1 row per (encounter_key, diagnosis_key, diagnosis_rank)** | One encounter has 1 primary + N secondary ICD-10 diagnoses; `diagnosis_rank = 1` cleanly separates primary-only vs any-diagnosis queries |

---

## 4. Dimensional Model (ERD)

```mermaid
erDiagram
    DIM_DATE ||--o{ FCT_ENCOUNTERS : "admit_date / discharge_date"
    DIM_PATIENT ||--o{ FCT_ENCOUNTERS : "patient_key (SCD2)"
    DIM_PROVIDER ||--o{ FCT_ENCOUNTERS : "attending_provider_key (SCD2)"
    DIM_FACILITY ||--o{ FCT_ENCOUNTERS : "facility_key"
    DIM_PAYER_PLAN ||--o{ FCT_ENCOUNTERS : "payer_plan_key"

    FCT_ENCOUNTERS ||--o{ BRIDGE_ENCOUNTER_DIAGNOSIS : "encounter_key"
    DIM_DIAGNOSIS ||--o{ BRIDGE_ENCOUNTER_DIAGNOSIS : "diagnosis_key"

    FCT_ENCOUNTERS ||--o{ FCT_CLAIM_LINES : "encounter_key"
    DIM_PROCEDURE ||--o{ FCT_CLAIM_LINES : "cpt_procedure_key"
    DIM_PAYER_PLAN ||--o{ FCT_CLAIM_LINES : "payer_plan_key"
    DIM_DATE ||--o{ FCT_CLAIM_LINES : "service_date / adjudicated_date"

    DIM_PATIENT {
        bigint patient_key PK "SCD2 surrogate"
        string patient_token "pseudonymous durable key"
        string age_band
        string gender
        string zip3
        string coverage_tier
        date valid_from
        date valid_to
        boolean is_current
    }
    DIM_PROVIDER {
        bigint provider_key PK "SCD2 surrogate"
        string npi_id "natural key"
        string specialty
        string primary_facility_id
        date valid_from
        date valid_to
        boolean is_current
    }
    DIM_DIAGNOSIS {
        bigint diagnosis_key PK
        string icd10_code
        string diagnosis_group
        boolean is_chronic
    }
    FCT_ENCOUNTERS {
        bigint encounter_key PK
        string encounter_id "degenerate dim"
        bigint patient_key FK
        bigint attending_provider_key FK
        bigint facility_key FK
        bigint payer_plan_key FK
        int admit_date_key FK
        int discharge_date_key FK
        string encounter_type "INPATIENT/OUTPATIENT/ER"
        int length_of_stay_days
        boolean is_30d_readmission
    }
    BRIDGE_ENCOUNTER_DIAGNOSIS {
        bigint encounter_key FK
        bigint diagnosis_key FK
        int diagnosis_rank "1 = primary"
        decimal weight_factor "1.0 for primary or 1/N allocated"
    }
    FCT_CLAIM_LINES {
        bigint claim_line_event_key PK
        string claim_id "degenerate dim"
        int line_number
        bigint encounter_key FK
        bigint cpt_procedure_key FK
        bigint payer_plan_key FK
        int service_date_key FK
        int adjudicated_date_key FK
        string claim_status "SUBMITTED/PAID/DENIED/ADJUSTED"
        decimal billed_amount_delta
        decimal allowed_amount_delta
        decimal paid_amount_delta
    }
```

---

## 5. Key Design Decisions

1. **SCD Type 2 on `dim_patient` (coverage/demographics) and `dim_provider` (specialty/affiliation):** If a patient switches insurance tiers or a doctor changes facilities mid-year, historical encounters and claims must still attribute to the plan/facility valid **on the date of service** (`service_ts >= valid_from AND service_ts < valid_to`).
2. **SCD Type 4 option for volatile clinical risk scores:** If patient risk scores (`HCC_score`, `readmission_risk_tier`) recompute daily from ML models, store them in a separate **history table / periodic snapshot** rather than exploding `dim_patient` with 365 versions per patient per year.
3. **Accounting ledger pattern for late-arriving claim adjustments:** Never overwrite a paid claim in place (breaks finance close reproducibility). Record adjustments as delta rows (`paid_amount_delta`) tied to `adjudicated_date_key` alongside `service_date_key` (role-playing `dim_date`). Summing `paid_amount_delta` gives current net paid, while filtering `adjudicated_date <= month_end` reproduces prior financial closes exactly.
4. **Preventing double counting with `bridge_encounter_diagnosis`:** Joining `fct_encounters` to `bridge_encounter_diagnosis` fans out rows when an encounter has 6 diagnoses.
   - For **primary diagnosis** rollups (additive revenue/cost), filter `WHERE diagnosis_rank = 1`.
   - For **any-diagnosis comorbidity** analysis, aggregate with `COUNT(DISTINCT encounter_key)` or semi-join (`WHERE EXISTS (...)`) before summing encounter costs.
5. **Vertical PHI separation + Unity Catalog governance:** Direct identifiers live only in `silver.patient_phi_vault` with strict `pii-approved` group access, column masks (`SET MASK`), and facility-based row filters (`SET ROW FILTER`).

---

## 6. Validate With SQL

### Q1: 30-day Inpatient Readmission Rate by Primary Diagnosis
```sql
SELECT
  d.icd10_code,
  d.diagnosis_group,
  COUNT(*) AS total_inpatient_discharges,
  SUM(CASE WHEN e.is_30d_readmission THEN 1 ELSE 0 END) AS readmissions,
  ROUND(100.0 * SUM(CASE WHEN e.is_30d_readmission THEN 1 ELSE 0 END) / COUNT(*), 2) AS readmission_rate_pct
FROM gold.fct_encounters e
JOIN gold.bridge_encounter_diagnosis b
  ON e.encounter_key = b.encounter_key AND b.diagnosis_rank = 1   -- primary only: prevents fan-out!
JOIN gold.dim_diagnosis d
  ON b.diagnosis_key = d.diagnosis_key
WHERE e.encounter_type = 'INPATIENT'
  AND e.discharge_date_key BETWEEN 20260101 AND 20260331
GROUP BY d.icd10_code, d.diagnosis_group
ORDER BY total_inpatient_discharges DESC;
```

### Q2: Average Claim Paid Amount for Encounters with Diabetes (`E11.9`) as Any Diagnosis (No Double Counting)
```sql
WITH diabetes_encounters AS (
  SELECT DISTINCT b.encounter_key
  FROM gold.bridge_encounter_diagnosis b
  JOIN gold.dim_diagnosis d ON b.diagnosis_key = d.diagnosis_key
  WHERE d.icd10_code = 'E11.9'
),
encounter_paid AS (
  SELECT c.encounter_key, SUM(c.paid_amount_delta) AS net_paid
  FROM gold.fct_claim_lines c
  JOIN diabetes_encounters de ON c.encounter_key = de.encounter_key
  GROUP BY c.encounter_key
)
SELECT COUNT(*) AS encounters, ROUND(AVG(net_paid), 2) AS avg_net_paid_usd
FROM encounter_paid;
```

---

## 7. Trade-Offs & Follow-Ups

<details><summary>A claim arrives for an encounter whose EHR record hasn't landed yet (late-arriving clinical data). How do you handle it?</summary>

Don't drop the claim! Insert an **inferred/stub row** in `fct_encounters` (or map `encounter_key` via deterministic hash of `encounter_id` with `is_inferred = true`) so financial claims reporting remains complete, then backfill the encounter attributes via idempotent `MERGE` once the EHR feed arrives. Alert if inferred-encounter rate exceeds threshold.
</details>

<details><summary>An insurance eligibility correction arrives 60 days late for a patient's SCD2 coverage history. What happens?</summary>

Perform a key-scoped **SCD Type 2 backfill** on `dim_patient` (split the affected `[valid_from, valid_to)` interval, verify zero gaps/overlaps), then re-key only the impacted `fct_encounters` and `fct_claim_lines` rows for that patient within the backdated window (or document whether prior closed accounting periods remain frozen while adjustments post as ledger deltas).
</details>

---

## Self-Assessment Rubric

- [ ] Clearly separates Bronze (raw PHI) → Silver (conformed + PHI vault) → Gold (de-identified star schema)
- [ ] Declares distinct grains for encounters vs claim lines (never mixes claim lines into encounter table)
- [ ] Models multi-diagnosis M:N with a ranked bridge table and avoids fan-out double counting in SQL
- [ ] Uses SCD Type 2 for point-in-time patient coverage and provider affiliation (and identifies SCD4 for daily volatile scores)
- [ ] Handles late claim adjustments with an auditable accounting ledger / delta pattern + role-playing `dim_date`
- [ ] Addresses HIPAA PHI minimization, masking, and facility-level row filters
