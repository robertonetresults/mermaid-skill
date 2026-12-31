# Example requests and outputs

[← Back to README](../README.md)

Use the skill to create, edit, validate, or export a Mermaid diagram. The agent can also use it when a visual explanation would clarify how a process or system works.

## What you get

| Request | Expected result |
| --- | --- |
| “Draw the order lifecycle in `order.mmd`.” | The agent writes and validates `order.mmd`. Only the source remains. |
| “Validate `order.mmd`.” | The agent checks the existing file locally and reports the result. |
| “Export the diagram as an image.” | The agent asks which format you want before exporting. |
| “Export it as PNG and SVG.” | The agent validates the source and writes `order.png` and `order.svg`. |
| “Add a cancellation path.” | The agent edits `order.mmd`, validates it again, and updates both requested exports at the same paths. |

You can ask for as many revisions as you need. For a requested PNG, the agent checks readability when vision is available and makes up to two automatic visual corrections per request. An SVG or PDF request alone creates no extra PNG.

## Choosing a diagram

Describe what you want to show or name a diagram type. The agent uses its existing Mermaid knowledge, and the local renderer determines which syntax works. Browse these examples to see how the same project can be documented from different angles.

- [Sequence diagram](../assets/example-sequence.mmd) for the messages exchanged during login.
- [State diagram](../assets/example-state.mmd) for the transitions an order can take.
- [Entity relationship diagram](../assets/example-er.mmd) for the data behind an order.
- [Architecture overview](../assets/example.mmd) for the services and data stores involved.

For precise placement, freehand drawing, heavy branding, or strict UML notation, see [other diagram tools](../README.md#-related-skills).

## Local requirements

Validation and export require a working local renderer. Kroki on loopback supports PNG and SVG. PDF requires local or containerized `mmdc`. If validation cannot finish, the agent keeps the source and reports why it remains unvalidated.

See [local setup](../skills/mermaid-skill/reference/LOCAL-RENDERING.md) and [how validation works](workflow.md).
