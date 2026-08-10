# Bug Fix Workflow

```mermaid
flowchart TD
  A["Bug"] --> B["Planner Agent"]
  B --> C["Root Cause"]
  C --> D["Implementation Agent"]
  D --> E["Regression Validation"]
  E --> F["Architecture Review"]
  F --> G["Pull Request"]
  G --> H["Merge"]
```

The [Planner](../../.github/agents/sitecore-planner.agent.md) bounds symptoms, affected ownership, comparable behavior, and evidence needed for root cause. The [Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) selects the narrowest repair or refactoring Skill. [Create MVC Unit Tests](../../.github/skills/create-mvc-unit-tests/SKILL.md) captures behavior where useful, and [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md) checks rendering, templates, serialization, configuration, search, tests, and deployment as applicable. Domain review Skills inspect affected relationships. The [Architecture Reviewer](../../.github/agents/sitecore-architecture-reviewer.agent.md) independently reviews the result before [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md). Failures return to an authorized correction loop; merge requires the repository's human approval process.
