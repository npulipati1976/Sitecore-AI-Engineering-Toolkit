# Documentation

## Enterprise Engineering Workflows

- [Feature Development](workflows/FEATURE_DEVELOPMENT.md)
- [Bug Fix](workflows/BUG_FIX.md)
- [Production Hotfix](workflows/PRODUCTION_HOTFIX.md)
- [Release Readiness](workflows/RELEASE_READINESS.md)
- [Platform Upgrade](workflows/PLATFORM_UPGRADE.md)
- [Performance Optimization](workflows/PERFORMANCE_OPTIMIZATION.md)
- [Security Review](workflows/SECURITY_REVIEW.md)
- [Technical Debt Remediation](workflows/TECHNICAL_DEBT_REMEDIATION.md)

Use this portal to navigate the Sitecore AI Engineering Toolkit. The engineering foundations are tool-neutral where practical; the Copilot section documents the repository's current GitHub-specific customization.

## Start Here

New to the toolkit? Begin with **[Start Here](../START_HERE.md)** for a practical adoption path.

## Overview

- [Project Vision](overview/PROJECT_VISION.md) — the project's purpose and intended impact
- [Why This Project](overview/WHY_THIS_PROJECT.md) — the engineering problems the toolkit addresses
- [Brand Guidelines](overview/BRAND_GUIDELINES.md) — repository identity and usage guidance
- [Toolkit Architecture](overview/ARCHITECTURE.md) — the relationship between Context, Agents, Skills, Tools, Validation, and Human Approval
- [Roadmap](overview/ROADMAP.md) — current release phases and stability guidance
- [AI Engineering Glossary](overview/AI_ENGINEERING_GLOSSARY.md) — shared terminology used throughout the toolkit

## AI Engineering Foundations

- [Context Engineering Specification](ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md) — defines how relevant repository evidence is discovered and supplied
- [Skill Specification](ai-engineering/SKILL_SPECIFICATION.md) — defines bounded, reusable engineering procedures
- [Agent Specification](ai-engineering/AGENT_SPECIFICATION.md) — defines responsibilities, authority, orchestration, and decision boundaries
- [Validation Specification](ai-engineering/VALIDATION_SPECIFICATION.md) — defines evidence, statuses, Validation levels, and stopping conditions

## GitHub Copilot

- [Copilot Foundation](copilot/COPILOT_FOUNDATION.md) — repository-wide Copilot customization and supported environments
- [Custom Instructions](copilot/CUSTOM_INSTRUCTIONS.md) — repository and path-specific Instruction design

These pages describe current GitHub Copilot behavior. The AI Engineering foundations above remain tool-neutral where practical.

## Skills

See the [Skills library](skills/README.md) for authority and Validation details.

- [Create Sitecore MVC Component](../.github/skills/create-sitecore-mvc-component/SKILL.md) — create a repository-aligned MVC component
- [Create Sitecore Configuration Patch](../.github/skills/create-sitecore-configuration-patch/SKILL.md) — create the smallest safe include patch
- [Review Helix Dependencies](../.github/skills/review-helix-dependencies/SKILL.md) — identify ownership and dependency violations
- [Validate Sitecore Serialization](../.github/skills/validate-sitecore-serialization/SKILL.md) — review serialized items, scope, and consuming-code alignment
- [Prepare Pull Request](../.github/skills/prepare-pull-request/SKILL.md) — prepare an evidence-based pull request package
- [Architecture Impact Assessment](../.github/skills/architecture-impact-assessment/SKILL.md) — assess ownership and impact before implementation

## Agents

- [Sitecore Planner Agent](../.github/agents/sitecore-planner.agent.md) — **Decision Authority Level 0**; discovers context and produces an implementation and Validation plan
- [Sitecore Architecture Reviewer Agent](../.github/agents/sitecore-architecture-reviewer.agent.md) — **Decision Authority Level 0**; independently reviews changes without modifying them
- [Sitecore Implementation Agent](../.github/agents/sitecore-implementation.agent.md) — **Decision Authority Level 2**; executes approved local engineering work
- [Sitecore Validation Agent](../.github/agents/sitecore-validation.agent.md) — **Decision Authority Level 2**; coordinates authorized local Validation without changing implementation

## Examples

- [End-to-End Sitecore MVC Component Workflow](examples/SITECORE_MVC_COMPONENT_WORKFLOW.md) — demonstrates the complete toolkit workflow without a sample application
- [Feature Development Workflow](examples/FEATURE_DEVELOPMENT_WORKFLOW.md)
- [Bug Fix Workflow](examples/BUG_FIX_WORKFLOW.md)
- [Reference implementation guidance](../examples/README.md) — standards for future examples

## Sitecore Engineering

### MVC Engineering

- [Sitecore MVC Engineering](sitecore/mvc/README.md) — scope, principles, assets, and recommended workflow
- [MVC Architecture](sitecore/mvc/MVC_ARCHITECTURE.md) — ownership, rendering types, responsibilities, items, authoring, and caching
- [MVC Patterns](sitecore/mvc/MVC_PATTERNS.md) — reusable implementation patterns and anti-patterns

### Templates & Content Structure

- [Sitecore Templates & Content Structure](sitecore/templates/README.md) — scope, principles, Skills, and workflow
- [Template Architecture](sitecore/templates/TEMPLATE_ARCHITECTURE.md) — ownership, fields, inheritance, datasources, serialization, and compatibility
- [Template Patterns](sitecore/templates/TEMPLATE_PATTERNS.md) — semantic modeling, authoring, evolution, and anti-patterns

### Serialization Engineering

- [Sitecore Content Serialization](sitecore/serialization/README.md) — scope, principles, Skills, and workflow
- [Serialization Architecture](sitecore/serialization/SERIALIZATION_ARCHITECTURE.md) — ownership, identity, environments, deployment, and code alignment
- [Serialization Patterns](sitecore/serialization/SERIALIZATION_PATTERNS.md) — narrow scope, stable identity, traceability, and anti-patterns

### Configuration Engineering

- [Sitecore Configuration Engineering](sitecore/configuration/README.md)
- [Configuration Architecture](sitecore/configuration/CONFIGURATION_ARCHITECTURE.md)
- [Configuration Patterns](sitecore/configuration/CONFIGURATION_PATTERNS.md)

### Search Engineering

- [Sitecore Search Engineering](sitecore/search/README.md)
- [Search Architecture](sitecore/search/SEARCH_ARCHITECTURE.md)
- [Search Patterns](sitecore/search/SEARCH_PATTERNS.md)

### Testing

- [Sitecore MVC Testing](sitecore/testing/README.md)
- [Testing Patterns](sitecore/testing/TESTING_PATTERNS.md)

Helix, Headless, and XM Cloud topic libraries remain **Planned**. Planned entries describe direction only and do not imply implemented support.

## Validation

Use the [Validation Specification](ai-engineering/VALIDATION_SPECIFICATION.md) to select applicable Validation levels, record evidence, separate automated from manual checks, and report incomplete work accurately.

## Releases

- [Version 0.4 — Sitecore Engineering Library](releases/v0.4.0.md)
- [v0.3.1 — Repository Polish](releases/v0.3.1.md)
- [Stability guidance](overview/ROADMAP.md#stability-model)

## Contributing

Read the [Contribution Guide](../CONTRIBUTING.md) before proposing documentation, Skills, Agents, or examples. Do not contribute proprietary client or employer material.

## Documentation Principles

- Practical and concise
- Evidence-based
- Sitecore-focused
- Tool-neutral where practical
- Free of proprietary client or employer code
