# Context Engineering Specification

## Purpose

This specification defines how AI-assisted engineering workflows MUST discover and use relevant, accurate, minimal, and task-specific context. It applies across Sitecore MVC, Headless, and XM Cloud work while allowing repository-specific conventions to take precedence.

In this specification, **MUST** means required, **SHOULD** means recommended unless a justified exception exists, and **MAY** means optional.

## Core Principles

1. **Relevant context over maximum context.** Workflows MUST gather the smallest body of context sufficient for the task.
2. **Repository evidence over model assumptions.** Current repository evidence MUST take precedence over recalled or generic guidance.
3. **Current implementation over generic best practice.** Established, valid repository patterns SHOULD be followed unless the task explicitly changes them.
4. **Architectural context before implementation.** Ownership, dependencies, and decision boundaries MUST be understood before changing code or Sitecore structure.
5. **Explicit uncertainty when context is incomplete.** Missing facts and assumptions MUST be identified rather than presented as evidence.
6. **Minimize sensitive or proprietary context.** Workflows MUST exclude information that is not necessary and authorized for the task.
7. **Progressive context discovery.** Workflows SHOULD inspect targeted evidence as questions arise rather than loading everything upfront.

Completion requires evidence. Human accountability remains at architectural, security, shared-environment, and production boundaries.

## Context Layers

### L1 - Product Context

The product and runtime baseline that constrains the solution:

- Sitecore version and update level
- XM versus XP
- MVC versus Headless versus XM Cloud
- .NET or application runtime version
- Serialization technology and version
- Hosting and deployment model
- Relevant Sitecore roles and topology

### L2 - Architecture Context

The boundaries that determine ownership and allowed dependencies:

- Helix structure and dependency direction
- Module and capability ownership
- Shared platform and Foundation boundaries
- Architecture decision records
- Global versus regional or tenant ownership, where applicable
- Security, data, deployment, and operational approval boundaries

### L3 - Repository Context

The current implementation conventions:

- Solution and project layout
- Package and project dependencies
- Build, test, lint, and analysis commands
- Naming and namespace conventions
- Configuration patch and role conventions
- Dependency injection conventions
- Test organization and fixtures
- Generated constants or mapping conventions

### L4 - Feature Context

The closest relevant implementation evidence:

- Comparable controller, service, model, and view
- Templates, fields, renderings, placeholders, and datasource conventions
- Serialization modules and item ownership
- Configuration includes
- Tests and validation assets
- Front-end assets and accessibility conventions
- Experience Editor or Page Builder behavior, where applicable

### L5 - Task Context

The requested change and its boundaries:

- Requested outcome and business intent
- Acceptance criteria
- Allowed files, modules, and environments
- Prohibited changes
- Validation requirements and expected evidence
- Escalation and Human Approval Gate boundaries
- Known risks, assumptions, and dependencies

### L6 - Runtime Feedback Context

Evidence gathered while validating and refining work:

- Compiler and build output
- Test failures and reports
- Logs filtered to the relevant behavior
- Analyzer and static-analysis results
- Serialization validation
- Effective configuration observations
- Runtime Sitecore observations from appropriate CM, CD, Experience Editor, headless, or XM Cloud surfaces

Runtime feedback MUST be distinguished from assumptions and from checks that were not run.

## Context Discovery Workflow

```text
Understand Task
      |
Identify Ownership
      |
Find Comparable Pattern
      |
Inspect Dependencies
      |
Inspect Sitecore Structure
      |
Identify Validation
      |
Implement
```

Implementation MUST NOT begin until sufficient context is known to make a bounded, architecture-aware change. Discovery MAY iterate when new evidence exposes another relevant dependency.

1. **Understand Task:** Clarify outcome, acceptance criteria, scope, exclusions, and approval boundaries.
2. **Identify Ownership:** Locate the owning layer, module, team, and Sitecore items.
3. **Find Comparable Pattern:** Inspect the nearest relevant, current implementation.
4. **Inspect Dependencies:** Confirm project references, services, configuration, packages, and consumers.
5. **Inspect Sitecore Structure:** Confirm templates, fields, renderings, datasource rules, serialization, and role behavior.
6. **Identify Validation:** Select applicable checks from the [Validation Specification](VALIDATION_SPECIFICATION.md).
7. **Implement:** Proceed only when the readiness criteria below are satisfied or an explicit assumption is accepted.

## Context Quality Checks

