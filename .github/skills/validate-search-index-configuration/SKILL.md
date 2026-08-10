---
name: validate-search-index-configuration
description: Validate a bounded Sitecore Solr index configuration for index availability, XML and patch structure, roles, crawlers, field mappings, computed fields, consuming code, deployment, and rebuild requirements. Use before completion or release.
---

# Validate Search Index Configuration
## Name
Validate Search Index Configuration
## Purpose
Produce an evidence-based search index configuration result.
## Use When
Use after index, crawler, field-map, computed-field, or consuming-code changes.
## Do Not Use When
Do not use to rebuild an index, mutate Solr or Sitecore environments, or mark unverified availability PASS.
## Preconditions
- Scope, provider, index, rendering behavior, and expected result are known.
- Comparable repository search configuration and code can be inspected.
- Commands, rebuilds, and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather target environments and roles, index name through configuration, effective index definition, crawlers, field mappings, computed fields, consumers, deployment path, and available runtime evidence. Declare gaps rather than assume.
## Procedure
1. Bound the index and changed configuration.
2. Validate XML, include structure, order, and roles.
3. Validate index existence where authorized.
4. Validate crawler, root, strategy, field mappings, and computed fields.
5. Validate assembly/type names and consuming code.
6. Determine and justify any rebuild requirement.
7. Validate deployment inclusion and environment differences.
8. Review the Git diff and report results.
## Constraints
- Typical authority is Level 0 or Level 2 for authorized local checks.
- Do not rebuild or mutate any environment by default.
- Do not hard-code or infer index availability.
- Do not hide unavailable runtime evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Use exactly PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED for index existence, configuration, mappings, computed fields, roles, deployment, rebuild need, consumers, and runtime checks. Record evidence and revalidate corrections.
## Escalation Conditions
Escalate missing or conflicting indexes, schema changes, global/shared index impact, security, rebuild execution, shared environments, production, or blocked critical evidence.
## Completion Criteria
Complete only when every applicable check has evidence, rebuild and manual requirements are explicit, approvals are complete, and overall status matches results.
## Expected Output
Report a status table, index and roles, configuration evidence, mappings and computed fields, consumers, rebuild requirement, deployment, manual checks, blockers, and overall status.
