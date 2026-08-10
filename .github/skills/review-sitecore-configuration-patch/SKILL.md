---
name: review-sitecore-configuration-patch
description: Perform a read-only, severity-ranked review of a Sitecore include patch for ordering, duplicate settings, role and environment applicability, ownership, dependencies, and deployment impact. Use before accepting a configuration change.
---

# Review Sitecore Configuration Patch
## Name
Review Sitecore Configuration Patch
## Purpose
Review one configuration patch without modifying it.
## Use When
Use during pull request, architecture, or release review.
## Do Not Use When
Do not use to implement fixes, inspect unrelated configuration broadly, or approve security and production changes.
## Preconditions
- Scope, owner, target roles or index, and expected result are known.
- Comparable repository configuration and available evidence can be inspected.
- Commands and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect the patch, target product configuration, comparable includes, ordering, roles, environment transformations, ownership, assembly dependencies, packaging, and effective-configuration evidence. Declare gaps rather than assume.
## Procedure
1. Confirm intended effective change and owner.
2. Review XML and patch operations.
3. Review ordering and dependencies.
4. Detect duplicate or competing settings.
5. Review role and environment applicability.
6. Review assembly/type names and deployment inclusion.
7. Assess effective configuration and deployment impact.
8. Classify findings and recommend the smallest correction.
## Constraints
- Typical Decision Authority is Level 0 — Read Only.
- Do not modify files or treat compilation as effective-configuration proof.
- Do not expose secrets or infer missing runtime evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Review V1, V4-V8 as applicable, including XML, order, ownership, roles, environments, dependencies, deployment, diff, and runtime status. Record attributable evidence and revalidate corrections.
## Escalation Conditions
Escalate Blocker or High findings, authentication, pipelines, shared platform behavior, secrets, production, unclear ordering, or missing critical evidence.
## Completion Criteria
Complete when scope and evidence are reviewed and every finding includes severity, location, impact, and correction.
## Expected Output
Report Blocker, High, Medium, or Low findings with file/setting, issue, impact, correction, evidence, and manual checks.
