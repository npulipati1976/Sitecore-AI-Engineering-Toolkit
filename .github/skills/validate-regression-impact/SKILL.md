---
name: validate-regression-impact
description: Determine whether a bounded Sitecore implementation change introduces regression risk across public rendering behavior, serialization, templates, search, configuration, tests, deployment, and manual runtime behavior. Use before completion or release.
---
# Validate Regression Impact
## Name
Validate Regression Impact
## Purpose
Produce evidence-based regression status for a change set.
## Use When
Use for a bounded Sitecore MVC change with known behavior, consumers, repository test conventions, and acceptance criteria.
## Do Not Use When
Do not use to replace runtime Validation, weaken acceptance criteria, or test unrelated domains.
## Preconditions
- Scope, expected behavior, comparable tests, commands, and authority are known.
- Required dependencies and implementation are available.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect affected behavior, closest tests, architecture, Sitecore relationships, failure history, runtime boundaries, and Validation plan.
## Procedure
1. Establish baseline and changed behavior.
2. Identify public rendering and consumer contracts.
3. Review serialization, templates, search, configuration, and deployment impact where affected.
4. Map automated tests and execute authorized checks.
5. Review the complete diff for unrelated changes.
6. Define and assess manual runtime and Experience Editor checks.
7. Report residual risk and status.
## Constraints
- Typical authority is Level 0 or Level 2 for authorized local checks.
- Do not modify implementation, deploy, or hide failures.
- Do not infer equivalence without baseline evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Use exactly PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED for each applicable contract and check. Revalidate after correction and record evidence.
## Escalation Conditions
Escalate architecture or public-contract change, security, shared Foundation, schema, shared environments, production, destructive effects, or missing critical evidence.
## Completion Criteria
Complete only when the bounded procedure and applicable checks have evidence, failures and gaps are explicit, and required manual Validation and approvals are resolved.
## Expected Output
Report baseline, affected contracts, status table, evidence, failures, residual risks, manual checks, deployment implications, and overall status.
