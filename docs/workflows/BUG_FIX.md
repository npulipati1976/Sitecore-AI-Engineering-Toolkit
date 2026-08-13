# Bug Fix Workflow

This workflow resolves a Sitecore defect without unnecessary architectural change. Reproduce before modifying code where practical, establish root cause before choosing a workaround, make the smallest safe change, preserve behavior outside defect scope, and avoid unrelated refactoring unless separately approved.

## Entry Criteria

- A defect report identifies the observed behavior, affected area, and expected behavior.
- The target repository and applicable Sitecore platform/version are known.
- Severity, business impact, and verification owner are identified or can be established.

## Context Required

Gather reproduction inputs, logs and error details, affected code/content/configuration, recent relevant changes, topology, serialization state, tests, commands, and known environment differences under the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md).

## Severity Considerations

Severity influences triage order, response time, approval cadence, and breadth of regression analysis. It does not eliminate Validation, evidence, Decision Authority, or human accountability. An urgent production defect should use the [Production Hotfix workflow](PRODUCTION_HOTFIX.md).

## Root Cause Evidence

| Evidence state | Meaning |
| --- | --- |
| Observed behavior | Reproducible facts, logs, outputs, environment, and expected-versus-actual results |
| Hypothesis | A testable explanation not yet demonstrated by evidence |
| Confirmed root cause | The explanation supported by code/configuration/content evidence and a discriminating test or equivalent analysis |

If root cause cannot be confirmed, label the working hypothesis and mitigation risk explicitly; do not present correlation as proof.

## Workflow Stages

| Stage | Responsible | Relevant Skills | Expected evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Defect Intake | Human + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Defect statement, expected/actual behavior, severity, scope | Missing acceptance outcome, security or production incident |
| 2. Reproduce / Confirm | Planner (read-only) or [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) for authorized local execution | Domain-specific review/validation Skills | Reproduction steps and output, or evidence explaining why reproduction is unavailable | Shared environment or destructive action required; report cannot be confirmed |
| 3. Context Discovery | Planner (Level 0) | Existing Skills provide their own prerequisites | Relevant paths, ownership, commands, topology, history evidence, context gaps | Conflicting ownership or inaccessible evidence |
| 4. Root Cause Analysis | Planner; Validation supports checks | [Review Sitecore MVC Component](../../.github/skills/review-mvc-component/SKILL.md), [Detect Sitecore Serialization Issues](../../.github/skills/detect-serialization-issues/SKILL.md), [Review Sitecore Configuration Patch](../../.github/skills/review-sitecore-configuration-patch/SKILL.md), [Review Solr Configuration](../../.github/skills/review-solr-configuration/SKILL.md), as applicable | Separate observations, hypotheses, tests, confirmed root cause or bounded uncertainty | Only a risky workaround exists; cause crosses architecture/security boundaries |
| 5. Impact Assessment | Planner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md), [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md) | Affected consumers, compatibility, regression surface, risk | Shared schema/Foundation, cross-module, production-data, or broad behavioral impact |
| 6. Fix Planning | Planner | Selected implementation and Validation Skills | Smallest-safe-change plan, exclusions, rollback concept, Validation plan | Unrelated refactoring appears necessary or plan exceeds Level 2 |
| 7. Implementation | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | Applicable creation/refactoring/configuration/serialization Skills, including [Refactor Sitecore MVC Component](../../.github/skills/refactor-mvc-component/SKILL.md) only when justified | Bounded diff tied to root cause, tests where practical, no unrelated cleanup | Scope expands, behavior cannot be preserved, destructive/shared/production action |
| 8. Regression Validation | Validation Agent (maximum Level 2) | Validate Regression Impact, [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md), applicable domain validation Skills | Reproduction now passes; relevant prior behavior, build/tests, and regression checks have statuses and evidence | Required check fails or is blocked; evidence is insufficient |
| 9. Architecture Review | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) when architecture, shared ownership, configuration, serialization, or material risk warrants it | Applicable read-only review Skills | Severity-ranked findings or recorded rationale for non-applicability | Blocker/High finding or unresolved architectural concern |
| 10. Pull Request | Planner/Implementation prepares; human performs authorized repository action | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) | Root-cause narrative, focused diff, regression evidence, risks, manual checks | Unrelated changes, missing evidence, authority above granted level |
| 11. Human Verification | Human | Documented manual checks | Defect scenario and critical adjacent behavior verified in appropriate environment | Defect persists, environment differs materially, acceptance is unclear |

## Validation

Follow the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Evidence must cover the original defect and the regression surface. Record failed, blocked, manual, not-run, and non-applicable checks accurately; urgency cannot convert missing evidence into success.

## Exit Criteria

- The defect is reproduced or the inability to reproduce is documented and accepted.
- Root cause is confirmed, or a working hypothesis and mitigation risk are explicit.
- The smallest safe fix is implemented without unrelated refactoring.
- Required regression Validation passes with evidence.
- Relevant architecture review has no unresolved Blocker/High findings.
- Human verification and repository approval requirements are satisfied or explicitly gated.

```mermaid
flowchart TD
    A["Defect Intake"] --> B["Reproduce / Confirm"]
    B --> C["Context Discovery"]
    C --> D["Root Cause Analysis"]
    D --> E["Impact Assessment"]
    E --> F["Fix Plan"]
    F --> G["Smallest Safe Implementation"]
    G --> H["Regression Validation"]
    H --> I{"Architecture review relevant?"}
    I -- Yes --> J["Sitecore Architecture Reviewer Agent"]
    I -- No, record rationale --> K["Prepare Pull Request"]
    J --> K
    K --> L["Human Verification"]
```

See the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and [Skills library](../skills/README.md) for governing boundaries and procedures.
