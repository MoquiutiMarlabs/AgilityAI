# C16 — Requirements Discovery

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** TO VALIDATE — candidate requirements and preliminary rules only  
**Source Basis:** C16 initial discovery material provided by the developer. No separate C16 interview records or approved requirements files were provided in this task.

## Objective

Capture candidate requirements, preliminary business rules, dependencies, and missing information for stakeholder validation. Nothing in this document constitutes an approved specification.

## Candidate Requirements

The identifiers below are proposed traceability identifiers for this discovery document, not existing project IDs.

| ID | Candidate requirement | Basis / status | Validation needed |
|---|---|---|---|
| C16-REQ-001 | The process should identify potential cases where available PO balance may be insufficient for projected billing before the applicable billing cutoff. | Derived from stated business objective; TO VALIDATE | Confirm calculation inputs, matching criteria, cutoff, and exceptions |
| C16-REQ-002 | The process should provide enough lead time for the responsible parties to request a new PO or a balance increase where needed. | Derived from stated business objective; TO VALIDATE | Confirm customer process, lead time, responsible parties, and escalation |
| C16-REQ-003 | The process should support the reported monthly second-remittance cycle. | DOCUMENTED in initial discovery; TO VALIDATE operationally | Confirm calendar, cycle boundaries, and whether other cycles are in scope |
| C16-REQ-004 | The process should compare projected and executed/invoiced values in accordance with approved business rules. | Derived from preliminary rules BR-002 and BR-003; TO VALIDATE | Define terms, data sources, formulas, timing, and exception handling |
| C16-REQ-005 | The process should make relevant source data and identified discrepancies reviewable by authorized stakeholders. | PROPOSED control requirement | Confirm users, evidence, access, retention, and audit needs |
| C16-REQ-006 | The process should expose missing, stale, or inconsistent inputs rather than silently treating them as valid. | PROPOSED control requirement, motivated by reported NetCorp inconsistency | Confirm validation rules, ownership, and remediation path |
| C16-REQ-007 | The process should support measurement of billing within the month, postponed billing, days postponed, and warning lead time. | Candidate metrics from initial discovery; TO VALIDATE definitions | Agree formulas, source of truth, baseline period, and reporting owner |

No user interface, integration, notification channel, automated PO request, or system-of-record behavior is approved by these candidate requirements.

## Preliminary Business Rules

These rules are **derived from the initial discovery material**. They require operational confirmation, detailed definitions, and exception analysis. Do not add formulas, rounding rules, contract terms, or forecast-to-PO matching criteria by assumption.

| ID | Preliminary rule | Status | Open detail |
|---|---|---|---|
| BR-001 | The PO must have sufficient balance to support projected billing. | TO VALIDATE | Meaning of “sufficient,” source and effective time of balance, association to forecast, currency, and exceptions |
| BR-002 | When executed is greater than invoiced, the difference must be invoiced according to process rules. | TO VALIDATE | Definitions, period alignment, approved calculation, timing, and exceptions |
| BR-003 | When executed is less than invoiced, credit is generated for the next projected billing. | TO VALIDATE | Credit treatment, carry-forward conditions, period, approval, and exceptions |
| BR-004 | When there is no PO or insufficient balance, billing cannot occur under the described process. | TO VALIDATE | Exceptions, partial billing, approval paths, and exact operational/contractual constraint |
| BR-005 | Comparing forecast and balance must allow insufficient balance to be identified before billing cutoff. | TO VALIDATE | Cutoff, required lead time, data availability, matching, and alert timing |

## Dependencies

| Dependency | Current evidence | Status / impact |
|---|---|---|
| Delivery forecast | Forecast information exists; estimate reportedly occurs around day 12 | Structure, owner, freshness, and identifiers are unknown; blocks reliable comparison |
| PO balance data | Spreadsheets, email information, and NetCorp are used | Authoritative source and reconciliation are unknown; reported inconsistency creates a reliability concern |
| Forecast-to-PO association | Required for a meaningful comparison | Matching key and relationship rules are unknown; no matching logic may be assumed |
| Business rules and exceptions | BR-001–BR-005 are preliminary | Operational approval and detailed exception handling are pending |
| Customer PO process | New PO or balance increase may be needed | Serasa request path, approval, and lead time are unconfirmed |
| Dynamics 365 global project | May cover billing, invoices, and PO balances | Scope and status must be checked before assuming a separate solution is needed |
| Bruno's forecast spreadsheet | An initiative was started | State, functionality, ownership, and reuse potential are unknown |
| Stakeholder responses | Rafael's responses are not all received; further Delivery interviews are pending | Discovery and acceptance cannot be considered complete |

## Information Gaps

The following are explicitly unresolved in the initial discovery:

- Input formats, schemas, and authoritative sources for forecast and PO balances.
- Forecast granularity, update cadence, ownership, and stable identifiers.
- Source-of-truth status and refresh/correction behavior of NetCorp.
- Forecast-to-PO association criteria.
- Complete financial rules, formulas, rounding, currency, contracts, and exceptions.
- Exact billing cutoff, customer lead time, and PO request workflow.
- State of Bruno's spreadsheet and overlap with any global solution.
- Scope and status of Dynamics 365.
- MVP boundaries, acceptance criteria, users, security/access needs, and operational support.
- Final architecture and integration approach.

