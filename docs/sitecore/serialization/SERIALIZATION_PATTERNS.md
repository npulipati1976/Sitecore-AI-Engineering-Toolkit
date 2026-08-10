# Sitecore Serialization Patterns

## Pattern 1 — Module-Scoped Serialization

Serialize only structural items owned by the module using narrow repository-established scopes.

## Pattern 2 — Structural Items with Code

Commit required templates, renderings, datasource structures, placeholder settings, and related configuration with their dependent implementation.

## Pattern 3 — Stable Item Identity

Preserve IDs when modifying existing items. Treat replacement or regeneration as a potentially breaking change.

## Pattern 4 — Explicit Parent Relationships

Validate parent IDs, paths, expected children, and tree location so serialized structure reconstructs the intended relationships.

## Pattern 5 — Minimal Serialization Diff

Prefer the smallest intentional change set and remove unrelated or editorial changes before review.

## Pattern 6 — Review Before Push

Require scope review, diff review, structural Validation, deployment assessment, and Human Approval before shared-environment operations.

## Pattern 7 — Code-to-Item Traceability

Maintain clear relationships between constants or mappings, templates and fields, rendering definitions, placeholder settings, and datasource configuration.

## Anti-Patterns

- Serializing large content roots or accidental editorial content
- Unrestricted pull or push operations
- Deleting and recreating items to fix IDs
- Moving structural items without impact analysis
- Committing unrelated YAML changes
- Assuming serialization is valid because YAML parses
- Ignoring consuming code
- Capturing environment-specific content in source control
