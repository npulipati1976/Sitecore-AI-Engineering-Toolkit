# Sitecore Serialization Architecture

## Serialization as Source Code

Serialized structural items are part of an implementation. Review, version, validate, and deploy them with dependent code so each release contains a coherent code-and-item contract.

## Module Ownership

Feature modules own their capability-specific structural items. Foundation owns genuinely shared infrastructure items, and Project owns site composition where repository conventions place it there. Serialization ownership must follow repository architecture and avoid duplicate ownership.

## Typical Structural Items

Typical items include templates, fields, Standard Values, rendering definitions, placeholder settings, datasource templates, datasource folders or settings, and content-tree structure required by implementation. Editorial content is excluded unless explicitly required and governed.

## Serialization Scope

Prefer narrow, module-oriented include paths. Avoid broad content roots, unrelated descendants, and overlapping ownership. Confirm exclusions and expected children from repository evidence.

## Item Identity

Preserve item IDs, parent IDs, paths, and database intent. Recreating existing items can break code references, serialized relationships, content, presentation, and integrations even when names remain unchanged.

## Code and Item Alignment

```text
Code <-> Template <-> Rendering Definition <-> Datasource Template <-> Serialized Items
```

Validation must confirm both sides, including generated constants, fields, controller or view mappings, rendering configuration, and datasource restrictions.

## Environment Boundaries

Local developer operations remain bounded to reviewed modules. Shared development, higher environments, and production require progressively stronger evidence and approval. Any push to a shared environment requires explicit Human Approval.

## Pull vs Push

A pull can overwrite local serialized state; a push can overwrite environment state. Broad operations can capture or change unrelated items. Inspect scope, target, diff, ownership, and recovery plan before either operation. This guidance intentionally provides no destructive commands.

## Deployment

Include serialization in CI/CD using repository-approved tooling. Keep structural-item and code versions consistent, validate ordering and dependencies, and define rollback behavior for both code and items. Treat destructive or incompatible item changes as migration work requiring approval.

## Validation

Apply the [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md). Validate format, scope, ownership, IDs, parents, code-to-item relationships, deployment impact, Git diff, and required manual or shared-environment checks.
