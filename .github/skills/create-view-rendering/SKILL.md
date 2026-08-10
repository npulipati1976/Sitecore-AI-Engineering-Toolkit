---
name: create-view-rendering
description: Create or update a Sitecore XM/XP 10.x MVC View Rendering when a repository-aligned, view-only approach is appropriate. Use for presentation-focused renderings that do not require controller orchestration, business logic, or data aggregation.
---

# Create Sitecore View Rendering

## Name

Create Sitecore View Rendering

## Purpose

Create a View Rendering when repository conventions and the use case justify a view-only approach.

## Use When

Use for a presentation-focused rendering whose model, datasource, and authoring behavior can be supplied through established Sitecore and repository conventions.

## Do Not Use When

Do not use when substantial orchestration or business logic is required, repository convention requires a Controller Rendering, or a controller is needed for data aggregation or decision logic.

## Preconditions

- View Rendering suitability is supported by repository evidence.
- The owning module and closest comparable View Rendering are known.
- Datasource and structural-item scope are approved.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the Sitecore version, owning module, comparable View Rendering, rendering-definition and Razor conventions, model expectations, datasource and template requirements, serialization conventions, Experience Editor behavior, and relevant validation commands.

## Procedure

1. Confirm that a View Rendering is appropriate for the behavior and repository convention.
2. Inspect the closest comparable implementation and its structural items.
3. Define the rendering's model, datasource, missing-data, and authoring expectations.
4. Create or update a presentation-only Razor view with safe handling and encoding.
5. Add or update the rendering definition item.
6. Configure datasource template and location when applicable.
7. Add or update narrowly scoped serialization.
8. Validate the view, model, rendering item, datasource, and runtime relationship.

## Related Template Skills

Delegate datasource template and location design to [Create Sitecore Datasource Structure](../create-datasource-structure/SKILL.md), and use [Validate Sitecore Template Usage](../validate-template-usage/SKILL.md) to verify structural alignment.

## Constraints

- Do not hide orchestration, business logic, data access, or service location in Razor.
- Do not choose View Rendering solely to avoid a justified controller.
- Follow established Helix ownership and constants conventions.
- Do not edit product configuration or perform unrestricted serialization operations.
- Do not claim runtime or authoring success without evidence.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate syntax and builds as applicable, rendering/view alignment, model availability, template and datasource alignment, serialization scope and integrity, Helix ownership, and the Git diff. Record manual page and Experience Editor checks separately.

## Escalation Conditions

Escalate unclear rendering-type choice, cross-module ownership, schema changes, security-sensitive output, shared environments, serialization push, publishing, material caching or personalization impact, or incomplete critical context.

## Completion Criteria

Complete only when the View Rendering choice is evidence-based, applicable automated checks pass, structural alignment is verified, approvals are complete, and required runtime and authoring checks pass.

## Expected Output

Report rendering-type rationale, changed files and items, view/model/datasource alignment, Validation evidence and statuses, manual checks, assumptions, escalations, and completion status.
