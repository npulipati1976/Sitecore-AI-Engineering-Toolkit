# Platform Upgrade Workflow

This workflow provides a controlled, evidence-based path for assessing and executing a Sitecore XM/XP platform upgrade without assuming a particular source version, target version, topology, or vendor-prescribed upgrade path.

> **Upgrade decisions must be based on repository evidence and authoritative product documentation, not model assumptions.**

## Entry Criteria

- The current environment and intended business outcome are identifiable.
- Candidate target versions and authoritative documentation can be supplied or verified by humans.
- Engineering, architecture, environment, deployment, and release decision owners are named.
- The repository and candidate upgrade branch or workspace are available for assessment.

## Context Required

Establish the Sitecore version and topology, .NET Framework requirements, NuGet and Sitecore package dependencies, Sitecore and third-party modules, configuration patches, deprecated APIs, serialization, Solr/search configuration, custom pipelines/processors, dependency injection, role configuration, deployment pipelines, tests, integrations, and known environment differences. Follow the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Compatibility claims require repository or authoritative vendor evidence with the applicable version and date.

## Workflow Stages

| Stage | Responsible | Applicable Skills | Required evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Define Upgrade Scope | Human sponsor + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Business outcome, in/out scope, candidate versions, environments, owners | Target or success criteria are ambiguous |
| 2. Establish Current-State Context | Planner (Level 0) | Prerequisites from applicable Skills | Version/topology inventory, repository paths, packages/modules, commands, integrations, gaps | Current state cannot be demonstrated or sensitive evidence is unavailable |
| 3. Review Target Platform Requirements | Planner + human product specialist | No dedicated upgrade Skill | Cited authoritative requirements, support matrix, deprecations, assumptions | Documentation conflicts, is unavailable, or requires specialist interpretation |
| 4. Dependency Assessment | Planner | [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md), applicable configuration/search review Skills | NuGet, Sitecore/third-party module, integration, and deployment dependency matrix | Unsupported/obsolete dependency, major package replacement, unknown vendor support |
| 5. Architecture Impact Assessment | Planner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md) | Ownership, compatibility, shared-module, runtime, topology, data, security, and rollback impacts | Target architecture, shared Foundation, schema, security, or cross-system decision needed |
| 6. Upgrade Planning | Planner | Existing Skills selected from discovered impact | Sequenced plan, file scope, dependency changes, migration assumptions, Validation plan, rollback strategy | No bounded safe plan or required action exceeds Level 2 |
| 7. Human Plan Approval | Human architecture and engineering owners | None | Approved target architecture, dependencies, scope, risk, Validation, rollback | Significant dependency/architecture decision lacks explicit approval |
| 8. Implementation | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | Applicable configuration, serialization, MVC, template, search, and testing Skills | Approved local diff, dependency changes, Skill outputs, deviations and assumptions | Shared-environment/destructive action, plan drift, unapproved architecture or dependency change |
| 9. Configuration Validation | [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) (maximum Level 2) | [Validate Sitecore Configuration](../../.github/skills/validate-sitecore-configuration/SKILL.md), [Review Sitecore Role Configuration](../../.github/skills/review-sitecore-role-configuration/SKILL.md), [Review Sitecore Configuration Patch](../../.github/skills/review-sitecore-configuration-patch/SKILL.md) | Patch order/syntax, role applicability, effective-configuration requirements and statuses | Topology is unknown, collision exists, or environment-only check is required |
| 10. Serialization Validation | Validation Agent | [Compare Sitecore Serialization](../../.github/skills/compare-sitecore-serialization/SKILL.md), [Validate Sitecore Serialized Changes](../../.github/skills/validate-serialized-changes/SKILL.md) | Changed-item scope, ownership, identity, dependencies, readiness status | Unexpected/orphaned items, ownership ambiguity, production serialization action |
| 11. Build and Test Validation | Validation Agent | [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md), repository-defined build/test commands | Exact commands, environment, results, gaps, manual requirements | Failure, missing dependency, unavailable authorized environment |
| 12. Regression Validation | Validation Agent | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md), [Validate Search Index Configuration](../../.github/skills/validate-search-index-configuration/SKILL.md) when applicable | Critical journeys, roles, integrations, search and compatibility evidence | Critical path lacks evidence or requires destructive/shared action |
| 13. Architecture Review | [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | Architecture Impact Assessment, Review Helix Dependencies, applicable review Skills | Independent severity-ranked findings and residual risks | Unresolved Blocker/High finding or target architecture divergence |
| 14. Environment Validation | Human environment owner; Validation Agent consolidates evidence | Applicable validation Skills within authority | Approved non-production environment/version, smoke/runtime results, deployment and rollback rehearsal | Environment change is unapproved; result differs from local evidence |
| 15. Human Release Approval | Human release authority | [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) may prepare evidence only | Candidate identifier, full evidence record, risks, deployment/rollback plan, explicit decision | Required status is FAIL/BLOCKED/NOT RUN, unresolved Blocker/High risk, approval absent |

## Validation

Follow the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Record each required area as **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, or **MANUAL VALIDATION REQUIRED**, with the command or procedure, candidate, environment, evidence, owner, and limitation. Lack of authoritative compatibility evidence cannot be reported as PASS.

## Human Approval Boundaries

Explicit human approval is required for target architecture decisions, significant dependency changes, shared-environment changes, deployment, and production release. Agents may prepare evidence but may not approve or perform production deployment.

## Capability Gap

The toolkit has no dedicated Sitecore platform-upgrade or vendor-compatibility Skill. The workflow therefore relies on cited authoritative product documentation, repository evidence, existing domain Skills, and human product expertise. This sprint does not create or imply a generalized upgrade procedure.

## Exit Criteria

- Target requirements and compatibility claims are evidence-backed.
- Approved implementation, configuration, serialization, build/test, regression, architecture, and environment checks have explicit statuses.
- No unresolved Blocker/High finding contradicts release.
- Deployment/rollback steps and all required human approvals are recorded.

```mermaid
flowchart TD
    A["Define Upgrade Scope"] --> B["Current State and Target Requirements"]
    B --> C["Dependency and Architecture Assessment"]
    C --> D["Sitecore Planner Agent: Upgrade Plan"]
    D --> G1{"Human Plan Approval"}
    G1 -- Revise --> D
    G1 -- Approve --> E["Sitecore Implementation Agent: Local Changes"]
    E --> V["Sitecore Validation Agent: Configuration, Serialization, Build, Tests, Regression"]
    V --> R["Sitecore Architecture Reviewer Agent"]
    R --> H["Human-Controlled Environment Validation"]
    H --> G2{"Human Release Approval"}
```

See the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and [Skills library](../skills/README.md).
