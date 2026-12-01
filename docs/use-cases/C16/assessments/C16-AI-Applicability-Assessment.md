# C16 — AI Applicability Assessment

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** PROPOSED — preliminary assessment; no final AI or architecture decision  
**Source Basis:** C16 initial discovery material provided by the developer. The assessment reflects the stated preliminary technical hypothesis, not an approved architecture.

## Objective

Compare deterministic automation, AI used to accelerate software delivery, and AI embedded in the business process. Recommend a safe discovery direction without pre-empting evidence, requirements, or architecture decisions.

## Initial Evidence

The process as currently described involves structured business information, comparison of forecast and PO balances, financial reconciliation, monetary calculations, shortage identification, alerts, and reporting. The available evidence does not establish a need for LLMs or autonomous agents in these activities.

Potential future needs involving unstructured documents, email interpretation, or forecasting without structured inputs are hypotheses only. They are not approved features.

## Applicability Comparison

| Option | Potential role in C16 | Preliminary assessment | Evidence / conditions needed |
|---|---|---|---|
| Deterministic process automation | Import validated data, apply approved matching and financial rules, identify shortfalls, produce traceable exceptions/alerts/reports | **Preliminary recommendation:** investigate as the process core. It is the clearest fit for rule-based financial operations, provided data and rules are validated. | Confirm source formats, identifiers, balance authority, business rules, exceptions, cutoff, and controls |
| AI assisting SDLC | Accelerate analysis, documentation, test design, coding, or review under developer control | The user has specified that AI will be used as an SDLC accelerator regardless of whether AI is embedded in the business process. This does not imply autonomous delivery or replace engineering validation. | Apply repository instructions and normal review, testing, security, and approval practices |
| Embedded AI / LLMs / agents | Potentially interpret unstructured PO documents or emails, or support forecasting if structured forecast data is unavailable | **Not currently justified.** Consider only if discovery confirms a concrete need and a measurable advantage over deterministic alternatives. Do not use AI to replace deterministic financial calculations. | Demonstrate a specific unmet need, evaluate accuracy and failure handling, validate controls and data constraints, and compare measurable value/cost/risk |

## Preliminary Recommendation — Not a Decision

Proceed with discovery and technical investigation centered on deterministic processing and explicit human review of exceptions. Keep the process calculation, reconciliation, sufficiency determination, and monetary outputs deterministic and traceable. Treat AI-assisted SDLC as a separate engineering practice; do not conflate it with embedded AI functionality.

Revisit embedded AI only if validated requirements demonstrate an appropriate use case, such as extracting relevant information from unstructured PO PDFs or emails, or forecasting where a structured forecast is unavailable. These examples remain hypotheses and are not MVP commitments.

## Guardrails and Open Questions

- Do not invent matching logic, financial formulas, rounding, contract terms, or exception rules.
- Do not introduce autonomous action to request POs, change balances, or authorize billing.
- A reported unreliable balance source is a data-quality concern, not a reason to use an LLM for financial truth.
- Assess whether input validation, reconciliation, source traceability, and human review are sufficient before considering probabilistic methods.
- Any future embedded AI proposal must define measurable evaluation criteria, error handling, human oversight where consequential, and data/security constraints.
- The initial AI-potential score of 4/5 is a prioritization assessment, not evidence that embedded AI is required or beneficial.

## Questions for Reassessment

- Are the necessary forecast and balance inputs structured and accessible?
- Can approved identifiers and deterministic rules support reliable matching?
- Which unstructured information, if any, is essential and cannot be captured through a simpler structured process?
- What measurable improvement would embedded AI provide over deterministic alternatives?
- What controls, review steps, and failure behavior would be required?

## Related Documents

- [Requirements Discovery](../discovery/C16-Requirements-Discovery.md)
- [Open Questions](../discovery/C16-Open-Questions.md)
- [Risk Register](C16-Risk-Register.md)
- [Implementation Roadmap](../planning/C16-Implementation-Roadmap.md)
