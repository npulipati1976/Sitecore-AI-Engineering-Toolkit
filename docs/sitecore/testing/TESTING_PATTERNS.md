# Sitecore MVC Testing Patterns

## Controller Unit Test
Test action coordination, dependency calls, missing datasource behavior, View Model mapping, and returned result without requiring a live Sitecore instance where repository abstractions permit it.

## Service Unit Test
Test business behavior, queries, mapping, null handling, and edge cases at the service boundary with clear inputs and assertions.

## Rendering Validation
Verify rendering definition, controller/action/view or view-only alignment, datasource configuration, fields, model, serialization, and output behavior.

## Regression Validation
Record baseline behavior, affected contracts, focused automated checks, diff review, and required manual runtime observations.

## Experience Editor Validation
Manually verify editable fields, useful empty states, datasource selection, authoring workflow, and normal-versus-editing behavior on an authorized CM environment.

## PR Validation Checklist
Record builds, tests, architecture, Sitecore structure, runtime, diff, approvals, failures, NOT RUN checks, and manual owners.

## Anti-Patterns
- Testing only generated code
- Relying only on build success
- Skipping runtime or authoring Validation
- Testing implementation details rather than behavior
