# C16 — Purchase Order Balance Control and Projected Billing

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** DOCUMENTED — initial discovery index; discovery remains open  
**Area:** Administrative  
**Macro-stage:** Billing  
**Development owner:** Leandro  
**Source Basis:** C16 initial discovery material provided by the developer. The repository sources listed below provide program/framework context only and are not evidence for C16-specific process details.

## Identifier Clarification

**C16 Administrative** identifies this use case: purchase order balance control and projected billing (area ID P16). **C16 AI Policy Authority** is a separate entry in the [Phase 1 Gap Register](../../assessments/AgilityAI_Phase1_Gap_Register_UPDATED_2026-08-14.xlsx). These are identifiers from distinct catalogs; no functional relationship between the two has been demonstrated. Both identifiers are preserved in their respective contexts.

## Objective and Purpose

This directory organizes the initial discovery and technical preparation for C16. It is the entry point to the case documentation and links to the current process assessment, stakeholder register, requirements discovery, open questions, risk assessment, AI applicability assessment, and proposed implementation roadmap.

The use case is intended to identify purchase orders (POs) whose available balance may be insufficient for projected billing early enough to request a new PO or an increase before the billing cutoff. The discovery is incomplete. No requirements or architecture have been approved, no PoC has been executed, and development has not started.

## Prioritization Context

The initial assessment records ALIGN score 4.0, prioritization “Automate Now,” financial impact / ROI 5/5, development effort 3/5, productization potential 4/5, and AI potential in discovery 4/5. These are assessment ratings, not technical requirements, verified financial outcomes, or proof that embedded AI is needed.

The reported approximately R$1 million exposure refers to billing not realized in the expected period. It is not confirmed savings, additional revenue, or realized ROI.

## Case Documents

| Document | Purpose | Status |
|---|---|---|
| [Process Assessment](discovery/C16-Process-Assessment.md) | Initial AS-IS, reconstructed flow, business problem, and conceptual TO-BE | TO VALIDATE |
| [Stakeholder Register](discovery/C16-Stakeholder-Register.md) | Known roles, RACI evidence, and proposed contributions | TO VALIDATE |
| [Requirements Discovery](discovery/C16-Requirements-Discovery.md) | Candidate requirements, preliminary business rules, dependencies, and validation status | TO VALIDATE |
| [Open Questions](discovery/C16-Open-Questions.md) | Stakeholder questions with priority, dependency classification, status, and impact | OPEN |
| [Risk Register](assessments/C16-Risk-Register.md) | Source risks RP02, RP04, RP12, and separately identified candidate risks | TO VALIDATE |
| [AI Applicability Assessment](assessments/C16-AI-Applicability-Assessment.md) | Comparison of deterministic automation, AI-assisted SDLC, and embedded AI | PROPOSED |
| [Implementation Roadmap](planning/C16-Implementation-Roadmap.md) | Proposed, dependency-aware path from discovery to value validation | PROPOSED |

## Current State and Guardrails

- The use case is prioritized and assigned to a developer; functional and technical discovery is ongoing.
- Answers from Rafael Araújo and other stakeholders remain pending.
- Source formats, authoritative balance source, forecast structure, matching keys, complete financial rules, cutoff date, integrations, MVP scope, acceptance criteria, and final architecture are unconfirmed.
- A limited PoC may be considered once its narrow question, minimum input data, approved comparison rule, expected result, validation criterion, and data-use authorization are available. It may use authorized anonymized samples without definitive corporate integration; remaining discovery can continue in parallel if limitations are explicit.
- Treat the business rules as derived from initial discovery and subject to operational confirmation and exception analysis.
- Do not infer formulas, rounding, contractual terms, or forecast-to-PO matching criteria.
- Deterministic financial calculations must not be delegated to AI.
- Embedded AI is only a hypothesis for specific needs that demonstrate measurable value; use of AI to accelerate SDLC is a separate consideration.
- Do not begin MVP implementation until its requirements and dependencies are sufficiently validated. A limited PoC has a separate minimum-readiness gate and may proceed with authorized samples and documented limitations; no PoC has started. No project initialization, code, infrastructure, or dependencies are in scope in this readiness review.

## Source and Status Interpretation

Use the document-level source basis and status in each linked file. C16-specific statements in this initial set come from **C16 initial discovery material provided by the developer**. No C16 source files were provided as repository artifacts in this task. Repository references are included only when relevant for program/framework context:

- [Project Charter](../../program/Project%20Charter%20AgilityAI%20Brazil%20Reference%20Implementation%20Program%202.pdf)
- [AgilityAI ABCs framework presentation](../../framework/AgilityAI%20-%20ABCs.pdf)

`DOCUMENTED` means recorded in the supplied discovery material, not independently verified. `PROPOSED` means a working concept requiring review. `TO VALIDATE` and `OPEN` identify unresolved items. `VALIDATED` and `SUPERSEDED` are reserved for later evidence and formal status changes; neither is implied here.
