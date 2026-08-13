# Technical Debt Remediation Workflow

This workflow reduces evidence-supported Sitecore technical debt without turning refactoring into uncontrolled architectural change. Subjective style preferences are not technical debt unless they have demonstrable engineering impact.

## Entry Criteria

- A debt candidate identifies a location and observable impact or risk.
- The target repository, Sitecore platform/version, and likely owner are known.
- Functional behavior that must be preserved can be described or discovered.

## Context Required

Collect affected implementation and tests, Helix ownership, template/content contracts, serialization, configuration, search, dependencies, consumers, documentation, supported commands, known defects, and prior decisions under the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md).

## Debt Categories and Classification

Potential categories include MVC implementation, duplicated code, Helix violations, template design, serialization, configuration, search, testing gaps, obsolete dependencies, maintainability, and documentation drift. Use only categories supported by evidence.

Each debt item records:

| Field | Required content |
| --- | --- |
| Evidence | Concrete location, behavior, duplication, failure, constraint, or maintenance history |
| Impact | Current cost to reliability, delivery, supportability, performance, security, or architecture |
| Risk of leaving unchanged | Likely consequence and affected consumers |
| Remediation effort | Bounded estimate with assumptions, not false precision |
| Remediation risk | Behavior, compatibility, architecture, content/data, deployment and regression risk |
| Dependencies | Owners, modules, items/configuration, packages, integrations, environments and decisions |

## Workflow Stages

| Stage | Responsible | Applicable Skills | Required evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Identify Technical Debt | Human + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | Applicable review Skills | Location and observable impact; style-only preferences excluded | Claim lacks evidence or is actually a defect/security incident |
| 2. Gather Evidence | Planner (Level 0) | [Review Sitecore MVC Component](../../.github/skills/review-mvc-component/SKILL.md), [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md), applicable domain reviews | Current behavior, consumers, tests, duplication/constraint, context gaps | Required evidence is unavailable or sensitive |
| 3. Classify Impact | Planner | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md), [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md) | Required classification fields, confidence, affected domains | Impact crosses security, production data, or unsupported domain boundaries |
| 4. Determine Ownership | Planner + human maintainers | Review Helix Dependencies | Owning layer/module/team and affected stakeholders | Shared Foundation or ownership conflict |
| 5. Architecture Impact Assessment | Planner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md) | Dependencies, compatibility, schema/config/search/runtime and deployment impact | Architectural decision or broad redesign is required |
| 6. Define Remediation Scope | Planner | Applicable existing implementation Skills | Smallest meaningful outcome, explicit exclusions, preserved behavior, Validation plan | Unrelated debt is bundled or safe boundary cannot be established |
| 7. Prioritize | Human product/engineering owner, informed by Planner | None | Impact, leave-as-is risk, effort, remediation risk, dependencies, priority decision | Priority depends on unowned risk or unsupported assumptions |
| 8. Human Approval where necessary | Human architecture/engineering/security owner | None | Approved scope, behavior changes, architecture/dependencies, risk conditions | Required approval absent; destructive/shared/high-impact action proposed |
| 9. Refactor / Implement | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | [Refactor Sitecore MVC Component](../../.github/skills/refactor-mvc-component/SKILL.md), [Create MVC Unit Tests](../../.github/skills/create-mvc-unit-tests/SKILL.md), applicable template/configuration/serialization/search Skills | Focused local diff, tests, Skill outputs, no unrelated refactoring | Scope expands, behavior change emerges, authority above Level 2 needed |
| 10. Regression Validation | [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) (maximum Level 2) | Validate Regression Impact, Review Test Coverage, applicable domain validation Skills | Build/tests, preserved behavior, affected consumers, check statuses and limitations | Required check fails, Agent would need to repair implementation, environment is unavailable |
| 11. Architecture Review | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | Architecture Impact Assessment, Review Helix Dependencies, applicable read-only reviews | Independent severity-ranked findings, scope and ownership confirmation | Blocker/High finding or architectural change lacks approval |
| 12. Document Outcome | Human owner + Planner | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) where relevant | Targeted debt addressed, evidence, remaining debt, decisions, follow-up owner | Outcome is vague, evidence missing, remaining risk unowned |

## Remediation Principles

- Evidence before remediation; code-style preference alone is insufficient.
- Use the smallest meaningful scope and do not combine unrelated refactoring.
- Preserve behavior unless a change is explicitly approved.
- Validate regressions and review architectural changes appropriately.
- Every technical-debt effort must have an explicit, verifiable outcome.

Validation uses **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, and **MANUAL VALIDATION REQUIRED** under the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Human approval remains mandatory for architecture, security, major dependency, shared-environment, destructive, production, or unresolved Blocker/High-risk decisions.

## Capability Gap

No new capability is required for bounded debt covered by existing review, refactoring, architecture, configuration, serialization, search, and testing Skills. Dependency modernization or debt outside those supported procedures must be recorded as a capability gap and handled through an approved repository-specific or specialist process.

## Exit Criteria

- The targeted debt and explicit outcome are addressed with evidence.
- Required tests pass and regression impact is assessed.
- Architecture findings are resolved or documented with owners and approvals.
- Preserved or approved-changed behavior is stated.
- Remaining debt, risks, dependencies, and follow-up work are clearly identified.

```mermaid
flowchart TD
    A["Identify Debt and Gather Evidence"] --> B["Classify Impact and Ownership"]
    B --> C["Architecture Impact Assessment"]
    C --> D["Define and Prioritize Bounded Scope"]
    D --> G{"Human Approval where required"}
    G -- Revise --> D
    G -- Approve / not required with rationale --> E["Sitecore Implementation Agent: Refactor / Implement"]
    E --> V["Sitecore Validation Agent: Regression Validation"]
    V --> R["Sitecore Architecture Reviewer Agent"]
    R --> O["Document Explicit Outcome and Remaining Debt"]
```

Agents and Skills remain governed by the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and [Skills library](../skills/README.md).
