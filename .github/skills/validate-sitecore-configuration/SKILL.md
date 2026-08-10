---
name: validate-sitecore-configuration
description: Validate a bounded Sitecore configuration change for XML, include structure, patch ordering, roles, deployment, assembly and type names, and effective runtime behavior. Use after patch changes and before completion or release.
---

# Validate Sitecore Configuration
## Name
Validate Sitecore Configuration
## Purpose
Produce evidence-based configuration readiness.
## Use When
Use for a specific patch change with known target and deployment boundary.
## Do Not Use When
Do not use to edit product configuration, deploy, or mark uninspected runtime behavior PASS.
## Preconditions
- Scope, owner, target roles or index, and expected result are known.
- Comparable repository configuration and available evidence can be inspected.
- Commands and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather include hierarchy, target nodes, role predicates, environment mechanism, dependencies, package and publish behavior, and effective-configuration access. Declare gaps rather than assume.
## Procedure
1. Bound changed patches and target nodes.
2. Validate XML and include structure.
3. Validate patch operations and order.
4. Validate role and environment applicability.
5. Validate assembly, namespace, and type names.
6. Validate packaging and deployment inclusion.
7. Inspect effective configuration when authorized.
8. Review the Git diff and report results.
## Constraints
- Typical authority is Level 0 or Level 2 for authorized local commands.
- Never modify product files or shared environments by default.
- Never commit secrets or claim inferred evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Use exactly PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED for XML, order, role, deployment, types, include structure, runtime, and diff checks. Record attributable evidence and revalidate corrections.
## Escalation Conditions
Escalate security, pipelines, global settings, secrets, production, role ambiguity, deployment risk, or blocked effective-configuration evidence.
## Completion Criteria
Complete only when every applicable check has evidence and required manual checks and approvals are resolved.
## Expected Output
Report a status table, commands and evidence, affected roles/environments, deployment scope, manual checks, blockers, and overall status.
