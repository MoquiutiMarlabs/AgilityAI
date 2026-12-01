# C16 — Process Assessment

**Use Case ID:** C16 (consolidated); P16 (Administrative area)  
**Document Status:** TO VALIDATE  
**Source Basis:** C16 initial discovery material provided by the developer. Repository program/framework documents provide context only and do not substantiate the C16-specific process facts below.

## Objective

Describe the initial understanding of the current projected-billing and PO-balance process, its business problem, and a conceptual future state for stakeholder review. This is not a validated process specification.

## Process Context

- **Area:** Administrative
- **Macro-stage:** Billing
- **Use case:** Purchase Order Balance Control and Projected Billing
- **Frequency reported:** Monthly, second billing remittance
- **Primary business objective:** Identify possible PO balance shortages before the billing cutoff so that a new PO or an increase can be requested in time.
- **Development owner:** Leandro

## AS-IS — Initial Discovery

The Delivery team has projected-billing forecast information. The estimate is reported to occur approximately on day 12. Insufficient PO balance is typically identified around days 18 or 19, which can leave limited time to request a new PO or an increase before the billing cutoff. Some billing may consequently be postponed to the following month.

The current process reportedly uses balance spreadsheets, information sent by email, and NetCorp. Rafael maintains a parallel control spreadsheet. A NetCorp inconsistency was reported in which an already-consumed PO appeared to have an available balance. Bruno started a forecast spreadsheet initiative; its current state, content, and overlap with this use case have not been confirmed.

These are initial discovery statements and require validation with the process owners. The authoritative source for balances, the forecast format, the systems of record, and the exact cutoff are unknown.

## Business Problem and Expected Value

Late identification of insufficient PO balance may prevent the organization from obtaining a new PO or balance increase before the billing cutoff, contributing to billing being postponed. The supplied discovery material reports approximately **R$1 million in values not billed in the expected period**. This is an exposure estimate as reported, not verified savings, additional revenue, or realized ROI.

The expected outcome is earlier visibility of potential shortfalls and enough lead time for the responsible parties to pursue the required PO action. Potential effects on cash flow and working capital are hypotheses to measure, not established results.

## Current Tools and Information

| Tool / information | Initial discovery statement | Validation still needed |
|---|---|---|
| Forecast information | Delivery has projected-billing information; estimate is approximately on day 12 | Structure, owner, granularity, update cadence, and authoritative version |
| Balance spreadsheets | Used in the current process; Rafael maintains a parallel control spreadsheet | Workbook inventory, ownership, formulas, update process, and relationship to any source of record |
| Email | Information is exchanged by email | Data exchanged, participants, timing, and whether email is a source or notification channel |
| NetCorp | Used in the current process; one inconsistency was reported for a consumed PO | Data fields, refresh timing, correction process, integration/access options, and authoritative status |
| Bruno's forecast spreadsheet initiative | Bruno started an initiative | Current status, capabilities, data sources, ownership, and reuse potential |

No source format or integration method is confirmed. Do not assume Excel, API access, database access, or automated extraction.

## Reconstructed AS-IS Flow

This sequence is a reconstruction from the initial discovery material, not a fully observed or approved procedure.

1. Delivery prepares or provides projected billing information, reportedly around day 12.
2. PO balances are consulted using spreadsheets, email information, and NetCorp.
3. Forecast entries and PO balances are compared in the current process; the matching criteria and exact calculation are not yet known.
4. A possible shortfall may be identified, often around days 18 or 19.
5. A new PO or balance increase may need to be requested from the customer before the billing cutoff.
6. If the required PO or balance is unavailable, billing may be postponed to the next month.
7. Actual execution and invoiced values are compared under the process rules; the handling of differences is captured only as preliminary business rules in the Requirements Discovery document.

The exact participants, handoffs, approval points, cutoff, exception paths, and evidence retained at each step remain open.

## Conceptual TO-BE — Proposed, Not Approved

Subject to data, process, and dependency validation, a future process could:

1. Receive forecast and PO-balance information through validated, traceable inputs.
2. Check input completeness, freshness, and consistency; surface discrepancies rather than silently treating a questionable balance as available.
3. Apply stakeholder-approved deterministic rules to associate forecast entries with POs and identify potential insufficiency.
4. Present exceptions and supporting source details for human review, including data-quality conflicts.
5. Notify designated stakeholders early enough to request a new PO or balance increase, subject to the actual customer lead time and cutoff.
6. Record resolution, billing outcome, and actual-versus-projected differences for the next process cycle.
7. Measure the candidate outcomes defined in the ROI and metrics section of the initial discovery material, using a validated baseline and agreed definitions.

This concept does not prescribe a technology, automated decision authority, matching logic, notification channel, or exact timing. Financial decisions and calculations remain deterministic and subject to approved business rules.

## Limited PoC Boundary — Proposed

A limited experiment could test a defined forecast-to-balance comparison using an authorized, representative or historical sample with documented limitations. It need not establish a definitive NetCorp integration or production balance source if the balance values used for the experiment are independently validated as suitable for that specific test. The experiment must use a confirmed relationship key, an approved minimum comparison rule, a known expected result, and an agreed validation criterion. It must not be presented as validating untested operational exceptions, production data freshness, customer alert timing, or complete financial reconciliation.

This boundary is a proposal for readiness planning, not approval to use data or to start a PoC.

## Information Confirmed by Initial Discovery Material

- The reported process is monthly and associated with the second remittance.
- Delivery forecast information is available; an estimate is made approximately on day 12.
- Insufficient balance is commonly found around days 18 or 19, according to the interviews summarized in the supplied material.
- The process uses spreadsheets, email information, and NetCorp.
- A NetCorp balance inconsistency, Rafael's parallel spreadsheet, and Bruno's forecast initiative were reported.
- The intended business outcome is earlier identification before the billing cutoff.

“Confirmed” here means recorded in the supplied initial discovery material; it does not mean independently verified with the stakeholders.

## Open Questions

- What is the actual end-to-end process, including handoffs and exception paths?
- Which balance source is authoritative, and how are corrections made?
- What are the forecast structure, granularity, and stable relationship to POs?
- What is the exact billing cutoff and what is the customer lead time for new or increased POs?
- Which reconciliation and financial rules, formulas, and exceptions are approved?
- What is the current state and reuse potential of Bruno's spreadsheet?
- What does the global Dynamics 365 project cover, and how does it affect this process?
- What are the validated MVP boundaries and acceptance criteria?

See [Open Questions](C16-Open-Questions.md) and [Requirements Discovery](C16-Requirements-Discovery.md) for traceable follow-up.

## Related Documents

- [Stakeholder Register](C16-Stakeholder-Register.md)
- [Requirements Discovery](C16-Requirements-Discovery.md)
- [Open Questions](C16-Open-Questions.md)
- [Risk Register](../assessments/C16-Risk-Register.md)
- [Implementation Roadmap](../planning/C16-Implementation-Roadmap.md)
