# Feature Development Workflow

This workflow delivers a new Sitecore feature from requirement through merge readiness. It composes existing procedures according to discovered context; no feature is required to use every listed Skill.

## Entry Criteria

- The requirement and acceptance criteria are sufficiently defined to plan.
- The target repository, solution area, and likely ownership are identified.
- The Sitecore platform/version and relevant topology are known or discoverable.
- Required access and human decision owners are identified.

## Context Required

Collect repository instructions, supported build/test commands, Helix ownership and dependencies, related code and tests, rendering and template conventions, serialization ownership, configuration/topology, search impact, runtime constraints, and the intended pull-request base. Follow the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md); unresolved assumptions remain explicit.

## Workflow Stages

| Stage | Responsible | Relevant Skills | Expected evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Requirement Intake | Human + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Requirement, acceptance criteria, scope, constraints, decision owners | Ambiguous outcome, conflicting requirements, security or production implications |
| 2. Context Discovery | Planner (Level 0) | Prerequisites from applicable Skills | Source paths, conventions, commands, platform/topology, known gaps | Missing repository evidence, unsupported platform, inaccessible dependency |
| 3. Architecture Impact Assessment | Planner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md), [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) | Ownership, dependency, runtime, serialization, configuration, compatibility, and risk findings | Shared Foundation/schema impact, cross-module ambiguity, security or high-impact change |
| 4. Planning | Planner | Applicable Skills from the [Skills library](../skills/README.md) | Ordered change plan, selected Skills, file scope, Validation plan, assumptions | No safe bounded approach or authority above Level 0 needed to continue planning |
| 5. Human Plan Approval | Human | None | Recorded approval and conditions when plan risk requires it | Material architecture, scope, risk, or environment decision remains unresolved |
| 6. Implementation | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | As applicable: [Create Sitecore MVC Component](../../.github/skills/create-sitecore-mvc-component/SKILL.md), [Create Sitecore Controller Rendering](../../.github/skills/create-controller-rendering/SKILL.md), [Create Sitecore View Rendering](../../.github/skills/create-view-rendering/SKILL.md), [Create Sitecore MVC View Model](../../.github/skills/create-view-model/SKILL.md), [Create Sitecore Template](../../.github/skills/create-sitecore-template/SKILL.md), [Create Sitecore Datasource Structure](../../.github/skills/create-datasource-structure/SKILL.md), [Serialize Sitecore Feature Module](../../.github/skills/serialize-sitecore-feature-module/SKILL.md), [Create Sitecore Configuration Patch](../../.github/skills/create-sitecore-configuration-patch/SKILL.md), [Create MVC Unit Tests](../../.github/skills/create-mvc-unit-tests/SKILL.md) | Bounded diff, Skill outputs, implementation notes, recorded deviations | Plan no longer fits, destructive/shared/production action, architecture ambiguity, authority above Level 2 |
| 7. Validation | [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) (maximum Level 2) | Applicable validation Skills, including [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md) and [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md) | Commands, results, status per check, failures, NOT RUN reasons, manual checks | Required check fails, evidence is missing, shared environment is required |
| 8. Architecture Review | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | Architecture Impact Assessment, Review Helix Dependencies, applicable review Skills | Severity-ranked findings and residual risks | Any unresolved Blocker/High finding or material design drift |
| 9. Pull Request Preparation | Implementation or Planner within authority; human owns repository action | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) | Reviewable summary, bounded diff, Validation evidence, risks, manual steps | Unrelated changes, missing base, secrets, unresolved findings, Level 3 action without approval |
| 10. Human Runtime Validation | Human in an approved Sitecore environment | Documented manual checks | Pages/components exercised, authoring/runtime results, screenshots/logs where appropriate | Environment unavailable, destructive operation needed, result differs from acceptance criteria |
| 11. Merge / Delivery | Human | Prepared pull-request evidence | Approval, repository checks, merge/deployment decision and traceability | Any approval, required evidence, or policy check is absent |

## Validation

Apply the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Select risk-appropriate Validation levels, distinguish automated from manual checks, record commands and observed outcomes, and report incomplete work honestly. A skipped or non-applicable check requires a reason; lack of evidence is not a pass.

## Exit Criteria

The feature is ready for merge only when:

- required Validation passes with evidence;
- architecture review has no unresolved Blocker or High findings;
- required manual Sitecore checks are identified and either completed or explicitly gated;
- required human approvals exist; and
- the pull-request package states scope, risks, Validation, and follow-up work.

```mermaid
flowchart TD
    A["Requirement Intake"] --> B["Context Discovery"]
    B --> C["Architecture Impact Assessment"]
    C --> D["Sitecore Planner Agent: Plan and select Skills"]
    D --> E{"Human plan approval required?"}
    E -- Yes --> F["Human Plan Approval"]
    E -- No, record rationale --> G["Sitecore Implementation Agent"]
    F --> G
    G --> H["Sitecore Validation Agent"]
    H --> I["Sitecore Architecture Reviewer Agent"]
    I --> J{"Blocker or High findings?"}
    J -- Yes --> D
    J -- No --> K["Prepare Pull Request"]
    K --> L["Human Runtime Validation"]
    L --> M["Human Merge / Delivery"]
```

Agent behavior is governed by the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md); Skill use by the [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md).
