# Roadmap

This roadmap is directional and is not tied to specific dates. Scope and ordering may change through community feedback, validation findings, and changes in supported Sitecore or AI engineering platforms.

## Roadmap principles

- Build foundations before advanced automation.
- Keep human review and explicit validation in every phase.
- Prefer focused, reusable capabilities over broad demonstrations.
- Document supported environments and evidence for each capability.
- Preserve vendor neutrality where practical while providing useful Sitecore depth.
- Mark immature work clearly rather than presenting experiments as established practice.

## Release phases

### v0.1 – Foundation

- Repository foundation
- Governance
- Project vision
- Branding
- Documentation architecture

### v0.2 – Copilot Foundation

- Repository-wide instructions
- Path-specific instructions
- Sitecore Copilot guidance
- Visual Studio Code and Visual Studio guidance

### v0.3 – Loop Engineering

- Loop engineering model
- Verification loops
- Planning workflows
- Stopping conditions
- Escalation patterns

### v0.4 – Core Skills

- Sitecore MVC component Skill
- Sitecore template Skill
- Configuration patch Skill
- Serialization review Skill
- Helix review Skill
- Release preparation Skill

### v0.5 – Agent Workflows

- Planner Agent
- Sitecore Architecture Reviewer
- Security Reviewer
- Performance Reviewer
- Implementation-review handoffs

### v0.6 – Validation

- Build validation
- Test validation
- Serialization validation
- Helix validation
- Git diff review
- Manual Sitecore runtime checklists

### v0.7 – Reference Implementations

- Practical examples
- Sitecore MVC sample Feature
- Example agent workflows
- Architecture diagrams
- End-to-end use cases

### v0.8 – Modern Sitecore

- Headless
- Sitecore Experience Accelerator (SXA)
- XM Cloud
- Next.js
- Sitecore CLI
- Modern serialization and deployment patterns

### v0.9 – Enterprise AI Engineering

- Governance
- Security
- Compliance
- Platform-team patterns
- Multi-team adoption
- AI engineering maturity model

### v1.0 – Public Stable Release

- Stable documentation
- Validated core Skills
- Validated agent workflows
- Examples
- Contribution model
- Release notes
- Public launch

## Stability model

New capabilities are **experimental** until their scope, prerequisites, limitations, security boundaries, examples, and validation approach are documented and reviewed. Experimental content may change without compatibility guarantees.

A capability qualifies as **stable** when it:

- has a defined purpose and supported environment;
- follows the toolkit architecture and terminology;
- includes reproducible validation evidence or a clear manual checklist;
- has been reviewed against security, intellectual-property, and operational boundaries;
- includes usable documentation and representative examples; and
- has no unresolved high-severity defects.

Before v1.0, backward compatibility is a goal but not a guarantee. Breaking changes must be identified in release notes, include migration guidance where practical, and avoid unnecessary churn. At v1.0, stable public interfaces, formats, and workflows should follow documented deprecation and migration practices.

Proposals should use the [feature request template](../../.github/ISSUE_TEMPLATE/feature_request.yml) and follow the [contribution guide](../../CONTRIBUTING.md).
