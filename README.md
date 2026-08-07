# Sitecore AI Engineering Toolkit

**Engineering AI-first Sitecore solutions.**

The Sitecore AI Engineering Toolkit is a practical open-source framework for AI-assisted Sitecore engineering, combining engineering guidance, reusable Instructions, Skills, Agent workflows, architecture patterns, validation, and enterprise governance.

It is designed as **the engineering playbook for AI-assisted Sitecore development**, not simply a prompt collection.

## Why it exists

Enterprise Sitecore teams need more than isolated AI experiments. Useful AI-assisted work depends on shared architecture rules, intentional context, repeatable procedures, validation evidence, governance, and accountable human review.

The toolkit is Sitecore-specific in engineering depth and AI-tool-neutral in its core principles where practical. Tool-specific guidance may be added where supported.

## Guiding Principles

- Architecture before implementation
- Verification before completion
- Reusable knowledge over one-off prompts
- Human oversight for critical decisions
- Enterprise-ready engineering practices

AI does not replace engineering discipline; it amplifies it.

## Initial scope

- Sitecore XM and XP 10.x
- Sitecore MVC on .NET Framework
- Helix architecture
- Sitecore Content Serialization
- GitHub Copilot in Visual Studio Code and Visual Studio
- PowerShell validation
- Azure DevOps-friendly workflows

Current tool-specific guidance focuses on GitHub Copilot. Codex, Cursor, Claude Code, and other adapters may be explored in later phases; no unimplemented compatibility is implied.

## Documentation

Start with the **[Documentation Index](docs/README.md)**.

Key resources:

- [Project Vision](docs/overview/PROJECT_VISION.md)
- [Why This Project](docs/overview/WHY_THIS_PROJECT.md)
- [Toolkit Architecture](docs/overview/ARCHITECTURE.md)
- [AI Engineering Glossary](docs/overview/AI_ENGINEERING_GLOSSARY.md)
- [AI Engineering Specifications](docs/README.md#ai-engineering-specifications)
- [Roadmap](docs/overview/ROADMAP.md)
- [Getting Started](docs/getting-started/README.md)

## Repository structure

| Path | Purpose |
| --- | --- |
| [`.github/`](.github/) | Repository and path-specific Instructions, issue forms, and contribution templates |
| [`docs/`](docs/README.md) | Engineering guidance, architecture, terminology, and roadmap |
| [`examples/`](examples/) | Standards for future reference implementations |
| [`scripts/`](scripts/) | Standards for future validation tooling |

## Project status

Version 0.3 adds six governed Skills, two read-only Sitecore Agents, and an end-to-end MVC workflow on top of the repository's specifications and Copilot Instructions. Validation tooling and broader reference implementations remain phased roadmap capabilities.

## What's Available

- [Six Sitecore engineering Skills](docs/skills/README.md)
- [Sitecore Planner Agent](.github/agents/sitecore-planner.agent.md)
- [Sitecore Architecture Reviewer Agent](.github/agents/sitecore-architecture-reviewer.agent.md)
- [End-to-End MVC Component Workflow](docs/examples/SITECORE_MVC_COMPONENT_WORKFLOW.md)

## Contributing

Community contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), follow the [Code of Conduct](CODE_OF_CONDUCT.md), and never submit proprietary client or employer material.

Report security concerns through the private process in [SECURITY.md](SECURITY.md), not a public issue.

## Disclaimer

This is an independent community project. It is not affiliated with or endorsed by Sitecore, GitHub, Microsoft, or OpenAI. Product and company names may be trademarks of their respective owners. Guidance is provided without warranty and does not replace vendor documentation, licensing terms, security review, or professional judgment.

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 VedanX Solutions LLC.
