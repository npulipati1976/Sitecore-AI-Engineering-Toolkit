# Roadmap

This roadmap is directional and is not tied to specific dates. Scope and ordering may change through community feedback, validation findings, and changes in supported Sitecore or AI engineering platforms.

## Roadmap principles

- Build foundations before advanced automation.
- Keep human review and explicit validation in every phase.
- Prefer focused, reusable capabilities over broad demonstrations.
- Document supported environments and evidence for each capability.
- Keep the AI Engineering Core tool-neutral where practical.
- Isolate tool-specific formats and claims in supported adapters.
- Preserve Sitecore-specific depth where it adds engineering value.
- Mark immature work clearly rather than presenting experiments as established practice.

## Release phases

### v0.1 - Foundation

- Repository foundation and governance
- Project vision and project rationale
- Brand guidance
- Documentation architecture and navigation
- AI Engineering Glossary
- Toolkit architecture

### v0.2 - Copilot Foundation

- Repository-wide Instructions
- Path-specific Instructions
- Sitecore Copilot guidance
- Visual Studio Code and Visual Studio guidance
- Initial tool-adapter boundaries and compatibility documentation

### v0.3 - Core Skills and Agents

- Normative Context Engineering, Skill, Agent, and Validation specifications
- Six bounded Sitecore engineering Skills
- Level 0 Sitecore Planner Agent
- Level 0 Sitecore Architecture Reviewer Agent
- End-to-end Sitecore MVC component workflow
- Evidence-based Validation and Human Approval Gates

### v0.3.1 - Repository Polish

- Polished repository entry points and navigation
- Start Here onboarding guide
- Curated documentation landing page
- v0.3.1 release notes and restrained repository badges

Version 0.3.1 improves discovery and usability without adding Skills, Agents, specifications, or architecture concepts.

### v0.4 - Loop Engineering

#### Sprint 1 - MVC Engineering

- MVC engineering landing page, architecture guidance, and implementation patterns
- Controller Rendering, View Rendering, and View Model Skills
- Read-only MVC component review Skill
- Regression-focused MVC component refactoring Skill

Sprint 1 implements only the MVC engineering scope.

#### Sprint 2 - Templates & Content Structure

- Template engineering landing page, architecture guidance, and patterns
- Template creation and safe extension Skills
- Read-only template design review Skill
- Datasource structure and template usage validation Skills

Sprint 2 implements only the Templates and Content Structure scope.

#### Sprint 3 - Serialization Engineering

- Serialization engineering landing page, architecture guidance, and patterns
- Feature-module serialization Skill
- Read-only review, comparison, and issue-detection Skills
- Bounded serialized-change validation Skill

Sprint 3 implements only the Serialization Engineering scope.

#### Sprint 4 - Platform Engineering (Configuration + Search)

- Configuration and Search engineering documentation libraries
- Configuration patch and role review Skills
- Configuration and search-index validation Skills
- Search-component implementation and Solr review Skills

Sprint 4 implements only Configuration and Search platform engineering.

#### Sprint 5 - AI Engineering Integration

- Level 2 Implementation and Validation Agents
- MVC testing guidance and three Testing Skills
- Feature-development and bug-fix workflows
- Integrated navigation and Version 0.4 release notes

Version 0.4 is complete as the Sitecore Engineering Library milestone. Capabilities remain subject to the stability model and repository-specific Validation.

### v0.5 - Enterprise Engineering Workflows — Complete

#### Sprint 1 - Core Delivery Workflows — Complete

- Feature Development workflow
- Bug Fix / Defect Resolution workflow
- Production Hotfix workflow with explicit human approval gates
- Release Readiness workflow and evidence-based release decisions

Sprint 1 composes existing toolkit assets into practical enterprise delivery workflows.

#### Sprint 2 - Architecture & Optimization Workflows — Complete

- Platform Upgrade workflow
- Performance Optimization workflow
- Security Review workflow
- Technical Debt Remediation workflow

Sprint 2 composes existing architecture, implementation, Validation, and review capabilities without adding Skills or engineering domains.

#### Sprint 3 - Integration, Stabilization & Release — Complete

- Cross-workflow integration and consistency review
- Documentation stabilization
- Version 0.5 release readiness and release notes

Version 0.5 is complete as the Enterprise Engineering Workflows milestone. See the [v0.5.0 release notes](../releases/v0.5.0.md).

### v0.6 - Validation

- Build validation
- Test validation
- Serialization validation
- Helix validation
- Git diff review
- Manual Sitecore runtime checklists
- Evidence reporting and validation guardrails

### v0.7 - Reference Implementations

- Practical examples
- Sitecore MVC sample Feature
- Example Agent workflows
- Architecture diagrams
- End-to-end use cases

### v0.8 - Modern Sitecore and Tool Adapters

- Headless
- Sitecore Experience Accelerator (SXA)
- XM Cloud
- Next.js
- Sitecore CLI
- Modern serialization and deployment patterns
- Additional tool adapters where supported
- Tool-specific capability and limitation guidance

### v0.9 - Enterprise AI Engineering

- Governance
- Security
- Compliance
- Platform-team patterns
- Multi-team adoption
- AI engineering maturity model
- Adapter governance and portfolio-level standards

### v1.0 - Public Stable Release

- Stable documentation
- Validated core Skills
- Validated Agent workflows
- Reference implementations
- Contribution model
- Release notes
- Public launch

## Stability model

New capabilities are **experimental** until their scope, prerequisites, limitations, security boundaries, examples, and validation approach are documented and reviewed. Experimental content may change without compatibility guarantees.

A capability qualifies as **stable** when it:

- has a defined purpose and supported environment;
- follows the toolkit architecture and [glossary](AI_ENGINEERING_GLOSSARY.md);
- includes reproducible validation evidence or a clear manual checklist;
- has been reviewed against security, intellectual-property, and operational boundaries;
- includes usable documentation and representative examples;
- states tool-specific compatibility and limitations accurately; and
- has no unresolved high-severity defects.

Before v1.0, backward compatibility is a goal but not a guarantee. Breaking changes must be identified in release notes, include migration guidance where practical, and avoid unnecessary churn. At v1.0, stable public interfaces, formats, and workflows should follow documented deprecation and migration practices.

Proposals should use the [feature request template](../../.github/ISSUE_TEMPLATE/feature_request.yml) and follow the [contribution guide](../../CONTRIBUTING.md).
