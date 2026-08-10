---
name: create-controller-rendering
description: Create or update a Sitecore XM/XP 10.x MVC Controller Rendering using the repository's Helix ownership, controller, dependency injection, view-model, Razor, rendering-item, datasource, serialization, test, and Validation conventions. Use for a bounded component that requires controller orchestration or data aggregation.
---

# Create Sitecore Controller Rendering

## Name

Create Sitecore Controller Rendering

## Purpose

Create a Controller Rendering aligned with the repository's MVC, Helix, dependency injection, serialization, and Validation conventions.

## Use When

Use for a bounded MVC component that needs orchestration, dependency injection, data aggregation, conditional behavior, or explicit mapping before rendering.

## Do Not Use When

Do not use when an established View Rendering is sufficient, when the task is only to create a View Model, or when ownership and requirements are unresolved.

## Preconditions

- The outcome and acceptance criteria are known.
- The owning module and closest comparable Controller Rendering are identified.
- Required structural-item or shared-module approvals are available.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the Sitecore version, owning Helix module, comparable Controller Rendering, controller and action naming conventions, DI pattern, rendering-item conventions, datasource requirements, serialization conventions, and relevant build and test commands. Inspect only relevant evidence and declare gaps.

## Procedure

1. Identify the owning module and confirm dependency boundaries.
2. Find and inspect the closest comparable Controller Rendering end to end.
3. Determine rendering, datasource, authoring, and runtime requirements.
4. Define narrow controller and action responsibilities.
5. Add or update the controller using repository conventions.
6. Add an explicit View Model when needed.
7. Add a service or repository only when its responsibility is justified.
8. Add or update the presentation-only Razor view when required.
9. Add DI registration through the established pattern when required.
10. Add or update the rendering definition item.
11. Configure datasource template and location when applicable.
12. Add or update narrowly scoped serialization.
13. Add meaningful tests supported by the repository.
14. Validate controller, view, model, item, configuration, and runtime alignment.

## Related Template Skills

Delegate datasource template and location design to [Create Sitecore Datasource Structure](../create-datasource-structure/SKILL.md), and use [Validate Sitecore Template Usage](../validate-template-usage/SKILL.md) to verify structural alignment.

## Constraints

- Keep controllers thin and business logic out of Razor.
- Prefer dependency injection over service locator.
- Do not introduce unnecessary Foundation changes or edit product configuration directly.
- Do not hard-code Sitecore identifiers, paths, field names, database names, or site names unless an established convention requires it.
- Do not perform unrestricted serialization pull or push operations.
- Do not fabricate test or runtime evidence.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md): validate syntax, affected-project and practical solution builds, relevant tests, rendering/controller/action alignment, view/View Model alignment, datasource setup, serialization, Helix ownership, and the complete Git diff. Separate automated evidence from manual runtime and Experience Editor checks and use only standard statuses.

## Escalation Conditions

Escalate shared Foundation changes, new architecture boundaries, template or schema changes, security or authentication impact, material caching or personalization behavior, shared-environment operations, serialization push, publishing, index operations, or missing critical context.

## Completion Criteria

Complete only when applicable checks have evidence, code and Sitecore items align, required approvals are recorded, and required manual runtime checks pass. Otherwise report FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED as appropriate.

## Expected Output

Report changed files and items, ownership, rendering/controller/action/view and datasource alignment, Validation statuses and evidence, manual checks, assumptions, escalations, and completion status.
