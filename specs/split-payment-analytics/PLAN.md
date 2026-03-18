# Split Payment Analytics — Backend Pipeline

## TL;DR

> **Quick Summary**: Add `is_split_payment` boolean dimension to the ClickHouse analytics pipeline, derived from `split_payments.is_some()`, enabling merchants to filter all existing payment analytics by split vs non-split payments.
> 
> **Deliverables**:
> - `is_split_payment` column in ClickHouse payment_intents tables (queue, storage, MV)
> - `is_split_payment` field in Kafka payment intent event payloads (v1 + v2)
> - `IsSplitPayment` registered as a filterable/groupable analytics dimension
> - All existing metrics (count, success rate, processed amount) become sliceable by this dimension
> 
> **Estimated Effort**: Medium
> **Parallel Execution**: YES — 2 waves + final verification
> **Critical Path**: T1/T2/T3 (parallel) → T4/T5 (parallel) → Final Verification

---

## Context

### Original Request
[GitHub Issue #4408](https://github.com/juspay/hyperswitch-control-center/issues/4408) — Merchants using Stripe Connect and Adyen for Platforms need visibility into split payment volume through the dashboard analytics. The `split_payments` JSONB field exists in PostgreSQL but is not propagated to the ClickHouse analytics pipeline.

### Interview Summary
**Key Discussions**:
- **Repo scope**: Backend (hyperswitch) only. Frontend dashboard changes are in a separate repo (`hyperswitch-control-center`).
- **Version scope**: Both v1 and v2 code paths (feature-gated) must be updated.
- **Metric strategy**: Dimension-only approach — adding `is_split_payment` as a filterable dimension makes all existing metrics sliceable by it. No new metric definitions needed.
- **Boolean semantics**: Strict non-nullable `bool` end-to-end. ClickHouse `Bool DEFAULT false`, Rust `bool`.
- **Historical data**: No backfill. Pre-rollout rows default to `false`.

**Research Findings**:
- The complete analytics pipeline pattern is well-established: `KafkaPaymentIntent → ClickHouse Queue → MV → Storage → Analytics API`
- The `processor_merchant_id` dimension addition is the closest reference pattern
- `split_payments` field exists in both v1 and v2 domain models as `Option<common_types::payments::SplitPaymentsRequest>`
- v2 Kafka events already carry `split_payments` as full JSONB; v1 events don't include it at all
- 9 files need modification across 4 crates

### Metis Review
**Identified Gaps** (addressed):
- Schema drift risk across queue/MV/storage — mitigated by explicit per-layer acceptance checks
- Filter-only vs group-by ambiguity — resolved: dimension supports both filtering AND grouping
- Default-false masking errors — mitigated by positive-path QA scenarios proving `true` is emitted
- Missing `utils.rs` touchpoint — added to plan
- Feature-gated v1/v2 divergence risk — mitigated by dual compile verification
- Deployment ordering risk — documented as guardrail (schema-first)

---

## Work Objectives

### Core Objective
Add `is_split_payment` as a boolean analytics dimension to the payment intents ClickHouse pipeline, enabling merchants to filter and group all existing payment analytics by split vs non-split payments.

### Concrete Deliverables
- Updated ClickHouse SQL schema: `crates/analytics/docs/clickhouse/scripts/payment_intents.sql`
- Updated Kafka event structs: `crates/router/src/services/kafka/payment_intent.rs` + `payment_intent_event.rs`
- Updated API models: `crates/api_models/src/analytics/payment_intents.rs`
- Updated analytics query/filter layer: `crates/analytics/src/payment_intents/{types,filters,metrics}.rs`
- Updated analytics core + dimension listing: `crates/analytics/src/payment_intents/core.rs` + `crates/analytics/src/utils.rs`

### Definition of Done
- [ ] `cargo check --features v1` passes with zero errors
- [ ] `cargo check --features v2` passes with zero errors
- [ ] `cargo test` passes with zero new failures
- [ ] `is_split_payment` appears in all 3 ClickHouse table definitions (queue, MV, storage)
- [ ] `IsSplitPayment` is listed in `get_payment_intent_dimensions()` output
- [ ] Analytics API can filter by `is_split_payment` dimension
- [ ] Analytics API can group by `is_split_payment` dimension

### Must Have
- `is_split_payment` derived exactly as `split_payments.is_some()` — no connector-specific logic
- Strict `bool` (not `Option<bool>`) in all Rust structs; `Bool DEFAULT false` in ClickHouse
- Both v1 and v2 code paths updated and compile-verified
- Full dimension support: filtering, grouping, and bucket identification
- All existing `PaymentIntentDimensions` match arms updated for exhaustiveness

### Must NOT Have (Guardrails)
- No new metric definitions — dimension filtering is sufficient
- No connector-specific logic (no "if Stripe then..." branching)
- No parsing of `SplitPaymentsRequest` internals (no destination counting, fee extraction, etc.)
- No nullable `Option<bool>` anywhere in the new plumbing
- No changes to business logic that decides when `split_payments` is populated
- No changes to payment attempts, refunds, payouts, or settlements
- No frontend/dashboard changes (separate repo)
- No backfill scripts or historical data recomputation
- No refactoring of surrounding analytics types "while touching them"
- No `split_payments` raw JSON exposure to analytics API
- No expansion to `split_refunds` column
- No per-destination breakdowns or fee/commission tracking

---

## Verification Strategy (MANDATORY)

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed. No exceptions.

### Test Decision
- **Infrastructure exists**: YES (cargo test, Rust standard test framework)
- **Automated tests**: Tests-after (compile verification + targeted unit tests)
- **Framework**: `cargo test` + `cargo check --features v1/v2`
- **No dedicated ClickHouse test infrastructure** — schema changes verified by content inspection

### QA Policy
Every task MUST include agent-executed QA scenarios.
Evidence saved to `.sisyphus/evidence/task-{N}-{scenario-slug}.{ext}`.

- **Kafka event structs**: Use Bash (`cargo test`) — compile and test both v1/v2 paths
- **Analytics models**: Use Bash (`cargo check`) — verify exhaustive match arms compile
- **Schema definitions**: Use Grep — verify column exists in all 3 table definitions
- **Integration**: Use Bash (`cargo test`) — full test suite passes

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Start Immediately — foundation, all parallel):
├── Task 1: ClickHouse SQL schema [quick]
├── Task 2: Kafka payment intent event payloads (v1+v2) [unspecified-high]
└── Task 3: Analytics API models — dimension, filters, bucket identifier [unspecified-high]

