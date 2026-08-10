# Sitecore Configuration Architecture

## Include Hierarchy

Use repository-established include locations, naming, namespaces, and ordering. Make each patch target the smallest effective node and preserve dependencies between settings, services, pipelines, events, sites, and agents.

## Role-Based Configuration

Apply configuration only to intended CM, CD, processing, reporting, or other roles. Review both included and excluded roles and avoid accidental global applicability.

## Environment Separation

Keep environment-specific values outside shared source configuration through approved transformations, deployment variables, or secret stores. Do not commit credentials or production-specific values.

## Dependency Management

Verify assembly-qualified types, referenced settings, patch order, package dependencies, and project publication behavior together.

## Deployment Safety

Confirm build or publish inclusion, target paths, effective configuration, rollback, and role impact. Authentication, pipelines, shared platform behavior, and production changes require escalation.

## Configuration Ownership

Place patches with the Helix module that owns the behavior. Foundation changes require evidence of genuinely shared technical ownership; Project may own site composition.

## Configuration Review

Review XML, target nodes, operations, ordering, duplicates, roles, environments, ownership, dependencies, deployment, diff, and runtime evidence. Apply the [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md).
