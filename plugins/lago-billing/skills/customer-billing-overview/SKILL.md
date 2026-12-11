---
name: customer-billing-overview
description: Summarize a customer's billing in Lago through the Lago MCP tools. Use when the user asks for a customer's billing status, account review, current usage or spend, open or overdue invoices, payment history, subscriptions, or prep for a customer call, renewal or collections conversation.
---

# Customer billing overview

Read-only by default. This skill makes no changes in Lago.

## Steps

1. **Identify the customer.** Use `get_customer` with the `external_id`. If the user gives a name, use `list_customers` and confirm the match when more than one fits.
2. **Subscriptions.** Call `list_customer_subscriptions`. For each: plan name and code, status, start date, billing time, and next renewal. Get plan details with `get_plan` when pricing matters.
3. **Current period.** Call `get_customer_current_usage` for each active subscription. Report usage per charge and the amount so far.
4. **Invoices.** Call `list_customer_invoices`. Report the last few, plus every invoice that is overdue, failed or pending payment, with totals and due dates.
5. **Payments and credits.** Call `list_customer_payments` and `list_credit_notes`. Note any applied coupons with `list_applied_coupons`.
6. **Summarize.** Lead with three lines: what they pay for, how this period is trending, and anything that needs action (overdue balance, failed payment, usage spike). Then give the details as short tables.

## Rules

- Amounts in Lago are in cents. Show currency and convert.
- Keep customer data in the answer. Don't copy it anywhere else unless the user asks.
- If the user asks to act on what you found, such as retrying a payment, switch to the matching skill and confirm before any change.
