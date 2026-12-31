---
name: mermaid-skill
description: >-
  Create, edit, validate, or export Mermaid diagrams locally. Use for diagram
  requests or when a diagram would clarify a process, interaction, or architecture.
---

# Mermaid diagrams

Use Mermaid for automatic layout. Flag requests that require precise placement,
heavy branding, freehand drawing, or strict UML notation.

## Local rendering only

Keep source, configuration, and artifacts local. Reject URLs and external
resources in the source. Use only the bundled `scripts/render-mermaid.sh`.
Keep CLI containers offline and Kroki on HTTP loopback without proxies or
redirects. Never use hosted renderers, install packages, or pull images as a
fallback. For setup or backend failures, see [local rendering](reference/LOCAL-RENDERING.md).

## Workflow

1. Write or update the `.mmd` file. A request to draw a diagram defaults to
   source only. If the user asks for an image or export without a format,
   ask which of PNG, SVG, or PDF they want.
2. Run `scripts/render-mermaid.sh validate diagram.mmd` after every edit.
   Fix syntax errors with minimal changes and retry. For backend failures or
   unresolved errors, keep the source, report it as unvalidated with the reason,
   and stop.
3. For source only, report the validated `.mmd` path and stop. Otherwise run
   `scripts/render-mermaid.sh export diagram.mmd diagram.<format>` once per
   requested format. Report unavailable formats. Kroki cannot export PDF.
4. Inspect only requested artifacts. If PNG was requested and vision is
   available, check for clipped labels, crowding, confusing edges, poor
   orientation, and low contrast. Make at most two automatic visual corrections
   per user request. Report any remaining issues or skipped PNG check.
5. After each correction, repeat from validation and regenerate all requested
   formats at the same paths. Report the source and successfully exported paths.
   Apply the same workflow to every user-requested revision, without a round limit.
