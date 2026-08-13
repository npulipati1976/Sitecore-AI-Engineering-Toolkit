# Start Here

## Welcome

The Sitecore AI Engineering Toolkit helps Sitecore teams apply AI with repeatable engineering procedures, repository context, Validation evidence, and accountable human review. It is intended for Sitecore developers, architects, technical leads, and platform teams working with enterprise repositories.

It is an engineering framework, not a prompt collection, autonomous delivery system, or substitute for Sitecore expertise. Adopt its assets selectively and align them with the conventions and risk boundaries of your repository.

## The Core Idea

```text
Context -> Agent -> Skill -> Tools -> Validation -> Human Approval
```

- **Context** supplies relevant repository evidence.
- **Agent** decides what should happen next within defined Decision Authority.
- **Skill** provides a reusable procedure for a bounded task.
- **Tools** read, change, build, test, or otherwise act when authorized.
- **Validation** records evidence rather than assuming completion.
- **Human Approval** remains required at high-impact boundaries.

## Before You Use the Toolkit

Know your Sitecore version, architecture style, repository conventions, serialization approach, and build and test process. Identify environment restrictions and approval boundaries before asking an AI system to act.

## Step 1 — Add Repository Instructions

Review [`.github/copilot-instructions.md`](.github/copilot-instructions.md) and adapt it to your repository. Do not blindly copy rules that conflict with established solution conventions.

The [path-specific Instructions](.github/instructions/) add focused guidance for Feature, Foundation, Project, configuration, Razor, and serialization files. Adjust their `applyTo` patterns to match your layout.

## Step 2 — Understand Context Engineering

Read the [Context Engineering Specification](docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Its key rule is:

> Repository evidence over model assumptions.

Start with the requested outcome, then discover only the architecture, comparable implementations, affected code, and operational evidence relevant to the task.

## Step 3 — Use a Skill

Browse the [Skills library](docs/skills/README.md). A Skill defines how to perform a reusable, bounded procedure, including Preconditions, context, constraints, Validation, and escalation.

For a practical first exercise, review [Create Sitecore MVC Component](.github/skills/create-sitecore-mvc-component/SKILL.md) and compare its procedure with a real component in your repository.

## Step 4 — Use the Planner Agent

Use the [Sitecore Planner Agent](.github/agents/sitecore-planner.agent.md) before significant implementation. It has Decision Authority Level 0: it discovers repository context, recommends Skills, identifies assumptions and risks, and defines a Validation plan without changing files.

## Step 5 — Validate

Apply the [Validation Specification](docs/ai-engineering/VALIDATION_SPECIFICATION.md). The governing principle is:

> Completion requires evidence.

Record build, test, architecture, Sitecore alignment, diff, and manual-runtime results using the defined statuses. Compilation alone is not full Sitecore Validation.

## Step 6 — Review

Use the [Sitecore Architecture Reviewer Agent](.github/agents/sitecore-architecture-reviewer.agent.md) for independent, read-only review. It evaluates Sitecore and Helix alignment, runtime implications, governance, and missing evidence, then reports severity-ranked findings.

## Step 7 — Apply an Enterprise Workflow

Use the [Enterprise Engineering Workflows](docs/workflows/README.md) to compose Context Engineering, the four Agents, applicable Skills, Validation, and Human Approval for a real delivery scenario. Select the workflow that matches the engineering outcome, then adapt its context, evidence, and approval gates to the repository; do not invoke every Skill mechanically.

## Walk Through an Example

The [End-to-End Sitecore MVC Component Workflow](docs/examples/SITECORE_MVC_COMPONENT_WORKFLOW.md) demonstrates Requirement → Planner → Context → Architecture Impact → Implementation Skill → Serialization and Helix review → Architecture Reviewer → pull request preparation → human runtime Validation.

It shows the complete process without requiring a full sample application.

## Recommended Learning Path

1. Start Here
2. [Project Vision](docs/overview/PROJECT_VISION.md)
3. [Context Engineering Specification](docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md)
4. [Skill Specification](docs/ai-engineering/SKILL_SPECIFICATION.md)
5. [Agent Specification](docs/ai-engineering/AGENT_SPECIFICATION.md)
6. [Validation Specification](docs/ai-engineering/VALIDATION_SPECIFICATION.md)
7. [Skills library](docs/skills/README.md)
8. [Enterprise Engineering Workflows](docs/workflows/README.md)
9. [MVC Workflow Example](docs/examples/SITECORE_MVC_COMPONENT_WORKFLOW.md)

## Adopting This in an Existing Sitecore Repository

- Start with repository Instructions and customize them for local conventions.
- Introduce one or two Skills that address recurring work.
- Preserve Human Approval for architecture, security, shared environments, and production operations.
- Avoid attempting full AI automation immediately.
- Evolve the configuration from evidence gathered during real project use.

## Next Steps

- Explore the [Documentation portal](docs/README.md).
- Review the [Roadmap](docs/overview/ROADMAP.md).
- Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing improvements.