Wave 2 (After Wave 1 — analytics wiring, MAX PARALLEL):
├── Task 4: Analytics query/filter/metric row (depends: T3) [unspecified-high]
└── Task 5: Analytics core + dimension listing (depends: T3) [unspecified-high]

Wave FINAL (After ALL tasks — 4 parallel reviews, then user okay):
├── Task F1: Plan compliance audit (oracle)
├── Task F2: Code quality review (unspecified-high)
├── Task F3: Real manual QA (unspecified-high)
└── Task F4: Scope fidelity check (deep)
-> Present results -> Get explicit user okay

Critical Path: T1/T2/T3 → T4/T5 → Final Verification
Parallel Speedup: ~50% faster than sequential
Max Concurrent: 3 (Wave 1)
```

### Dependency Matrix

| Task | Blocked By | Blocks |
|------|-----------|--------|
| T1   | —         | F1-F4  |
| T2   | —         | F1-F4  |
| T3   | —         | T4, T5, F1-F4 |
| T4   | T3        | F1-F4  |
| T5   | T3        | F1-F4  |

### Agent Dispatch Summary

- **Wave 1**: **3 tasks** — T1 → `quick`, T2 → `unspecified-high`, T3 → `unspecified-high`
- **Wave 2**: **2 tasks** — T4 → `unspecified-high`, T5 → `unspecified-high`
- **FINAL**: **4 tasks** — F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`, F4 → `deep`

---

## TODOs

