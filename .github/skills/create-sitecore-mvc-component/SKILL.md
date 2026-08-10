---
name: create-sitecore-mvc-component
description: Implement or plan a complete Sitecore XM/XP 10.x MVC component across Helix code, views, Sitecore items, serialization, dependency injection, tests, and validation. Use for new or materially changed controller renderings after inspecting the closest comparable repository component.
---

# Create Sitecore MVC Component

## Name

Create Sitecore MVC Component

## Purpose

Create the smallest complete Sitecore MVC component that follows current repository, Helix, authoring, serialization, and validation conventions.

## Use When

Use for a new or materially changed Sitecore XM/XP 10.x controller rendering on .NET Framework MVC.

## Do Not Use When

Do not use for Headless or XM Cloud components, minor markup-only changes, or work whose owning module or required schema is unresolved.

## Preconditions

- The requested outcome and acceptance criteria are explicit.
- The Sitecore version and solution type are known.
- The owning Helix module and allowed scope are known.
- The closest comparable component has been inspected.
- Required schema or shared-module approvals are available.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather:

- Sitecore version and topology
- Owning Helix module and dependencies
- Closest comparable component
- Controller and action conventions
- Dependency injection conventions
- View-model conventions
- Razor and Experience Editor conventions
- Template and field conventions
- Rendering-item and datasource conventions
- Serialization module conventions
- Test, build, and generated-constant conventions

Do not begin implementation until this evidence is sufficient.

## Procedure

1. Identify the owning module and confirm Helix boundaries.
2. Inspect the closest comparable implementation end to end.
3. Determine required templates, fields, rendering items, datasource rules, placeholders, and serialization ownership.
4. Define the minimal data contract and authoring behavior.
5. Implement a thin controller or established rendering entry point.
6. Add a service or repository only when behavior warrants it; inject dependencies through the repository convention.
7. Create an explicit view model aligned with templates and fields.
8. Create a presentation-only Razor view with safe field access and Experience Editor behavior.
9. Register dependencies through the established include-patch or DI convention.
10. Add or update narrowly scoped Sitecore Content Serialization items.
11. Add focused tests where the repository supports them.
12. Validate the complete rendering, code, item, configuration, serialization, and runtime relationship.

## Related Narrower Skills

Delegate focused work to [Create Sitecore Controller Rendering](../create-controller-rendering/SKILL.md), [Create Sitecore View Rendering](../create-view-rendering/SKILL.md), or [Create Sitecore MVC View Model](../create-view-model/SKILL.md) when the broader component lifecycle is not required.

## Related Template Skills

Use [Create Sitecore Template](../create-sitecore-template/SKILL.md) for a new content contract, [Create Sitecore Datasource Structure](../create-datasource-structure/SKILL.md) for datasource ownership and location, and [Validate Sitecore Template Usage](../validate-template-usage/SKILL.md) for template-to-consumer alignment.

## Constraints

- Keep business logic out of Razor.
- Do not introduce an unnecessary Foundation change.
- Do not hard-code item, template, or field IDs, item paths, field names, database names, or site names unless an established repository convention requires it.
- Do not perform an unrestricted serialization pull or push.
- Do not treat compilation as proof of Sitecore correctness.
- Do not invent templates, items, configuration, or dependency conventions.
- Keep the change within the owning module and smallest safe scope.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md):

- V1: Validate C#, Razor, XML, JSON, and YAML syntax as applicable.
- V2: Build the affected project and full solution where practical.
- V3: Run relevant tests.
- V4: Review Helix ownership and dependencies.
- V5: Verify rendering/controller/action/view, template/field/model, datasource, configuration, and serialization alignment.
- V6: Mark page, CM/CD, and Experience Editor checks as manual when not executed.
- V7: Review the complete Git diff.
- V8: Obtain required human approval.

Record actual evidence and use only standard validation statuses.

## Escalation Conditions

Stop and escalate for:

- Shared Foundation or global platform changes
- New or changed architecture boundaries
- Authentication, authorization, identity, or security impact
- Shared-environment operations
- Template or other schema changes outside approved scope
- Serialization push, publishing, or index operations
- Unclear ownership or incomplete critical context

## Completion Criteria

Complete only when the component relationship is coherent, applicable V1-V7 checks pass, required Human Approval Gates are complete, evidence is recorded, and any required manual runtime check has been completed. Otherwise report incomplete, blocked, or escalated.

## Expected Output

Report:

- Work performed
- Files and Sitecore items changed
- Rendering/controller/action/view alignment
- Template/field/model and datasource alignment
- Validation executed, statuses, and evidence
- Assumptions and unresolved blockers
- Manual checks and approvals
- Completion status
