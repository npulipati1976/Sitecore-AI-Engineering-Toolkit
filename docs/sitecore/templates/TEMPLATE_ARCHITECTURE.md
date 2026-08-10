# Sitecore Template Architecture

Repository conventions and existing content models take precedence over generic examples.

## Template Ownership

Feature modules typically own business content templates. Foundation templates should represent genuinely reusable technical or shared abstractions with known consumers, not convenient field reuse. Project modules may own site-specific composition templates where repository conventions support that boundary. Confirm ownership and dependencies before implementation.

## Data Template Design

Model a cohesive content concept with stable structure. Use semantic field names, appropriate field types, understandable sections, and established naming conventions. Decide whether fields are versioned, shared, or unversioned from their content semantics, localization needs, and operational behavior—not convenience.

## Base Templates

Use inheritance when multiple content types genuinely share one coherent concept or contract. Avoid inheritance solely to save a few fields, excessive chains, and bases that couple unrelated capabilities. Review the complete inheritance graph before changing it.

## Standard Values

Use Standard Values for intentional defaults, layout where repository conventions require it, workflow settings, insert options, and field validation. Treat changes as structural behavior that can affect existing and newly created items.

## Template Fields

Choose field types that match content meaning and consuming behavior. Define required-field validation and constrained sources only when they improve correctness and authoring. Use clear author labels, sections, and help text where supported. Review source paths or queries for portability and ownership.

## Datasource Templates

```text
Rendering -> Datasource Template -> Datasource Item -> View Model
```

The rendering definition, datasource restrictions, template fields, mapping, and presentation contract must align.

## Datasource Locations

Choose page-local, site-shared, or centralized locations from content ownership and authoring workflow. Follow repository and site conventions, make selection understandable, and avoid hard-coded tree assumptions when established configuration can express the relationship.

## Serialization

Version structural templates, sections, fields, Standard Values, rendering datasource configuration, and related items with consuming implementation when repository ownership requires it. Preserve IDs and parent relationships, keep scope narrow, and exclude editorial content by default.

## Backward Compatibility

Changing an existing template can affect existing content, rendering code, generated constants, search indexes, personalization, integrations, serialization, and migrations. Prefer additive changes where practical and assess consumers before field deletion, type changes, ID changes, or inheritance restructuring.

## Validation

Apply the [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md). Validate serialized structure, IDs, inheritance, field definitions, source settings, ownership, consumers, authoring behavior, backward compatibility, and the complete Git diff. Report runtime or authoring checks separately when manual evidence is required.
