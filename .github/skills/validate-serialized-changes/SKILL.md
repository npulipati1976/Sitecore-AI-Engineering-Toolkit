---
name: validate-serialized-changes
description: Validate a specific Sitecore Content Serialization change set for format, ownership, identity, parents, expected items, consuming code, rendering and datasource relationships, unrelated changes, deployment scope, and manual approval requirements. Use before completion or release.
---

# Validate Sitecore Serialized Changes

## Name
Validate Sitecore Serialized Changes
## Purpose
Provide an evidence-based readiness result for one bounded serialization change set.
## Use When
Use after serialized items or module definitions change and before completion, pull request acceptance, or release.
## Do Not Use When
Do not use to push items to any environment by default, authorize destructive changes, or mark skipped checks as passing.
## Preconditions
- The scope, expected structure, ownership, and available evidence are known.
- Relevant files and consumers are available read-only.
- Any command execution is separately authorized.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the intended change, baseline, module ownership, serialization configuration, item identities and parents, expected structural items, consuming code, rendering and datasource configuration, deployment boundary, and available commands. Declare missing evidence.
## Procedure
1. Bound the change set and expected structural outcome.
2. Validate syntax and serialization format.
3. Validate module ownership and include scope.
4. Validate item IDs, parents, paths, additions, moves, and deletes.
5. Validate expected templates, fields, renderings, placeholders, and datasources.
6. Validate consuming code, mappings, and configuration alignment.
7. Detect unrelated or editorial changes.
8. Assess deployment scope, rollback, and manual or shared-environment requirements.
9. Execute only authorized local validation commands.
10. Review the complete Git diff and report status.
## Constraints
- Typical Decision Authority is Level 0 for static review or Level 2 for authorized local commands.
- Do not push serialized items to any environment by default.
- Do not mutate shared environments or weaken acceptance criteria.
- Do not infer Sitecore correctness from syntax alone.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Use exactly PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED for every check. Record attributable evidence and revalidate after corrections.
## Escalation Conditions
Escalate ID or parent churn, destructive or broad changes, unknown consumers, shared-environment operations, deployment or rollback uncertainty, publishing, index effects, or incomplete critical context.
## Completion Criteria
Complete only when every applicable check has evidence, required manual checks and approvals are complete, and the overall status matches the results.
## Expected Output
Report a status table for format, ownership, identity, parents, expected items, consumers, relationships, unrelated changes, deployment, manual checks, approvals, evidence, and overall readiness.
