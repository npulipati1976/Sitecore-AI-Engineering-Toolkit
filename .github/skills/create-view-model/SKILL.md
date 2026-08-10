---
name: create-view-model
description: Create or refine an explicit View Model for a Sitecore XM/XP 10.x MVC rendering using repository mapping, null-handling, field, and Experience Editor conventions. Use when a Razor view needs a bounded presentation contract or an existing model exposes unnecessary Sitecore details.
---

# Create Sitecore MVC View Model

## Name

Create Sitecore MVC View Model

## Purpose

Create or refine an explicit, presentation-oriented View Model for one Sitecore MVC rendering.

## Use When

Use when a consuming view needs a clear data contract, safer mapping, or reduced exposure of Sitecore implementation details.

## Do Not Use When

Do not use to create a domain model, service, repository, template schema, or unrelated rendering implementation.

## Preconditions

- The consuming view and controller or rendering are known.
- Required fields and expected missing-data behavior are understood.
- Comparable View Models and mapping conventions are available.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect the consuming view, controller or rendering, Sitecore fields, comparable View Models, mapping conventions, null and default behavior, Experience Editor requirements, tests, and established generated constants.

## Procedure

1. Inspect the closest comparable View Models and consumers.
2. Identify only the data required by the view.
3. Define presentation-oriented properties and safe defaults.
4. Map Sitecore data safely through the established layer.
5. Avoid leaking unnecessary Sitecore implementation details.
6. Support editing metadata only where the repository pattern requires it.
7. Update controller or service mapping without adding unrelated behavior.
8. Validate the consuming view and missing-data behavior.

## Related Template Skills

Use [Validate Sitecore Template Usage](../validate-template-usage/SKILL.md) when field, template, generated-constant, and consuming-model alignment must be reviewed.

## Constraints

- Do not turn the View Model into a service or add business logic.
- Avoid unnecessary `Item` exposure and unrelated fields.
- Do not perform hidden repository or service-locator access from the View Model.
- Do not invent fields or mapping conventions.
- Keep the contract bounded to its presentation responsibility.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate C# and Razor syntax, affected builds and tests, field-to-property mapping, controller/service-to-model mapping, view consumption, null/default behavior, Experience Editor implications, and the Git diff. Report unavailable runtime checks accurately.

## Escalation Conditions

Escalate template or schema changes, shared contracts, public rendering-contract changes, unclear ownership, security-sensitive output, or missing critical field and consumer evidence.

## Completion Criteria

Complete only when every property has an evidenced consumer, mapping and defaults align with repository conventions, applicable checks pass, and required manual behavior is recorded.

## Expected Output

Report the View Model contract, changed mappings and consumers, removed exposure or fields, Validation evidence and statuses, assumptions, escalations, and completion status.
