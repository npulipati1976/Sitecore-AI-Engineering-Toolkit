---
name: create-sitecore-template
description: Create a new Sitecore XM/XP 10.x Data Template using repository Helix ownership, semantic content modeling, Base Template, field, Standard Values, serialization, authoring, and Validation conventions. Use for a bounded new content type with known purpose and consumers.
---

# Create Sitecore Template
## Name
Create Sitecore Template
## Purpose
Create a new Data Template aligned with repository architecture, content-modeling, serialization, and authoring conventions.
## Use When
Use when a new, cohesive content concept is required and cannot be represented safely by an existing template.
## Do Not Use When
Do not use to evolve an existing template, redesign unrelated content, or create a presentation-only schema without semantic justification.
## Preconditions
- Content purpose, ownership, and expected consumers are known.
- Comparable templates and serialization conventions can be inspected.
- Required structural approvals are available.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather Sitecore version, owning Helix module, comparable templates, business purpose, consuming renderings or code, field naming and type conventions, Base Template conventions, serialization ownership, and authoring requirements. Declare evidence gaps.
## Procedure
1. Identify the content responsibility and boundaries.
2. Identify the owning module.
3. Inspect the closest comparable templates and consumers.
4. Define cohesive sections and semantic fields.
5. Select field types from content and operational behavior.
6. Evaluate meaningful Base Template reuse without creating convenience inheritance.
7. Define Standard Values where required.
8. Add authoring validation, sources, labels, and help where useful.
9. Add narrowly scoped serialized structural items with stable IDs.
10. Validate known consuming code and renderings.
11. Review authoring usability.
12. Review the complete Git diff.
## Constraints
- Do not model presentation unnecessarily or create unnecessary Base Templates.
- Do not change existing IDs or create shared Foundation templates without justified shared ownership.
- Do not serialize editorial content by default.
- Do not invent field, source, Standard Values, or serialization conventions.
- Do not perform unrestricted serialization operations.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate item syntax and structure, template/section/field IDs and parents, inheritance, field types and sources, Standard Values, Helix ownership, serialization scope, known consumer alignment, authoring behavior, and Git diff. Separate manual authoring or runtime checks from static evidence.
## Escalation Conditions
Escalate shared Foundation ownership, ambiguous content responsibility, security or permissions, workflow impact, schema shared across modules, shared-environment operations, serialization push, or missing critical context.
## Completion Criteria
Complete only when the semantic model, ownership, serialized structure, consumers, and authoring behavior have applicable evidence and required approvals. Otherwise report the exact incomplete status.
## Expected Output
Report created templates and items, ownership, fields and inheritance, Standard Values and sources, consumer alignment, Validation evidence and statuses, manual checks, assumptions, and escalations.
