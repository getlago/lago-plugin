---
name: billing-setup
description: Set up usage-based, subscription or hybrid pricing in Lago through the Lago MCP tools. Use when the user wants to create or change a billable metric, plan, charge, customer or subscription in Lago, model a pricing page in Lago, or check that a new plan bills the right amount. Examples include per-token, per-API-call, per-seat plus usage, tiered, volume, package and free-tier pricing.
---

# Set up pricing in Lago

Lago is the source of truth. Read current state with the Lago MCP tools before proposing anything, and never invent IDs, codes or amounts.

## Steps

1. **Understand the pricing.** Restate it as: who pays, what unit they pay for, the price per unit, any free allowance, the billing period, the currency, and any fixed subscription fee. Ask one question at a time if something is missing.
2. **Check what exists.** Call `list_billable_metrics` and `list_plans`. Reuse a matching metric or plan instead of creating a duplicate.
3. **Propose the model.** Show a short table before any write:
   - billable metric: `code`, aggregation (`count_agg`, `sum_agg`, `max_agg`, `unique_count_agg`, `latest_agg` or `weighted_sum_agg`), `field_name` when it sums or maxes a property, and whether it is recurring;
   - plan: `code`, interval, `amount_cents`, currency, `pay_in_advance`, trial days;
   - each charge: metric, charge model (`standard`, `graduated`, `volume`, `package`, `percentage`), its properties, and `pay_in_advance`.
   Add one worked example: "1,250,000 calls in a month cost ...". Check the arithmetic.
4. **Confirm, then write.** After the user says yes, call `create_billable_metric`, then `create_plan` with its charges. Change an existing plan with `update_plan` only after showing what changes. Plan changes can affect live subscriptions: say so.
5. **Attach a customer, if asked.** Use `get_customer` or `create_customer`, then `create_subscription` with an explicit `external_id`. Confirm the plan, start date and billing time first.
6. **Prove it.** Offer to send one test event with `create_event` (a unique `transaction_id`, the customer's `external_subscription_id`, the metric `code`, and an explicit `timestamp`). Then call `get_customer_current_usage` or `preview_invoice` and compare the amount with the worked example. Report any difference. Don't explain it away.

## Rules

- Amounts in Lago are in cents. Convert carefully and show both.
- Every create, update and delete needs the user's explicit yes in this conversation. A yes covers only the change you described.
- Prefer a sandbox organization for trials. If you can't tell whether the organization is production, ask.
- Never ask the user to paste an API key into the chat. The key lives in the plugin settings.
- If a tool returns an error, show the error message and what it means. Don't retry a write blindly.
