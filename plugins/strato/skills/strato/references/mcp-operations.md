# Shared Strato MCP operations

Discover tools by capability. Check the connected server's schemas for the record types, fields, and operations it supports. Keep IDs, revisions, links, and attachments scoped to the selected product.

| Capability | Current tool contract |
| --- | --- |
| Discover product | `products_list_v1`, no product slug required |
| Enumerate records | `items_list_v1`, product slug, optional record types; follow `next_offset` until exhausted |
| Read records | `items_get_details_v1`, product slug and bounded `item_ids`; inspect each result's status |
| List folders | `folders_list_v1`, product slug and category; omit parent for roots, supply `parent_folder_id` for children |
| Create folders | `folders_create_v1`, product slug and `creates` entries: category, name, optional `parent_folder_id` |
| Move records | `items_move_v1`, product slug and `moves` entries: item ID, reviewed `expected_revision`, `target_folder_id` (null for root), and one-based `target_position` |
| Create records | `items_create_v1`, product slug and `creates` entries: entity type, title, supported fields |
| Update records | `items_update_v1`, product slug and `updates` entries: entity type, item ID, reviewed `expected_revision`, and changed fields |

## Apply writes

Read affected records and links, including pending changes, before writing. Preserve unrelated content, diagrams, and attachments. The bulk writes above accept 1–100 entries. Use smaller batches for large records. Create dependencies first, then copy the returned IDs exactly, including leading zeros. Use titles for proposed records until Strato assigns IDs.

For Specifications and Design Elements, set `external_reference_id` only from an ID the user or source supplied. Preserve it exactly and keep it out of titles. Use the Strato ID for record operations. Keep provenance, import status, and review caveats in chat.

For supported folder categories, batch needed root folders, then children using returned parent IDs. Create records directly in their intended `target_folder_id`. Moves preserve content and links. Positions apply after earlier moves in the batch.

Creates and moves are ordered and non-atomic. Inspect every receipt: `created` or `moved` confirms a saved change, `unknown` needs reconciliation, and `not_attempted` was not sent to the write service. Updates are atomic: a stale revision or invalid entry rejects the whole batch. After a timeout or lost response, let the outstanding request settle and reread Strato, including pending changes, before deciding what remains. External reference IDs help matching but do not prevent duplicates.

For sparse updates, omit untouched fields. Supplied relationship lists are complete replacements for that category, not additions; merge intended additions with the current list. `[]` clears the category. Do not send null to preserve a value. Other users can edit governed relationships from reciprocal endpoints; reread both sides before a replacement because a record revision alone does not cover those changes.

Reads require `dhf:records:read`. Development writes require `dhf:development:write`. Check create and update support separately. Keep User Needs and risks read-only. Respect the user's selected scope and the skill's limits even when the server offers broader access. Acceptance and release remain separate decisions.

## Confirm the outcome

Read back the saved records and affected relationships. Summarize the outcome by public ID and title, including unfinished work and any material inconsistencies. A successful governed write may still await human review. Report acceptance only when Strato exposes it.
