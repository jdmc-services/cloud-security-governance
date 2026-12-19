# Executive scorecard and evidence record

[Executive overview](README.md) · [Control criteria](governance-checklist.md)

## Fictional example — order processing

**Decision requested** · Approve a seven-day recovery improvement exercise capped at $2,000. The business owner must decide how to handle potential missing orders until the retest.

| Control | Finding | Status | Next decision |
| --- | --- | --- | --- |
| MFA | 12 of 12 administrators covered by effective policy and sign-in review | Verified | Recheck after identity changes |
| Least privilege | 18 of 18 grants matched current approvals and duties | Verified | Review at next role change |
| Logging | Events arrived from two of three environments. Third environment lacks a test record. | Unverified | Obtain a trace within two days |
| Encryption | All 14 stores and 14 backups matched encryption and key policy | Verified | Reconcile after inventory changes |
| Recovery | 78 minutes to restore, 45 minutes of data loss, integrity passed | Gap | Authorize corrective work and retest |

**3 verified · 1 unverified · 1 gap.** The service remains outside recovery tolerance. Counting verified controls cannot quantify the likelihood of an outage.

## Investment decision

The recovery time objective (RTO) limits downtime to 120 minutes. The recovery point objective (RPO) limits lost data to 30 minutes. The restore finished 42 minutes inside the time limit but exceeded the data loss limit by 15 minutes.

At an assumed 20 orders per minute, the excess window contains roughly 300 orders. At $8 per manual reconciliation, that represents up to **$2,400 of incremental labor per comparable incident** if every excess order needs review. This estimate excludes revenue loss and customer impact. Incident frequency is unknown, so annual savings remain uncertain.

| Option | Illustrative cost | Trade-off |
| --- | --- | --- |
| Tune existing recovery and retest | 16 hours × $125 = $2,000 once | Tests whether configuration or process changes can close the gap. Additional storage costs require separate estimates. |
| Buy a recovery tool | $12,000 per year plus deployment | May add capability. Require a trial against the same targets before purchase. |
| Accept the gap temporarily | No immediate purchase | Exposure continues. Require an authorized owner, reconciliation plan and expiry date. |

**Recommendation** · Fund the first option. Have the platform lead inspect backup cadence and replication lag, then repeat the restore within seven days. The application owner validates correctness. Escalate any repeat failure to the service owner for a funding or time-limited risk decision.

## Reusable private record

Copy once per control into a restricted workspace. Keep actual evidence, identifiers and screenshots out of public repositories.

| Field | Enter |
| --- | --- |
| Scope | Service, environment, review window, exclusions |
| Accountability | Business owner, technical lead, independent reviewer |
| Test | Control ID, threshold, population and coverage |
| Evidence | Restricted reference, collection date, method and limitations |
| Result | Observed value, business impact and status |
| Decision | Action, funding limit, approver and due date |
| Residual risk | Interim safeguard, acceptance authority and expiry |
| Closure | Retest date, observed result, evidence and reviewer sign-off |

Use **Verified** when evidence covers the agreed scope and meets the criterion, **Gap** when a test fails, and **Unverified** when evidence is insufficient. Record exceptions separately. A signed exception does not change a failed test.
