# End-to-End Sitecore MVC Component Workflow

This example shows how Version 0.3 assets guide a realistic request without providing the component implementation.

## Example task

> Create a Related Articles Sitecore MVC component for Sitecore XP 10.x. Authors select a datasource item, the component renders related article cards, and Experience Editor provides a useful empty state. Follow the repository's Helix, dependency injection, serialization, and testing conventions.

## Workflow

```mermaid
flowchart TD
    Requirement["Business Requirement"] --> Planner["Planner Agent"]
    Planner --> Context["Context Engineering"]
    Context --> Impact["Architecture Impact Assessment Skill"]
    Impact --> Create["Create Sitecore MVC Component Skill"]
    Create --> Serialization["Validate Sitecore Serialization Skill"]
    Serialization --> Helix["Review Helix Dependencies Skill"]
    Helix --> Reviewer["Sitecore Architecture Reviewer Agent"]
    Reviewer --> PR["Prepare Pull Request Skill"]
    PR --> Runtime["Human Runtime Validation"]
    Runtime --> PullRequest["Pull Request"]
```

The diagram is a representative Engineering Loop. A failed check returns to the responsible implementation step; a high-impact boundary stops at a Human Approval Gate.

## 1. Planner Agent

Use the [Sitecore Planner](../../.github/agents/sitecore-planner.agent.md) at Decision Authority Level 0. It does not modify files. It clarifies the outcome, discovers repository evidence, identifies ownership, selects Skills, and defines Validation.

### Context gathered

- Sitecore XP version, .NET Framework MVC runtime, and CM/CD topology
- Owning Feature module and allowed Foundation dependencies
- Closest comparable controller rendering
- Controller, service, dependency injection, view-model, and Razor conventions
- Existing article template, generated constants, rendering item, datasource template, and datasource-location conventions
- Serialization module and configuration patch conventions
- Experience Editor empty-state pattern
- Build and test commands
- Acceptance criteria, prohibited changes, and approval boundaries

The Planner marks missing evidence explicitly rather than inventing item IDs, field names, paths, index names, or site names.

### Planner output summary

- **Ownership:** Proposed `Feature/RelatedArticles`, subject to repository evidence
- **Likely affected scope:** Feature code project, view, tests, rendering and datasource items, narrow serialization module, and DI patch if required
- **Primary implementation Skill:** Create Sitecore MVC Component
- **Review Skills:** Validate Sitecore Serialization and Review Helix Dependencies
- **Validation:** V1-V7 as applicable; V8 for any schema, shared Foundation, or shared-environment boundary
- **Manual checks:** Page rendering and Experience Editor behavior on an authorized CM environment

## 2. Architecture Impact Assessment

Use the [Architecture Impact Assessment Skill](../../.github/skills/architecture-impact-assessment/SKILL.md) before implementation.

It evaluates ownership, dependencies, shared services, templates, renderings, serialization, configuration, search, caching, publishing, CM/CD, Experience Editor, deployment, and backward compatibility. Its recommendation favors the smallest Feature-owned implementation.

### Example escalation

If related-article selection requires a new shared search abstraction in Foundation, stop. Identify consumers, alternatives, compatibility, and Validation, then request architectural approval. The Planner and Skill may recommend the change but cannot approve it.

## 3. Create Sitecore MVC Component

An authorized implementation workflow uses the [Create Sitecore MVC Component Skill](../../.github/skills/create-sitecore-mvc-component/SKILL.md).

The Skill requires the comparable component first, then guides the controller or rendering entry point, service only when needed, explicit view model, presentation-only Razor view, dependency registration, structural Sitecore items, serialization, and tests. It does not authorize a serialization push or shared-environment operation.

## 4. Validation

Apply the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md).

| Level | Example evidence |
| --- | --- |
| V1 | C#, Razor, XML, JSON, and YAML syntax checks |
| V2 | Affected Feature project build and full solution build where practical |
| V3 | Focused service, controller, and mapping tests |
| V4 | Helix ownership and dependency review |
| V5 | Rendering/controller/action/view, template/field/model, datasource, configuration, and serialization alignment |
| V6 | CM/CD rendering and Experience Editor observations |
| V7 | Complete Git diff and unrelated-change review |
| V8 | Explicit human approval when a high-impact boundary applies |

Use PASS, FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED. Compilation is partial evidence only.

## 5. Serialization and Helix review

Use [Validate Sitecore Serialization](../../.github/skills/validate-sitecore-serialization/SKILL.md) to inspect module scope, item IDs, parent relationships, templates, fields, rendering and datasource items, placeholders, configuration, consuming code, and accidental editorial content.

Use [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) to verify Feature ownership, allowed Foundation dependencies, absence of Project references, related Feature conventions, and shared-module impact. Both reviews remain read-only by default.

## 6. Independent architecture review

The [Sitecore Architecture Reviewer](../../.github/agents/sitecore-architecture-reviewer.agent.md) independently evaluates the complete change and evidence. Findings use Blocker, High, Medium, or Low and include the affected file or item, issue, impact, and smallest safe correction.

Blocker and High findings return to an authorized implementation workflow, followed by revalidation and independent re-review.

## 7. Pull request preparation

After required engineering and Validation are complete, use [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) to draft:

- Suggested title
- Implementation summary and scope
- Validation evidence and statuses
- Architecture and security implications
- Risks and assumptions
- Manual checks
- Reviewer notes

The Skill does not commit, push, create a pull request, or merge unless the applicable operation is separately requested and authorized. Merging is always outside the Skill.

## 8. Human runtime validation

An authorized person validates the component on the appropriate Sitecore environment:

- Normal page rendering with valid and missing datasources
- Experience Editor field editing and empty state
- Authoring behavior and datasource selection
- CM/CD behavior after publishing where applicable
- Rendering output, caching, and accessibility expectations

Until required runtime checks pass, report:

> Code verified — runtime validation pending.

The final pull request includes the evidence, human observations, approvals, and any remaining limitations. Humans remain accountable for architectural, security, shared-environment, and production decisions.

See the [Skills library](../skills/README.md) and the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md) for the governing procedures.
