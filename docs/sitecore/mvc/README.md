# Sitecore MVC Engineering

Practical guidance for building and reviewing Sitecore MVC components using repository evidence and established solution conventions.

## Scope

The current focus is:

- Sitecore XM/XP 10.x
- .NET Framework MVC
- Helix architecture
- Controller Renderings
- View Renderings
- Explicit View Models
- Sitecore Content Serialization
- Experience Editor considerations

## Core Principles

- Follow repository-established patterns first.
- Keep controllers thin.
- Keep business logic out of Razor.
- Use explicit View Models.
- Prefer dependency injection over service locator.
- Handle missing datasources and items safely.
- Consider Experience Editor behavior.
- Validate code and Sitecore structural items together.

## MVC Engineering Assets

- [MVC Architecture](MVC_ARCHITECTURE.md)
- [MVC Patterns](MVC_PATTERNS.md)
- [Create Sitecore MVC Component Skill](../../../.github/skills/create-sitecore-mvc-component/SKILL.md)
- [Create Sitecore Controller Rendering Skill](../../../.github/skills/create-controller-rendering/SKILL.md)
- [Create Sitecore View Rendering Skill](../../../.github/skills/create-view-rendering/SKILL.md)
- [Create Sitecore MVC View Model Skill](../../../.github/skills/create-view-model/SKILL.md)
- [Review Sitecore MVC Component Skill](../../../.github/skills/review-mvc-component/SKILL.md)
- [Refactor Sitecore MVC Component Skill](../../../.github/skills/refactor-mvc-component/SKILL.md)

## Recommended Workflow

```text
Plan -> Identify rendering type -> Inspect comparable implementation -> Implement -> Validate -> Architecture review -> Runtime verification
```

## Related Guidance

- [Context Engineering Specification](../../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md)
- [Skill Specification](../../ai-engineering/SKILL_SPECIFICATION.md)
- [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md)
- [End-to-End Sitecore MVC Component Workflow](../../examples/SITECORE_MVC_COMPONENT_WORKFLOW.md)
