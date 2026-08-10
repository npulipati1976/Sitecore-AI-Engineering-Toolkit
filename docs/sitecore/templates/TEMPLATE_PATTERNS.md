# Sitecore Template Patterns

Use these patterns with repository-specific content-modeling and serialization conventions.

## Pattern 1 — Semantic Content Template

Model a business or content concept such as an article, promotion, or contact method. Avoid shaping fields around one rendering layout when the content meaning is broader.

## Pattern 2 — Small Purposeful Base Template

Create a Base Template only when multiple content types genuinely share a coherent concept or contract. Keep its ownership, consumers, and evolution clear.

## Pattern 3 — Datasource-Specific Template

Use a component-owned datasource template when content exists specifically for that component and has clear Feature ownership. Keep the authoring contract focused and align it with the rendering and View Model.

## Pattern 4 — Shared Content Template

Shared or global content is appropriate when content has independent lifecycle, multiple known consumers, and clear governance. Assess permissions, workflow, localization, publishing, ownership, and change impact before centralizing it.

## Pattern 5 — Author-Friendly Field Design

Use clear field names and sections, appropriate field types, helpful descriptions where supported, and constrained sources where they make valid choices easier. Avoid exposing implementation terminology to authors without need.

## Pattern 6 — Stable Template Evolution

Prefer additive, backward-compatible changes. Preserve template and field IDs, assess existing content and consumers, and document migrations or rollout sequencing when compatibility cannot be preserved.

## Anti-Patterns

- A monolithic "everything" template
- Inheritance chains that are difficult to understand
- Duplicate fields across unrelated templates
- UI-specific names such as `LeftColumnBlueText` without semantic justification
- Hard-coded content-tree assumptions
- Changing template or field IDs
- Deleting fields without impact assessment
- Ignoring existing content
- Using Foundation as a dumping ground for shared templates
