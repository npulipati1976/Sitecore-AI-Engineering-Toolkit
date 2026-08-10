---
name: validate-template-usage
description: Validate read-only by default that Sitecore XM/XP 10.x templates, fields, Base Templates, content assumptions, datasource configuration, serialization, generated constants, View Models, and consuming code align. Use before accepting template or consumer changes, optionally executing authorized validation commands.
---

# Validate Sitecore Template Usage
## Name
Validate Sitecore Template Usage
## Purpose
Validate that templates, fields, content items, rendering configuration, and consuming code are aligned correctly.
## Use When
Use after template, datasource, model, rendering, or serialized structural changes and during regression review.
## Do Not Use When
Do not use to mutate content, perform unrestricted pulls or pushes, or infer runtime success from static evidence.
## Preconditions
- The validation scope and expected contracts are known.
- Relevant serialized items and consumers are available.
- Any command execution is separately authorized.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather template and field IDs and names, generated constants or mappings, Base Templates, rendering datasource configuration, serialized structure, content assumptions, field types and sources, consuming View Models and code, and compatibility expectations.
## Procedure
1. Bound the changed templates, fields, datasources, and consumers.
2. Verify template and field IDs, names, parents, and serialized ownership.
3. Verify Base Template inheritance and inherited-field assumptions.
4. Compare field types and sources with generated constants, mappings, and code behavior.
5. Verify rendering datasource configuration and consuming View Models.
6. Identify missing, unused, duplicate, or incompatible fields.
7. Assess existing-content and backward-compatibility implications.
8. Execute only authorized validation commands.
9. Review the complete Git diff and report evidence.
## Constraints
- Typical Decision Authority is Level 0 for static review or Level 2 for authorized local validation commands.
- Do not mutate content or shared environments by default.
- Do not change IDs, tests, or acceptance criteria to make validation pass.
- Do not report inferred, skipped, or stale evidence as PASS.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Use exactly PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED. Report evidence for IDs, fields, inheritance, datasource configuration, serialized structure, constants and mappings, field assumptions, sources, View Models, consumers, compatibility, and any authoring/runtime observation.
## Escalation Conditions
Escalate ID mismatch or churn, destructive or incompatible schema changes, unknown consumers, shared-template impact, migration need, integration or search contract impact, shared environments, serialization push, or missing critical evidence.
## Completion Criteria
Complete only when every applicable relationship has attributable evidence, failures and gaps are explicit, required manual checks and approvals are resolved, and the overall status matches the evidence.
## Expected Output
Report scope, a check-by-check status table, evidence, discrepancies and affected consumers, compatibility risks, manual checks, approvals, and overall status.
