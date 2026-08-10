---
name: review-sitecore-template-design
description: Perform a read-only, severity-ranked review of Sitecore XM/XP 10.x template design, ownership, cohesion, fields, inheritance, Standard Values, authoring, serialization, compatibility, consumers, and migration risk. Use before approving a new or changed content model.
---

# Review Sitecore Template Design
## Name
Review Sitecore Template Design
## Purpose
Perform an independent, read-only engineering review of a template design or change.
## Use When
Use before accepting a new template, inheritance design, or structural template change.
## Do Not Use When
Do not use to modify items, approve breaking changes, or replace content-governance and migration owners.
## Preconditions
- Scope, intended content semantics, and comparison point are known.
- Template definitions, serialization, consumers, and available evidence can be inspected.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect ownership, comparable templates, sections, fields, types, sources, inheritance, shared templates, Standard Values, authoring expectations, serialization, consumers, existing content, compatibility, and migration evidence.
## Procedure
1. Confirm scope, purpose, ownership, and evidence.
2. Review semantic cohesion and Helix placement.
3. Review field names, types, sections, sources, and validation.
4. Review inheritance depth, coupling, and shared abstractions.
5. Review Standard Values and authoring usability.
6. Review serialization integrity and stable IDs.
7. Review consumers, existing content, backward compatibility, and migration risk.
8. Classify findings and recommend the smallest safe correction.
## Constraints
- Typical Decision Authority is Level 0 — Read Only.
- Do not modify files or items by default.
- Do not invent consumers or evidence.
- Do not treat personal naming preference as a defect without repository evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Distinguish reviewed evidence from NOT RUN, BLOCKED, and MANUAL VALIDATION REQUIRED checks. Review structure, ownership, serialization, consumers, compatibility, authoring, and the complete diff.
## Escalation Conditions
Escalate Blocker or High findings, shared Foundation impact, destructive schema changes, unclear ownership, missing consumer evidence, migrations, shared environments, security or workflow implications.
## Completion Criteria
Complete when the available scope is reviewed, gaps are explicit, and every actionable finding has severity, location, impact, and correction.
## Expected Output
For each finding report **Severity** (Blocker, High, Medium, or Low), **Template/item**, **Issue**, **Impact**, and **Recommended correction**. Conclude with evidence, risks, manual checks, and status.
