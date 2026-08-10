# Sitecore Templates & Content Structure

Practical guidance for designing Sitecore content structures from repository evidence and authoring needs.

## Scope

- Sitecore XM/XP 10.x
- Data Templates and Base Templates
- Template Fields and Standard Values
- Datasource Templates and Datasource Locations
- Helix ownership
- Sitecore Content Serialization
- Authoring usability

## Core Principles

- Design templates for content semantics, not rendering convenience.
- Prefer reuse through meaningful Base Templates.
- Avoid deep or confusing inheritance.
- Use stable IDs and preserve repository-established conventions.
- Keep the authoring experience understandable.
- Version structural items with dependent code.
- Avoid presentation-only concepts in content models unless justified.

## Available Skills

- [Create Sitecore Template](../../../.github/skills/create-sitecore-template/SKILL.md)
- [Extend Sitecore Template](../../../.github/skills/extend-sitecore-template/SKILL.md)
- [Review Sitecore Template Design](../../../.github/skills/review-sitecore-template-design/SKILL.md)
- [Create Sitecore Datasource Structure](../../../.github/skills/create-datasource-structure/SKILL.md)
- [Validate Sitecore Template Usage](../../../.github/skills/validate-template-usage/SKILL.md)

## Recommended Workflow

```text
Requirement -> Inspect existing content model -> Identify ownership -> Design template -> Review inheritance -> Implement serialization -> Validate consuming code and renderings -> Authoring review
```
