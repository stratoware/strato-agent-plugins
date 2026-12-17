---
name: strato-verification-sync
description: Compare software, firmware, electrical, and mechanical verification with Strato specifications and Test Cases through MCP. Identify gaps and drift in both directions and apply selected test, procedure, or reporting changes. Does not execute tests or write Strato Test Runs.
---

# Strato Verification Sync

Compare the project's verification work with its Strato product. Read and follow the [shared sync workflow](../strato/references/sync-workflow.md) for discovery, the user interview, plan confirmation, and completion.

Follow [Writing Strato records](../strato/references/record-authoring.md) for requirement levels and verification links. Derive expected results from Specifications. Compare these with what the tests actually check and what the execution evidence shows.

Test execution belongs to GitHub or humans. This skill does not execute tests or create, update, or complete Strato Test Runs. Static validation of mappings, schemas, and workflow configuration is allowed.

## Review alignment

Within the user's requested scope, identify the relevant product areas and verification methods from Strato intent, system overviews, and supplied engineering materials, including artifacts outside the repo. Software tests alone do not establish coverage of hardware or mechanical requirements. Include relevant manual and bench procedures, and ask for missing inputs such as equipment, operating conditions, or acceptance criteria.

Read the applicable Strato Product Requirements, specifications, relevant designs, Test Cases, and available Test Run evidence. Review local tests and procedures, CI configuration, and existing execution evidence alongside them.

For XCTest or Swift Testing work, read [Swift testing guidance](references/swift-testing.md).

Assess all tests and procedures in scope against specifications and [Test authoring](references/test-authoring.md) before proposing imports or improvements. Preserve individual checks and their traceability when summarizing by group.

Look for:

- Specifications with missing or partial verification coverage.
- Local tests or procedures missing from Strato, and Strato cases missing a local counterpart where one is intended.
- Missing or incorrect specification links, and checks that do not demonstrate the linked requirement.
- Mismatched setup, actions, or expected results; outdated protocols and ambiguous acceptance criteria.
- Broken automation mappings, renamed tests, or changed case revisions and step identities.
- Missing or outdated execution evidence, separately from observed failures.

Match by meaning as well as IDs. Assess actual assertions, procedure steps, and expected results; a link alone does not establish coverage. Account for the tested commit, case revision, configuration, and conditions when judging evidence. Distinguish absent, skipped, unreadable, or inapplicable results from failure, and “not found here” from “does not exist.”

For gaps in coverage, recommend Test Cases and, where useful, local tests or procedures that demonstrate the required behavior. Use the shared interview and planning flow to resolve questions before dependent writes. Route unclear requirements or missing design intent to design reconciliation rather than inventing acceptance criteria or weakening them to match current tests.

For folder changes, follow [Folder organization](../strato/references/folder-organization.md). Choose a consistent organizing principle from the product's verification strategy and review needs, including areas whose evidence is incomplete. Existing case placement or the most developed local test suite should not dictate the whole product's organization. Propose improvements and moves where justified.

## Apply selected changes

Read [shared MCP operations](../strato/references/mcp-operations.md) and [Test authoring](references/test-authoring.md) before Test Case writes. Apply the agreed case and folder changes, native specification links, and selected local test or procedure changes.

Automation mappings and GitHub reporting are optional. Read [GitHub mapping and results](references/github-results.md) when they are selected or when case changes affect existing mappings. Maintain those mappings against authoritative case revisions and step IDs before result export. Manual-only work needs no mapping file.

Adapt the project's existing reporter and workflow when selected, preserving CI failure behavior and available results from failed runs. Validate contracts with static checks and synthetic fixtures; GitHub or humans provide execution evidence.

## Close the loop

Distinguish authored Test Cases from adequate coverage and from passing execution evidence. Cases need substantive setup, actions, and expected results. Summarize unresolved discrepancies and gaps in coverage, Test Cases, and execution evidence in chat and recommend the next useful pass within the shared workflow.
