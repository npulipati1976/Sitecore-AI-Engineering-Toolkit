---
name: refactor-mvc-component
description: Safely refactor an existing Sitecore XM/XP 10.x MVC component while preserving its rendering contracts and evidenced behavior. Use for a bounded maintainability improvement with known consumers, tests, configuration, serialization, and runtime expectations.
---

# Refactor Sitecore MVC Component

## Name

Refactor Sitecore MVC Component

## Purpose

Improve an existing MVC component through the smallest safe change while preserving expected behavior.

## Use When

Use for a specific, bounded refactoring objective supported by current behavior, comparable patterns, and regression evidence.

## Do Not Use When

Do not use for a feature redesign, unapproved public contract or schema change, broad architecture migration, or work whose current behavior cannot be established.

## Preconditions

- The current component, behavior, consumers, and refactoring objective are known.
- Current tests and relevant manual behavior are available or their absence is explicit.
- Comparable patterns and compatibility constraints have been inspected.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the existing component, current tests, closest comparable patterns, public rendering behavior, serialization and configuration relationships, known consumers, datasource and Experience Editor behavior, caching and personalization expectations, and build and runtime evidence.

## Procedure

1. Establish current behavior and evidence.
2. Define one specific refactoring objective.
3. Identify public, structural, runtime, and consumer compatibility constraints.
4. Make the smallest safe change.
5. Preserve rendering, datasource, View Model, authoring, and serialized-item contracts.
6. Avoid unrelated architecture or formatting changes.
7. Update focused tests when necessary without weakening acceptance criteria.
8. Validate before-and-after behavior and applicable Sitecore relationships.
9. Review the complete Git diff for regressions and unrelated changes.

## Constraints

- Preserve expected behavior unless a change is explicitly approved.
- Keep controllers thin and Razor presentation-only.
- Do not introduce unjustified abstractions or Foundation changes.
- Do not change tests merely to accept a regression.
- Do not perform shared-environment, publishing, or unrestricted serialization operations.
- Do not claim equivalence without evidence.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md), emphasizing regression safety. Compare baseline and post-change syntax, build, tests, rendering/controller/action/view alignment, View Model and datasource contracts, serialization and configuration relationships, Helix dependencies, complete diff, and manual page and Experience Editor behavior. Record unavailable baseline or runtime evidence as BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED.

## Escalation Conditions

Stop and escalate if the public rendering contract changes, a template or schema changes, shared Foundation is affected, personalization behavior changes, caching behavior materially changes, security or authentication changes, known consumers cannot be assessed, or baseline evidence is insufficient.

## Completion Criteria

Complete only when the stated objective is met, expected contracts and behavior are preserved with evidence, regression checks pass, no unrelated changes remain, and required approvals and manual checks are recorded.

## Expected Output

Report the objective, baseline evidence, changed files and items, preserved contracts, before-and-after Validation results, regression risks, manual checks, assumptions, escalations, and completion status.
