### Improvements in error related communication on analytics

1. Part 1: creating new metrics using standardised_code

- Make use of standardised_code instead of existing unified_code as standardised_code has better communication about the errors
- Build new graphs using this variable

**Flow: How it gets populated**                                                

1.   Connector returns an error (error_code + error_message)                    
2.   GSM lookup matches the connector error → retrieves standardised_code,description, user_guidance_message                                           
3. These get written into payment_attempt.error_details JSONB under unified_details 

**Implementation**

- Column should be exposed in payment_attempts of clickhouse before we can make use of it
- Some possible metrics:

1. Failure Distribution by Standardised Code
Like the existing FailureReasons metric (which uses error_message), but with normalized categories instead of raw connector-specific strings. Today error_message gives you hundreds of connector-specific strings ("Your card was declined", "DECLINED", "card_declined", "05") — standardised_code collapses these into ~46 clean buckets

2. Failure Count / Failure Rate per Standardised Code
  - Count of failures grouped by standardised_code over time
  - % of total failures attributed to each code
  - Allows merchants to answer: "What's my #1 failure reason this week?"

3. Standardised Code x Connector (cross-dimension)
  - Which connectors produce the most InsufficientFunds vs InvalidCardNumber vs
  SuspectedFraud
  - Identify if a specific connector has disproportionate
  DownstreamTechnicalIssue failures (connector health signal)

4. Standardised Code x Payment Method / Card Network
  - InvalidCvv or InvalidExpiryDate broken down by card network (Visa vs
  Mastercard)
  - PaymentMethodIssue by payment_method_type (wallets vs cards vs bank
  transfers)

5. Success Rate excluding specific Standardised Codes

  - Success rate excluding PaymentCancelledByUser (user-initiated, not a real
  failure)
  - Success rate excluding AuthenticationRequired / 3DS codes (not processor
  failures)
  - Gives merchants a "true failure rate" by filtering out noise

6. Retry Effectiveness per Standardised Code

  - Which standardised_code values are retried and succeed on retry vs which
  always fail
  - e.g., IssuerUnavailable may succeed on retry, CardLostOrStolen never will
  - Helps tune smart retry rules

7. Standardised Code Trends over Time (time-series)

  - Spike detection: sudden increase in DownstreamTechnicalIssue = connector
  outage
  - Gradual increase in SuspectedFraud = possible fraud pattern emerging
  - Seasonal patterns in InsufficientFunds

Part 2: creating new metrics using error_reason
🧠 1. Required Data to Identify “Recovered Errors”
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Step | Fields Required
-- | --
Attempt 1 (Failed) | error_code, error_message, error_reason, standardised_code, connector
Attempt 2 (Success) | status = success, connector (which succeeded)
Correlation Needed | payment_id to link multiple attempts together
Technical Requirement | JOIN between attempts OR attempts ↔ intents

⚙️ 2. Current Approach (No JOINs)
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Technique | Table | Field | Purpose
-- | -- | -- | --
First Attempt Flag | sessionizer_payment_attempts | first_attempt (boolean) | Identifies whether attempt is first
Attempt Count | payment_intents | attempt_count | Derives if payment was retried (attempt_count > 1)
Failure Grouping | sessionizer_payment_attempts | (error_reason, first_attempt) | Separates original failures vs retry failures

⚠️ 3. Limitation of Current Approach
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Capability | Supported? | Explanation
-- | -- | --
Count failures by error | ✅ | Aggregation works
Count retries | ✅ | Using attempt_count / first_attempt
Identify recovered errors | ❌ | No linkage between attempts
Map failure → success | ❌ | Requires correlation across attempts


🚀 4. Recommended Solution — Precompute at Write Time
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
New Column | Source | Description
-- | -- | --
recovered_from_error_code | Previous attempt error_code | Error code that got recovered
recovered_from_error_reason | Previous attempt error_reason | Reason that got recovered
recovered_from_standardised_code | Previous attempt standardised_code | Normalized error recovered
recovered_from_connector | Previous attempt connector | Connector where failure occurred

5. Final Query (No JOIN Needed)
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Query Logic | Description
-- | --
WHERE status = 'success' | Only successful attempts
AND recovered_from_error_code IS NOT NULL | Ensures it was a retry recovery
Single-table scan | No JOIN required

Possible metrics
 1. Recovery Rate by Standardised Code

  - Of all payments that failed with InsufficientFunds, what % were eventually
  recovered?
  - Shows which errors are "recoverable" vs "terminal"
  - Query: count(recovered_from_standardised_code = X AND status = success) /
  count(standardised_code = X AND status = failure)

  2. Connector Recovery Matrix

  - "Connector A failed with error X → Connector B saved it"
  - Heatmap of recovered_from_connector x connector (the successful one)
  - Reveals which connector pairs work well as fallback routes

  3. Best Recovery Connector per Error

  - For IssuerUnavailable, which connector recovers the most?
  - For DownstreamTechnicalIssue, which connector is the best fallback?
  - Directly actionable for routing rule configuration

  4. Recovery Rate by Connector

  - "Connector B recovers X% of failures routed to it as retry"
  - Helps rank connectors not just by primary success rate, but by their rescue
  capability

  5. Revenue Recovered

  - SUM(amount) WHERE recovered_from_standardised_code IS NOT NULL AND status =
  success
  - Broken down by standardised_code, connector, payment_method
  - Direct dollar value of smart retries — the money metric for justifying retry
   infrastructure

  6. Revenue Recovered by Standardised Code

  - "Retrying IssuerUnavailable errors recovered $X this month"
  - "Retrying SuspectedFraud errors recovered $0" (confirms these shouldn't be
  retried)
  - Prioritizes which error categories to invest retry logic in
