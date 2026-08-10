---
name: review-mvc-component
description: Perform a read-only, severity-ranked engineering review of an existing Sitecore XM/XP 10.x MVC component. Use to assess Helix ownership, controller, service, View Model, Razor, datasource, rendering, serialization, DI, Experience Editor, caching, security, tests, and Validation evidence without modifying files.
---

# Review Sitecore MVC Component

## Name

Review Sitecore MVC Component

## Purpose

Perform an independent, read-only engineering review of an existing Sitecore MVC component.

## Use When

Use before accepting or refactoring an MVC component, or when architecture, runtime, or Validation risks require evidence-based review.

## Do Not Use When

Do not use to implement corrections, approve high-impact decisions, or replace specialist security and runtime review.

## Preconditions

- The review scope and intended behavior are defined.
- The component and available Validation evidence can be inspected read-only.
- The intended base or comparison point is known.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect the owning module, comparable patterns, controller, services or repositories, View Model, Razor, rendering configuration, datasource template and location, serialization, DI, caching, tests, consumers, and supplied runtime evidence. Avoid unrelated repository ingestion.

## Procedure

1. Confirm scope, intended behavior, base, and available evidence.
2. Review module ownership and Helix dependencies.
3. Review controller responsibilities and service or repository design.
4. Review View Model boundaries and Razor responsibilities.
5. Review null, datasource, and missing-field handling.
6. Review rendering definition, datasource template and location, serialization, and DI alignment.
7. Review Experience Editor, caching, personalization, security, and encoding implications.
8. Review tests and Validation completeness.
9. Classify evidence-based findings and recommend the smallest safe correction.

## Constraints

- Typical Decision Authority is Level 0 — Read Only.
- Do not modify files or Sitecore items by default.
- Do not treat compilation as architectural or runtime approval.
- Do not invent evidence or classify personal preference as a defect.
- Do not weaken tests or acceptance criteria.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Distinguish evidence reviewed from NOT RUN, BLOCKED, and MANUAL VALIDATION REQUIRED checks. Confirm code-to-rendering, datasource, template, View Model, Razor, configuration, serialization, and Git-diff alignment.

## Escalation Conditions

Escalate Blocker or High findings, unclear ownership, shared Foundation impact, schema or public contract changes, security or authentication, shared environments, material caching or personalization changes, publishing, serialization push, or missing critical evidence.

## Completion Criteria

Complete when the entire available scope is reviewed, evidence gaps are explicit, every actionable finding has the required fields and severity, and manual checks and escalation owners are identified.

## Expected Output

For each finding report:

- **Severity:** Blocker, High, Medium, or Low
- **Location:** Exact file, item, or relationship
- **Issue:** Evidence-based problem
- **Why it matters:** Architecture, Sitecore, security, runtime, or maintainability impact
- **Recommended correction:** Smallest safe correction

Conclude with reviewed scope, Validation evidence, manual checks, escalations, and review status.
