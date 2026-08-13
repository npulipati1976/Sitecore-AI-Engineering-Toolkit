# Release Readiness Workflow

This pre-release workflow determines whether a defined set of Sitecore changes is ready for deployment. It produces an evidence-based decision, not a deployment action.

## Entry Criteria

- Release scope, candidate version/commit, target environments, and human release owner are identified.
- The change set is reviewable and expected build/test commands are known.
- Required release policies and manual Sitecore validation responsibilities are available.

## Context Required

Collect the candidate diff, included pull requests/work items, build and test commands, architecture findings, serialized item changes, effective configuration/topology, search-index impact, deployment/rollback notes, manual results, known defects, and prior Validation evidence under the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md).

## Workflow Stages

| Stage | Responsible | Relevant Skills | Expected evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Define Release Scope | Human release owner + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Immutable candidate reference, included/excluded changes, environments, owners | Candidate or ownership is ambiguous |
| 2. Review Change Set | Planner (Level 0) | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) where relevant | Diff inventory, mapped requirements, unrelated-change findings | Untraceable or unexpected changes, secrets, incomplete scope |
| 3. Validate Builds | [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) (maximum Level 2) | Repository-defined commands | Exact command/environment, result, logs or summary | Failure, unavailable dependency, shared environment required |
| 4. Validate Tests | Validation Agent | [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md) | Test commands/results, coverage-gap and manual-test analysis | Failed tests or unaccepted critical gap |
| 5. Review Architecture | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md), [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) | Severity-ranked findings, ownership/dependency assessment | Unresolved Blocker/High finding |
| 6. Review Serialization | Validation/Reviewer within authority | [Compare Sitecore Serialization](../../.github/skills/compare-sitecore-serialization/SKILL.md), [Validate Sitecore Serialized Changes](../../.github/skills/validate-serialized-changes/SKILL.md) | Scope, ownership, identity, dependencies, difference and readiness result | Orphaned/unexpected item, ambiguous ownership, production push requested |
| 7. Review Configuration | Validation/Reviewer | [Validate Sitecore Configuration](../../.github/skills/validate-sitecore-configuration/SKILL.md) | Patch syntax/order, role applicability, effective-config/manual requirements | Unknown topology, collision, secret, or shared-environment need |
| 8. Review Search Impact | Validation/Reviewer when applicable | [Validate Search Index Configuration](../../.github/skills/validate-search-index-configuration/SKILL.md) | Index, role, schema/field, rebuild and operational impact evidence | Destructive index action, production rebuild, incompatible schema |
| 9. Review Regression Risk | Validation Agent | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md) | Affected journeys/consumers, completed and missing regression checks | Critical path lacks evidence or risk owner |
| 10. Review Manual Validation | Human owners; Validation Agent consolidates | Review Test Coverage | Manual results, environment/version, unmet checks and owners | Required runtime check not run or result fails |
| 11. Identify Deployment Risks | Planner + human operations/release owners | Existing review outputs | Dependencies, ordering, rollback, content/config/search steps, residual risks | Rollback absent, destructive/high-impact action unapproved |
| 12. Human Release Decision | Human release authority | None | Completed evidence table, explicit decision and conditions | Evidence is contradictory, incomplete, failed, or blocked |

## Release Evidence

Use only these statuses: **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, and **MANUAL VALIDATION REQUIRED**. A status records the evidence state; it does not conceal exceptions or waive policy.

| Area | Status | Evidence | Owner | Notes |
| --- | --- | --- | --- | --- |
| Release scope/change set |  |  |  |  |
| Build |  |  |  |  |
| Automated tests/coverage |  |  |  |  |
| Architecture/Helix |  |  |  |  |
| Serialization |  |  |  |  |
| Configuration/topology |  |  |  |  |
| Search (if applicable) |  |  |  |  |
| Regression |  |  |  |  |
| Manual Sitecore validation |  |  |  |  |
| Deployment/rollback |  |  |  |  |

## Validation

Apply the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Evidence must identify the candidate, command or manual procedure, environment, result, owner, and limitations. Reused evidence must demonstrably apply to the exact release candidate.

## Release Decision

The human release authority records exactly one decision:

- **READY** — all required evidence is PASS and no unresolved release blocker remains.
- **NOT READY** — any required area is FAIL/BLOCKED, a required check is unjustifiably NOT RUN, or a Blocker/High finding remains.
- **READY WITH MANUAL VALIDATION** — automated/static evidence is otherwise sufficient and explicitly identified checks with status MANUAL VALIDATION REQUIRED are approved as deployment gates with owners and stopping conditions.

Do not use vague conclusions such as “looks good.” The decision, evidence, conditions, and accountable human must be explicit.

## Exit Criteria

- [ ] Candidate and release scope are fixed and traceable.
- [ ] Every evidence-table area has an allowed status, evidence or reason, and owner.
- [ ] Builds, tests, architecture, serialization, configuration, search where applicable, and regression risk were evaluated.
- [ ] Manual Sitecore checks and deployment/rollback risks are resolved or explicitly gated.
- [ ] No unresolved Blocker/High finding contradicts readiness.
- [ ] The human release authority records READY, NOT READY, or READY WITH MANUAL VALIDATION.

```mermaid
flowchart TD
    A["Define Release Scope"] --> B["Review Change Set"]
    B --> C["Build and Test Validation"]
    C --> D["Architecture Review"]
    D --> E["Serialization Review"]
    E --> F["Configuration Review"]
    F --> G{"Search impact applicable?"}
    G -- Yes --> H["Search Review"]
    G -- No, record rationale --> I["Regression and Manual Validation Review"]
    H --> I
    I --> J["Deployment and Rollback Risks"]
    J --> K{"Human Release Decision"}
    K --> L["READY"]
    K --> M["NOT READY"]
    K --> N["READY WITH MANUAL VALIDATION"]
```

Agents and Skills operate under the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and the existing [Agents](../README.md#agents) and [Skills library](../skills/README.md).
