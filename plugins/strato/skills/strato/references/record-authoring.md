# Writing Strato records

Use concise, objective engineering language and one concept per statement. Match title capitalization to comparable records in the product. Keep edits at the record’s level of abstraction. Use available evidence and ask a focused question only when a missing fact or decision matters.

## Sources and Product Requirements

- **User Needs** express one goal in the user's language. Omit “shall” and implementation choices.
- **Applicable Standards / Regulations** identify the source or clause in the title and description. Cite only constraints supported by product evidence. Give the exact edition and clause when known.
- **Product Requirements** use “shall” to describe observable product behavior or outcomes. Assess clarity and coverage. Retain required quantitative outcomes here and put verification conditions and engineering limits in Specifications. Link only the needs and standards the requirement actually addresses. Compliance alone does not establish a User Need link.

## Specifications

Read the current parent Product Requirements. Link each Specification to the confirmed parents it implements. Flag missing parents and any relevant Risk Control gaps. Use Strato relationships for traceability.

Give each Specification a short noun-phrase title without “shall” or source IDs. In the description, name the subject and state one measurable “shall” obligation that implements the parent. Split independent obligations while keeping ranges and indivisible interface constraints together.

Specify the conditions and observable result needed for a pass/fail decision, including supported units, limits and tolerances or the exact response to an input. Identify components by function. Include specific interface details when required for compatibility. Ask for missing criteria. Implementation constants alone do not establish requirements.

## Design and verification

Follow [Design Element authoring](design-elements.md) to explain how the design meets its Specifications. Follow [Test authoring](../../strato-verification-sync/references/test-authoring.md) for Test Cases. Link each case to the Specifications it verifies and trace the evidence through them to Product Requirements.
