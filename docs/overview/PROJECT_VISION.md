# Project Vision

## Sitecore AI Engineering Toolkit

**The Engineering Playbook for AI-Assisted Sitecore Development**

> To become a leading open-source toolkit for AI-assisted Sitecore engineering, helping development teams build faster, maintain higher quality, and adopt AI responsibly across the software delivery lifecycle.

## Mission

Provide practical frameworks, reusable engineering assets, governance guidance, reference implementations, and validation practices that help Sitecore teams integrate AI into architecture, development, testing, deployment, and solution maintenance.

## Why this project exists

Sitecore teams are adopting AI assistants at different speeds and with different standards. Without shared engineering practices, that adoption can produce fragmented prompts, inconsistent code, limited validation, missing governance, architectural drift, and knowledge that cannot be reused across a team.

The toolkit gives teams a common foundation for applying AI within established Sitecore engineering and delivery practices. It makes assumptions visible, preserves architectural boundaries, improves verification, and turns effective approaches into maintainable team assets.

This repository is not intended to be simply a prompt collection. It combines AI-assisted engineering, Instructions, Context Engineering, Loop Engineering, reusable Skills, Agent workflows, Engineering Templates, architecture guidance, validation, governance, and Sitecore engineering practices.

AI does not replace engineering discipline; it amplifies it.

## Positioning

The toolkit is:

- **Sitecore-specific in engineering depth:** guidance addresses MVC, Helix, serialization, configuration, search, authoring, publishing, headless development, and XM Cloud where relevant.
- **AI-tool-neutral in core principles where practical:** architecture, context, loops, validation, governance, and human accountability should remain portable.
- **Adapter-friendly:** tool-specific formats and guidance can be added without redefining the engineering core.

The repository currently provides GitHub Copilot guidance. Tool-specific guidance may be added where supported for Codex, Cursor, Claude Code, and other platforms. Mentioning a tool does not claim implemented or complete compatibility.

## Core philosophy

- Engineering before prompting.
- Architecture before implementation.
- Verification over assumptions.
- Reusable knowledge over one-off prompts.
- Human accountability and oversight.

## AI engineering lifecycle

```text
Define
  ↓
Plan
  ↓
Engineer
  ↓
Validate
  ↓
Review
  ↓
Deploy
  ↓
Learn
```

The lifecycle is a conceptual model for AI-assisted engineering, not a mandatory replacement for an organization's software development lifecycle.

- **Define:** Establish the outcome, context, constraints, risks, acceptance criteria, and approval boundaries.
- **Plan:** Decompose the outcome into bounded work, dependencies, validation, stopping conditions, and escalation points.
- **Engineer:** Implement or refine the solution using appropriate Instructions, Skills, Tools, and human judgment.
- **Validate:** Collect build, test, static, diff, serialization, and manual runtime evidence appropriate to the change.
- **Review:** Evaluate correctness, architecture, security, evidence, maintainability, and operational impact.
- **Deploy:** Release through authorized pipelines and human approval gates; AI guidance does not grant operational permission.
- **Learn:** Capture findings as improved context, Engineering Templates, Instructions, future Skills, and governance.

Teams can enter feedback loops between phases and adapt the model to their existing delivery process.

## Audience

### Primary

- Sitecore developers
- Senior developers
- Technical leads
- Solution architects

### Secondary

- Enterprise architects
- Engineering managers
- Platform teams
- AI engineering champions

### Future

- XM Cloud teams
- Sitecore headless teams
- Digital agencies
- Consulting organizations

## Long-term capability areas

- Repository-wide and path-specific Instructions
- Context Engineering
- Loop Engineering
- Skills
- Agents
- Prompt Templates for reusable prompt wording
- Engineering Templates for broader reusable assets
- Architecture playbooks
- Validation tooling
- Reference implementations
- Learning material
- Community contributions
- XM Cloud
- Headless development
- MCP integrations
- Tool adapters
- AI governance

Continue with [Why This Project](WHY_THIS_PROJECT.md), the [toolkit architecture](ARCHITECTURE.md), or the [roadmap](ROADMAP.md).
