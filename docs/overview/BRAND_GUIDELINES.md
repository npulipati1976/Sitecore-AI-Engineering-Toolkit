# Brand Guidelines

## Project identity

**Project name:** Sitecore AI Engineering Toolkit

**Preferred tagline:** Engineering AI-first Sitecore solutions.

**Brand positioning phrase:** The Engineering Playbook for AI-Assisted Sitecore Development

**Supporting positioning statement:** AI-assisted engineering for Sitecore teams.

**Brand position:** A professional, practical, enterprise-oriented open-source engineering toolkit.

The brand emphasizes engineering quality, architecture, repeatability, validation, and responsible AI adoption.

## Repository identity

- **Maintained by:** VedanX Solutions LLC
- **Creator and Lead Maintainer:** Niranjan Pulipati
- **Copyright:** Copyright (c) 2026 VedanX Solutions LLC

The repository is distributed under the [MIT License](../../LICENSE).

## Tone of voice

- Professional
- Practical
- Clear
- Educational
- Evidence-based
- Architect-friendly
- Vendor-neutral where practical

Avoid AI hype, unsupported productivity claims, "replace developers" messaging, excessive marketing language, and generic prompt-library positioning.

## Writing principles

- Explain why before how.
- Prefer practical examples.
- Prefer clarity over cleverness.
- Avoid unnecessary jargon.
- Distinguish product facts from recommendations.
- Link to official product documentation for capabilities that can change.
- State assumptions, evidence, limitations, and human approval boundaries.
- Describe tool compatibility only when it is implemented and verified.

## Terminology

Use the [AI Engineering Glossary](AI_ENGINEERING_GLOSSARY.md) as the authoritative terminology reference. In summary:

| Term | Meaning |
| --- | --- |
| Skill | Reusable knowledge and a procedure for a bounded type of engineering task |
| Agent | A defined role that coordinates multi-step work, Tools, checks, and handoffs |
| Prompt | Task wording and context for one AI interaction |
| Prompt Template | Reusable wording specifically intended as a prompt |
| Engineering Template | A broader reusable checklist, workflow outline, decision record, or engineering asset |
| Instruction | Persistent repository-wide or path-specific context and constraints |
| Loop | An iterative cycle of context, action, evidence, refinement, and stopping conditions |
| Tool | An executable capability used to inspect, change, build, test, or validate |
| Validation | Evidence-producing checks used to evaluate correctness and risk |
| Reference architecture | A reviewed model showing recommended structures, boundaries, and decisions |

Do not use these terms interchangeably. An Instruction does not execute Tools, and an Agent does not replace human approval.

## Naming conventions

Use concise, descriptive, outcome-oriented names in title case.

### Skills

Prefer a verb and a specific engineering object. Examples:

- Create Sitecore MVC Component
- Review Helix Dependencies
- Validate Sitecore Serialization

Future Skill directory or file identifiers should use matching lowercase kebab case, such as `create-sitecore-mvc-component`.

### Agents

Name an Agent for its accountable role or review perspective. Examples include `Sitecore Architecture Reviewer` and `Security Reviewer`. Future Agent file identifiers should use lowercase kebab case, such as `sitecore-architecture-reviewer`.

Avoid vague names such as `Helper`, `Utility`, `Misc`, `AI Magic`, and `Smart Bot`.

## Visual direction

Preferred visual concepts include:

- Blueprints
- Architecture grids
- Circuit or node networks
- Geometric engineering symbols
- Modular blocks
- Hexagonal structures

Avoid:

- Chatbot mascots
- Humanoid robots
- Cartoon AI imagery
- Generic glowing brains
- Excessive futuristic neon styling

Logo, final color palette, GitHub social preview image, and diagram visual standards are still **To Be Finalized**. Do not invent final colors or infer a palette from Sitecore, GitHub, Microsoft, OpenAI, or VedanX Solutions LLC branding.

Future visuals should remain accessible, technically precise, readable at repository-documentation sizes, and usable in light and dark contexts.

## Independence

This is an independent community project. It is not affiliated with or endorsed by Sitecore, GitHub, Microsoft, or OpenAI. Product and company names may be trademarks of their respective owners.

See the [project vision](PROJECT_VISION.md) for product direction and the [documentation index](../README.md) for current guidance.