- [ ] 1. ClickHouse SQL Schema — Add `is_split_payment` to payment_intents tables

  **What to do**:
  - Open `crates/analytics/docs/clickhouse/scripts/payment_intents.sql`
  - Add `is_split_payment Bool DEFAULT false` to the `payment_intents_queue` table definition (after `processor_merchant_id`, before `sign_flag`)
  - Add `is_split_payment Bool DEFAULT false` to the `payment_intents` storage table definition (same position)
  - Add `is_split_payment Bool DEFAULT false` to the `payment_intents_mv` materialized view column list AND the SELECT statement
  - Ensure all 3 tables are in sync — same column name, same type, same position relative to other columns

  **Must NOT do**:
  - Do NOT use `Nullable(Bool)` — use strict `Bool DEFAULT false`
  - Do NOT add any index for this column (low-cardinality boolean doesn't benefit from bloom filters)
  - Do NOT modify any existing column definitions

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single file edit with a clear, mechanical pattern to follow
  - **Skills**: []
    - No special skills needed — straightforward SQL DDL addition

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3)
  - **Blocks**: F1-F4
  - **Blocked By**: None (can start immediately)

  **References** (CRITICAL):

  **Pattern References**:
  - `crates/analytics/docs/clickhouse/scripts/payment_intents.sql:27` — `processor_merchant_id Nullable(String)` — the most recently added column. Add `is_split_payment` directly after this, before `sign_flag`.
  - `crates/analytics/docs/clickhouse/scripts/payment_intents.sql:1-33` — Queue table definition. Follow exact column format.
  - `crates/analytics/docs/clickhouse/scripts/payment_intents.sql:35-72` — Storage table definition. Must match queue columns.
  - `crates/analytics/docs/clickhouse/scripts/payment_intents.sql:74-132` — Materialized View definition. Must match both queue and storage, plus include in SELECT.

  **WHY Each Reference Matters**:
  - The queue, storage, and MV MUST have identical column lists. If any one is missing `is_split_payment`, data ingestion will either fail or silently produce `false` values.
  - `processor_merchant_id` shows the exact position and pattern for the latest column addition.
  - `sign_flag` must remain the LAST column in the queue table (it's the CollapsingMergeTree sign column).

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: All 3 tables contain is_split_payment column
    Tool: Bash (grep)
    Preconditions: File exists at crates/analytics/docs/clickhouse/scripts/payment_intents.sql
    Steps:
      1. grep -c "is_split_payment" crates/analytics/docs/clickhouse/scripts/payment_intents.sql
      2. Assert count >= 3 (one per table/view definition)
      3. grep "is_split_payment" crates/analytics/docs/clickhouse/scripts/payment_intents.sql — verify all use "Bool DEFAULT false" (not Nullable)
    Expected Result: Count is exactly 4 (queue column, storage column, MV column list, MV SELECT)
    Failure Indicators: Count < 4, or any line contains "Nullable" for this column
    Evidence: .sisyphus/evidence/task-1-schema-verification.txt

  Scenario: sign_flag remains last column in queue table
    Tool: Bash (grep)
    Preconditions: Same file
    Steps:
      1. Read lines 1-33 (queue table definition)
      2. Verify `sign_flag` appears after `is_split_payment`
      3. Verify `is_split_payment` appears after `processor_merchant_id`
    Expected Result: Column order is: ...processor_merchant_id, is_split_payment, sign_flag
    Failure Indicators: sign_flag not last, or is_split_payment not between processor_merchant_id and sign_flag
    Evidence: .sisyphus/evidence/task-1-column-order.txt
  ```

  **Commit**: YES (Commit 1)
  - Message: `feat(analytics): add is_split_payment to clickhouse payment_intents schema`
  - Files: `crates/analytics/docs/clickhouse/scripts/payment_intents.sql`

---

- [ ] 2. Kafka Payment Intent Event Payloads — Derive `is_split_payment` in v1 + v2

  **What to do**:
  - **File 1**: `crates/router/src/services/kafka/payment_intent.rs`
    - **v1 struct** (`#[cfg(feature = "v1")] KafkaPaymentIntent`): Add field `pub is_split_payment: bool` to the struct
    - **v1 `from_storage`**: Add `is_split_payment: intent.split_payments.is_some()` in the constructor
    - **v2 struct** (`#[cfg(feature = "v2")] KafkaPaymentIntent`): Add field `pub is_split_payment: bool` to the struct
    - **v2 `from_storage`**: In the destructuring block that unpacks `intent`, the `split_payments` variable is already bound. Add `is_split_payment: split_payments.is_some()` in the Self constructor.
  - **File 2**: `crates/router/src/services/kafka/payment_intent_event.rs`
    - **v1 struct** (`#[cfg(feature = "v1")] KafkaPaymentIntentEvent`): Add field `pub is_split_payment: bool`
    - **v1 `from_storage`**: Add `is_split_payment: intent.split_payments.is_some()`
    - **v2 struct** (`#[cfg(feature = "v2")] KafkaPaymentIntentEvent`): Add field `pub is_split_payment: bool`
    - **v2 `from_storage`**: Add `is_split_payment: split_payments.is_some()` (variable already bound from destructuring)

  **Must NOT do**:
  - Do NOT use `Option<bool>` — use strict `bool`
  - Do NOT serialize the full `split_payments` JSONB to Kafka — only the boolean
  - Do NOT add any connector-specific logic — just `is_some()` check
  - Do NOT modify any existing fields in the Kafka structs

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Touches 2 files with 4 feature-gated struct variants each. Requires careful attention to v1/v2 parity.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3)
  - **Blocks**: F1-F4
  - **Blocked By**: None (can start immediately)

  **References** (CRITICAL):

  **Pattern References**:
  - `crates/router/src/services/kafka/payment_intent.rs:60` — v1 struct: `pub processor_merchant_id: &'a id_type::MerchantId` — add `is_split_payment: bool` near this position
  - `crates/router/src/services/kafka/payment_intent.rs:107` — v1 `from_storage`: `processor_merchant_id: &intent.processor_merchant_id` — add derivation after this line
  - `crates/router/src/services/kafka/payment_intent.rs:163` — v2 struct: `pub split_payments: Option<&'a payments::SplitPaymentsRequest>` — field already exists on struct, add `is_split_payment: bool` near it
  - `crates/router/src/services/kafka/payment_intent.rs:239` — v2 `from_storage` destructuring: `split_payments` is already bound from `let PaymentIntent { ... split_payments, ... } = intent;`
  - `crates/router/src/services/kafka/payment_intent.rs:296` — v2 constructor: `split_payments: split_payments.as_ref()` — add `is_split_payment: split_payments.is_some()` near this

  **API/Type References**:
  - `crates/hyperswitch_domain_models/src/payments.rs:116` — v1 PaymentIntent: `pub split_payments: Option<common_types::payments::SplitPaymentsRequest>` — confirms field exists in v1 domain model
  - `crates/hyperswitch_domain_models/src/payments.rs:822` — v2 PaymentIntent: same field definition

  **Event file references** (same pattern):
  - `crates/router/src/services/kafka/payment_intent_event.rs:61` — v1 struct: `pub processor_merchant_id: &'a id_type::MerchantId`
  - `crates/router/src/services/kafka/payment_intent_event.rs:198` — v1 `from_storage`: `processor_merchant_id: &intent.processor_merchant_id`
  - `crates/router/src/services/kafka/payment_intent_event.rs:117` — v2 struct: `pub split_payments: Option<&'a payments::SplitPaymentsRequest>`
  - `crates/router/src/services/kafka/payment_intent_event.rs:253` — v2 destructuring: `split_payments` already bound
  - `crates/router/src/services/kafka/payment_intent_event.rs:310` — v2 constructor: `split_payments: split_payments.as_ref()`

  **WHY Each Reference Matters**:
  - The v2 structs already have `split_payments` bound in destructuring — you just need to add `is_split_payment: split_payments.is_some()` to the constructor
  - The v1 structs DON'T have `split_payments` in the struct but the domain model has it — use `intent.split_payments.is_some()`
  - Both files follow identical patterns — changes in `payment_intent.rs` should be mirrored exactly in `payment_intent_event.rs`

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Both v1 and v2 compile with is_split_payment field
    Tool: Bash (cargo check)
    Preconditions: All 4 struct variants updated (2 files × 2 feature flags)
    Steps:
      1. cargo check --features v1 2>&1 | tail -5
      2. Assert exit code 0
      3. cargo check --features v2 2>&1 | tail -5
      4. Assert exit code 0
    Expected Result: Both compile with zero errors
    Failure Indicators: Compilation error mentioning is_split_payment, missing field, or type mismatch
    Evidence: .sisyphus/evidence/task-2-compile-v1.txt, .sisyphus/evidence/task-2-compile-v2.txt

  Scenario: is_split_payment field exists in all 4 struct definitions
    Tool: Bash (grep)
    Preconditions: Files modified
    Steps:
      1. grep -c "is_split_payment" crates/router/src/services/kafka/payment_intent.rs
      2. Assert count >= 4 (2 struct definitions + 2 from_storage derivations)
      3. grep -c "is_split_payment" crates/router/src/services/kafka/payment_intent_event.rs
      4. Assert count >= 4 (same pattern)
    Expected Result: Each file has at least 4 occurrences
    Failure Indicators: Count < 4 in either file — means a v1 or v2 path was missed
    Evidence: .sisyphus/evidence/task-2-field-count.txt

  Scenario: No Option<bool> used for is_split_payment
    Tool: Bash (grep)
    Preconditions: Files modified
    Steps:
      1. grep "Option.*is_split_payment\|is_split_payment.*Option" crates/router/src/services/kafka/payment_intent.rs
      2. Assert zero matches
      3. Same for payment_intent_event.rs
    Expected Result: Zero matches — field is strict bool, not Option<bool>
    Failure Indicators: Any match — nullable semantics leaking in
    Evidence: .sisyphus/evidence/task-2-no-nullable.txt
  ```

  **Commit**: YES (Commit 2)
  - Message: `feat(kafka): derive is_split_payment in payment intent kafka payloads`
  - Files: `crates/router/src/services/kafka/payment_intent.rs`, `crates/router/src/services/kafka/payment_intent_event.rs`
  - Pre-commit: `cargo check --features v1 && cargo check --features v2`

---

- [ ] 3. Analytics API Models — Add `IsSplitPayment` dimension, filter, and bucket identifier

  **What to do**:
  - Open `crates/api_models/src/analytics/payment_intents.rs`
  - **PaymentIntentDimensions enum** (line 59-78): Add `IsSplitPayment` variant. No strum/serde rename needed — `snake_case` serialization will produce `is_split_payment` automatically.
  - **PaymentIntentFilters struct** (line 14-41): Add `#[serde(default)] pub is_split_payment: Vec<bool>` field
  - **PaymentIntentMetricsBucketIdentifier struct** (line 154-173): Add `pub is_split_payment: Option<bool>` field
  - **`PaymentIntentMetricsBucketIdentifier::new()`** (line 177-208): Add `is_split_payment: Option<bool>` parameter and assignment
  - **`Hash` impl** (line 211-226): Add `self.is_split_payment.hash(state);`
  - **Note**: `PartialEq` impl delegates to Hash, so it's automatically covered

  **Must NOT do**:
  - Do NOT add any new metric variants to `PaymentIntentMetrics` enum
  - Do NOT modify `PaymentIntentMetricsBucketValue` — no new metric output fields
  - Do NOT change the serialization of existing dimensions

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Multiple related changes in one file that must be internally consistent. Touches enum, struct, and impl blocks.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2)
  - **Blocks**: T4, T5, F1-F4
  - **Blocked By**: None (can start immediately)

  **References** (CRITICAL):

  **Pattern References**:
  - `crates/api_models/src/analytics/payment_intents.rs:59-78` — `PaymentIntentDimensions` enum — add `IsSplitPayment` after `ErrorReason`. Follow the pattern of variants without strum/serde renames (like `Currency`, `ProfileId`).
  - `crates/api_models/src/analytics/payment_intents.rs:14-41` — `PaymentIntentFilters` struct — add `is_split_payment: Vec<bool>` following the `#[serde(default)]` pattern of other fields.
  - `crates/api_models/src/analytics/payment_intents.rs:154-173` — `PaymentIntentMetricsBucketIdentifier` struct — add `is_split_payment: Option<bool>`.
  - `crates/api_models/src/analytics/payment_intents.rs:177-208` — `new()` constructor — add parameter and assignment.
  - `crates/api_models/src/analytics/payment_intents.rs:211-226` — `Hash` impl — add `.hash(state)` call.

  **WHY Each Reference Matters**:
  - The `PaymentIntentDimensions` enum is the single source of truth for which dimensions exist. Adding a variant here makes the compiler enforce exhaustive handling everywhere it's matched.
  - The `PaymentIntentFilters` struct defines what the API accepts as filter input.
  - The `PaymentIntentMetricsBucketIdentifier` defines how metrics are grouped — `Option<bool>` here because grouping may or may not include this dimension.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: IsSplitPayment variant exists in PaymentIntentDimensions enum
    Tool: Bash (grep)
    Preconditions: File modified
    Steps:
      1. grep "IsSplitPayment" crates/api_models/src/analytics/payment_intents.rs
      2. Assert at least 1 match in the enum definition
    Expected Result: IsSplitPayment appears as an enum variant
    Failure Indicators: No match
    Evidence: .sisyphus/evidence/task-3-enum-variant.txt

  Scenario: is_split_payment field exists in filters and bucket identifier
    Tool: Bash (grep)
    Preconditions: File modified
    Steps:
      1. grep -c "is_split_payment" crates/api_models/src/analytics/payment_intents.rs
      2. Assert count >= 5 (enum, filter field, bucket field, new() param, hash call)
    Expected Result: Count >= 5
    Failure Indicators: Count < 5 — means a location was missed
    Evidence: .sisyphus/evidence/task-3-field-count.txt

  Scenario: Compilation succeeds with new dimension
    Tool: Bash (cargo check)
    Preconditions: Only this file modified (no downstream wiring yet — may produce warnings but should compile)
    Steps:
      1. cargo check 2>&1 | grep -i "error" | head -10
      2. Note: Non-exhaustive match warnings are EXPECTED and will be resolved in Tasks 4-5
    Expected Result: No compilation errors (warnings about non-exhaustive matches are acceptable)
    Failure Indicators: Hard compilation error in this file
    Evidence: .sisyphus/evidence/task-3-compile.txt
  ```

  **Commit**: YES (Commit 3)
  - Message: `feat(analytics): add IsSplitPayment dimension to payment intent analytics API models`
  - Files: `crates/api_models/src/analytics/payment_intents.rs`
  - Pre-commit: `cargo check`

- [ ] 4. Analytics Query/Filter/Metric Row — Wire `is_split_payment` into analytics query layer

  **What to do**:
  - **File 1**: `crates/analytics/src/payment_intents/types.rs`
    - In the `QueryFilter<T> for PaymentIntentFilters` impl (line 14-96): Add a new filter clause block for `is_split_payment`:
      ```rust
      if !self.is_split_payment.is_empty() {
          builder
              .add_filter_in_range_clause(PaymentIntentDimensions::IsSplitPayment, &self.is_split_payment)
              .attach_printable("Error adding is_split_payment filter")?;
      }
      ```
    - Add this after the `customer_id` filter block and before `Ok(())`

  - **File 2**: `crates/analytics/src/payment_intents/filters.rs`
    - In the `PaymentIntentFilterRow` struct (line 52-67): Add `pub is_split_payment: Option<bool>` field
    - This struct represents a row returned from the filter query — `Option` because the column may not be the one being queried

  - **File 3**: `crates/analytics/src/payment_intents/metrics.rs`
    - In the `PaymentIntentMetricRow` struct (line 34-55): Add `pub is_split_payment: Option<bool>` field
    - This struct represents a row returned from a metrics query — `Option` because the column is optional in query results

  **Must NOT do**:
  - Do NOT modify any existing filter clauses
  - Do NOT add custom SQL for boolean handling — use the same `add_filter_in_range_clause` pattern as other fields
  - Do NOT modify metric calculation logic in the accumulator
  - Do NOT touch any files in `metrics/` subdirectories (the metric implementations don't need changes — they inherit dimensions from the framework)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Touches 3 files in the analytics crate with related but distinct changes. Must understand the query builder pattern.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Task 5)
  - **Blocks**: F1-F4
  - **Blocked By**: T3 (needs `IsSplitPayment` variant in `PaymentIntentDimensions`)

  **References** (CRITICAL):

  **Pattern References**:
  - `crates/analytics/src/payment_intents/types.rs:82-94` — `customer_id` filter clause — the last filter block before `Ok(())`. Follow this exact pattern for `is_split_payment`, using `PaymentIntentDimensions::IsSplitPayment` as the dimension.
  - `crates/analytics/src/payment_intents/filters.rs:52-67` — `PaymentIntentFilterRow` — add `is_split_payment: Option<bool>` following the pattern of other `Option<String>` fields. Boolean fields use `Option<bool>` here.
  - `crates/analytics/src/payment_intents/metrics.rs:34-55` — `PaymentIntentMetricRow` — add `is_split_payment: Option<bool>` following the same row pattern.

  **WHY Each Reference Matters**:
  - `types.rs` is where filter input is translated into SQL WHERE clauses. Missing this means the dimension is registered but cannot be filtered.
  - `filters.rs` `PaymentIntentFilterRow` is deserialized from ClickHouse query results for filter value discovery. Missing this means the API can't list available filter values.
  - `metrics.rs` `PaymentIntentMetricRow` is deserialized from ClickHouse metric queries. Missing this means the dimension can't be part of query results for grouping.

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Filter clause added in types.rs
    Tool: Bash (grep)
    Preconditions: File modified
    Steps:
      1. grep "is_split_payment" crates/analytics/src/payment_intents/types.rs
      2. Assert at least 2 matches (the filter check + the dimension reference)
    Expected Result: Filter clause for IsSplitPayment exists
    Failure Indicators: Zero matches
    Evidence: .sisyphus/evidence/task-4-filter-clause.txt

  Scenario: Field added to both row structs
    Tool: Bash (grep)
    Preconditions: Files modified
    Steps:
      1. grep "is_split_payment" crates/analytics/src/payment_intents/filters.rs
      2. Assert at least 1 match
      3. grep "is_split_payment" crates/analytics/src/payment_intents/metrics.rs
      4. Assert at least 1 match
    Expected Result: Both files contain the field
    Failure Indicators: Missing from either file
    Evidence: .sisyphus/evidence/task-4-row-fields.txt

  Scenario: Compilation succeeds with all analytics changes
    Tool: Bash (cargo check)
    Preconditions: Tasks 3 and 4 both complete
    Steps:
      1. cargo check 2>&1 | grep -i "error" | head -10
      2. Assert exit code 0 or only non-exhaustive warnings from core.rs (resolved in Task 5)
    Expected Result: Compiles without errors
    Failure Indicators: Compilation error in types.rs, filters.rs, or metrics.rs
    Evidence: .sisyphus/evidence/task-4-compile.txt
  ```

  **Commit**: YES (Commit 4)
  - Message: `feat(analytics): wire is_split_payment filter/query/metric row in analytics layer`
  - Files: `crates/analytics/src/payment_intents/types.rs`, `crates/analytics/src/payment_intents/filters.rs`, `crates/analytics/src/payment_intents/metrics.rs`
  - Pre-commit: `cargo check`