## Readiness Boundaries

PoC readiness is narrower than MVP readiness. A limited experiment can use authorized, anonymized or historical samples and a documented manual/file-based setup without a definitive corporate integration. This does not establish production source reliability, production access, or full business-process readiness.

### Minimum PoC Inputs

| Readiness item | Minimum evidence needed | Related open questions | Current state |
|---|---|---|---|
| Forecast structure | Representative forecast fields and record granularity sufficient for the scoped comparison | C16-Q-011, C16-Q-020 | OPEN |
| PO balance structure | Representative balance fields and the meaning/as-of point of the balance values used | C16-Q-002, C16-Q-009, C16-Q-020 | OPEN |
| Relationship key | Confirmed field(s) or other explicitly approved method that joins the selected forecast and PO records | C16-Q-004, C16-Q-012 | OPEN |
| Balance trust for the experiment | A data owner or process authority confirms that the selected sample's balance values are fit for the experiment; discrepancies and limitations are recorded | C16-Q-002, C16-Q-009, C16-Q-023, C16-Q-028 | OPEN |
| Minimum comparison rule | Stakeholder-approved definition of the limited comparison; no inferred formula, rounding, commitment treatment, or contractual rule | C16-Q-003, C16-Q-034 | OPEN |
| Expected result | A known expected result for selected sample cases, supplied or confirmed by the responsible process/Accounts stakeholders | C16-Q-034, C16-Q-035 | OPEN |
| Representative sample | Authorized anonymized or otherwise permitted sample, with relevant historical/representative cases and known limitations | C16-Q-024, C16-Q-036 | OPEN |
| Validation criterion | Agreed way to compare experiment output with the known expected result, including how mismatches are recorded | C16-Q-035 | OPEN |
| Data-use authorization | Explicit permission and constraints for using the selected sample in the experiment | C16-Q-036 | OPEN |
| Bounded experiment scope | Written statement of the question, included records/process slice, exclusions, assumptions, and limitations; no definitive integration is required | C16-Q-008, C16-Q-031, C16-Q-035 | OPEN |

These are readiness conditions, not claims that the inputs exist. A PoC should not begin until the minimum items for its specific experiment are evidenced and authorized. Lack of a complete integration, full exception catalog, final production architecture, or all customer-scope answers is not by itself a blocker to such a limited experiment.

### MVP Readiness — Separate from PoC

The following information is needed to define and implement an MVP. The precise solution is not selected here.

| Area | Information needed before MVP implementation | Related open questions | Current state |
|---|---|---|---|
| Functional requirements | Approved users, supported process steps, scope/customer, forecast and billing behaviors, and explicit exclusions | C16-Q-001, C16-Q-008, C16-Q-030, C16-Q-031 | OPEN |
| Non-functional requirements | Agreed operational quality attributes and measurable constraints relevant to the intended service | C16-Q-019, C16-Q-037 | OPEN |
| Architecture | Validated constraints, options, boundaries, and accountable design approval; no architecture is chosen by this document | C16-Q-014, C16-Q-038 | OPEN |
| Integrations | Required source/target systems, access method, data exchange, and whether a validated file-based process is acceptable | C16-Q-014, C16-Q-027 | OPEN |
| Persistence | Whether process history, reconciliation results, audit evidence, or other data must be retained, and for how long | C16-Q-019, C16-Q-039 | OPEN |
| Complete financial rules | Approved balance definitions, commitments, credits, adjustments, projected-versus-executed calculations, period handling, and exceptions | C16-Q-002, C16-Q-003, C16-Q-010, C16-Q-026 | OPEN |
| Exception handling | Missing/stale data, unmatched records, source discrepancies, partial/insufficient balances, ownership, and escalation | C16-Q-023, C16-Q-025 | OPEN |
| Interface | User tasks, views, review/approval interactions, and required output/report format | C16-Q-032, C16-Q-040 | OPEN |
| Notifications | Recipients, trigger, channel, timing, routing, and handling of failed or repeated notifications | C16-Q-032, C16-Q-033 | OPEN |
| Security | Authorized roles, data access, privacy, audit, retention, and other applicable controls | C16-Q-019 | OPEN |
| Acceptance criteria | Observable functional, data-quality, operational, and exception outcomes with accountable approval | C16-Q-007, C16-Q-018 | OPEN |

## Validation Status

No candidate requirement, preliminary business rule, or readiness item is marked VALIDATED. Ratings in the initial prioritization are assessment scores only and do not close these gaps. Discovery remains in progress; no PoC or implementation is reported as started.

## Related Documents

- [Process Assessment](C16-Process-Assessment.md)
- [Stakeholder Register](C16-Stakeholder-Register.md)
- [Open Questions](C16-Open-Questions.md)
- [Risk Register](../assessments/C16-Risk-Register.md)
- [AI Applicability Assessment](../assessments/C16-AI-Applicability-Assessment.md)
- [Implementation Roadmap](../planning/C16-Implementation-Roadmap.md)
