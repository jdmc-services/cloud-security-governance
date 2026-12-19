# Would you retry 1,500 payments?

**The Executive Technology Brief · 02 · FinTech | James D. McClain, MBA**

A customer sees an $80 charge. The merchant sees an unpaid order. Your system is back online. What evidence would you need before asking the customer to pay again?

[Open the practice worksheet](payment-review.csv) · [Download CSV](https://raw.githubusercontent.com/jdmc-services/cloud-security-governance/main/fintech/payment-review.csv) · [Cloud governance framework](../README.md)

## The incident

In this fictional exercise, the payment platform fails at 10:00 a.m. The restored ledger ends at 9:45 a.m. Processor records show 1,500 requests in the intervening 15 minutes, averaging $80 each.

**$120,000 is the value of requests under review. Actual losses remain unknown.** A missing ledger entry alone cannot tell you whether money moved.

## Run a 15-minute team exercise

**Minutes 1–5 · Establish the scope.** Pause bulk retries for the affected requests. Have payments operations preserve the original records, agree on the time zone and reconcile order references against processor attempts. Include late responses. Check amounts and currencies, and flag any order with multiple attempts.

**Minutes 6–10 · Make five decisions.** Open the CSV in a spreadsheet. The five fictional orders are independent examples from the incident. For each, enter the next action, owner, evidence needed and next review time. Decide what support can safely tell the customer. Use only synthetic data here. Keep real payment and customer records in approved private systems.

**Minutes 11–15 · Challenge the decision.** Ask a second reviewer to explain which order could be charged twice and which order needs a bank or processor follow-up. Compare your answers below.

<details>
<summary><strong>Facilitator’s answer key</strong></summary>

| Order | Recommended action | Evidence and owner |
| --- | --- | --- |
| A101 | Do not retry. Repair the missing ledger entry through an approved adjustment. | Finance verifies the settlement reference and checks that the adjustment posts once. |
| A102 | Hold. Tell the customer the payment is pending and give a time for the next update. | Payments operations checks the processor again for a final status. |
| A103 | Consider a retry only after approval. | Payments operations confirms final failure, rules out other successful or pending attempts and checks customer authorization and provider retry rules. |
| A104 | Escalate the amount mismatch. Do not collect the difference automatically. | Finance compares the order, capture and settlement records and resolves the $20 variance. |
| A105 | Block another attempt and investigate a possible duplicate. | Payments operations checks both settlement references against the same order. If duplicated, follow the approved refund process and confirm the customer outcome. |

**Debrief:** A103 is the only potential retry. A105 shows why matching the first successful payment can hide a second charge.

</details>

## What would automation save?

Assume each request takes $4 of staff time to review. Suppose software reliably resolves 90% of requests, leaving every ambiguous case for human review.

| Approach | Manual reviews | Labor cost |
| --- | ---: | ---: |
| Review every request | 1,500 | $6,000 |
| Review exceptions | 150 | $600 |
| Difference | 1,350 | $5,400 |

The $5,400 estimate covers labor for one incident before software, validation and oversight costs. At a 70% match rate, 450 reviews cost $1,800 and the difference falls to $4,200. Test match accuracy on known exceptions before relying on savings.

## Close the incident

Ask the incident lead to complete this handoff in a private record.

> Of 1,500 requests, ___ have verified outcomes and ___ remain open. The open items total $___ in request value. The next update is due at ___ from ___. Finance confirmed ___ duplicate charges and $___ in realized losses, or marked these figures unknown.

Track time to account for every request and any duplicate charges caused by recovery. Close only after Finance reconciles totals, verifies corrections and records customer follow-up. Use the [evidence template](../evidence-template.md) to document the result.

For an example of how one provider handles repeat requests, see [Stripe’s idempotency guidance](https://docs.stripe.com/api/idempotent_requests). Verify your processor’s rules before acting.
