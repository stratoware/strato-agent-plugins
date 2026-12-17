# Design Element authoring

Keep each Design Element high level. Usually two short paragraphs and one focused diagram are enough.

Explain the design choice and why it meets the linked Specifications. Then describe how the main components interact across the relevant interfaces. Use a fenced Mermaid diagram or a supported engineering drawing to show the structure, sequence, or signal flow that best explains the design.

Group related design choices around one technical concern. Link the Software and Hardware Specifications the design implements so a shared solution is explained once. Add implementation detail only where it explains an essential design choice or the user requests it. Omit file inventories, repeated requirements, project plans, and delivery status.

Ground the text and diagram in code, schematics, drawings, or technical documentation. Keep alignment findings and open questions in chat. Ask about missing rationale instead of guessing.

## Architecture overview

Use a Design Element as the system architecture document. It gives readers an overview before they explore individual designs. Look for an existing overview by content, regardless of title or folder. Flag a missing or inaccurate overview during review. Draft or revise it when requested or selected.

Show the system boundary, external interfaces, major subsystems, and main data or signal flows in one diagram. Explain each subsystem’s responsibilities and the constraints that shaped the architecture. Allow a little more space for interactions and trade-offs when needed. Leave component-specific decisions in the individual Design Elements.
