# C16 — Risk Register

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** TO VALIDATE — source risks preserved; candidate risks are not official IDs  
**Source Basis:** C16 initial discovery material provided by the developer. No separate C16 risk-register source file was provided in this task.

## Objective

Preserve the supplied risk identifiers RP02, RP04, and RP12 and separately track additional technical/business risks as candidates for review. Likelihood, impact scoring, owners, and mitigations are not assigned unless stated below.

## Source Risks

| ID | Risk | Initial evidence / status | Potential impact | Follow-up |
|---|---|---|---|---|
| RP02 | Delivery mapping is pending; forecast understanding must be deepened with Bruno and Priscila Luporini. | Recorded in initial discovery; open | Forecast inputs, ownership, and process requirements may remain incomplete | Arrange and document Delivery interviews; validate forecast structure, timing, identifiers, and exceptions |
| RP04 | The global Dynamics 365 project led from India may cover billing, invoices, and PO balances; scope and status need confirmation before assuming a separate solution is required. | Recorded in initial discovery; open | Duplicate capability, conflicting scope, or integration/dependency changes | Confirm global project scope, status, ownership, and relevant interfaces with the appropriate stakeholders |
| RP12 | Bruno started a spreadsheet initiative for balance forecasting; current state and reuse potential are unknown. | Recorded in initial discovery; open | Existing work may be duplicated or a useful capability overlooked | Review the artifact, if available, with Bruno; document status, functionality, source data, and ownership |

## Candidate Risks — Not Official IDs

The identifiers below are local proposed tracking labels only. They are not represented as official program risk IDs. Assess likelihood, impact, owner, and mitigation with stakeholders before treating them as accepted risks.

| Candidate ID | Candidate risk | Basis | Potential impact | Status / follow-up |
|---|---|---|---|---|
| C16-CR-01 | NetCorp balance data may be unreliable or inconsistent. | A consumed PO was reportedly shown with available balance | False assurance or incorrect shortage identification | TO VALIDATE; verify source behavior, correction process, and reconciliation |
| C16-CR-02 | Required source data may be unavailable, stale, incomplete, or updated at incompatible times. | Source formats, ownership, and refresh cadence are unknown | Missed or late warnings; unreliable comparison | TO VALIDATE; inventory sources and define freshness/completeness checks |
| C16-CR-03 | No confirmed criteria currently define how forecast entries map to POs. | Matching identifiers/rules are explicitly unconfirmed | Incorrect or ambiguous association and financial conclusions | TO VALIDATE; obtain approved keys and exception rules before implementation |
| C16-CR-04 | Customer PO issuance or balance-increase timing may not fit the billing cutoff. | Customer process and lead time are unknown | A warning may arrive too late to prevent postponement | TO VALIDATE; confirm the Serasa request path and lead time |
| C16-CR-05 | Financial rules and exceptions are not fully detailed. | BR-001–BR-005 are preliminary | Incorrect calculations, billing treatment, or acceptance decisions | TO VALIDATE; obtain operational and Accounts confirmation; do not infer rules |

## Cross-Cutting Constraints

- Do not treat the reported approximately R$1 million exposure as guaranteed savings, additional revenue, or realized ROI.
- Do not interpret absence of evidence about Dynamics 365 or Bruno's spreadsheet as evidence that they lack relevant functionality.
- No probability/impact scoring or mitigation plan is approved in this initial register.

## Related Documents

- [Process Assessment](../discovery/C16-Process-Assessment.md)
- [Stakeholder Register](../discovery/C16-Stakeholder-Register.md)
- [Requirements Discovery](../discovery/C16-Requirements-Discovery.md)
- [Open Questions](../discovery/C16-Open-Questions.md)
- [Implementation Roadmap](../planning/C16-Implementation-Roadmap.md)
