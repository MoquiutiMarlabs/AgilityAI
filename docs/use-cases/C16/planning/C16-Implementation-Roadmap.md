# C16 — Implementation Roadmap

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** PROPOSED — dependency-aware sequence; no dates or delivery commitments  
**Source Basis:** C16 initial discovery material provided by the developer. The stages below are a proposed planning aid, not an approved EAP, architecture, or implementation commitment.

## Objective

Map the work required to move from open discovery through technical validation, delivery, operational support, and value validation. Progression is gated by evidence and stakeholder approval; no dates are assigned.

## Roadmap

| Stage | Purpose and candidate outputs | Entry / dependency | Status |
|---|---|---|---|
| 1. Discovery completion | Validate AS-IS, process boundaries, stakeholders, BR-001–BR-005, exceptions, cutoff, MVP scope, and acceptance criteria; update this documentation with traceability | Stakeholder responses, especially Rafael, Delivery, Accounts, and process accountability | IN PROGRESS at discovery level; completion not established |
| 2. Data source and quality validation | For a PoC, establish the selected sample's structure, provenance, fit-for-test balance meaning, and limitations; separately inventory production sources, owners, refresh timing, identifiers, and discrepancy handling for MVP readiness | Authorized sample and participation from relevant data/process owners; production source of record is not assumed | TO VALIDATE |
| 3. Dependency and reuse validation | In parallel with limited PoC preparation, confirm RP04 Dynamics 365 scope/status and RP12 Bruno spreadsheet status; identify overlap, reuse options, and any interface or sequencing dependency before committing to an independent MVP | Appropriate global-project and Delivery contacts; artifacts/status evidence | OPEN; not a gate for an isolated sample-based PoC |
| 4. Technical feasibility / PoC | If justified, test a bounded deterministic comparison using authorized anonymized or historical samples; record data quality, matching feasibility, expected-versus-observed result, limitations, and evidence | Minimum PoC readiness set in Open Questions and Requirements Discovery: known forecast/balance structures, approved relationship key and comparison rule, trusted-for-test sample, data authorization, expected result, validation criterion, and bounded scope | NOT STARTED; readiness inputs open |
| 5. Architecture definition | Compare viable approaches and document an architecture decision only after functional, data, integration, security, operational, and NFR inputs are sufficient | Discovery, data validation, dependency findings, and PoC evidence as applicable | NOT STARTED; architecture undecided |
| 6. MVP definition and implementation | Define the smallest approved capability, interfaces, roles, exception handling, and acceptance criteria; implement only after approval and architecture readiness | Validated requirements, scope, decision rights, source access, and approved design | NOT STARTED |
| 7. Quality Engineering | Define and execute tests for calculations, business-rule boundaries, data quality, matching, exceptions, integration, security, and operational behavior; maintain traceability to approved requirements | Approved rules, representative test data, and implementation increments; QE activities should inform earlier stages as well | NOT STARTED |
| 8. Deployment readiness and Deployment | Establish environment/configuration, access, release approval, monitoring, recovery, runbook, and operational ownership; deploy only with agreed readiness evidence | Approved implementation, passed quality gates, operational controls, and deployment authorization | NOT STARTED |
| 9. Maintenance & Support | Define incident and discrepancy handling, support ownership, monitoring, change control for rules/data, and ongoing validation | Operational owner, service expectations, and deployed solution | NOT STARTED |
| 10. Value Validation | Compare actual outcomes to an agreed baseline using validated definitions for in-month billing, postponed billing, days postponed, and alert lead time; report results with limitations | Reliable measurement data, agreed baseline/period, and accountable metric owners | NOT STARTED; no baseline or target established |

## Progression Gates

1. Do not treat discovery as complete until open process, data, rules, and scope questions have evidence-based disposition. A limited PoC need only close its explicit POC BLOCKER questions; MVP and production blockers may remain open with documented limitations.
2. Do not build matching or financial logic until the relevant identifiers and business rules are approved.
3. Confirm global Dynamics 365 and Bruno's spreadsheet before committing to an independent MVP or architecture; neither confirmation is required for an isolated sample-based PoC unless it changes the experiment itself.
4. Define the PoC question, boundary, data authorization, expected result, and validation criterion before any PoC activity; no PoC is reported as executed.
5. Do not approve architecture or begin MVP implementation based only on the current stack recommendations; those technologies are candidates, not decisions.
6. Resolve MVP and production requirements at the appropriate stage; do not make every outstanding discovery item a prerequisite to limited experimentation.
7. Define quality, deployment, support, and value-validation needs before operational release, not as assumed post-development work.
8. Do not claim ROI or savings without a validated baseline and measured results.

## Dependencies and Current Limits

- Responses from Rafael and remaining Delivery discovery are pending; only the experiment-specific minimum evidence is required before a bounded PoC.
- Formats, authoritative balance source, forecast structure, matching keys, complete financial rules, cutoff, NetCorp integration, Bruno's initiative, Dynamics 365 scope, MVP, acceptance criteria, and architecture remain unconfirmed.
- No schedule, effort estimate, committed delivery date, target, or technology selection is established by this roadmap.
- No code, infrastructure, dependencies, project initialization, PoC, or development work is reported as started.

## Related Documents

- [Process Assessment](../discovery/C16-Process-Assessment.md)
- [Stakeholder Register](../discovery/C16-Stakeholder-Register.md)
- [Requirements Discovery](../discovery/C16-Requirements-Discovery.md)
- [Open Questions](../discovery/C16-Open-Questions.md)
- [Risk Register](../assessments/C16-Risk-Register.md)
- [AI Applicability Assessment](../assessments/C16-AI-Applicability-Assessment.md)
