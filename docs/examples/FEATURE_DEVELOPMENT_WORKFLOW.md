# Feature Development Workflow

```mermaid
flowchart TD
  A["Business Requirement"] --> B["Planner Agent"]
  B --> C["Architecture Impact Assessment"]
  C --> D["Implementation Agent"]
  D --> E["Create MVC Component"]
  E --> F["Template Skills"]
  F --> G["Serialization Skills"]
  G --> H["Validation Agent"]
  H --> I["Architecture Reviewer"]
  I --> J["Prepare Pull Request"]
  J --> K["Human Approval"]
  K --> L["Merge"]
```

The [Planner](../../.github/agents/sitecore-planner.agent.md) discovers context and produces an approved plan. [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md) identifies ownership and escalation. The [Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) selects MVC, template, configuration, search, and serialization Skills as required. The [Validation Agent](../../.github/agents/sitecore-validation.agent.md) collects evidence; the [Architecture Reviewer](../../.github/agents/sitecore-architecture-reviewer.agent.md) remains independent. [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) reports evidence and risks. Human Approval is mandatory at high-impact boundaries, and merging remains a human/repository workflow action.
