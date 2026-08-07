# Toolkit Architecture

The Sitecore AI Engineering Toolkit separates persistent guidance, reusable procedures, coordinated workflows, executable tooling, validation evidence, and human decisions. These elements complement one another; none replaces the others.

## Repository architecture

```text
.github/
  copilot-instructions.md
  instructions/
  agents/                 # Future
  skills/                 # Future
  prompts/                # Future
docs/
  overview/
  getting-started/
  copilot/
  loop-engineering/       # Future
  skills/                 # Future
  agents/                 # Future
  sitecore/               # Future
  validation/             # Future
  examples/               # Future
  releases/               # Future
scripts/
examples/
assets/                   # Future
```

Future paths describe the intended architecture only. They are created when useful content is ready; the repository does not track empty placeholder folders.

## Layers

- **Repository instructions:** Durable architecture, safety, quality, and validation rules that apply broadly.
- **Path-specific instructions:** Focused rules selected through `applyTo` patterns for a layer, technology, or file type.
- **Skills:** Future reusable knowledge and procedures for bounded engineering tasks.
- **Agents:** Future roles that coordinate planning, implementation, tools, validation, review, and handoffs.
- **Tools:** Executable capabilities used to inspect repositories, change files, build solutions, run tests, or collect evidence.
- **Engineering loop:** A controlled cycle of context, action, validation, refinement, stopping conditions, and escalation.
- **Validation:** Automated checks, static review, and explicitly separated manual runtime checks.
- **Human approval:** The accountable decision boundary for architecture, security, shared environments, publishing, serialization pushes, index operations, and release acceptance.

## Conceptual AI engineering model

```text
Repository Instructions
        ↓
Path-specific Instructions
        ↓
Skills
        ↓
Agents
        ↓
Tools
        ↓
Engineering Loop
        ↓
Validation
        ↓
Human Approval
```

Instructions constrain work; Skills package reusable procedures; Agents coordinate; Tools act; loops refine; Validation produces evidence; humans remain accountable.

## Interaction model

```mermaid
flowchart LR
    Developer["Developer"] --> Agent["AI Agent"]
    Agent --> Knowledge["Instructions and Skills"]
    Knowledge --> Tools["Tools"]
    Tools --> Repository["Sitecore repository"]
    Repository --> Validation["Validation"]
    Validation --> Review["Human review"]
    Review -->|Refine or approve| Developer
```

## Architecture principles

- **Separation of concerns:** Store rules, procedures, orchestration, executable checks, and explanations in their appropriate layers.
- **Reusable knowledge:** Capture proven practices as maintainable assets rather than one-off conversations.
- **Minimal duplication:** Keep one authoritative definition and link to it from related guidance.
- **Progressive disclosure:** Provide concise global context and load detailed knowledge only when relevant.
- **Explicit validation:** Identify expected evidence and distinguish automated, static, and manual checks.
- **Human approval boundaries:** Treat high-impact decisions and shared-environment operations as explicit escalation points.
- **Vendor neutrality where practical:** Use transferable engineering principles while documenting real platform behavior accurately.
- **Sitecore-specific depth where valuable:** Address Helix, Sitecore MVC, serialization, configuration, authoring, publishing, and runtime concerns directly.

## Where content belongs

| Content | Location |
| --- | --- |
| Durable repository rule | `.github/copilot-instructions.md` |
| Helix or file-type rule | `.github/instructions/*.instructions.md` or an architecture guide |
| Sitecore MVC procedure | Future Skill |
| Reusable task wording | Future prompt template |
| Planning or review persona | Future Agent |
| Executable quality gate | `scripts/` or future `scripts/validation/` |
| Conceptual explanation | `docs/` |
| Runnable or inspectable reference | `examples/` |
| Release history and migration notes | Future `docs/releases/` |

Before adding content, confirm that it has one clear owner, does not duplicate existing guidance, states its validation boundary, and contains no client, employer, credential, or licensed product material.

## Related documents

- [Project vision](PROJECT_VISION.md)
- [Brand guidelines](BRAND_GUIDELINES.md)
- [Roadmap](ROADMAP.md)
- [Copilot foundation](../copilot/COPILOT_FOUNDATION.md)
