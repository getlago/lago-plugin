---
name: invoice-investigation
description: Investigate a Lago invoice, fee or usage discrepancy through the Lago MCP tools. Use when the user asks why an invoice is wrong, higher or lower than expected, missing usage, duplicated, failed to pay, or needs a credit note, refresh, retry or void. Also use when usage in Lago doesn't match the user's own records.
---

# Investigate an invoice or usage discrepancy

Work from evidence in Lago. Every claim in the answer should trace back to a tool result.

## Steps

1. **Find the invoice.** Use `find_invoice_by_number` for a number like `LAG-1234-005`, `get_invoice` for an ID, or `list_customer_invoices` for a customer and period.
2. **Break it down.** Call `list_fees` for the invoice. For each fee, note the charge, units, unit amount, amount, and the period it covers. Note taxes, coupons, credits, wallet credits and prepaid amounts applied.
3. **Compare.** Pick the baseline the user cares about: the previous invoice, the plan's price, or their own usage numbers. Get the plan with `get_plan` and its subscription with `get_subscription`. Show the difference fee by fee.
4. **Trace usage.** For usage fees, use `list_events` filtered to the subscription and period. Look for these common causes:
   - events sent with the wrong `external_subscription_id` or metric `code`;
   - a missing or late `timestamp`, so the event landed in another period;
   - duplicates that reused or skipped `transaction_id`;
   - a plan change, upgrade, downgrade or proration mid-period;
   - a charge model surprise, such as graduated vs volume tiers.
   For the current period, `get_customer_current_usage` shows what Lago has counted so far.
5. **Check money movement.** Use `list_credit_notes` and `list_customer_payments` for the customer. Check the invoice's `payment_status` and `status` (draft, finalized, voided).
6. **Explain.** Give a short answer first: the cause, the amount, and the evidence. Then the fee-by-fee table.
7. **Propose a fix. Don't apply it.** Options include `refresh_invoice` (draft only), `create_credit_note`, `void_invoice`, `retry_invoice_payment`, or correcting future events. State what each one does to the customer and to the books. Act only on the user's explicit yes, and only on the option they chose.

## Rules

- Amounts in Lago are in cents. Show currency and both forms.
- Voiding, credit notes and payment retries affect the customer and accounting. Treat them as irreversible and confirm each one.
- If evidence is missing, say what is missing and which tool or export would settle it. Don't guess.