---

- [ ] 5. Analytics Core + Dimension Listing — Register `IsSplitPayment` in core matching and utils

  **What to do**:
  - **File 1**: `crates/analytics/src/payment_intents/core.rs`
    - In the `get_filters` function, find the large `match dim { ... }` block (line 431-444). Add a new arm:
      ```rust
      PaymentIntentDimensions::IsSplitPayment => fil.is_split_payment.map(|i| i.to_string()),
      ```
    - This maps the filter row's boolean to a string representation for the filter values response.

  - **File 2**: `crates/analytics/src/utils.rs`
    - In the `get_payment_intent_dimensions()` function (line 34-49): Add `PaymentIntentDimensions::IsSplitPayment` to the vec.

  - **Bucket identifier wiring** — verify that all metrics that construct `PaymentIntentMetricsBucketIdentifier::new()` pass the new `is_split_payment` parameter. Check these files:
    - `crates/analytics/src/payment_intents/metrics/payment_intent_count.rs` (line 100)
    - `crates/analytics/src/payment_intents/metrics/payment_processed_amount.rs`
    - `crates/analytics/src/payment_intents/metrics/payments_success_rate.rs`
    - `crates/analytics/src/payment_intents/metrics/smart_retried_amount.rs`
    - `crates/analytics/src/payment_intents/metrics/successful_smart_retries.rs`
    - `crates/analytics/src/payment_intents/metrics/total_smart_retries.rs`
    - And all corresponding `sessionized_metrics/` counterparts
    - Each call to `PaymentIntentMetricsBucketIdentifier::new()` needs the new `is_split_payment` parameter added (from `i.is_split_payment`)

  **Must NOT do**:
  - Do NOT modify metric accumulation logic or math
  - Do NOT add new metric variants or metric dispatch arms in `core.rs`
  - Do NOT change the order of existing match arms
  - Do NOT refactor surrounding code

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Multiple files need coordinated changes. The bucket identifier wiring spans ~13 metric files. Must be thorough.
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 2 (with Task 4)
  - **Blocks**: F1-F4
  - **Blocked By**: T3 (needs `IsSplitPayment` variant), T4 (needs `is_split_payment` on filter/metric rows)

  **References** (CRITICAL):

  **Pattern References**:
  - `crates/analytics/src/payment_intents/core.rs:431-444` — `get_filters` match block — add `IsSplitPayment` arm. Follow pattern of `PaymentIntentDimensions::ErrorReason => fil.error_reason` (the last current arm).
  - `crates/analytics/src/utils.rs:34-49` — `get_payment_intent_dimensions()` vec — add `PaymentIntentDimensions::IsSplitPayment` to the list. Follow pattern of other entries.
  - `crates/analytics/src/payment_intents/metrics/payment_intent_count.rs:100-123` — `PaymentIntentMetricsBucketIdentifier::new()` call — each metric file constructs this. The new `is_split_payment` parameter must be passed from `i.is_split_payment` (where `i` is the `PaymentIntentMetricRow`).

  **Metric files that construct BucketIdentifier (ALL need updating)**:
  - `crates/analytics/src/payment_intents/metrics/payment_intent_count.rs`
  - `crates/analytics/src/payment_intents/metrics/payment_processed_amount.rs`
  - `crates/analytics/src/payment_intents/metrics/payments_success_rate.rs`
  - `crates/analytics/src/payment_intents/metrics/smart_retried_amount.rs`
  - `crates/analytics/src/payment_intents/metrics/successful_smart_retries.rs`
  - `crates/analytics/src/payment_intents/metrics/total_smart_retries.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/payment_intent_count.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/payment_processed_amount.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/payments_success_rate.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/payments_distribution.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/smart_retried_amount.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/successful_smart_retries.rs`
  - `crates/analytics/src/payment_intents/metrics/sessionized_metrics/total_smart_retries.rs`

  **WHY Each Reference Matters**:
  - `core.rs` `get_filters` is the ONLY place that maps dimensions to filter row values. Missing this means the filter discovery endpoint won't return `is_split_payment` values.
  - `utils.rs` lists dimensions for the API's dimension listing endpoint. Missing this means the dimension won't appear in the available dimensions response.
  - Every metric file that constructs `PaymentIntentMetricsBucketIdentifier::new()` must pass the new parameter or compilation will fail (the constructor signature changed in Task 3).

  **Acceptance Criteria**:

  **QA Scenarios (MANDATORY):**

  ```
  Scenario: Full dual-feature compilation succeeds
    Tool: Bash (cargo check)
    Preconditions: All Tasks 1-5 complete
    Steps:
      1. cargo check --features v1 2>&1 | tail -5
      2. Assert exit code 0
      3. cargo check --features v2 2>&1 | tail -5
      4. Assert exit code 0
    Expected Result: Both feature flags compile cleanly with zero errors and zero warnings about non-exhaustive matches
    Failure Indicators: Any compilation error or non-exhaustive match warning involving PaymentIntentDimensions
    Evidence: .sisyphus/evidence/task-5-compile-v1.txt, .sisyphus/evidence/task-5-compile-v2.txt

  Scenario: IsSplitPayment in dimension listing
    Tool: Bash (grep)
    Preconditions: utils.rs modified
    Steps:
      1. grep "IsSplitPayment" crates/analytics/src/utils.rs
      2. Assert at least 1 match
    Expected Result: IsSplitPayment appears in get_payment_intent_dimensions()
    Failure Indicators: Zero matches
    Evidence: .sisyphus/evidence/task-5-utils-dimension.txt

  Scenario: IsSplitPayment in core filter matching
    Tool: Bash (grep)
    Preconditions: core.rs modified
    Steps:
      1. grep "IsSplitPayment" crates/analytics/src/payment_intents/core.rs
      2. Assert at least 1 match
    Expected Result: Match arm exists in get_filters
    Failure Indicators: Zero matches
    Evidence: .sisyphus/evidence/task-5-core-match.txt

  Scenario: All metric files pass is_split_payment to bucket identifier
    Tool: Bash (grep)
    Preconditions: Metric files updated
    Steps:
      1. grep -r "is_split_payment" crates/analytics/src/payment_intents/metrics/ --include="*.rs" | wc -l
      2. Assert count >= 13 (one per metric file)
    Expected Result: All 13 metric files reference is_split_payment
    Failure Indicators: Count < 13 — means a metric file was missed
    Evidence: .sisyphus/evidence/task-5-metric-files.txt

  Scenario: Full test suite passes
    Tool: Bash (cargo test)
    Preconditions: All changes complete
    Steps:
      1. cargo test 2>&1 | tail -20
      2. Assert "test result: ok" in output
      3. Assert zero failures
    Expected Result: All existing tests pass with zero regressions
    Failure Indicators: Any test failure
    Evidence: .sisyphus/evidence/task-5-test-suite.txt
  ```

  **Commit**: YES (Commit 5)
  - Message: `feat(analytics): register IsSplitPayment in core dimension listing and filter matching`
  - Files: `crates/analytics/src/payment_intents/core.rs`, `crates/analytics/src/utils.rs`, and all 13 metric files listed above
  - Pre-commit: `cargo check --features v1 && cargo check --features v2 && cargo test`

