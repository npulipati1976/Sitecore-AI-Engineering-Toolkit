---
name: extend-sitecore-template
description: Safely add or evolve fields, Standard Values, or inheritance on an existing Sitecore XM/XP 10.x template while assessing consumers, existing content, serialization, backward compatibility, and migration risk. Use for a bounded change to an established content contract.
---

# Extend Sitecore Template
## Name
Extend Sitecore Template
## Purpose
Safely evolve an existing template while preserving compatibility where practical.
## Use When
Use for a bounded addition or approved change to fields, Standard Values, sources, validation, or inheritance.
## Do Not Use When
Do not use to create a new content concept, perform an unapproved migration, or conceal a breaking schema change.
## Preconditions
- The existing template, desired change, and ownership are known.
- Existing content, consumers, and inheritance can be assessed.
- Approval exists for any known breaking change.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect the existing template, inheritance graph, content assumptions, consumers, serialization, generated constants or mappings, and relevant search/index or integration dependencies. Limit inspection to impacted contracts.
## Procedure
1. Inspect the current template, fields, Standard Values, and inheritance.
2. Identify all known consumers and existing-content assumptions.
3. Define the specific desired change.
4. Assess backward compatibility and rollout risk.
5. Prefer an additive change where possible.
6. Add or update fields, sources, Standard Values, or Base Templates.
7. Update serialized items while preserving IDs and parents.
8. Update consuming models or constants where required.
9. Validate existing-content assumptions.
10. Identify migration and deployment requirements.
11. Review the complete Git diff.
## Constraints
- Preserve template and field IDs.
- Do not delete or change field types silently.
- Do not restructure inheritance for convenience.
- Do not mutate production or shared content by default.
- Do not weaken validation to accept incompatible content.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Compare before and after IDs, inheritance, fields, types, sources, Standard Values, serialization, consumers, existing-content assumptions, backward compatibility, and diff. Record migrations and manual authoring/runtime checks explicitly.
## Escalation Conditions
Escalate field deletion, field-type or template-ID changes, Base Template restructuring, shared-template impact, large content migration, integration or search contract impact, shared environments, or missing consumer evidence.
## Completion Criteria
Complete only when compatibility is evidenced or approved migration is defined, consumers align, serialized changes are safe, and required Validation and approvals are complete.
## Expected Output
Report the change, affected items and consumers, compatibility analysis, migration needs, Validation evidence and statuses, manual checks, risks, and approvals.
