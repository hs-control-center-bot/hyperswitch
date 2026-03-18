# Improve Smart Retry Analytics (Issue #4407)

## TL;DR

> **Quick Summary**: Add normalized error analytics using `standardised_code` (Part 1) and precomputed recovery tracking with `recovered_from_*` columns (Part 2) to the HyperSwitch backend analytics pipeline. This spans ClickHouse schema migrations, Kafka event updates, router-level recovery attribution, analytics API model extensions, and 8 new metric implementations.
> 
> **Deliverables**:
> - `standardised_code` exposed as top-level ClickHouse column + analytics dimension/filter
> - `recovered_from_*` columns in PostgreSQL, Kafka, and ClickHouse for recovery tracking
> - Router logic to populate recovery attribution from previous failed attempt during retry
> - 2 new Part 1 metrics (StandardisedCodeDistribution, RetryEffectivenessPerCode) + dimension enabling 5 more
> - 6 new Part 2 metrics (RecoveryRate, ConnectorRecoveryMatrix, BestRecoveryConnector, RecoveryRateByConnector, RevenueRecovered, RevenueRecoveredByCode)
> 
> **Estimated Effort**: Large
> **Parallel Execution**: YES - 6 waves
> **Critical Path**: ClickHouse schema → Kafka events → Router recovery logic → Analytics API models → Metric implementations → Verification

---

## Context

### Original Request
GitHub Issue [#4407](https://github.com/juspay/hyperswitch-control-center/issues/4407): Improve Smart Retry Analytics with two major parts:
1. **Part 1**: Create new metrics using `standardised_code` (normalized error buckets) instead of raw connector-specific error strings
2. **Part 2**: Create recovery tracking metrics using precomputed `recovered_from_*` columns that enable correlation between failed and successful retry attempts

### Interview Summary
**Key Discussions**:
- **Scope**: Backend only — no frontend control center UI changes
- **Coverage**: All 13 metrics from the issue
- **Recovery Data**: Include router-level changes to populate `recovered_from_*` at write time
- **Test Strategy**: No unit tests (matches zero-test analytics crate convention); agent-executed QA scenarios for all tasks

**Research Findings**:
- `StandardisedCode` enum exists with 40+ variants in `common_enums`; populated via GSM lookup
- `standardised_code` is currently only in `error_details` JSONB (not a top-level ClickHouse column) — this is the Part 1 blocker
- NO `recovered_from_*` columns exist anywhere — entirely new infrastructure needed for Part 2
- Existing retry metrics (`TotalSmartRetries`, `SuccessfulSmartRetries`, `SmartRetriedAmount`) filter by `attempt_count > 1`
- `FailureReasons` metric is the template for Part 1 distribution metrics
- Analytics crate has zero test coverage

### Metis Review
**Identified Gaps** (addressed):
- **Recovery attribution semantics**: Frozen as "immediate predecessor" per issue's explicit "Previous attempt" specification
- **NULL/unmapped standardised_code**: Exposed as NULL in analytics; queries use `IS NOT NULL` filters where needed. Frontend can bucket as "Unknown"
- **Historical backfill**: New data only — existing rows will have NULL in new columns. Forward-looking metrics only
- **Step-up/3DS flows**: Not distinguished from smart retries in analytics queries (same attempt_count mechanism)
- **Revenue currency**: Stored payment currency only (no normalized currency conversion)
- **Manual vs automatic retries**: Both counted — `recovered_from_*` populated for all retry attempts regardless of trigger
- **Cross-crate regression risk**: Atomic commits per pipeline stage with end-to-end QA checkpoints

---

## Work Objectives

### Core Objective
Extend the HyperSwitch analytics pipeline to support normalized error categorization via `standardised_code` and recovery attribution via `recovered_from_*` columns, enabling merchants to understand failure patterns, retry effectiveness, and revenue recovery across connectors.

### Concrete Deliverables
- ClickHouse schema migrations adding `standardised_code` + 4 `recovered_from_*` columns to `payment_attempts` and `sessionizer_payment_attempts`
- PostgreSQL diesel model + migration for `recovered_from_*` fields on `PaymentAttempt`
- Kafka `payment_attempt_event` updated with `standardised_code` + `recovered_from_*` fields
- Router retry flow modified to look up previous attempt errors and populate `recovered_from_*`
- `StandardisedCode` added as `PaymentDimension` + `PaymentFilter` in analytics API models
- `recovered_from_*` fields added as dimensions/filters for recovery metrics
- 2 new Part 1 metric implementations + 6 new Part 2 metric implementations
- All accumulator, core.rs, and type registration changes

### Definition of Done
- [ ] `cargo check` passes across all affected crates
- [ ] `cargo clippy` has no new warnings
- [ ] ClickHouse schema files updated in `crates/analytics/docs/clickhouse/scripts/`
- [ ] All new metrics return data when queried via analytics API with seeded test data
- [ ] Recovery attribution correctly links retry success to previous attempt failure

### Must Have
- `standardised_code` as first-class ClickHouse column (not extracted from JSONB at query time)
- `recovered_from_*` populated at write time in router (no ClickHouse JOINs)
- All 13 metrics from the issue accessible via analytics API
- Backward compatibility: existing analytics endpoints must not regress

### Must NOT Have (Guardrails)
- NO frontend/control center UI changes
- NO GSM redesign or connector mapping quality changes
- NO generic retry-chain framework or broad analytics refactor
- NO historical backfill logic — new data only
- NO currency normalization for revenue metrics
- NO changes to existing metric semantics or query behavior
- NO broad analytics test framework — match existing zero-test convention
- NO abstract "retry chain" data model — only immediate predecessor tracking

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed. No exceptions.

### Test Decision
- **Infrastructure exists**: NO (analytics crate has zero tests)
- **Automated tests**: None (match existing convention)
- **Framework**: N/A

### QA Policy
Every task MUST include agent-executed QA scenarios.
Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

- **Schema/Migration**: Use Bash — run `cargo check`, verify SQL files parse, check diesel model compiles
- **Data Pipeline**: Use Bash — verify Kafka event struct serialization, verify ClickHouse column exists
- **Router Logic**: Use Bash — `cargo check` + `cargo clippy` on router crate
- **Analytics Metrics**: Use Bash (curl) — POST to analytics API endpoint, assert response fields
- **Integration**: Use Bash — seed data, run analytics query, verify expected metric values

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Schema Foundation — 3 parallel tasks):
├── Task 1: ClickHouse migration: standardised_code column [quick]
├── Task 2: ClickHouse migration: recovered_from_* columns [quick]
└── Task 3: PostgreSQL diesel model + migration: recovered_from_* fields [unspecified-high]

Wave 2 (Data Pipeline — 3 parallel tasks, depends Wave 1):
├── Task 4: Kafka event: add standardised_code extraction (depends: 1) [quick]
├── Task 5: Kafka event: add recovered_from_* fields (depends: 2, 3) [quick]
└── Task 6: Router: populate recovered_from_* during retry flow (depends: 3) [deep]

Wave 3 (Analytics API Models — 2 parallel tasks, depends Wave 2):
├── Task 7: Add StandardisedCode dimension + filter + types (depends: 4) [unspecified-high]
└── Task 8: Add recovered_from_* dimensions + filters + types (depends: 5) [unspecified-high]

Wave 4 (Part 1 Metrics — 2 parallel tasks, depends Task 7):
├── Task 9: StandardisedCodeDistribution metric (depends: 7) [unspecified-high]
└── Task 10: RetryEffectivenessPerCode metric (depends: 7, 8) [deep]

