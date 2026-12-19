# Five controls for one critical service

[Executive overview](README.md) · [Record a decision](evidence-template.md)

Define the service boundary, review period and approved exceptions first. Use the tests below as a starting point. For each gap identify who can authorize a remedy.

| Control and risk | Accountable lead | Evidence and pass criterion |
| --- | --- | --- |
| 01 · Multifactor authentication — account takeover | Identity lead | Reconcile human administrator lists against effective sign-in policies and exclusions. Verify MFA enforcement for every in-scope admin using policy evaluation and sign-in records. |
| 02 · Least privilege — excess authority | Application owner | Match every effective privileged grant, including inherited roles, to a current approval and job need. Flag expired or orphaned grants. |
| 03 · Audit logging — undetected changes | Security operations lead | Trace a known administrative change from each in-scope environment to the central log store. Confirm actor, time, action and required retention against policy and available history. |
| 04 · Encryption at rest — data disclosure | Data owner | Match each store and backup in inventory to its effective encryption settings. Verify encryption and key management meet the approved data classification policy. |
| 05 · Recovery — interrupted service and lost transactions | Business service owner | Time a restore through application validation. Compare elapsed time and recovered data age at disruption with approved limits. Both must pass, along with integrity checks. |

## Where reviewers can look

| ID | AWS | Microsoft Azure | Google Cloud |
| --- | --- | --- | --- |
| 01 | IAM Identity Center or external identity provider | Microsoft Entra Conditional Access | Cloud Identity or federated identity provider |
| 02 | IAM roles and permission sets | Azure RBAC assignments | IAM allow policies and inherited bindings |
| 03 | CloudTrail | Azure Activity Log | Cloud Audit Logs |
| 04 | Resource encryption settings and AWS KMS | Resource settings and Key Vault | Resource settings and Cloud KMS |
| 05 | AWS Backup restore jobs | Azure Backup restore jobs | Backup and DR restore jobs |

Service names are starting points. For federated access, inspect the enforcing identity provider. For recovery, pair job records with application-level checks.

## Selected standards crosswalk

| ID | NIST CSF 2.0 | NIST SP 800-53 Rev. 5 | ISO/IEC 27001:2022 Annex A | CIS Controls v8.1 | HIPAA Security Rule, where applicable |
| --- | --- | --- | --- | --- | --- |
| 01 | PR.AA-03 | IA-2(1) | 8.5 | 6.5 | §164.312(d) |
| 02 | PR.AA-05 | AC-6 | 8.2 | 6.8 | §164.312(a)(1) |
| 03 | PR.PS-04 | AU-2, AU-11 | 8.15 | 8.2, 8.10 | §164.312(b) |
| 04 | PR.DS-01 | SC-28 | 8.24 | 3.11 | §164.312(a)(2)(iv) |
| 05 | PR.DS-11 | CP-9, CP-10 | 8.13 | 11.5 | §164.308(a)(7)(ii)(A)–(B) |

These are related topics, not equivalent requirements. For example, a general authentication provision alone does not establish the specific MFA test above. Confirm applicable versions and obligations before relying on this crosswalk.

[NIST CSF](https://www.nist.gov/cyberframework) · [SP 800-53](https://doi.org/10.6028/NIST.SP.800-53r5) · [ISO 27001](https://www.iso.org/standard/27001) · [CIS](https://www.cisecurity.org/controls) · [45 CFR Part 164, Subpart C](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C)
