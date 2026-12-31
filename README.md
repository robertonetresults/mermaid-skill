# mermaid-skill — Validated Diagrams, Local-Only Rendering

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/robertonetresults/mermaid-skill?style=flat&logo=github)](https://github.com/robertonetresults/mermaid-skill/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/robertonetresults/mermaid-skill?style=flat&logo=github)](https://github.com/robertonetresults/mermaid-skill/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/robertonetresults/mermaid-skill?logo=github)](https://github.com/robertonetresults/mermaid-skill/commits/main)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-2ea44f)](https://agentskills.io)

[📖 Online Docs](https://robertonetresults.github.io/mermaid-skill/)

Create and edit Mermaid diagrams as version-controlled `.mmd` files. The skill validates each change locally and exports PNG, SVG, or PDF only when you request those formats.

<p align="center">
  <img src="assets/example.png" width="900" alt="E-commerce architecture with an API gateway, four services, and a Kafka event bus">
</p>

## 🗺️ Origin and functional differences

This repository is a security-focused fork of the original [Agents365-ai/mermaid-skill](https://github.com/Agents365-ai/mermaid-skill), created and copyrighted by Agents365-ai. Both projects are distributed under the [MIT License](LICENSE).

| Area | Original skill | This fork |
| --- | --- | --- |
| Source validation | Validates as part of the export workflow | Always validates `.mmd`, including source-only requests |
| Persistent export | Produces PNG/SVG/PDF in the normal workflow | Exports only formats explicitly requested by the user |
| Rendering backends | Local `mmdc` or a hosted Kroki API | Local `mmdc`, network-isolated local CLI container, or loopback-only Kroki |
| Dependency handling | Setup may require installing `mmdc`, Chrome, or using `curl` | Never installs packages or pulls container images implicitly |
| Documentation scope | Multilingual documentation and language-specific trigger aliases | English documentation without language-specific aliases |

## ✨ How it works

The agent uses its existing Mermaid knowledge to choose a diagram and write the source. The skill handles what happens next.

- **Local validation.** The agent checks each `.mmd` file, fixes syntax errors, and validates again. If validation cannot finish, you keep the source and get an explanation.
- **Optional export.** Ask for a diagram to get the source alone. Name the formats you want to save. If you ask for an image without specifying a format, the agent asks which one.
- **PNG review.** When visual inspection is available, the agent checks requested PNGs for readability and makes up to two automatic visual corrections per request.
- **Revisions.** Ask for as many changes as you need. Each edit triggers validation and regenerates the requested formats at the same paths.

See [example requests and outputs](docs/features.md) and the [validation workflow](docs/workflow.md).

## 🖼️ Examples

To create a diagram like the one above, try this prompt.

```text
Draw an e-commerce architecture with mobile, web and admin clients calling
an API gateway. Include user, order, product and payment services, their
data stores, Stripe and a notification service consuming events from Kafka.
Export it as PNG.
```

[View the Mermaid source](assets/example.mmd). Select a gallery image below to open its source. Available diagram types depend on the Mermaid version in your local renderer.

<table>
  <tr>
    <td align="center"><a href="assets/example-sequence.mmd"><img src="assets/example-sequence.png" width="260" alt="OAuth login sequence diagram"></a><br><sub><b>Sequence</b> · auth flow</sub></td>
    <td align="center"><a href="assets/example-class.mmd"><img src="assets/example-class.png" width="140" alt="Blog domain class diagram"></a><br><sub><b>Class</b> · domain model</sub></td>
    <td align="center"><a href="assets/example-state.mmd"><img src="assets/example-state.png" width="150" alt="Order lifecycle state machine"></a><br><sub><b>State</b> · order lifecycle</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/example-er.mmd"><img src="assets/example-er.png" width="240" alt="E-commerce ER diagram"></a><br><sub><b>ER</b> · e-commerce schema</sub></td>
    <td align="center"><a href="assets/example-gantt.mmd"><img src="assets/example-gantt.png" width="300" alt="Product launch Gantt chart"></a><br><sub><b>Gantt</b> · launch plan</sub></td>
    <td align="center"><a href="assets/example-gitgraph.mmd"><img src="assets/example-gitgraph.png" width="300" alt="Git branching strategy graph"></a><br><sub><b>Git graph</b> · branch strategy</sub></td>
  </tr>
</table>

## 🚀 Installation

### 1. Prepare at least one local validation backend

| Option | Preparation | When to use |
| --- | --- | --- |
| **A — Local `mmdc`** | `mmdc --version` | First choice when already installed with working Chromium |
| **B — Local CLI container** | Preload `minlag/mermaid-cli:latest` | Network-isolated fallback for all formats |
| **C — Local Kroki containers** | Gateway + Mermaid companion on loopback | Final fallback for validation and PNG/SVG export |

The skill tries these backends in order. It never installs rendering packages, pulls images, or calls a hosted renderer as a fallback. See [local rendering setup](skills/mermaid-skill/reference/LOCAL-RENDERING.md).

### 2. Install globally for Codex

```bash
npx skills@latest add robertonetresults/mermaid-skill \
  --skill mermaid-skill --global --agent codex --yes
```

This requires Node.js and `npx` for installation and management only. The skill itself does not require Node.js unless your chosen local rendering backend does.

### 3. List, update, or remove

```bash
npx skills@latest list --global --agent codex
npx skills@latest update mermaid-skill --global --yes
npx skills@latest remove mermaid-skill --global --agent codex --yes
```

The CLI records this fork as the installation source for later updates.

### Other skills-compatible agents and project installs

Run the interactive installer to choose your agents and installation scope.

```bash
npx skills@latest add robertonetresults/mermaid-skill
```

Omit `--global` for project-level installation, or use `--agent` to target supported agents non-interactively. See the [`skills` CLI documentation](https://www.npmjs.com/package/skills) for the complete option list.

> [!IMPORTANT]
> When migrating from a release installed with the legacy repository script, uninstall that managed copy before switching to the `skills` CLI. The CLI does not adopt installations created by the old installer.

## ⚡ Quick Start

After installation, describe the diagram you need.

```
Create a sequence diagram for JWT login. Client posts credentials to API
Gateway, gateway calls Auth Service, Auth Service reads the User DB,
verifies the password hash, and returns a signed JWT back through the
gateway to the client. Show the failure path for an invalid password too.
```

This produces a validated `.mmd` file. To get an image as well, add “Export it as SVG.” If you then ask “Show what happens when the user account is locked,” the agent updates both files.

## 🎯 When to use it

Use the skill for diagram requests and when a visual explanation would clarify a process, interaction, or architecture. Mermaid works well when you want editable source alongside your code and automatic layout.

## 🔗 Related Skills

For manual placement, freehand drawing, heavy branding, or strict UML notation, consider these tools from the [Agents365-ai diagram-skill family](https://github.com/Agents365-ai).

| Skill | Style | Best for |
| --- | --- | --- |
| [drawio-skill](https://github.com/Agents365-ai/drawio-skill) | XML, manual layout control | Polished architecture diagrams, ML model figures |
| [excalidraw-skill](https://github.com/Agents365-ai/excalidraw-skill) | Hand-drawn / sketchy | Whiteboard mockups, informal diagrams |
| [plantuml-skill](https://github.com/Agents365-ai/plantuml-skill) | UML-focused | Class / sequence diagrams in CI pipelines |
| [tldraw-skill](https://github.com/Agents365-ai/tldraw-skill) | Whiteboard collaboration | Casual sketches, FigJam-style boards |

## ❤️ Support

If this skill helps you, consider supporting the author:

<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Agents365-ai/images_payment/main/qrcode/wechat-pay.png" width="180" alt="WeChat Pay">
      <br>
      <b>WeChat Pay</b>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Agents365-ai/images_payment/main/qrcode/alipay.png" width="180" alt="Alipay">
      <br>
      <b>Alipay</b>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Agents365-ai/images_payment/main/qrcode/buymeacoffee.png" width="180" alt="Buy Me a Coffee">
      <br>
      <b>Buy Me a Coffee</b>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Agents365-ai/images_payment/main/awarding/award.gif" width="180" alt="Give a Reward">
      <br>
      <b>Give a Reward</b>
    </td>
  </tr>
</table>

## 👤 Author

**Agents365-ai**

- GitHub: <https://github.com/Agents365-ai>
- Bilibili: <https://space.bilibili.com/441831884>

## 📄 License

[MIT](LICENSE)
