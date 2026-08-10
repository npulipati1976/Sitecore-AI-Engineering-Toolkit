# Sitecore Configuration Patterns

## Small Focused Patches

Patch one coherent behavior with the narrowest operation and clear filename.

## Feature-Owned Configuration

Keep Feature-specific services or behavior with the owning Feature when repository conventions support it.

## Role-Specific Patches

Use explicit role applicability and review excluded roles as carefully as included roles.

## Environment Isolation

Use approved environment transformations and secret management rather than committed environment values.

## Configuration Ownership

Make ownership, ordering, deployment, and rollback responsibility discoverable.

## Anti-Patterns

- Editing Sitecore product configuration
- Giant include files
- Duplicate or competing settings
- Accidentally committed environment-specific values or secrets
- Unclear ownership or patch ordering