---

## Final Verification Wave (MANDATORY — after ALL implementation tasks)

> 4 review agents run in PARALLEL. ALL must APPROVE. Present consolidated results to user and get explicit "okay" before completing.

- [ ] F1. **Plan Compliance Audit** — `oracle`
  Read the plan end-to-end. For each "Must Have": verify implementation exists (read file, grep for `is_split_payment`). For each "Must NOT Have": search codebase for forbidden patterns (nullable `Option<bool>`, connector-specific branching, new metric definitions). Check evidence files exist in `.sisyphus/evidence/`. Compare deliverables against plan.
  Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **Code Quality Review** — `unspecified-high`
  Run `cargo check --features v1`, `cargo check --features v2`, `cargo test`. Review all changed files for: `as any`/`unwrap()` in new code, missing match arms, inconsistent boolean semantics. Check for dead code, unused imports, missing documentation on public enums.
  Output: `Build v1 [PASS/FAIL] | Build v2 [PASS/FAIL] | Tests [N pass/N fail] | Files [N clean/N issues] | VERDICT`

- [ ] F3. **Real Manual QA** — `unspecified-high`
  Start from clean state. Execute EVERY QA scenario from EVERY task — follow exact steps, capture evidence. Test cross-task integration: verify `is_split_payment` flows end-to-end from Kafka struct derivation through analytics API models. Save to `.sisyphus/evidence/final-qa/`.
  Output: `Scenarios [N/N pass] | Integration [N/N] | Edge Cases [N tested] | VERDICT`

