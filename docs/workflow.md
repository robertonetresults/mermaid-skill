# Validation and export workflow

[← Back to README](../README.md)

[![Local validation and optional export](../assets/workflow.png)](../assets/workflow.mmd)

## From source to output

1. **Write or edit the source.** The agent saves a `.mmd` file. Asking to draw a diagram gives you source only. If you ask for an image or export without naming a format, the agent asks which format you want.
2. **Validate locally.** The skill rejects URLs and external resources in the source. The [rendering script](../skills/mermaid-skill/scripts/render-mermaid.sh) probes local backends with a built-in diagram, then renders the source to a temporary SVG. The script cleans up temporary files automatically.
3. **Handle errors.** The agent fixes syntax errors and validates again. If no backend is available or the source cannot be corrected, the agent keeps the file, reports why it remains unvalidated, and stops before export.
4. **Export on request.** After validation, the agent runs the script once for each requested format. It reports successful paths and identifies any unavailable outputs. Kroki can validate the source and export PNG or SVG. PDF requires local or containerized `mmdc`.
5. **Review and revise.** When PNG is requested and vision is available, the agent checks for clipped labels, crowding, confusing edges, poor orientation, and low contrast. It makes up to two automatic visual corrections per request and reports any remaining issues or skipped PNG check.

Every edit repeats validation and regenerates all requested formats at the same paths. You can request further revisions without a round limit.

## Running the helper directly

From the repository root, validate an existing example with a [configured local backend](../skills/mermaid-skill/reference/LOCAL-RENDERING.md).

```bash
skills/mermaid-skill/scripts/render-mermaid.sh validate assets/example.mmd
```

To save an SVG, run the export command. The script also validates the source before writing the output.

```bash
skills/mermaid-skill/scripts/render-mermaid.sh export assets/example.mmd example.svg
```

## Installed files

```text
skills/mermaid-skill/
├── SKILL.md
├── scripts/
│   └── render-mermaid.sh
└── reference/
    └── LOCAL-RENDERING.md
```
