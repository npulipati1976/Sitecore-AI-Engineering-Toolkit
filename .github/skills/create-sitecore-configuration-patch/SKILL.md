---
name: create-sitecore-configuration-patch
description: Create or modify a Sitecore configuration include patch using existing repository naming, ordering, role, environment, deployment, and validation conventions. Use when a bounded Sitecore setting, service, pipeline, event, site, or role-specific configuration change is required.
---

# Create Sitecore Configuration Patch

## Name

Create Sitecore Configuration Patch

## Purpose

Create the smallest safe Sitecore include patch that changes the intended effective configuration without editing product files.

## Use When

Use for a bounded Sitecore configuration change with known ownership, target nodes, deployment path, and affected roles.

## Do Not Use When

Do not use to edit Sitecore product configuration, redesign authentication or security without approval, or copy a complete configuration file when a narrow patch is sufficient.

## Preconditions

- Sitecore version, topology, and target roles are known.
- The owning module is known.
- Existing patch and deployment conventions have been inspected.
- The intended effective configuration change is explicit.
- Security or shared-platform approvals are available when required.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect:

- Current include-patch location, naming, and ordering
- Comparable patch files
- Exact target node and existing effective configuration
- CM, CD, processing, or other role applicability
- Environment transformation conventions
- Assembly-qualified type names and package dependencies
- Project inclusion, publish, and deployment behavior
- Relevant runtime verification method

## Procedure

1. Find the current configuration and closest repository patch pattern.
2. Confirm owning module, target node, intended result, and affected roles.
3. Choose the narrowest patch operation.
4. Create or modify the include patch using repository naming and namespace conventions.
5. Preserve patch ordering and processor, event, service, site, or agent dependencies.
6. Apply established role and environment predicates.
7. Verify assembly names, namespaces, type names, and referenced settings.
8. Confirm project, publish, packaging, and deployment inclusion.
9. Review the expected effective-configuration impact.
10. Validate syntax, scope, diff, and runtime evidence where available.

## Constraints

- Never edit Sitecore product configuration directly.
- Do not reproduce an entire product configuration file when a narrow patch is sufficient.
- Avoid broad role applicability.
- Do not store secrets or production-specific values in source control.
- Do not change authentication, authorization, identity, or security behavior silently.
- Do not claim effective runtime configuration was verified unless it was inspected.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md):

- V1: Validate XML and patch structure.
- V2: Build affected projects where configuration is packaged with code.
- V4: Review ownership and shared-platform impact.
- V5: Verify target node, patch operation, ordering, role applicability, type names, and deployment inclusion.
- V6: Inspect effective configuration in an authorized runtime when required.
- V7: Review the complete Git diff.
- V8: Obtain approval for security, shared-environment, or high-impact changes.

## Escalation Conditions

Stop for authentication or security impact, global platform changes, pipeline behavior with broad consumers, ambiguous patch ordering, shared-environment operations, production deployment, schema impact, or unclear ownership.

## Completion Criteria

Complete only when the narrow patch targets the intended configuration, required roles and deployment inclusion are verified, applicable Validation passes with evidence, and required approvals and runtime checks are complete.

## Expected Output

Report:

- Patch file and owning module
- Intended target and effective change
- Roles and environments affected
- Ordering and deployment inclusion
- Validation statuses and evidence
- Assumptions, risks, manual checks, and approval needs
- Completion status
