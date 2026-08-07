# Sitecore AI Engineering Toolkit

**Engineering AI-first Sitecore solutions.**

An open-source, community-maintained toolkit for practical, responsible AI-assisted engineering across Sitecore development and architecture.

## The problem

AI assistants can accelerate engineering, but useful output depends on clear context, bounded tasks, architectural constraints, and reliable validation. Sitecore teams must also account for platform topology, .NET Framework conventions, Helix boundaries, serialization safety, security, and enterprise delivery workflows. General AI guidance rarely addresses these concerns together.

This toolkit aims to provide practical patterns that help engineers use AI assistance without replacing technical judgment or established quality controls.

## Loop engineering

Loop engineering is an iterative working model:

1. Define the outcome, context, constraints, and acceptance criteria.
2. Ask an AI assistant or engineering tool to propose or implement a bounded change.
3. Run deterministic checks and inspect the evidence.
4. Feed findings back into the context, instructions, or implementation.
5. Repeat until the acceptance criteria are satisfied and a human reviewer approves the result.

The loop combines probabilistic assistance with repeatable validation. Engineers remain accountable for correctness, architecture, security, licensing, performance, accessibility, and operations.

## Initial scope

- Sitecore XM and XP 10.x;
- Sitecore MVC on .NET Framework;
- Helix architecture;
- Sitecore Content Serialization;
- GitHub Copilot in Visual Studio Code and Visual Studio;
- PowerShell validation; and
- Azure DevOps-friendly workflows.

The project remains vendor-neutral where practical while documenting concrete support for these tools and platforms.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`.github/`](.github/) | Issue and pull request templates |
| [`docs/`](docs/) | Getting-started guidance and roadmap |
| [`examples/`](examples/) | Standards for future reference examples |
| [`scripts/`](scripts/) | Standards for future validation utilities |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow and content requirements |
| [`SECURITY.md`](SECURITY.md) | Private vulnerability reporting guidance |

## Planned capabilities

- AI-assisted engineering practices tailored to Sitecore work;
- GitHub Copilot guidance for Visual Studio Code and Visual Studio;
- reusable agent workflows, prompts, and skills;
- loop-engineering patterns with human-review checkpoints;
- PowerShell validation utilities and evidence-oriented output;
- Sitecore MVC, Helix, and serialization examples; and
- local and Azure DevOps-friendly quality workflows.

See the [project roadmap](docs/overview/ROADMAP.md) for phased capability planning and stability expectations.

## Documentation

- [Project Vision](docs/overview/PROJECT_VISION.md)
- [Brand Guidelines](docs/overview/BRAND_GUIDELINES.md)
- [Roadmap](docs/overview/ROADMAP.md)
- [Toolkit Architecture](docs/overview/ARCHITECTURE.md)
- [Getting Started](docs/getting-started/README.md)
- [Copilot Foundation](docs/copilot/COPILOT_FOUNDATION.md)
- [Custom Instructions](docs/copilot/CUSTOM_INSTRUCTIONS.md)

## Getting started

Read the [getting-started guide](docs/getting-started/README.md), then select a bounded practice relevant to your Sitecore environment. Review [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a change.

## Project status

The repository provides its foundation, governance, documentation architecture, and initial Copilot instructions. Skills, agents, prompts, executable validation scripts, and application examples remain planned capabilities.

## Contributing

Community contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), follow the [Code of Conduct](CODE_OF_CONDUCT.md), and use the issue templates for bugs or proposals. Never submit proprietary client or employer material.

Security concerns should follow the private process in [SECURITY.md](SECURITY.md), not a public issue.

## Disclaimer

This is an independent community project. It is not affiliated with or endorsed by Sitecore, GitHub, Microsoft, or OpenAI. Product and company names may be trademarks of their respective owners. Guidance in this repository is provided without warranty and does not replace vendor documentation, licensing terms, security review, or professional judgment.

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 VedanX Solutions LLC.
