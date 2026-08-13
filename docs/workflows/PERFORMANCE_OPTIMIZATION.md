# Performance Optimization Workflow

This workflow diagnoses and improves Sitecore performance through measurable evidence while preserving functional behavior and architecture boundaries.

> **Measure before optimizing.** Speculative optimization must not be presented as confirmed remediation.

## Entry Criteria

- A performance concern identifies an affected journey, component, operation, or service.
- The measurement environment and representative workload can be described.
- Success criteria, functional constraints, and human acceptance owner are identified.

## Context Required

Collect relevant code, configuration, topology, caching and search behavior, integrations, logs/telemetry supplied through approved channels, repository commands, tests, and environment limitations under the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Potential investigation areas include rendering execution, controller/service logic, Sitecore item access, caching, Solr queries/index configuration, serialization/configuration side effects, external dependency calls, payload size, repeated queries, and Experience Editor behavior. Investigate only areas supported by the observed evidence.

## Workflow Stages

| Stage | Responsible | Applicable Skills | Required evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Define Performance Problem | Human + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Affected operation, symptom, workload, environment, target and constraints | Vague symptom, unsafe measurement, or production-only access required |
| 2. Establish Baseline | Human telemetry owner or [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) within Level 2 | Repository-authorized measurement commands | Repeatable method, candidate/environment, sample conditions and baseline | Representative measurement cannot be obtained or requires shared/production change |
| 3. Collect Evidence | Validation Agent; Planner analyzes read-only | Applicable review/validation Skills | Timings, query counts, error rate, resource use or telemetry actually observed; limitations | Sensitive telemetry, inconsistent workload, insufficient signal |
| 4. Identify Bottleneck | Planner (Level 0) | [Review Sitecore MVC Component](../../.github/skills/review-mvc-component/SKILL.md), [Review Solr Configuration](../../.github/skills/review-solr-configuration/SKILL.md), configuration review Skills as applicable | Ranked evidence-supported bottleneck candidates | No bottleneck can be isolated; specialist profiling is required |
| 5. Root Cause Analysis | Planner; Validation runs discriminating checks | Applicable review/validation Skills | Observations, hypotheses, experiments, confirmed cause or bounded uncertainty | Correlation is being treated as causation or safe test is unavailable |
| 6. Architecture Impact Assessment | Planner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md), [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) | Ownership, caching/data freshness, search, integration, authoring, compatibility, and regression impact | Architecture/shared-module/security decision is required |
| 7. Optimization Plan | Planner | Existing implementation/testing Skills selected by cause | Smallest targeted change, expected mechanism, measurement and regression plan, rollback | Speculative broad rewrite, unapproved behavior/architecture change |
| 8. Implementation | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | [Refactor Sitecore MVC Component](../../.github/skills/refactor-mvc-component/SKILL.md), [Create MVC Unit Tests](../../.github/skills/create-mvc-unit-tests/SKILL.md), configuration/search Skills only when applicable | Focused local diff tied to bottleneck, functional safeguards, deviations | Scope expands, shared environment/destructive operation or higher authority needed |
| 9. Validation | Validation Agent (maximum Level 2) | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md), [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md), applicable configuration/search validation Skills | Build/test/functional results and measurement procedure with statuses | Functional regression, required check failure, measurement invalid |
| 10. Compare Against Baseline | Validation Agent | Same authorized measurement method used for baseline | Before/after results with comparable conditions, variability and limitations | Conditions are not comparable or improvement is not demonstrated |
| 11. Architecture Review | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | Applicable architecture/domain review Skills | Independent findings on behavior, dependencies, caching/data and maintainability | Blocker/High finding or unapproved architectural change |
| 12. Human Acceptance | Human product/performance owner | None | Accepted result against criteria, residual risk and follow-up decision | Target unmet, evidence inconclusive, behavior changed without approval |

## Evidence and Optimization Rules

Use execution duration, request/query timing, query count, error rate, resource usage, or relevant application telemetry only when actually measured. Never fabricate numbers. Preserve raw or summarized evidence sufficient to reproduce the comparison.

- Identify the bottleneck before changing code.
- Prefer the smallest targeted optimization and preserve functional behavior.
- Do not make architectural changes without approval.
- Validate regression risk and relevant Experience Editor behavior.
- Document measurement limitations, variability, and environmental differences.

Validation uses **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, and **MANUAL VALIDATION REQUIRED** under the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). A performance claim requires comparable before/after evidence where practical; otherwise state that the result is inconclusive or requires manual/specialist validation.

## Human Approval Boundaries

Humans approve architecture, shared-environment, destructive, production measurement/deployment, and acceptance decisions. Optimization goals do not expand Agent authority or permit the Implementation Agent to approve its own result.

## Capability Gap

The toolkit has no dedicated profiling, load-testing, or performance-analysis Skill. Use only repository-authorized tools and supplied telemetry; escalate environment-specific instrumentation, load generation, and specialist interpretation to qualified humans rather than implying coverage.

## Exit Criteria

- The bottleneck and root cause are evidence-supported or uncertainty is explicit.
- The targeted change preserves approved behavior and required Validation passes.
- Comparable before/after evidence demonstrates the result where practical.
- Architecture findings and measurement limitations are resolved or documented.
- A human records acceptance or rejects the optimization.

```mermaid
flowchart TD
    A["Define Performance Problem"] --> B["Establish Measured Baseline"]
    B --> C["Collect Evidence and Identify Bottleneck"]
    C --> D["Root Cause and Architecture Impact"]
    D --> E["Sitecore Planner Agent: Targeted Optimization Plan"]
    E --> F["Sitecore Implementation Agent"]
    F --> G["Sitecore Validation Agent"]
    G --> H["Compare with Baseline"]
    H --> I["Sitecore Architecture Reviewer Agent"]
    I --> J{"Human Acceptance"}
    J -- Not accepted --> E
```

Agents and Skills remain governed by the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and [Skills library](../skills/README.md).