Wave 5 (Part 2 Metrics — 6 parallel tasks, depends Task 8):
├── Task 11: RecoveryRateByCode metric (depends: 8) [unspecified-high]
├── Task 12: ConnectorRecoveryMatrix metric (depends: 8) [unspecified-high]
├── Task 13: BestRecoveryConnectorPerError metric (depends: 8) [unspecified-high]
├── Task 14: RecoveryRateByConnector metric (depends: 8) [unspecified-high]
├── Task 15: RevenueRecovered metric (depends: 8) [unspecified-high]
└── Task 16: RevenueRecoveredByCode metric (depends: 8) [unspecified-high]

Wave FINAL (Verification — 4 parallel, then user okay):
├── Task F1: Plan compliance audit (oracle)
├── Task F2: Code quality review (unspecified-high)
├── Task F3: End-to-end QA (unspecified-high)
└── Task F4: Scope fidelity check (deep)
-> Present results -> Get explicit user okay

Critical Path: Task 1 → Task 4 → Task 7 → Task 9/10 → F1-F4 → user okay
Parallel Speedup: ~65% faster than sequential
Max Concurrent: 6 (Wave 5)
```

### Dependency Matrix

| Task | Blocked By | Blocks |
|------|-----------|--------|
| 1 | — | 4, 7 |
| 2 | — | 5, 8 |
| 3 | — | 5, 6 |
| 4 | 1 | 7 |
| 5 | 2, 3 | 8 |
| 6 | 3 | 10 |
| 7 | 4 | 9, 10 |
| 8 | 5 | 10, 11-16 |
| 9 | 7 | — |
| 10 | 7, 8 | — |
| 11-16 | 8 | — |

### Agent Dispatch Summary

- **Wave 1**: **3** — T1 → `quick`, T2 → `quick`, T3 → `unspecified-high`
- **Wave 2**: **3** — T4 → `quick`, T5 → `quick`, T6 → `deep`
- **Wave 3**: **2** — T7 → `unspecified-high`, T8 → `unspecified-high`
- **Wave 4**: **2** — T9 → `unspecified-high`, T10 → `deep`
- **Wave 5**: **6** — T11-T16 → `unspecified-high`
- **FINAL**: **4** — F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`, F4 → `deep`

---

## TODOs

- [ ] 1. ClickHouse Migration: Add `standardised_code` Column

  **What to do**:
  - Add `standardised_code Nullable(String)` column to the ClickHouse `payment_attempts` table schema
  - Add the same column to the `sessionizer_payment_attempts` table schema (if separate schema file exists)
  - Follow existing column naming and type conventions from the schema files
  - Place the column near the existing error fields (`error_code`, `error_message`, `error_reason`, `unified_code`, `unified_message`)

  **Must NOT do**:
  - Do NOT modify any Rust code in this task — schema files only
  - Do NOT add `recovered_from_*` columns (that's Task 2)
  - Do NOT change existing column definitions

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single-file SQL schema change, well-defined pattern from existing columns
  - **Skills**: []
  - **Skills Evaluated but Omitted**:
    - None needed — straightforward SQL DDL

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3)
  - **Blocks**: Task 4 (Kafka standardised_code), Task 7 (analytics dimension)
  - **Blocked By**: None (can start immediately)

  **References**:

  **Pattern References**:
  - `crates/analytics/docs/clickhouse/scripts/payment_attempts.sql` — Existing ClickHouse schema with `error_code Nullable(String)`, `error_message Nullable(String)`, `error_reason Nullable(String)`, `unified_code Nullable(String)`, `unified_message Nullable(String)` columns. Add `standardised_code` in the same section following the same `Nullable(String)` type pattern.

  **API/Type References**:
  - `crates/common_enums/src/enums.rs:458` — `StandardisedCode` enum with 40+ variants (AccountClosedOrInvalid, AuthenticationFailed, InsufficientFunds, etc.). The ClickHouse column stores the string representation of these enum variants.

  **WHY Each Reference Matters**:
  - The payment_attempts.sql file shows the exact DDL syntax, column ordering convention, and Nullable pattern to follow. The standardised_code column must match the same style.
  - The StandardisedCode enum shows what values will be stored — they're PascalCase enum variant names serialized as strings.

  **Acceptance Criteria**:
  - [ ] `standardised_code Nullable(String)` column exists in payment_attempts.sql
  - [ ] Column is placed near existing error fields (after unified_message)
  - [ ] SQL file is syntactically valid

  **QA Scenarios**:

  ```
  Scenario: standardised_code column added to payment_attempts schema
    Tool: Bash (grep + syntax check)
    Preconditions: Schema file exists at crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
    Steps:
      1. grep "standardised_code" crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
      2. Verify the line contains "Nullable(String)"
      3. Run cargo check to ensure no Rust compilation issues
    Expected Result: grep finds exactly 1 match with "standardised_code Nullable(String)"
    Failure Indicators: grep returns 0 matches, or column type is wrong
    Evidence: .sisyphus/evidence/task-1-clickhouse-standardised-code.txt
  ```

  **Commit**: YES (groups with Task 2)
  - Message: `feat(analytics): add standardised_code and recovered_from columns to ClickHouse schema`
  - Files: `crates/analytics/docs/clickhouse/scripts/payment_attempts.sql`

- [ ] 2. ClickHouse Migration: Add `recovered_from_*` Columns

  **What to do**:
  - Add 4 new Nullable(String) columns to the ClickHouse `payment_attempts` table schema:
    - `recovered_from_error_code Nullable(String)`
    - `recovered_from_error_reason Nullable(String)`
    - `recovered_from_standardised_code Nullable(String)`
    - `recovered_from_connector Nullable(String)`
  - Add the same columns to `sessionizer_payment_attempts` table schema (if separate schema file exists)
  - Place these columns after the error fields section, grouped together with a comment

  **Must NOT do**:
  - Do NOT modify Rust code — schema files only
  - Do NOT add `standardised_code` column (that's Task 1)
  - Do NOT change existing column definitions

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single-file SQL schema change, 4 columns following established pattern
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3)
  - **Blocks**: Task 5 (Kafka recovered_from), Task 8 (analytics recovered_from dimensions)
  - **Blocked By**: None (can start immediately)

  **References**:

  **Pattern References**:
  - `crates/analytics/docs/clickhouse/scripts/payment_attempts.sql` — Existing schema showing column naming convention and Nullable(String) type pattern. The `recovered_from_*` columns follow the same convention.

  **WHY Each Reference Matters**:
  - The existing schema shows exactly how to add nullable string columns. The 4 new columns store error attribution from the previous failed attempt.

  **Acceptance Criteria**:
  - [ ] All 4 `recovered_from_*` columns exist in payment_attempts.sql as Nullable(String)
  - [ ] Columns are grouped together in the schema
  - [ ] SQL file is syntactically valid

  **QA Scenarios**:

  ```
  Scenario: recovered_from columns added to payment_attempts schema
    Tool: Bash (grep)
    Preconditions: Schema file exists at crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
    Steps:
      1. grep "recovered_from_error_code" crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
      2. grep "recovered_from_error_reason" crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
      3. grep "recovered_from_standardised_code" crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
      4. grep "recovered_from_connector" crates/analytics/docs/clickhouse/scripts/payment_attempts.sql
      5. Verify each line contains "Nullable(String)"
    Expected Result: All 4 grep commands find exactly 1 match each with "Nullable(String)"
    Failure Indicators: Any grep returns 0 matches or wrong column type
    Evidence: .sisyphus/evidence/task-2-clickhouse-recovered-from.txt
  ```

  **Commit**: YES (groups with Task 1)
  - Message: `feat(analytics): add standardised_code and recovered_from columns to ClickHouse schema`
  - Files: `crates/analytics/docs/clickhouse/scripts/payment_attempts.sql`

