# Sitecore AI Engineering Toolkit

**Engineering AI-first Sitecore solutions.**

The Sitecore AI Engineering Toolkit is an open-source engineering framework for AI-assisted Sitecore development. It combines Context Engineering, reusable Skills, Agent workflows, Validation practices, architecture guidance, and human governance to help teams use AI with greater consistency and engineering discipline.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release: v0.5.0](https://img.shields.io/badge/Release-v0.5.0-2f6f9f.svg)](docs/releases/v0.5.0.md)
![Project status: Active Development](https://img.shields.io/badge/Status-Active%20Development-orange.svg)
![Sitecore: XM/XP 10.x](https://img.shields.io/badge/Sitecore-XM%2FXP%2010.x-dc291e.svg)
![AI Engineering](https://img.shields.io/badge/AI-Engineering-6f42c1.svg)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

## What is this?

This toolkit is an engineering framework, not simply a prompt library. It provides shared rules, repeatable procedures, planning and review roles, and evidence-based Validation for AI-assisted Sitecore work.

Its core engineering principles are tool-neutral where practical. Sitecore-specific guidance adds the domain depth needed for Sitecore XM/XP 10.x, .NET Framework MVC, Helix, and Sitecore Content Serialization solutions. Current tool-specific guidance focuses on GitHub Copilot in Visual Studio Code and Visual Studio.

## Why this project?

AI usage often varies between developers, encourages one-off prompting, and can introduce architectural drift when repository context and Validation are missing. The toolkit turns reusable engineering knowledge into a consistent workflow without removing human accountability.

Read [Why This Project](docs/overview/WHY_THIS_PROJECT.md) for the full rationale.

## Engineering Model

```text
Context -> Agent -> Skill -> Tools -> Validation -> Human Approval
```

- **Context** determines what the AI knows.
- **Agent** determines what should happen next.
- **Skill** defines how the task is performed.
- **Tools** execute actions.
- **Validation** provides evidence.
- **Humans** remain accountable for high-impact decisions.

See the [Toolkit Architecture](docs/overview/ARCHITECTURE.md) for the complete model.

## What's Available

- [Repository-wide Copilot Instructions](.github/copilot-instructions.md) and [path-specific Sitecore Instructions](.github/instructions/)
- [Context Engineering](docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md), [Skill](docs/ai-engineering/SKILL_SPECIFICATION.md), [Agent](docs/ai-engineering/AGENT_SPECIFICATION.md), and [Validation](docs/ai-engineering/VALIDATION_SPECIFICATION.md) specifications
- [30 Sitecore engineering Skills](docs/skills/README.md)
- [Sitecore Planner Agent](.github/agents/sitecore-planner.agent.md) and [Sitecore Architecture Reviewer Agent](.github/agents/sitecore-architecture-reviewer.agent.md)
- [Sitecore Implementation Agent](.github/agents/sitecore-implementation.agent.md) and [Sitecore Validation Agent](.github/agents/sitecore-validation.agent.md)
- [Enterprise Engineering Workflows](docs/workflows/README.md) and the [Sitecore MVC example](docs/examples/SITECORE_MVC_COMPONENT_WORKFLOW.md)

## Start Here

**[Start Here](START_HERE.md)** is the recommended entry point for new users who want to apply the toolkit to an existing Sitecore repository.

## Enterprise Engineering Workflows

Version 0.5 composes the toolkit's existing Context Engineering model, Agents, Skills, and Validation practices into repeatable enterprise Sitecore delivery workflows. The [Enterprise Engineering Workflows](docs/workflows/README.md) library preserves evidence requirements and Human Approval at high-impact boundaries.

## Documentation

The [Documentation portal](docs/README.md) is the canonical index. It provides access to the Project Vision, AI Engineering specifications, Skills, example workflow, and roadmap.

## Guiding Principles

- Repository evidence over model assumptions
- Context before implementation
- Architecture before code
- Completion requires evidence
- Reusable knowledge over repeated prompting
- Human accountability at high-impact boundaries

## Project Status

Current release: **v0.5.0 — Enterprise Engineering Workflows**

The toolkit is actively evolving. Core formats and interfaces may continue to improve before v1.0; see the [roadmap](docs/overview/ROADMAP.md) and [v0.5.0 release notes](docs/releases/v0.5.0.md).

## Contributing

Community contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), follow the [Code of Conduct](CODE_OF_CONDUCT.md), and never submit proprietary client or employer material.

Report security concerns through the private process in [SECURITY.md](SECURITY.md), not a public issue.

## Disclaimer

This is an independent community project. It is not affiliated with or endorsed by Sitecore, GitHub, Microsoft, or OpenAI. Product and company names may be trademarks of their respective owners. Guidance is provided without warranty and does not replace vendor documentation, licensing terms, security review, or professional judgment.

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 VedanX Solutions LLC.
