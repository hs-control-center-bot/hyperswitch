# Split Payment Analytics for Platform Connectors

## Problem

Merchants using Stripe Connect and Adyen for Platforms process payments through split payment flows. These transactions carry a split_payments JSONB field on the payment_intent table in PostgreSQL, recording the split configuration — charge type, application fees, transfer accounts (Stripe), and split items with amounts and accounts (Adyen).

Today this field exists only in PostgreSQL. It is not propagated to the ClickHouse analytics pipeline. As a result:

- The dashboard cannot distinguish a split payment from a regular payment
- There is no way to see what portion of total processed volume went through split payment flows
- Merchants have no visibility into their split payment adoption or performance
- There is no indicator on individual payment records showing that a payment was a split payment

---

## What We Want

A merchant using split payments should be able to see:

"Of the total amount I processed, how much was processed as split payments?"

This means:

1. A clear split vs non-split breakdown of processed volume — total amount processed through split payments alongside total amount processed overall, shown as both absolute values and a percentage
2. A visual indicator on payment records — when viewing a payment in the dashboard, it should be clear whether that payment was a split payment
3. Filtering capability — the ability to filter payment lists and analytics by split vs non-split

---

## Scope

- Connectors: Stripe Connect and Adyen for Platforms only
- Field: payment_intent.split_payments (JSONB, nullable)
- Core question to answer: What amount was split payments out of the total amount processed?

---

## What Needs to Happen

### Backend — ClickHouse pipeline

The split_payments field is not in the ClickHouse payment_intents table. To power analytics, we need to:

1. Add an is_split_payment (Bool) column to the ClickHouse payment_intents table — derived from split_payments IS NOT NULL
2. Update the Kafka event schema (hyperswitch-payment-intent-events) to include this field
3. Update the ClickHouse queue table, materialized view, and storage table
4. Register IsSplitPayment as a dimension in the analytics API models
5. Add a metric that computes split payment processed amount (SUM(amount) WHERE is_split_payment = true)

---

### Frontend — Dashboard

1. Add a split payment indicator (badge/tag) on the payment detail page when split_payments is present
2. Add a split vs non-split filter to the payments analytics filters
3. Add a summary view showing split payment amount vs total processed amount (card or chart)

---

## What This Enables

| Metric | Definition |
|--------|------------|
| Split Payment Amount | SUM(amount) WHERE is_split_payment = true |
| Total Processed Amount | SUM(amount) |
| Split Payment Share | split_amount / total_amount * 100 |
| Split Payment Count | COUNT WHERE is_split_payment = true |
| Split Payment Success Rate | Existing success rate metric filtered by is_split_payment |

All existing payment analytics metrics (count, success rate, processed amount) become sliceable by the is_split_payment dimension — no new metric definitions needed beyond the split-specific aggregation.

---

## Out of Scope

- Xendit split payments
- Split refund analytics (split_refunds column)
- Platform account hierarchy and merchant management
- Per-destination breakdowns (which connected account received what amount)
- Fee/commission tracking
- Alerting
