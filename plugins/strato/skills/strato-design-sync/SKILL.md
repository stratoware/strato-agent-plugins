---
name: strato-design-sync
description: Compare software, firmware, electrical, and mechanical engineering work with Strato DHF specifications and designs through MCP. Find coverage gaps, outdated or incorrect records, and implementation deviations. Propose and apply selected resolutions. Use for design alignment, not verification coverage or test execution.
---

# Strato Design Sync

Compare the current project with its Strato product. Read and follow the [shared sync workflow](../strato/references/sync-workflow.md) for discovery, the user interview, plan confirmation, and completion.

Use [Writing Strato records](../strato/references/record-authoring.md) to assess requirements and traceability. Follow [Design Element authoring](../strato/references/design-elements.md) when reviewing or drafting architecture overviews and individual designs.

## Review alignment

Within the user's requested scope, identify relevant engineering areas and major subsystems from product intent and all supplied materials, including artifacts outside the repo. Use system overviews and block diagrams to include subsystems whose detailed documentation is missing. Read relevant Strato User Needs, Applicable Standards / Regulations, Product Requirements, Risk Controls, Specifications, and Design Elements. Ask for missing engineering inputs where needed, including subsystem schematics or drawings.

Compare each relevant Specification and Design Element with product intent and engineering evidence. Match by meaning as well as IDs and links. For local specifications and designs, follow [Reconcile the source](references/documented-imports.md#reconcile-the-source) across the documented scope.

- Check **accuracy** even where coverage appears complete. Look for outdated or incorrect statements, diagrams, and links in Strato and local documents. Compare actual behavior with required conditions, limits, and interfaces.
- Check **coverage in both directions**. Trace each Specification to implementation evidence and each implemented capability back to a Specification. Flag missing or partial implementations, undocumented functionality, and missing or unclear requirements.
- Review the **architecture overview** and individual designs. Check whether they explain how the system fits together and implements the Software and Hardware Specifications. Distinguish missing design content from a missing link to an existing design.
- Check **traceability** from User Needs and applicable standards to Product Requirements, and from Product Requirements and Risk Controls to adequate Specifications.

For each discrepancy, cite what the record says and what the evidence shows. Identify an implementation deviation or a record that needs correction only when the evidence establishes which is wrong. Otherwise report the conflict and what would resolve it. Code alone cannot establish intent, and age alone cannot establish that a record is outdated.

Report both directions in chat, including where you found no issues or lacked evidence. Keep individual requirements identifiable. Distinguish “not found in this folder” from “not implemented.” If you confirm Strato has no Specifications in scope, recommend how to establish an initial set from the available evidence.

## Plan selected resolutions

Reuse documented requirements and designs where they fit, following the [import guidance](references/documented-imports.md#recommend-or-apply-the-import) for selected imports. For undocumented capabilities, derive candidate specifications and designs from implementation evidence and existing User Needs and Product Requirements. Distinguish inferred intent from documented requirements. Where evidence is sparse, ask focused questions and ground drafts in the answers and existing Strato intent.

For folder changes, follow [Folder organization](../strato/references/folder-organization.md). Choose a consistent organizing principle from the product's overall architecture and review needs. Include known parts whose specifications are still incomplete, and propose moves of existing records where needed. Avoid mixing functions, assemblies, and shared constraints as undifferentiated siblings.

## Apply selected changes

Read [shared MCP operations](../strato/references/mcp-operations.md) and [design record guidance](references/mcp-operations.md) before writing. Apply the agreed folder plan and preserve supported meaning, conditions, units, limits, and diagrams while making selected improvements.

For selected implementation or issue-tracker work, use the agreed expected behavior and the project's normal development workflow.

## Close the loop and recommend the next pass

Assess the relevant product areas for grounded specifications, explanatory designs, native relationships, and unresolved decisions. Imported titles alone do not provide substantive coverage.

Where Test Case coverage remains unassessed or incomplete, recommend a verification-sync pass with a defined scope. Do not claim verification completeness from design links or create Test Cases under this skill's authority.
