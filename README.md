## Lab 03 Completion Summary

### 1. Incremental Ingestion, Policy & Atomic Replacement
- **Unit Tests:** All 9 policy unit tests in `tests/` passed.
- **Monthly Loads & Backfill (`2024-01` to `2024-03`):**
  - Initial loads ingested `2024-01` (3 accepted rows, `$60.00` fare), `2024-02` (2 rows, `$40.00` fare), and `2024-03` (2 rows, `$30.00` fare), with unchanged reruns cleanly skipped (`SKIP`) via SHA-256 checksum tracking in `meta.loaded_files`.
  - **Atomic Failure & Correction:** Simulated a mid-transaction failure (`--fail-after-delete`) on `2024-01`; PostgreSQL rolled back cleanly without losing existing rows while logging the `RuntimeError` in `meta.ingestion_failures`. Re-running without failure replaced `2024-01` (`REPLACE`, 2 rows, `$33.00` fare).
- **Final Reconciled Totals (`raw.yellow_taxi_trips`):** `6` trips and `$103.00` total fare across Jan–Mar 2024 (`0` discrepancy rows between actual table counts and `meta.loaded_files`).

### 2. dbt Transformations & Reconciliation
- `dbt debug` and `dbt build` passed with `0` errors against `nyc_taxi_lab03`.
- Reconciled counts and fare totals across `raw.yellow_taxi_trips`, `analytics_core.fct_trips`, and `analytics_marts.daily_taxi_report`: `6` trips and `$103.00` total fare, with unknown zone `999` mapped to `Unknown`.

### 3. Change Data Capture (CDC) Demo
- Implemented transactional event replay with row-level checkpoint locking (`FOR UPDATE`) in `sql/cdc_demo/apply.sql`.
- Verified rollback safety (leaving `last_event_id = 3` untouched on `ROLLBACK`) and idempotent replay (`last_event_id = 6` after applying inserts, update, and delete).
- Confirmed exact synchronization between `cdc_demo.source_customers` and `cdc_demo.target_customers` (`0` rows returned in both `EXCEPT` queries; final target rows: `101 Colombo`, `102 Matara`, `104 Negombo`).