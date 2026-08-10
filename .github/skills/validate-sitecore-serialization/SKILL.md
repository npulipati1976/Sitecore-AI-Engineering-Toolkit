---
name: validate-sitecore-serialization
description: Review Sitecore Content Serialization module definitions and serialized item changes for completeness, ownership, ID and parent integrity, consuming-code alignment, accidental content, and shared-environment safety. Use before accepting serialization changes or planning a bounded pull or approved push.
---

# Validate Sitecore Serialization

## Name

Validate Sitecore Serialization

## Purpose

Evaluate Sitecore Content Serialization changes for structural completeness, repository alignment, and operational safety.

## Use When

Use for changed SCS module files, serialized items, item moves or deletes, new renderings or templates, and pre-pull-request serialization review.

## Do Not Use When

Do not use to authorize an unrestricted pull or push, mutate a shared environment without approval, or normalize unrelated editorial content.

## Preconditions

- Sitecore version and serialization technology are known.
- Changed module and item files are available.
- Owning Helix modules and consuming code can be inspected.
- The intended structural change is explicit.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather:

- Serialization module files, roots, scopes, and rules
- Changed item IDs, paths, parents, languages, and versions
- Owning code modules
- Consuming controllers, models, views, configuration, constants, and tests
- Comparable serialization patterns
- Intended editorial versus structural ownership
- Target environment and approval boundary for any proposed operation

## Procedure

1. Identify changed serialization modules and item files.
2. Confirm module ownership and narrow scope.
3. Compare item IDs, parent relationships, paths, and references before and after the change.
4. Review templates, fields, renderings, datasource templates, placeholder settings, and required configuration.
5. Compare structural items with consuming code and generated constants where relevant.
6. Detect editorial content, media, unrelated descendants, duplicate ownership, accidental deletes, or ID churn.
7. Review module ordering, dependencies, and ignored or excluded paths.
8. Classify each applicable Validation check and record evidence.
9. State any bounded manual or shared-environment action requiring approval; do not execute it implicitly.

## Related Narrower Skills

Use [Review Sitecore Serialization](../review-sitecore-serialization/SKILL.md) for severity-ranked review, [Compare Sitecore Serialization](../compare-sitecore-serialization/SKILL.md) for state comparison, [Detect Sitecore Serialization Issues](../detect-serialization-issues/SKILL.md) for diagnosis, and [Validate Sitecore Serialized Changes](../validate-serialized-changes/SKILL.md) for a bounded readiness result.

## Constraints

- No unrestricted serialization pull.
- No unrestricted serialization push.
- No shared-environment mutation without explicit human approval.
- Do not serialize editorial content unless explicitly required and reviewed.
- Do not hand-edit serialized data when repository workflow requires Sitecore tooling.
- Do not assume syntactically valid YAML is structurally correct.
- Do not hide unrelated or accidental changes.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md), especially V1, V4, V5, V6, V7, and V8.

Report each check using only:

- PASS
- FAIL
- BLOCKED
- NOT RUN
- MANUAL VALIDATION REQUIRED

At minimum assess module syntax and scope, item IDs and parents, templates and fields, rendering and datasource alignment, placeholder settings, configuration, consuming-code alignment, accidental content, unrelated changes, and the Git diff.

## Escalation Conditions

Escalate ambiguous ownership, item ID replacement, parent or path changes with unknown consumers, broad scope expansion, editorial content, destructive deletes, shared-environment pull or push, publishing, index effects, schema impact, or missing critical context.

## Completion Criteria

Complete only when all applicable serialization and consuming-code checks have evidence, no required manual Validation remains, required approvals are complete, and the overall status is PASS. Otherwise report FAIL, BLOCKED, or MANUAL VALIDATION REQUIRED as appropriate.

## Expected Output

Provide a Validation summary with:

- Reviewed modules and item paths
- V1/V4/V5/V6/V7/V8 statuses as applicable
- ID, parent, scope, template, rendering, datasource, placeholder, configuration, and consuming-code findings
- Accidental or unrelated content findings
- Proposed operations and approval requirements
- Evidence, assumptions, manual checks, and overall status