- [ ] F4. **Scope Fidelity Check** — `deep`
  For each task: read "What to do", read actual diff (`git log`/`git diff`). Verify 1:1 — everything in spec was built (no missing), nothing beyond spec was built (no creep). Check "Must NOT do" compliance. Detect cross-task contamination. Flag unaccounted changes.
  Output: `Tasks [N/N compliant] | Contamination [CLEAN/N issues] | Unaccounted [CLEAN/N files] | VERDICT`

---

## Commit Strategy

| Commit | Message | Files | Pre-commit |
|--------|---------|-------|------------|
| 1 | `feat(analytics): add is_split_payment to clickhouse payment_intents schema` | `payment_intents.sql` | — |
| 2 | `feat(kafka): derive is_split_payment in payment intent kafka payloads` | `payment_intent.rs`, `payment_intent_event.rs` | `cargo check --features v1 && cargo check --features v2` |
| 3 | `feat(analytics): add IsSplitPayment dimension to payment intent analytics API models` | `api_models/analytics/payment_intents.rs` | `cargo check` |
| 4 | `feat(analytics): wire is_split_payment filter/query/metric row in analytics layer` | `types.rs`, `filters.rs`, `metrics.rs` | `cargo check` |
| 5 | `feat(analytics): register IsSplitPayment in core dimension listing and filter matching` | `core.rs`, `utils.rs` | `cargo check --features v1 && cargo check --features v2 && cargo test` |

---

## Success Criteria

### Verification Commands
```bash
cargo check --features v1   # Expected: compiles with zero errors
cargo check --features v2   # Expected: compiles with zero errors
cargo test                  # Expected: all tests pass, zero new failures
grep -c "is_split_payment" crates/analytics/docs/clickhouse/scripts/payment_intents.sql  # Expected: 3+ (queue, storage, MV)
grep "IsSplitPayment" crates/api_models/src/analytics/payment_intents.rs  # Expected: present in PaymentIntentDimensions enum
grep "IsSplitPayment" crates/analytics/src/utils.rs  # Expected: present in get_payment_intent_dimensions()
grep "is_split_payment" crates/analytics/src/payment_intents/core.rs  # Expected: present in get_filters match
```

### Final Checklist
- [ ] All "Must Have" present
- [ ] All "Must NOT Have" absent
- [ ] Both v1 and v2 compile without errors
- [ ] All tests pass
- [ ] ClickHouse schema has `is_split_payment` in all 3 tables
- [ ] Kafka events derive `is_split_payment` correctly for both v1 and v2
- [ ] Analytics API exposes `IsSplitPayment` as a dimension
- [ ] Filtering and grouping by `is_split_payment` works in query builder

