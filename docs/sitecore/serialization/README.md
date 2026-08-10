# Sitecore Content Serialization

Practical guidance for treating serialized Sitecore structure as reviewed, deployable source code.

## Scope

- Sitecore XM/XP 10.x and Sitecore Content Serialization
- Serialized structural items and Helix module ownership
- Templates, renderings, placeholder settings, and datasource structures
- Configuration alignment, deployment safety, review, and Validation

## Core Principles

- Version structural Sitecore items with dependent code.
- Keep serialization scopes narrow and preserve item IDs and parent relationships.
- Prefer repository evidence over assumptions.
- Avoid serializing editorial content by default.
- Avoid unrestricted pull and push operations.
- Validate consuming code and serialized items together.
- Treat serialization changes as deployable source code.

## Available Skills

- [Serialize Sitecore Feature Module](../../../.github/skills/serialize-sitecore-feature-module/SKILL.md)
- [Review Sitecore Serialization](../../../.github/skills/review-sitecore-serialization/SKILL.md)
- [Compare Sitecore Serialization](../../../.github/skills/compare-sitecore-serialization/SKILL.md)
- [Detect Sitecore Serialization Issues](../../../.github/skills/detect-serialization-issues/SKILL.md)
- [Validate Sitecore Serialized Changes](../../../.github/skills/validate-serialized-changes/SKILL.md)
- [Validate Sitecore Serialization](../../../.github/skills/validate-sitecore-serialization/SKILL.md)

## Recommended Workflow

```text
Identify module -> Inspect serialization conventions -> Define structural items -> Serialize narrowly -> Compare changes -> Validate relationships -> Review deployment impact -> Human approval for shared-environment push
```