Before context is used, assess:

- **Relevance:** Does it directly inform the task or a material risk?
- **Recency:** Does it reflect the current branch, platform version, and implementation?
- **Authority:** Is it current code, configuration, a governing specification, an approved decision, or only informal guidance?
- **Sufficiency:** Is enough known to implement and validate without inventing conventions?
- **Consistency:** Do code, documentation, serialization, configuration, and tests agree?
- **Sensitivity:** Is the information necessary, authorized, and safe to expose?
- **Assumptions versus evidence:** Is every assumption labeled, and can it be verified?

Conflicting authoritative evidence MUST be surfaced and resolved or escalated.

## Context Boundaries

AI workflows SHOULD NOT ingest these sources by default:

- The entire repository
- Unrelated Features or solutions
- Credentials, tokens, keys, or secrets
- Production data or database extracts
- Client-sensitive or employer-proprietary documentation
- Generated binaries or build output
- Unrelated serialization
- Large log sets without relevance filtering

A workflow MUST NOT expand context merely because more data is available. Sensitive context MUST be redacted or excluded, and applicable repository security guidance MUST be followed.

## Missing Context Behavior

When required context is missing, the workflow MUST:

1. Identify the missing fact and why it matters.
2. Avoid inventing repository conventions, identifiers, paths, commands, or ownership.
3. Use the nearest established repository pattern only when the evidence is relevant and the risk is low.
4. Declare any remaining assumption and its effect on implementation or Validation.
5. Escalate when architecture, cross-module ownership, security, shared-environment impact, or production behavior is ambiguous.

The workflow SHOULD stop before implementation when missing context could change architecture, safety, or acceptance criteria.

## Sitecore Example

### Task: Create a Related Articles MVC component

Before implementation, gather:

- **L1 Product:** Sitecore XM or XP version, MVC runtime, serialization technology, CM/CD topology, and supported Visual Studio build environment.
- **L2 Architecture:** Owning Feature module, allowed Foundation dependencies, existing Project composition, and whether search or content relationships are owned globally or by the Feature.
- **L3 Repository:** The affected project, namespace and DI conventions, build/test commands, configuration naming, and generated template-constant pattern.
- **L4 Feature:** The nearest comparable listing component; controller, service, view model, Razor view, rendering item, datasource template, fields, serialization module, Experience Editor empty state, and relevant tests.
- **L5 Task:** How related articles are selected, result limits and ordering, empty behavior, authoring requirements, allowed modules, acceptance criteria, and prohibited schema or shared-platform changes.
- **L6 Feedback:** Affected-project build output, test results, Helix review, template/field/model alignment, serialization diff, rendered output, and manual Experience Editor observations.

Do not invent item IDs, field names, datasource locations, search indexes, or site names. Use repository constants and existing patterns where evidence supports them.

## Context Readiness Checklist

Context is ready when all applicable items are checked:

- [ ] The owning layer and module are known.
- [ ] The closest relevant implementation has been inspected.
- [ ] Architecture and dependency boundaries are understood.
- [ ] Relevant Sitecore items, configuration, and serialization ownership are identified.
- [ ] Product version, topology, and runtime assumptions are explicit.
- [ ] Acceptance criteria, allowed scope, and prohibited changes are explicit.
- [ ] The Validation approach and expected evidence are known.
- [ ] Sensitive or proprietary context has been excluded.
- [ ] Remaining assumptions are documented and safe, or escalation is complete.

## Anti-Patterns

- Loading the entire repository before identifying the task boundary
- Relying on generic Sitecore knowledge without inspecting the repository
- Using stale documentation over current code or approved decisions
- Treating assumptions or model recall as facts
- Copying a pattern from an unrelated module
- Selecting a popular pattern without confirming Sitecore version or topology
- Using large, unfiltered logs as context
- Beginning implementation before ownership and Validation are known

## Relationship to Other Specifications

Context determines what the AI knows. An [Agent](AGENT_SPECIFICATION.md) MUST use this specification to discover sufficient context before selecting a [Skill](SKILL_SPECIFICATION.md) or Tool. Each Skill MUST declare its Required Context. The [Validation Specification](VALIDATION_SPECIFICATION.md) determines what evidence feeds back into L6 and whether completion is acceptable.

The shared model is:

```text
Task -> Context Engineering -> Agent -> Skill -> Tools -> Validation -> Human Approval -> Done
```
