# Enterprise Engineering Workflows

Enterprise workflows compose the toolkit's existing capabilities into repeatable delivery sequences. This page is the canonical index; each workflow defines sequence and ownership while linking to the governing procedures and specifications.

## How Workflows Fit the Toolkit

[Context Engineering](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md) → [Agents](../ai-engineering/AGENT_SPECIFICATION.md) → [Skills](../ai-engineering/SKILL_SPECIFICATION.md) → Tools → [Validation](../ai-engineering/VALIDATION_SPECIFICATION.md) → Human Approval

```text
Engineering Requirement
        ↓
Context Discovery
        ↓
Planner Agent
        ↓
Applicable Skills
        ↓
Implementation Agent
        ↓
Validation Agent
        ↓
Architecture Reviewer
        ↓
Human Approval
        ↓
Delivery
```

Workflows orchestrate existing assets; they do not duplicate Skill procedures. Agents select and invoke only the Skills justified by discovered repository context, remain within their declared Decision Authority, and escalate when the next action exceeds it. Completion requires Validation evidence. Humans retain approval at repository, shared-environment, production, and other high-impact boundaries.

The sequence is adaptable: stages or Skills that are demonstrably not applicable may be omitted when that decision and its evidence are recorded. The governing pattern remains **Context → Plan → Implement → Validate → Review → Human Approval** where applicable.

Across the library, **completion requires evidence**. Validation results use **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, and **MANUAL VALIDATION REQUIRED**; code generation, build success, test generation, or Agent completion alone does not establish engineering completion.

## Agent Model

| Agent | Authority | Workflow responsibility and boundary |
| --- | --- | --- |
| [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | Level 0 | Gathers context, plans, identifies impact, selects Skills, and escalates; does not implement. |
| [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) | Maximum Level 2 | Executes approved local changes and records evidence; does not approve its own work. |
| [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) | Maximum Level 2 | Coordinates Validation and reports evidence/status; does not repair implementation during Validation. |
| [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) | Level 0 | Independently reviews architecture and reports findings; does not implement corrections. |

## Core Delivery Workflows

- [Feature Development](FEATURE_DEVELOPMENT.md) — deliver a new Sitecore capability from requirement through merge readiness.
- [Bug Fix](BUG_FIX.md) — resolve a confirmed defect with the smallest safe change and regression evidence.
- [Production Hotfix](PRODUCTION_HOTFIX.md) — control an urgent production fix through explicit human approval gates.
- [Release Readiness](RELEASE_READINESS.md) — determine whether a defined release has sufficient evidence for deployment.

## Architecture & Optimization Workflows

- [Platform Upgrade](PLATFORM_UPGRADE.md) — assess and execute an evidence-based Sitecore platform upgrade.
- [Performance Optimization](PERFORMANCE_OPTIMIZATION.md) — diagnose and improve performance using measurable before/after evidence.
- [Security Review](SECURITY_REVIEW.md) — review Sitecore implementation changes for evidence-supported security risk.
- [Technical Debt Remediation](TECHNICAL_DEBT_REMEDIATION.md) — reduce evidence-supported debt within controlled architecture and regression boundaries.

Use the [Skills library](../skills/README.md) to select established procedures and the toolkit's [four existing Agents](../README.md#agents) for bounded orchestration.