- [ ] 3. PostgreSQL Diesel Model: Add `recovered_from_*` Fields + Migration

  **What to do**:
  - Add 4 new `Option<String>` fields to the `PaymentAttempt` struct in diesel_models:
    - `recovered_from_error_code: Option<String>`
    - `recovered_from_error_reason: Option<String>`
    - `recovered_from_standardised_code: Option<String>`
    - `recovered_from_connector: Option<String>`
  - Add the same fields to `PaymentAttemptNew` (or equivalent insert struct)
  - Add the same fields to any `PaymentAttemptUpdate` struct if it exists
  - Create a diesel migration adding these 4 columns to the `payment_attempt` PostgreSQL table
  - Update the diesel schema.rs if auto-generated, or the table! macro definition
  - Ensure fields default to NULL for existing rows

  **Must NOT do**:
  - Do NOT modify router logic (that's Task 6)
  - Do NOT modify Kafka events (that's Task 5)
  - Do NOT modify analytics code
  - Do NOT add `standardised_code` to the diesel model (it already exists in error_details)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Touches multiple structs across diesel_models crate, requires migration file creation, needs careful alignment with existing field patterns
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2)
  - **Blocks**: Task 5 (Kafka recovered_from), Task 6 (Router retry logic)
  - **Blocked By**: None (can start immediately)

  **References**:

  **Pattern References**:
  - `crates/diesel_models/src/payment_attempt.rs` — Main PaymentAttempt struct. Look for existing error fields (`error_code: Option<String>`, `error_message: Option<String>`, `error_reason: Option<String>`, `unified_code: Option<String>`). Add `recovered_from_*` fields in the same style after the error fields section.
  - `crates/diesel_models/src/payment_attempt.rs` — Also contains `PaymentAttemptNew` struct (the insert struct) and any update structs. All must get the new fields.

  **API/Type References**:
  - `migrations/` directory — Contains existing diesel migrations. Create a new migration following the numbering convention with `ALTER TABLE payment_attempt ADD COLUMN recovered_from_error_code VARCHAR(255)` etc.

  **Test References**:
  - No existing tests in diesel_models for payment_attempt — follow the zero-test convention.

  **WHY Each Reference Matters**:
  - The PaymentAttempt struct shows the exact field naming convention, type pattern (Option<String>), and serde attributes needed. New fields must match exactly.
  - The migrations directory shows the migration format (timestamp + name directory with up.sql/down.sql).

  **Acceptance Criteria**:
  - [ ] `recovered_from_error_code: Option<String>` field in PaymentAttempt struct
  - [ ] `recovered_from_error_reason: Option<String>` field in PaymentAttempt struct
  - [ ] `recovered_from_standardised_code: Option<String>` field in PaymentAttempt struct
  - [ ] `recovered_from_connector: Option<String>` field in PaymentAttempt struct
  - [ ] Same fields in PaymentAttemptNew / insert struct
  - [ ] Migration file created with ALTER TABLE statements
  - [ ] `cargo check -p diesel_models` passes

  **QA Scenarios**:

  ```
  Scenario: Diesel model compiles with new recovered_from fields
    Tool: Bash
    Preconditions: Rust toolchain available, diesel_models crate exists
    Steps:
      1. Run cargo check -p diesel_models
      2. grep "recovered_from_error_code" crates/diesel_models/src/payment_attempt.rs
      3. grep "recovered_from_connector" crates/diesel_models/src/payment_attempt.rs
      4. Verify migration file exists in migrations/ directory
    Expected Result: cargo check succeeds with exit code 0; grep finds all 4 fields
    Failure Indicators: Compilation error, missing fields, missing migration
    Evidence: .sisyphus/evidence/task-3-diesel-recovered-from.txt

  Scenario: Migration SQL is valid
    Tool: Bash
    Preconditions: Migration file created
    Steps:
      1. Find the new migration directory in migrations/
      2. Read up.sql — verify it contains ALTER TABLE payment_attempt ADD COLUMN for all 4 fields
      3. Read down.sql — verify it contains ALTER TABLE payment_attempt DROP COLUMN for all 4 fields
    Expected Result: Both up.sql and down.sql exist with correct ALTER TABLE statements
    Failure Indicators: Missing migration files, wrong table name, wrong column names
    Evidence: .sisyphus/evidence/task-3-migration-sql.txt
  ```

  **Commit**: YES
  - Message: `feat(diesel): add recovered_from fields to PaymentAttempt model with migration`
  - Files: `crates/diesel_models/src/payment_attempt.rs`, `migrations/*/up.sql`, `migrations/*/down.sql`

- [ ] 4. Kafka Event: Add `standardised_code` to Payment Attempt Event

  **What to do**:
  - In the Kafka payment attempt event struct, add a `standardised_code: Option<String>` field
  - Extract `standardised_code` from the `error_details` JSONB field (specifically from `unified_details.standardised_code`) during event construction
  - Ensure the field is serialized in the Kafka event sent to the `hyperswitch-payment-attempt-events` topic
  - This enables ClickHouse to ingest `standardised_code` as a top-level column instead of requiring JSONB extraction at query time

  **Must NOT do**:
  - Do NOT modify ClickHouse schema (that's Task 1)
  - Do NOT add `recovered_from_*` fields (that's Task 5)
  - Do NOT modify analytics query code

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single file change — add field to event struct and extract from existing data
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 5, 6)
  - **Blocks**: Task 7 (analytics standardised_code dimension)
  - **Blocked By**: Task 1 (ClickHouse schema must have the column)

  **References**:

  **Pattern References**:
  - `crates/router/src/services/kafka/payment_attempt_event.rs` — Kafka event struct. Already includes `error_code`, `error_message`, `error_reason`, `unified_code`, `unified_message`. Add `standardised_code` following the same pattern.

  **API/Type References**:
  - `crates/diesel_models/src/payment_attempt.rs` — PaymentAttempt struct with `error_details: Option<ErrorDetails>`. The `ErrorDetails` struct contains `unified_details` which has `standardised_code`. This is the source for extraction.
  - `crates/common_enums/src/enums.rs:458` — `StandardisedCode` enum. Convert to string using `.to_string()` or serde serialization.

  **WHY Each Reference Matters**:
  - The Kafka event file shows exactly how other error fields are mapped from PaymentAttempt to the event. Follow the same pattern for standardised_code.
  - The error_details structure shows the extraction path: `payment_attempt.error_details.unified_details.standardised_code`.

  **Acceptance Criteria**:
  - [ ] `standardised_code: Option<String>` field exists in Kafka event struct
  - [ ] Extraction logic maps from `error_details.unified_details.standardised_code`
  - [ ] `cargo check -p router` passes

  **QA Scenarios**:

  ```
  Scenario: Kafka event struct includes standardised_code
    Tool: Bash
    Preconditions: Kafka event file exists
    Steps:
      1. grep "standardised_code" crates/router/src/services/kafka/payment_attempt_event.rs
      2. Run cargo check -p router
    Expected Result: grep finds the field definition; cargo check passes
    Failure Indicators: Field missing, compilation error
    Evidence: .sisyphus/evidence/task-4-kafka-standardised-code.txt
  ```

  **Commit**: YES (groups with Task 5)
  - Message: `feat(kafka): add standardised_code and recovered_from fields to payment attempt event`
  - Files: `crates/router/src/services/kafka/payment_attempt_event.rs`

- [ ] 5. Kafka Event: Add `recovered_from_*` Fields to Payment Attempt Event

  **What to do**:
  - Add 4 new `Option<String>` fields to the Kafka payment attempt event struct:
    - `recovered_from_error_code: Option<String>`
    - `recovered_from_error_reason: Option<String>`
    - `recovered_from_standardised_code: Option<String>`
    - `recovered_from_connector: Option<String>`
  - Map these from the PaymentAttempt model fields (added in Task 3) to the event struct
  - Ensure fields are serialized in the Kafka event

  **Must NOT do**:
  - Do NOT modify ClickHouse schema (that's Task 2)
  - Do NOT add router logic to populate these fields (that's Task 6)
  - Do NOT add `standardised_code` field (that's Task 4)

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Add fields to event struct and map from model — straightforward
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 4, 6)
  - **Blocks**: Task 8 (analytics recovered_from dimensions)
  - **Blocked By**: Task 2 (ClickHouse schema), Task 3 (diesel model fields)

  **References**:

  **Pattern References**:
  - `crates/router/src/services/kafka/payment_attempt_event.rs` — Kafka event struct. Follow the same field mapping pattern used for `error_code`, `error_message`, etc.

  **API/Type References**:
  - `crates/diesel_models/src/payment_attempt.rs` — PaymentAttempt struct with the new `recovered_from_*` fields (added in Task 3). These are the source fields.

  **WHY Each Reference Matters**:
  - The Kafka event file shows the From/Into impl that maps PaymentAttempt fields to event fields. Add the new field mappings in the same impl.

  **Acceptance Criteria**:
  - [ ] All 4 `recovered_from_*` fields in Kafka event struct
  - [ ] Field mapping from PaymentAttempt model to event struct
  - [ ] `cargo check -p router` passes

  **QA Scenarios**:

  ```
  Scenario: Kafka event struct includes recovered_from fields
    Tool: Bash
    Preconditions: Kafka event file exists, Task 3 diesel model changes applied
    Steps:
      1. grep "recovered_from_error_code" crates/router/src/services/kafka/payment_attempt_event.rs
      2. grep "recovered_from_connector" crates/router/src/services/kafka/payment_attempt_event.rs
      3. Run cargo check -p router
    Expected Result: grep finds all 4 fields; cargo check passes
    Failure Indicators: Missing fields, compilation error
    Evidence: .sisyphus/evidence/task-5-kafka-recovered-from.txt
  ```

  **Commit**: YES (groups with Task 4)
  - Message: `feat(kafka): add standardised_code and recovered_from fields to payment attempt event`
  - Files: `crates/router/src/services/kafka/payment_attempt_event.rs`

- [ ] 6. Router: Populate `recovered_from_*` from Previous Attempt During Retry

  **What to do**:
  - Find the payment retry flow in the router where a new payment attempt is created after a previous failure
  - Before creating the new attempt, look up the most recent failed attempt for the same `payment_id`
  - Extract from the previous attempt: `error_code`, `error_reason`, `connector` (as string), and `standardised_code` (from error_details)
  - Set these values on the new attempt's `recovered_from_*` fields:
    - `recovered_from_error_code` = previous attempt's `error_code`
    - `recovered_from_error_reason` = previous attempt's `error_reason`
    - `recovered_from_standardised_code` = previous attempt's standardised_code (extracted from error_details.unified_details)
    - `recovered_from_connector` = previous attempt's `connector` (as string)
  - For first attempts (no previous failure), leave `recovered_from_*` as None/NULL
  - This applies to ALL retry attempts (both manual and automatic/smart retries)

  **Must NOT do**:
  - Do NOT modify ClickHouse schema or Kafka events
  - Do NOT build a full retry chain tracker — only immediate predecessor
  - Do NOT add retry-chain reconstruction logic
  - Do NOT modify GSM lookup or error categorization logic
  - Do NOT change existing payment attempt creation for non-retry flows

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Requires understanding the payment retry flow across multiple files in the router crate, identifying the correct insertion point, and safely accessing previous attempt data
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Tasks 4, 5)
  - **Blocks**: Task 10 (RetryEffectiveness metric, indirectly)
  - **Blocked By**: Task 3 (diesel model must have recovered_from_* fields)

  **References**:

  **Pattern References**:
  - `crates/router/src/core/payments/retry.rs` (or similar path) — The retry flow where new payment attempts are created. Search for where `attempt_count` is incremented or where `PaymentAttemptNew` is constructed during retry.
  - `crates/router/src/core/payments/operations/` — Payment operations that handle retry logic. Look for `retry` or `make_pm_data` or attempt creation logic.

  **API/Type References**:
  - `crates/diesel_models/src/payment_attempt.rs` — `PaymentAttemptNew` struct where `recovered_from_*` fields need to be set during construction
  - `crates/diesel_models/src/payment_attempt.rs` — `PaymentAttempt` struct for reading previous attempt's error fields

  **External References**:
  - The existing smart retry metrics use `attempt_count > 1` to identify retries. The router increments `attempt_count` when creating retry attempts — find this code to identify the retry creation point.

  **WHY Each Reference Matters**:
  - The retry.rs or payments operations files contain the logic where a new attempt is spawned after failure. This is where you insert the "look up previous attempt" logic.
  - The PaymentAttemptNew struct is what gets written to the database — this is where recovered_from_* values must be set.

  **Acceptance Criteria**:
  - [ ] When a retry attempt is created, `recovered_from_error_code` is populated from previous attempt's `error_code`
  - [ ] When a retry attempt is created, `recovered_from_error_reason` is populated from previous attempt's `error_reason`
  - [ ] When a retry attempt is created, `recovered_from_standardised_code` is populated from previous attempt's standardised_code
  - [ ] When a retry attempt is created, `recovered_from_connector` is populated from previous attempt's connector
  - [ ] First attempts have NULL/None for all `recovered_from_*` fields
  - [ ] `cargo check -p router` passes
  - [ ] `cargo clippy -p router` has no new warnings

  **QA Scenarios**:

  ```
  Scenario: Router retry flow populates recovered_from fields
    Tool: Bash
    Preconditions: Router crate compiles, Task 3 diesel changes applied
    Steps:
      1. grep -r "recovered_from_error_code" crates/router/src/ to find the population logic
      2. Verify the logic reads from previous attempt's error fields
      3. Run cargo check -p router
      4. Run cargo clippy -p router
    Expected Result: recovered_from_* fields are set during retry attempt creation; cargo check and clippy pass
    Failure Indicators: Fields never set, compilation error, clippy warnings
    Evidence: .sisyphus/evidence/task-6-router-recovery-attribution.txt

  Scenario: First attempts have NULL recovered_from fields
    Tool: Bash
    Preconditions: Router crate compiles
    Steps:
      1. Search for PaymentAttemptNew construction in non-retry paths
      2. Verify recovered_from_* fields are set to None in first attempt creation
    Expected Result: Non-retry attempt creation sets recovered_from_* = None
    Failure Indicators: Fields accidentally set on first attempts
    Evidence: .sisyphus/evidence/task-6-first-attempt-null.txt
  ```

  **Commit**: YES
  - Message: `feat(router): populate recovered_from fields from previous attempt during retry`
  - Files: `crates/router/src/core/payments/*.rs` (specific files TBD by executor)

- [ ] 7. Analytics API Models: Add `StandardisedCode` Dimension, Filter, and Types

  **What to do**:
  - Add `StandardisedCode` variant to `PaymentDimensions` enum in api_models
  - Add `standardised_code: Vec<String>` field to `PaymentFilters` struct
  - Add `standardised_code: Option<String>` to `PaymentMetricsBucketIdentifier` struct
  - Add `standardised_code: Option<String>` to `PaymentMetricRow` in analytics crate
  - Add `standardised_code: Option<String>` to `PaymentFilterRow` in analytics crate
  - Implement the `QueryFilter` / `ToSql` traits for the new dimension (following existing pattern for `ErrorReason`)
  - Register the dimension in `core.rs` where dimensions are mapped to filter column names
  - This single dimension + filter addition enables 5 of the 7 Part 1 metrics:
    - Failure Count / Failure Rate per Standardised Code (use PaymentCount + dimension)
    - Standardised Code × Connector (use PaymentCount + both dimensions)
    - Standardised Code × Payment Method / Card Network (use PaymentCount + both dimensions)
    - Success Rate excluding specific codes (use PaymentSuccessRate + filter exclusion)
    - Standardised Code Trends over Time (use PaymentCount + dimension + time series)

  **Must NOT do**:
  - Do NOT implement new metric structs (that's Tasks 9-10)
  - Do NOT add `recovered_from_*` dimensions (that's Task 8)
  - Do NOT modify ClickHouse query builder core logic
  - Do NOT change existing dimension behavior

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Touches multiple files across api_models and analytics crates; requires understanding the dimension registration pattern across enums, filters, types, and core.rs
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3 (with Task 8)
  - **Blocks**: Task 9 (StandardisedCodeDistribution), Task 10 (RetryEffectiveness)
  - **Blocked By**: Task 4 (Kafka must send standardised_code to ClickHouse)

  **References**:

  **Pattern References**:
  - `crates/api_models/src/analytics/payments.rs:72-99` — `PaymentDimensions` enum. Follow the `ErrorReason` variant pattern exactly. Add `StandardisedCode` variant with appropriate serde attributes.
  - `crates/api_models/src/analytics/payments.rs:15-54` — `PaymentFilters` struct. Add `standardised_code: Vec<String>` following the `error_reason: Vec<String>` pattern.
  - `crates/analytics/src/payments/metrics.rs` — `PaymentMetricRow` struct. Add `standardised_code: Option<String>` field.
  - `crates/analytics/src/payments/filters.rs` — `PaymentFilterRow` and filter analytics trait implementation. Add the new field and filter query.
  - `crates/analytics/src/payments/core.rs` — Dimension-to-column mapping in the `get_metrics` / `get_filters` functions. Register `StandardisedCode` dimension here.

  **API/Type References**:
  - `crates/api_models/src/analytics/payments.rs` — `PaymentMetricsBucketIdentifier` struct. Add `standardised_code: Option<String>` for grouping support.

  **WHY Each Reference Matters**:
  - The ErrorReason dimension is the closest pattern match — it's also a string-based error field used for failure analysis. Follow its registration pattern across ALL files.
  - The core.rs file is critical — if the dimension isn't registered there, the query builder won't include it in GROUP BY clauses.

  **Acceptance Criteria**:
  - [ ] `StandardisedCode` variant in `PaymentDimensions` enum
  - [ ] `standardised_code` field in `PaymentFilters` struct
  - [ ] `standardised_code` field in `PaymentMetricsBucketIdentifier`
  - [ ] `standardised_code` field in `PaymentMetricRow`
  - [ ] `standardised_code` field in `PaymentFilterRow`
  - [ ] Dimension registered in core.rs for query builder
  - [ ] `cargo check -p api_models -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: StandardisedCode dimension compiles across all crates
    Tool: Bash
    Preconditions: api_models and analytics crates exist
    Steps:
      1. grep "StandardisedCode" crates/api_models/src/analytics/payments.rs
      2. grep "standardised_code" crates/analytics/src/payments/metrics.rs
      3. grep "standardised_code" crates/analytics/src/payments/filters.rs
      4. grep "standardised_code" crates/analytics/src/payments/core.rs
      5. Run cargo check -p api_models -p analytics
    Expected Result: All grep commands find matches; cargo check passes
    Failure Indicators: Missing registration in any file, compilation error
    Evidence: .sisyphus/evidence/task-7-standardised-code-dimension.txt

  Scenario: Dimension is missing from a registration point
    Tool: Bash
    Preconditions: All changes applied
    Steps:
      1. Use ast-grep to search for all match arms on PaymentDimensions
      2. Verify StandardisedCode is handled in every match
    Expected Result: No exhaustive match warnings; StandardisedCode handled everywhere
    Failure Indicators: "non-exhaustive patterns" compiler error
    Evidence: .sisyphus/evidence/task-7-dimension-completeness.txt
  ```

  **Commit**: YES (groups with Task 8)
  - Message: `feat(analytics): add standardised_code and recovered_from dimensions, filters, types`
  - Files: `crates/api_models/src/analytics/payments.rs`, `crates/analytics/src/payments/metrics.rs`, `crates/analytics/src/payments/filters.rs`, `crates/analytics/src/payments/core.rs`

- [ ] 8. Analytics API Models: Add `recovered_from_*` Dimensions, Filters, and Types

  **What to do**:
  - Add dimension variants for recovery tracking. Depending on which analytics collection is appropriate (payments vs payment_intents), add:
    - `RecoveredFromErrorCode` to the dimensions enum
    - `RecoveredFromStandardisedCode` to the dimensions enum
    - `RecoveredFromConnector` to the dimensions enum
  - Add filter fields to the appropriate filters struct:
    - `recovered_from_error_code: Vec<String>`
    - `recovered_from_standardised_code: Vec<String>`
    - `recovered_from_connector: Vec<String>`
  - Add fields to MetricRow and FilterRow structs
  - Add to MetricsBucketIdentifier for grouping support
  - Register all dimensions in core.rs
  - Implement QueryFilter / ToSql traits for each new dimension

  **Must NOT do**:
  - Do NOT implement recovery metric query logic (that's Tasks 11-16)
  - Do NOT add `standardised_code` dimension (that's Task 7)
  - Do NOT modify existing dimensions or filters

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Same multi-file pattern as Task 7 but with 3 new dimensions instead of 1; requires careful alignment with Task 7's changes
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 3 (with Task 7)
  - **Blocks**: Tasks 10-16 (all recovery metrics)
  - **Blocked By**: Task 5 (Kafka must send recovered_from_* to ClickHouse)

  **References**:

  **Pattern References**:
  - `crates/api_models/src/analytics/payments.rs` — Same files as Task 7. Follow identical pattern for adding dimensions and filters.
  - `crates/analytics/src/payments/core.rs` — Dimension-to-column mapping. Register all 3 new recovery dimensions.

  **API/Type References**:
  - Task 7's changes — This task builds on top of Task 7's pattern. Follow the exact same registration steps for each `recovered_from_*` dimension.

  **WHY Each Reference Matters**:
  - These dimensions follow the exact same pattern as StandardisedCode (Task 7) but for recovery-specific fields. The same files need updating.

  **Acceptance Criteria**:
  - [ ] `RecoveredFromErrorCode`, `RecoveredFromStandardisedCode`, `RecoveredFromConnector` dimension variants added
  - [ ] Corresponding filter fields added to filters struct
  - [ ] Fields added to MetricRow, FilterRow, and BucketIdentifier
  - [ ] All dimensions registered in core.rs
  - [ ] `cargo check -p api_models -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: recovered_from dimensions compile and register correctly
    Tool: Bash
    Preconditions: Task 7 changes applied, api_models and analytics crates exist
    Steps:
      1. grep "RecoveredFromConnector" crates/api_models/src/analytics/payments.rs
      2. grep "recovered_from_connector" crates/analytics/src/payments/core.rs
      3. grep "recovered_from_standardised_code" crates/analytics/src/payments/filters.rs
      4. Run cargo check -p api_models -p analytics
    Expected Result: All grep commands find matches; cargo check passes
    Failure Indicators: Missing dimension, missing filter field, compilation error
    Evidence: .sisyphus/evidence/task-8-recovered-from-dimensions.txt
  ```

  **Commit**: YES (groups with Task 7)
  - Message: `feat(analytics): add standardised_code and recovered_from dimensions, filters, types`
  - Files: Same files as Task 7

- [ ] 9. Part 1 Metric: Failure Distribution by Standardised Code

  **What to do**:
  - Create a new metric implementation `StandardisedCodeDistribution` (or equivalent name) following the `FailureReasons` metric pattern
  - This is a distribution metric that:
    - Filters for failed payments (`status = Failure`)
    - Filters for non-null `standardised_code`
    - Groups by `standardised_code`
    - Counts failures per code
    - Optionally uses window function to compute percentage of total failures
  - Add the metric enum variant to `PaymentMetrics` (or as a `PaymentDistributions` variant)
  - Implement the `PaymentMetric<T>` trait (or `PaymentDistribution<T>` trait)
  - Add accumulator for the new metric
  - Register in the match statement in metrics.rs
  - This metric answers: "What's my #1 failure reason this week?" using normalized categories instead of raw error strings

  **Must NOT do**:
  - Do NOT implement recovery metrics (that's Tasks 11-16)
  - Do NOT modify existing FailureReasons metric
  - Do NOT add new ClickHouse columns or Kafka fields

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Requires implementing a trait, building ClickHouse queries, adding accumulator logic — follows established pattern but needs careful SQL construction
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 4 (with Task 10)
  - **Blocks**: None
  - **Blocked By**: Task 7 (standardised_code dimension must exist)

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — **Primary template**. This is the FailureReasons metric that groups by `error_reason`. Clone this pattern but replace `error_reason` with `standardised_code`. Follow the exact query builder usage, filter logic, and result mapping.
  - `crates/analytics/src/payments/distribution/payment_error_message.rs` — Alternative distribution pattern using window functions for percentage calculation. Consider this if the distribution should include percentage-of-total.

  **API/Type References**:
  - `crates/api_models/src/analytics/payments.rs:115-134` — `PaymentMetrics` enum. Add the new variant here.
  - `crates/analytics/src/payments/accumulator.rs` — `PaymentMetricsAccumulator` struct. Add a new accumulator field and implement the accumulator trait.

  **WHY Each Reference Matters**:
  - failure_reasons.rs is the EXACT pattern to follow — it filters for failures, groups by an error field, counts. Just swap the field name.
  - The accumulator is required to aggregate query results into the API response format.

  **Acceptance Criteria**:
  - [ ] New metric variant in PaymentMetrics enum (or PaymentDistributions)
  - [ ] Metric implementation file created in `crates/analytics/src/payments/metrics/`
  - [ ] Query builder filters for status=Failure AND standardised_code IS NOT NULL
  - [ ] Query groups by standardised_code and counts failures
  - [ ] Accumulator added and registered
  - [ ] Match statement in metrics.rs handles the new variant
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: StandardisedCodeDistribution metric compiles and is registered
    Tool: Bash
    Preconditions: Task 7 changes applied, analytics crate exists
    Steps:
      1. Verify new metric file exists in crates/analytics/src/payments/metrics/
      2. grep "StandardisedCode" crates/analytics/src/payments/metrics.rs (match statement)
      3. grep "standardised_code" crates/analytics/src/payments/accumulator.rs
      4. Run cargo check -p analytics
    Expected Result: File exists, grep finds registrations, cargo check passes
    Failure Indicators: Missing file, unregistered metric, compilation error
    Evidence: .sisyphus/evidence/task-9-standardised-code-distribution.txt

  Scenario: Query builder constructs correct ClickHouse SQL
    Tool: Bash
    Preconditions: Metric implementation exists
    Steps:
      1. Read the metric implementation file
      2. Verify it adds filter for AttemptStatus::Failure
      3. Verify it adds filter for standardised_code IS NOT NULL
      4. Verify it adds GROUP BY standardised_code
    Expected Result: All query builder calls present with correct parameters
    Failure Indicators: Missing filters, wrong column name, missing GROUP BY
    Evidence: .sisyphus/evidence/task-9-query-builder-review.txt
  ```

  **Commit**: YES (groups with Task 10)
  - Message: `feat(analytics): implement Part 1 metrics - standardised code distribution and retry effectiveness`
  - Files: `crates/analytics/src/payments/metrics/*.rs`, `crates/analytics/src/payments/accumulator.rs`, `crates/api_models/src/analytics/payments.rs`

- [ ] 10. Part 1 Metric: Retry Effectiveness per Standardised Code

  **What to do**:
  - Create a new metric `RetryEffectivenessPerCode` that measures which `standardised_code` values are retried and succeed on retry vs which always fail
  - This metric requires data from BOTH Parts 1 and 2:
    - Use `recovered_from_standardised_code` to know what error code the retry recovered from
    - Filter for `status = success` AND `recovered_from_standardised_code IS NOT NULL`
    - Group by `recovered_from_standardised_code`
    - Count successful recoveries per code
    - To compute the rate: compare against total failures with that code
  - Add metric enum variant, implement trait, add accumulator, register
  - This metric answers: "IssuerUnavailable may succeed on retry, CardLostOrStolen never will"

  **Must NOT do**:
  - Do NOT implement other recovery metrics (that's Tasks 11-16)
  - Do NOT modify existing retry metrics (TotalSmartRetries, etc.)

  **Recommended Agent Profile**:
  - **Category**: `deep`
    - Reason: Most complex Part 1 metric — requires correlating recovery data with original failure codes, computing rates, and potentially using subqueries or multiple aggregations
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 4 (with Task 9)
  - **Blocks**: None
  - **Blocked By**: Task 7 (standardised_code dimension), Task 8 (recovered_from dimensions)

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payment_intents/metrics/smart_retried_amount.rs` — Retry metric pattern using `attempt_count > 1` filter. This shows how retry-specific queries are structured.
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — Distribution query pattern for grouping by error fields.

  **API/Type References**:
  - `crates/api_models/src/analytics/payments.rs` — Add the new metric variant
  - `crates/analytics/src/payments/accumulator.rs` — Add accumulator

  **WHY Each Reference Matters**:
  - smart_retried_amount.rs shows the attempt_count > 1 filter pattern for retry queries
  - failure_reasons.rs shows the grouping-by-error-field pattern
  - This metric combines both patterns: filter for successful retries, group by the error they recovered from

  **Acceptance Criteria**:
  - [ ] New metric variant in PaymentMetrics enum
  - [ ] Metric filters for status=success AND recovered_from_standardised_code IS NOT NULL
  - [ ] Groups by recovered_from_standardised_code
  - [ ] Counts successful recoveries per standardised_code
  - [ ] Accumulator added and registered
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: RetryEffectiveness metric compiles and queries correctly
    Tool: Bash
    Preconditions: Tasks 7 and 8 changes applied
    Steps:
      1. Verify metric file exists
      2. Read the implementation — verify it filters for success status
      3. Verify it uses recovered_from_standardised_code for grouping
      4. Run cargo check -p analytics
    Expected Result: Metric compiles, uses correct filters and grouping
    Failure Indicators: Wrong filter field, wrong grouping column, compilation error
    Evidence: .sisyphus/evidence/task-10-retry-effectiveness.txt
  ```

  **Commit**: YES (groups with Task 9)
  - Message: `feat(analytics): implement Part 1 metrics - standardised code distribution and retry effectiveness`
  - Files: `crates/analytics/src/payments/metrics/*.rs`, `crates/analytics/src/payments/accumulator.rs`

- [ ] 11. Part 2 Metric: Recovery Rate by Standardised Code

  **What to do**:
  - Create metric `RecoveryRateByCode` that answers: "Of all payments that failed with InsufficientFunds, what % were eventually recovered?"
  - Query logic:
    - Numerator: `COUNT(*) WHERE status = 'success' AND recovered_from_standardised_code = X`
    - Denominator: `COUNT(*) WHERE standardised_code = X AND status = 'failure'` (from all failures with that code)
    - Or simplified: count successful recoveries grouped by `recovered_from_standardised_code`
  - Groups by `recovered_from_standardised_code`
  - This shows which errors are "recoverable" vs "terminal"
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT compute the denominator if it requires a JOIN — keep as single-table scan
  - Do NOT modify existing metrics

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Standard metric implementation following established pattern; single-table query
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 12-16)
  - **Blocks**: None
  - **Blocked By**: Task 8 (recovered_from dimensions must exist)

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — Distribution pattern: filter, group, count
  - `crates/analytics/src/payment_intents/metrics/successful_smart_retries.rs` — Success-filtered retry metric pattern

  **WHY Each Reference Matters**:
  - failure_reasons.rs shows counting grouped by an error field — same pattern for counting recoveries grouped by recovered_from_standardised_code
  - successful_smart_retries.rs shows how to filter for successful retries

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query filters: status=success, recovered_from_standardised_code IS NOT NULL
  - [ ] Groups by recovered_from_standardised_code, counts
  - [ ] Accumulator added and registered
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: RecoveryRateByCode metric implementation
    Tool: Bash
    Preconditions: Task 8 changes applied
    Steps:
      1. Verify metric file exists
      2. Verify query filters for success AND recovered_from_standardised_code IS NOT NULL
      3. Run cargo check -p analytics
    Expected Result: Compiles, correct filters
    Failure Indicators: Wrong filters, compilation error
    Evidence: .sisyphus/evidence/task-11-recovery-rate-by-code.txt
  ```

  **Commit**: YES (groups with Tasks 12-16)
  - Message: `feat(analytics): implement Part 2 recovery metrics`

- [ ] 12. Part 2 Metric: Connector Recovery Matrix

  **What to do**:
  - Create metric `ConnectorRecoveryMatrix` that builds a heatmap: "Connector A failed → Connector B saved it"
  - Query logic:
    - Filter: `status = 'success' AND recovered_from_connector IS NOT NULL`
    - Group by: `(recovered_from_connector, connector)` — the failing connector and the successful connector
    - Count successful recoveries per connector pair
  - This reveals which connector pairs work well as fallback routes
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT compute percentages requiring JOINs
  - Do NOT modify existing connector-related metrics

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Standard metric pattern with two GROUP BY dimensions
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 11, 13-16)
  - **Blocks**: None
  - **Blocked By**: Task 8

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — Multi-column grouping pattern
  - Task 11's implementation — Same base query, different GROUP BY columns

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query groups by (recovered_from_connector, connector)
  - [ ] Filters for status=success, recovered_from_connector IS NOT NULL
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: ConnectorRecoveryMatrix metric groups correctly
    Tool: Bash
    Preconditions: Task 8 changes applied
    Steps:
      1. Verify metric file exists
      2. Verify query groups by both recovered_from_connector and connector
      3. Run cargo check -p analytics
    Expected Result: Compiles, groups by connector pair
    Evidence: .sisyphus/evidence/task-12-connector-recovery-matrix.txt
  ```

  **Commit**: YES (groups with Tasks 11, 13-16)

- [ ] 13. Part 2 Metric: Best Recovery Connector per Error

  **What to do**:
  - Create metric `BestRecoveryConnectorPerError` that answers: "For IssuerUnavailable, which connector recovers the most?"
  - Query logic:
    - Filter: `status = 'success' AND recovered_from_standardised_code IS NOT NULL`
    - Group by: `(recovered_from_standardised_code, connector)`
    - Count successful recoveries
    - Order by count descending within each standardised_code group
  - Directly actionable for routing rule configuration
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT implement ranking logic in the backend (frontend can rank by count)
  - Do NOT modify routing rules

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Standard metric pattern with two GROUP BY dimensions and ordering
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 11-12, 14-16)
  - **Blocks**: None
  - **Blocked By**: Task 8

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — Query pattern
  - Task 11's implementation — Same base filter, different GROUP BY

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query groups by (recovered_from_standardised_code, connector)
  - [ ] Filters for status=success, recovered_from_standardised_code IS NOT NULL
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: BestRecoveryConnector metric implementation
    Tool: Bash
    Steps:
      1. Verify metric file exists with correct GROUP BY
      2. Run cargo check -p analytics
    Expected Result: Compiles, correct grouping
    Evidence: .sisyphus/evidence/task-13-best-recovery-connector.txt
  ```

  **Commit**: YES (groups with Tasks 11-12, 14-16)

- [ ] 14. Part 2 Metric: Recovery Rate by Connector

  **What to do**:
  - Create metric `RecoveryRateByConnector` that answers: "Connector B recovers X% of failures routed to it as retry"
  - Query logic:
    - Filter: `status = 'success' AND recovered_from_connector IS NOT NULL`
    - Group by: `connector` (the successful connector, not the failed one)
    - Count successful recoveries per connector
  - Helps rank connectors by their "rescue capability", not just primary success rate
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT compute denominator requiring JOIN with total retries per connector
  - Do NOT modify existing ConnectorSuccessRate metric

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Standard metric pattern
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 11-13, 15-16)
  - **Blocks**: None
  - **Blocked By**: Task 8

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payments/metrics/sessionized_metrics/failure_reasons.rs` — Count + group pattern
  - `crates/analytics/src/payment_intents/metrics/successful_smart_retries.rs` — Success-filtered retry metric

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query filters for status=success, recovered_from_connector IS NOT NULL
  - [ ] Groups by connector (the successful one)
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: RecoveryRateByConnector metric
    Tool: Bash
    Steps:
      1. Verify metric file, correct filter and GROUP BY connector
      2. Run cargo check -p analytics
    Expected Result: Compiles, groups by connector
    Evidence: .sisyphus/evidence/task-14-recovery-rate-by-connector.txt
  ```

  **Commit**: YES (groups with Tasks 11-13, 15-16)

- [ ] 15. Part 2 Metric: Revenue Recovered

  **What to do**:
  - Create metric `RevenueRecovered` that answers: "How much money did smart retries save?"
  - Query logic:
    - Filter: `status = 'success' AND recovered_from_standardised_code IS NOT NULL` (ensures it was a retry recovery, not a first-attempt success)
    - Aggregate: `SUM(amount)` — total revenue recovered through retries
    - Optionally group by time period for time-series view
  - Can be further grouped by standardised_code, connector, payment_method via existing dimensions
  - This is "the money metric for justifying retry infrastructure"
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT implement currency normalization — use stored payment currency
  - Do NOT subtract refunds/disputes — payment-attempt-scoped only

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Standard metric pattern using SUM aggregate instead of COUNT
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 11-14, 16)
  - **Blocks**: None
  - **Blocked By**: Task 8

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payment_intents/metrics/smart_retried_amount.rs` — **Primary template**. This metric already computes `SUM(amount)` for retried payments. Follow this exact pattern but filter for `recovered_from_standardised_code IS NOT NULL` instead of `attempt_count > 1`.
  - `crates/analytics/src/query.rs` — `Aggregate::Sum` usage for SUM aggregation

  **WHY Each Reference Matters**:
  - smart_retried_amount.rs is the closest existing metric — it computes SUM(amount) for retry scenarios. The only difference is the filter condition.

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query uses SUM(amount) aggregate
  - [ ] Filters for status=success, recovered_from_standardised_code IS NOT NULL
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: RevenueRecovered metric uses SUM aggregate
    Tool: Bash
    Steps:
      1. Verify metric file exists
      2. Verify it uses Aggregate::Sum on the amount field
      3. Verify it filters for success AND recovered_from IS NOT NULL
      4. Run cargo check -p analytics
    Expected Result: Compiles, uses SUM(amount) with correct filters
    Evidence: .sisyphus/evidence/task-15-revenue-recovered.txt
  ```

  **Commit**: YES (groups with Tasks 11-14, 16)

- [ ] 16. Part 2 Metric: Revenue Recovered by Standardised Code

  **What to do**:
  - Create metric `RevenueRecoveredByCode` that answers: "Retrying IssuerUnavailable errors recovered $X this month" and "Retrying SuspectedFraud recovered $0 (confirms these shouldn't be retried)"
  - Query logic:
    - Filter: `status = 'success' AND recovered_from_standardised_code IS NOT NULL`
    - Aggregate: `SUM(amount)`
    - Group by: `recovered_from_standardised_code`
  - Prioritizes which error categories to invest retry logic in
  - Add metric enum variant, implement trait, add accumulator, register

  **Must NOT do**:
  - Do NOT implement currency normalization
  - Do NOT merge with Task 15 — keep as separate metric for clear semantics

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Extends Task 15 pattern with additional GROUP BY
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 5 (with Tasks 11-15)
  - **Blocks**: None
  - **Blocked By**: Task 8

  **References**:

  **Pattern References**:
  - `crates/analytics/src/payment_intents/metrics/smart_retried_amount.rs` — SUM(amount) pattern
  - Task 15's implementation — Same base query, adds GROUP BY recovered_from_standardised_code

  **Acceptance Criteria**:
  - [ ] Metric variant added
  - [ ] Query uses SUM(amount) grouped by recovered_from_standardised_code
  - [ ] Filters for status=success, recovered_from_standardised_code IS NOT NULL
  - [ ] `cargo check -p analytics` passes

  **QA Scenarios**:

  ```
  Scenario: RevenueRecoveredByCode metric groups correctly
    Tool: Bash
    Steps:
      1. Verify metric file exists
      2. Verify it uses SUM(amount) with GROUP BY recovered_from_standardised_code
      3. Run cargo check -p analytics
    Expected Result: Compiles, correct aggregate and grouping
    Evidence: .sisyphus/evidence/task-16-revenue-recovered-by-code.txt
  ```

  **Commit**: YES (groups with Tasks 11-15)
  - Message: `feat(analytics): implement Part 2 recovery metrics - recovery rate, connector matrix, revenue recovered`
  - Files: `crates/analytics/src/payments/metrics/*.rs`, `crates/analytics/src/payments/accumulator.rs`, `crates/api_models/src/analytics/payments.rs`

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

> 4 review agents run in PARALLEL. ALL must APPROVE. Present consolidated results to user and get explicit "okay" before completing.

- [ ] F1. **Plan Compliance Audit** — `oracle`
  Read the plan end-to-end. For each "Must Have": verify implementation exists (read file, check ClickHouse schema, check Kafka event fields, check analytics API models). For each "Must NOT Have": search codebase for forbidden patterns — reject with file:line if found. Check evidence files exist in .sisyphus/evidence/. Compare deliverables against plan.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **Code Quality Review** — `unspecified-high`
  Run `cargo check` + `cargo clippy` across all affected crates. Review all changed files for: `unwrap()` in production paths, empty match arms, unused imports, dead code. Check for consistent naming patterns across new metrics. Verify all new enum variants have proper serde attributes.
  Output: `Build [PASS/FAIL] | Clippy [PASS/FAIL] | Files [N clean/N issues] | VERDICT`

- [ ] F3. **End-to-End QA** — `unspecified-high`
  Verify the complete data pipeline: (1) Check ClickHouse schema files have all new columns, (2) Check Kafka event struct includes all new fields, (3) Check router retry logic populates recovered_from_*, (4) Check analytics API models have new dimensions/filters/metrics, (5) Check each metric implementation exists and compiles. Run `cargo check` on the full workspace.
  Output: `Schema [PASS/FAIL] | Pipeline [PASS/FAIL] | Metrics [N/N] | VERDICT`

- [ ] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual diff (git log/diff). Verify 1:1 — everything in spec was built (no missing), nothing beyond spec was built (no creep). Check "Must NOT do" compliance. Detect cross-task contamination: Task N touching Task M's files. Flag unaccounted changes.
  Output: `Tasks [N/N compliant] | Contamination [CLEAN/N issues] | Unaccounted [CLEAN/N files] | VERDICT`

---

## Commit Strategy

| Commit | Scope | Message | Verification |
|--------|-------|---------|-------------|
| 1 | Tasks 1-2 | `feat(analytics): add standardised_code and recovered_from columns to ClickHouse schema` | SQL files parse correctly |
| 2 | Task 3 | `feat(diesel): add recovered_from fields to PaymentAttempt model with migration` | `cargo check` on diesel_models |
| 3 | Tasks 4-5 | `feat(kafka): add standardised_code and recovered_from fields to payment attempt event` | `cargo check` on router |
| 4 | Task 6 | `feat(router): populate recovered_from fields from previous attempt during retry` | `cargo check` + `cargo clippy` on router |
| 5 | Tasks 7-8 | `feat(analytics): add standardised_code and recovered_from dimensions, filters, types` | `cargo check` on analytics + api_models |
| 6 | Tasks 9-10 | `feat(analytics): implement Part 1 metrics - standardised code distribution and retry effectiveness` | `cargo check` on analytics |
| 7 | Tasks 11-16 | `feat(analytics): implement Part 2 recovery metrics - recovery rate, connector matrix, revenue recovered` | `cargo check` on analytics |

---

## Success Criteria

### Verification Commands
```bash
cargo check --workspace  # Expected: no errors
cargo clippy --workspace  # Expected: no new warnings
```

### Final Checklist
- [ ] All "Must Have" present — standardised_code column, recovered_from_* columns, router logic, all 13 metrics accessible
- [ ] All "Must NOT Have" absent — no frontend changes, no GSM redesign, no historical backfill
- [ ] `cargo check` passes workspace-wide
- [ ] `cargo clippy` has no new warnings
- [ ] ClickHouse schema files updated with all new columns
- [ ] Kafka event includes all new fields
- [ ] Router retry flow populates recovered_from_* correctly
- [ ] All new metric implementations compile and follow existing patterns

