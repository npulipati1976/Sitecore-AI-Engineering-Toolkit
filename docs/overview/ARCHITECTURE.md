# Toolkit Architecture

The Sitecore AI Engineering Toolkit separates portable AI engineering concepts, tool-specific adapters, Sitecore domain practices, executable tooling, validation evidence, and human decisions. These elements complement one another; none replaces the others.

## Architectural model

### AI Engineering Core

- Principles
- Instructions
- Context Engineering
- Loop Engineering
- Skills
- Agents
- Validation
- Governance

Core engineering concepts should remain portable across AI tools where practical. They define how teams provide context, structure work, verify results, and preserve human accountability.

### Tool Adapters

- GitHub Copilot
- Codex
- Cursor — Planned
- Claude Code — Planned

Tool-specific file formats, capabilities, limitations, and setup belong in adapter-specific guidance. The repository currently contains GitHub Copilot instructions and guidance. Other adapters may be added where supported; their inclusion here does not claim implemented compatibility.

### Sitecore Engineering Layer

- MVC
- Helix
- Serialization
- Configuration
- Search
- Headless
- XM Cloud

Sitecore-specific practices provide the domain depth. They connect portable AI engineering methods to real architecture, content, authoring, deployment, and runtime concerns.

## Governance specifications

The following normative standards form the governance foundation for future AI Engineering workflows:

- [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md)
- [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md)
- [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md)
- [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md)

Together they define the flow from task context through Agent decisions, Skill procedures, authorized Tools, evidence-based Validation, and Human Approval Gates. Repository evidence takes precedence over model assumptions, completion requires evidence, and humans remain accountable at high-impact boundaries.

## Architecture diagram

```mermaid
flowchart TB
    Developer["Developer"]

    subgraph Core["AI Engineering Core"]
        Principles["Principles"] --> Instructions["Instructions"]
        Instructions --> Context["Context Engineering"]
        Context --> Loops["Loop Engineering"]
        Loops --> Skills["Skills"]
        Skills --> Agents["Agents"]
        Agents --> CoreValidation["Validation"]
        CoreValidation --> Governance["Governance"]
    end

    subgraph Adapters["Tool Adapters"]
        Copilot["GitHub Copilot"]
        Codex["Codex"]
        Cursor["Cursor (planned)"]
        Claude["Claude Code (planned)"]
    end

    subgraph Sitecore["Sitecore Engineering Layer"]
        MVC["MVC"] --> Helix["Helix"]
        Helix --> Serialization["Serialization"]
        Serialization --> Configuration["Configuration"]
        Configuration --> Search["Search"]
        Search --> Headless["Headless"]
        Headless --> XMCloud["XM Cloud"]
    end

    Developer --> Principles
    Governance --> Copilot
    Governance --> Codex
    Governance --> Cursor
    Governance --> Claude
    Copilot --> MVC
    Codex --> MVC
    Cursor --> MVC
    Claude --> MVC
    XMCloud --> Evidence["Validation evidence"]
    Evidence --> Human["Human review"]
    Human -->|Approve or refine| Developer
```

The diagram describes conceptual relationships, not a requirement to use every capability or tool.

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

## Complementary responsibilities

| Capability | Responsibility |
| --- | --- |
| Repository Instruction | Durable architecture, safety, quality, and validation rules that apply broadly |
| Path-specific Instruction | Focused rules selected for a layer, technology, or file type |
| Context Engineering | Selection and organization of task-relevant knowledge and constraints |
| Skill | Future reusable knowledge and procedure for bounded engineering work |
| Agent | Future coordination of planning, tools, validation, review, and handoffs |
| Tool | Executable capability used to inspect, change, build, test, or validate |
| Engineering Loop | Controlled iteration through action, evidence, refinement, and stopping conditions |
| Validation | Automated checks, static review, and explicitly separated manual checks |
| Governance | Ownership, guardrails, approval gates, auditability, and adoption standards |
| Human approval | Accountable decision boundary for high-impact work and operations |

Instructions constrain work; Skills package reusable procedures; Agents coordinate; Tools act; loops refine; Validation produces evidence; governance defines boundaries; humans remain accountable.

## Architecture principles

- **Separation of concerns:** Store principles, rules, procedures, orchestration, executable checks, and explanations in their appropriate layers.
- **Reusable knowledge:** Capture proven practices as maintainable Engineering Templates, Instructions, and future Skills rather than one-off conversations.
- **Minimal duplication:** Keep one authoritative definition and link to it from related guidance.
- **Progressive disclosure:** Provide concise global context and load detailed knowledge only when relevant.
- **Explicit validation:** Identify expected evidence and distinguish automated, static, and manual checks.
- **Human approval boundaries:** Treat high-impact decisions and shared-environment operations as explicit escalation points.
- **Portable core:** Keep core engineering concepts AI-tool-neutral where practical.
- **Adapter isolation:** Keep tool-specific formats and capabilities in adapter-specific guidance.
- **Sitecore depth:** Address Helix, MVC, serialization, configuration, search, authoring, publishing, headless, and XM Cloud concerns where valuable.

## Where content belongs

| Content | Location |
| --- | --- |
| Durable repository rule | `.github/copilot-instructions.md` |
| Helix or file-type rule | `.github/instructions/*.instructions.md` or an architecture guide |
| Sitecore MVC procedure | Future Skill |
| Reusable prompt wording | Future Prompt Template |
| Broader reusable checklist or workflow outline | Engineering Template in the relevant documentation area |
| Planning or review persona | Future Agent |
| Executable quality gate | `scripts/` or future `scripts/validation/` |
| Tool-specific behavior | Adapter-specific guidance, currently `docs/copilot/` |
| Conceptual explanation | `docs/` |
| Runnable or inspectable reference | `examples/` |
| Release history and migration notes | Future `docs/releases/` |

Before adding content, confirm that it has one clear owner, does not duplicate existing guidance, states its validation boundary, and contains no client, employer, credential, or licensed product material.

## Related documents

- [Documentation index](../README.md)
- [Project Vision](PROJECT_VISION.md)
- [Brand Guidelines](BRAND_GUIDELINES.md)
- [Roadmap](ROADMAP.md)
- [AI Engineering Glossary](AI_ENGINEERING_GLOSSARY.md)
- [Why This Project](WHY_THIS_PROJECT.md)
