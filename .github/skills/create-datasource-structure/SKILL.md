---
name: create-datasource-structure
description: Define and implement a repository-aligned Sitecore XM/XP 10.x datasource template and location structure for a rendering. Use when component content ownership, page-local versus shared reuse, authoring workflow, rendering configuration, and serialization must be designed together.
---

# Create Sitecore Datasource Structure
## Name
Create Sitecore Datasource Structure
## Purpose
Define and implement the datasource template and location structure for one rendering.
## Use When
Use when a rendering needs a new or refined datasource authoring contract.
## Do Not Use When
Do not use to redesign unrelated content trees, force one global datasource pattern, or change a rendering without known ownership.
## Preconditions
- The rendering, owning module, content responsibility, and authoring outcome are known.
- Comparable datasource patterns and serialization conventions are available.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the rendering, module, content ownership and lifecycle, reuse needs, existing datasource conventions, local and shared locations, authoring experience, template and View Model expectations, and serialization scope.
## Procedure
1. Inspect comparable rendering datasource patterns.
2. Determine datasource content semantics and ownership.
3. Create or reuse an appropriate datasource template.
4. Choose a page-local, site-shared, or centralized location from lifecycle and authoring needs.
5. Configure rendering datasource template and location.
6. Add Standard Values or source restrictions when they improve authoring safely.
7. Serialize structural items with stable IDs and narrow scope.
8. Validate the author selection and creation workflow.
9. Validate rendering, template, field, and View Model alignment.
## Constraints
- Do not force a universal local or shared pattern.
- Centralize content only with clear ownership, governance, permissions, localization, and publishing behavior.
- Do not hard-code tree assumptions outside established conventions.
- Do not serialize editorial content or perform unrestricted serialization operations by default.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate rendering configuration, template IDs and fields, location existence and ownership, source restrictions, serialization, model alignment, Helix placement, diff, and manual author selection and Experience Editor behavior.
## Escalation Conditions
Escalate cross-site shared content, ambiguous ownership, permissions or workflow changes, hard-coded global locations, schema shared across modules, migrations, shared environments, or serialization push.
## Completion Criteria
Complete only when the selected pattern is evidence-based, structural items and consumers align, authoring behavior is verified, and applicable approvals and Validation are complete.
## Expected Output
Report pattern rationale, templates and locations, rendering configuration, serialization, consumer alignment, Validation statuses and evidence, manual checks, assumptions, and escalations.
