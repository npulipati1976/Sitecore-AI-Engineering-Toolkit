# Production Hotfix Workflow

This conservative workflow controls urgent production fixes while preserving engineering and approval boundaries.

> **Urgency does not remove Validation or human accountability.**

## Entry Criteria

- A credible active production incident or severe production defect exists.
- Human incident, engineering, deployment, and acceptance owners are named.
- The affected service, Sitecore topology/roles, impact, and containment status are known or being established.

## Context Required

Capture incident timeline, symptoms, logs/telemetry supplied through approved channels, affected versions and roles, recent deployments, relevant code/configuration/serialization, rollback options, environment constraints, and data/security implications. Follow the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md) without copying secrets or production data into unapproved contexts.

## Hotfix Principles

- Make the smallest possible change and avoid opportunistic refactoring.
- Preserve rollback capability and define rollback triggers.
- Capture decisions, commands, results, limitations, and approvals as evidence.
- Document skipped, blocked, and non-applicable checks with reasons.
- Schedule follow-up work when a temporary mitigation or deferred validation is used.

## Decision Authority and Production Boundaries

| Participant | Maximum authority in this workflow |
| --- | --- |
| [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | Level 0 — Read Only |
| [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) | Level 0 — Read Only |
| [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) | Level 2 — Local Execution |
| [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) | Level 2 — Local Execution |

No toolkit Agent may deploy directly to production, modify production content/data, perform a production serialization push, or bypass approval. Production actions remain human-controlled. Level 3 repository changes and Levels 4–5 shared/production actions require separately authorized human workflows under the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md).

## Workflow Stages

| Stage | Responsible | Relevant Skills | Expected evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Incident Confirmation | Human incident owner + Planner | None required | Timeline, symptoms, affected roles/users, severity, incident owner | Security/privacy concern, uncertain incident authority, uncontrolled impact |
| 2. Scope Containment | Human operations owner; Planner advises read-only | None; existing runbooks remain authoritative | Containment action, current blast radius, preserved diagnostic evidence | Any production action lacks authorization or risks destructive effects |
| 3. Production Impact Assessment | Planner (Level 0) | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md), [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) as applicable | Affected topology, consumers, content/data, security, rollback and compatibility risks | Cross-system, data-integrity, security, or unknown blast radius |
| 4. Root Cause / Working Hypothesis | Planner; Validation performs authorized local checks | Applicable review Skills such as [Review Sitecore Configuration Patch](../../.github/skills/review-sitecore-configuration-patch/SKILL.md), [Detect Sitecore Serialization Issues](../../.github/skills/detect-serialization-issues/SKILL.md), [Review Solr Configuration](../../.github/skills/review-solr-configuration/SKILL.md) | Observations separated from hypothesis; confidence and unknowns stated | Evidence does not support a safe bounded fix |
| 5. Hotfix Plan | Planner | Applicable existing implementation/validation Skills | Minimal file scope, expected effect, focused Validation, rollback plan/triggers, deferred checks | Plan requires production data/content change, serialization push, or authority above Level 2 |
| 6. Explicit Human Approval | Human engineering/incident owner | None | Recorded approval of scope, risk, Validation, rollback, and implementer | Approval is absent, ambiguous, or conditions cannot be met |
| 7. Minimal Implementation | Implementation Agent (maximum Level 2, local only) | Only Skills justified by the plan | Focused diff, tests or checks added where feasible, no unrelated refactoring | Scope expands, local reproduction diverges, destructive/shared/production action needed |
| 8. Focused Validation | Validation Agent (maximum Level 2, local only) | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md), [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md), applicable domain validation Skills | Risk-based check statuses, commands/results, limitations, rollback verification, manual requirements | Required focused check fails or evidence is missing |
| 9. Independent Review | Architecture Reviewer (Level 0) and human peer | Applicable read-only review Skills | Severity-ranked findings, scope confirmation, residual/deferred risk | Blocker/High finding, reviewer independence unavailable, scope creep |
| 10. Deployment Approval | Human deployment authority | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) may prepare evidence only | Approved artifact/version, evidence, deployment and rollback steps, decision record | Approval/check absent; rollback unavailable; unresolved finding |
| 11. Post-Deployment Verification | Human operators and product owner | Approved operational checks; Agent may analyze supplied evidence read-only | Health, logs, affected journey, rollback trigger status, acceptance result | Regression, unresolved symptom, data/security anomaly; execute human rollback process |
| 12. Follow-Up / Technical Debt Capture | Human owner + Planner | Existing Skills selected for separately approved follow-up | Permanent-fix/deferred-validation work, owner, priority, incident learnings | Temporary mitigation has no owner or risk remains unaccepted |

## Required Human Approval Gates

1. **Plan approval:** before the Implementation Agent changes local files, a human approves scope, risk, focused Validation, and rollback approach.
2. **Deployment approval:** a human with operational authority approves the exact artifact and production procedure. Agents do not deploy.
3. **Post-deployment acceptance:** a human confirms production evidence, accepts residual risk, or invokes the rollback/escalation process.

## Validation

Use risk-based Validation under the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Prioritize checks that discriminate the incident cause, demonstrate the fix, protect critical adjacent behavior, and validate rollback. Time pressure may narrow a check set only when the omission, reason, risk, owner, and follow-up are recorded. Missing evidence never becomes PASS.

## Exit Criteria

- All three human approval gates are recorded.
- Focused Validation and independent review provide sufficient evidence with no unresolved Blocker/High finding.
- The production change and rollback were performed by authorized humans.
- Post-deployment checks have an explicit accepted outcome.
- Deferred validation, permanent remediation, and technical debt have accountable owners.

```mermaid
flowchart TD
    A["Incident Confirmation"] --> B["Contain Scope"]
    B --> C["Impact and Root-Cause Assessment"]
    C --> D["Sitecore Planner Agent: Minimal Hotfix Plan"]
    D --> G1{"HUMAN GATE 1: Plan Approval"}
    G1 -- Reject / revise --> D
    G1 -- Approve --> E["Sitecore Implementation Agent: Local Change"]
    E --> F["Sitecore Validation Agent: Focused Validation"]
    F --> R["Independent Review"]
    R --> G2{"HUMAN GATE 2: Deployment Approval"}
    G2 -- Reject / revise --> D
    G2 -- Approve --> P["Human-Controlled Production Deployment"]
    P --> V["Post-Deployment Verification"]
    V --> G3{"HUMAN GATE 3: Acceptance"}
    G3 -- Roll back / escalate --> X["Human Incident Process"]
    G3 -- Accept --> T["Follow-Up / Technical Debt"]
```

Skill procedures remain in the [Skills library](../skills/README.md) and are governed by the [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md).
