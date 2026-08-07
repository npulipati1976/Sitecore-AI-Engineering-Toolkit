# Skill Specification

## Purpose

This specification defines what qualifies as a reusable Skill and the mandatory structure, quality standard, and lifecycle of every Skill contributed to the Sitecore AI Engineering Toolkit.

In this specification, **MUST** means required, **SHOULD** means recommended unless a justified exception exists, and **MAY** means optional.

Repository evidence takes precedence over model assumptions. Completion requires evidence. Human accountability remains at architectural, security, shared-environment, and production boundaries.

## Definition

A Skill is:

> A reusable engineering procedure that teaches an AI agent how to perform a specific task consistently.

A Skill defines a bounded procedure, its required context, constraints, Validation, stopping conditions, and output. It does not independently grant an Agent permission to act.

## What a Skill Is

Representative Skills include:

- Create Sitecore MVC Component
- Create Sitecore Configuration Patch
- Review Helix Dependencies
- Validate Sitecore Serialization

A Skill SHOULD encode a procedure that is valuable across more than one task and specific enough to produce consistent evidence.

## What a Skill Is Not

A Skill is not:

- An architecture guide or reference architecture
- A generic coding standard
- A repository or path-specific Instruction
- A one-off Prompt
- An Agent persona or decision-making role
- An executable script or Tool
- Product documentation
- A substitute for current repository inspection

These assets MAY be referenced by a Skill, but their responsibilities MUST remain separate.

## Required Skill Structure

Every Skill MUST include these sections:

| # | Section | Required content |
| --- | --- | --- |
| 1 | Name | A unique, outcome-oriented Verb + Object name |
| 2 | Purpose | The problem solved and intended engineering outcome |
| 3 | Use When | Positive selection conditions and supported situations |
| 4 | Do Not Use When | Exclusions, unsupported variants, and conditions requiring another Skill or escalation |
| 5 | Preconditions | Facts, permissions, dependencies, and repository state required before starting |
| 6 | Required Context | Evidence that MUST be discovered under the [Context Engineering Specification](CONTEXT_ENGINEERING_SPECIFICATION.md) |
| 7 | Procedure | Ordered, bounded steps with decision points where needed |
| 8 | Constraints | Architecture, safety, scope, intellectual-property, and operational limits |
| 9 | Validation | Applicable Validation levels, checks, and expected evidence |
| 10 | Escalation Conditions | Conditions that require stopping and seeking human or architectural review |
| 11 | Completion Criteria | Objective conditions that establish success, partial completion, or blockage |
| 12 | Expected Output | A consistent report of changes, evidence, assumptions, risks, and remaining work |

A Skill MUST NOT omit a section because a Tool or Agent appears to provide the same information. Concise references to governing specifications are preferred over duplicating them.

## Naming Standard

Use **Verb + Object**.

Preferred:

- Create Sitecore MVC Component
- Review Helix Dependencies
- Validate Sitecore Serialization

Avoid:

- Helper
- Utility
- Misc
- AI Magic
- Smart Assistant

The name MUST describe the primary engineering outcome. Repository identifiers SHOULD use a matching lowercase kebab-case form when a future Skill format requires one.

## Skill Granularity

### Too broad

**Build Sitecore Feature**

This combines discovery, architecture, templates, MVC implementation, serialization, configuration, testing, and release behavior without a single bounded procedure.

### Appropriate

**Create Sitecore MVC Component**

This has a coherent outcome, known context layers, a repeatable procedure, and identifiable Sitecore structural and runtime Validation.

### Too narrow

**Add a Text Field to the Hero Template**

This is usually a single step within a broader template or component procedure and may not justify a reusable Skill unless the repository has a distinct, repeated governance need.

A Skill SHOULD have one primary responsibility. Split a Skill when its variants require materially different context, authority, safety boundaries, or completion criteria.

## Skill Design Principles

A Skill:

- MUST have one primary responsibility.
- SHOULD use a deterministic procedure where practical.
- MUST perform discovery before implementation.
- MUST use repository evidence rather than model assumptions.
- MUST NOT duplicate repository Instructions; it SHOULD reference them.
- MUST reference Validation and MUST NOT bypass it.
- MUST define explicit stopping and escalation conditions.
- SHOULD keep its core tool-neutral where practical.
- SHOULD provide Sitecore-specific depth where valuable.
- MUST prefer the smallest safe change.
- MUST distinguish required behavior from optional recommendations.
- MUST NOT claim execution or success without evidence.

## Context Requirements

Every Skill MUST specify the context required before execution and link to the [Context Engineering Specification](CONTEXT_ENGINEERING_SPECIFICATION.md).

At minimum, Required Context SHOULD identify:

- Product and topology assumptions
- Owning architecture layer and module
- Closest comparable repository pattern
- Relevant dependencies and consumers
- Sitecore items, configuration, and serialization ownership
- Task acceptance criteria and allowed scope
- Applicable Validation and Human Approval Gates

If required context is incomplete, the Skill MUST stop, declare what is missing, and follow its escalation conditions.

## Validation Requirements

Every Skill MUST define the evidence required for completion under the [Validation Specification](VALIDATION_SPECIFICATION.md).

The Validation section MUST:

- Select applicable Validation levels.
- Identify automated, static, and manual checks.
- State expected evidence and accepted statuses.
- Separate runtime checks from compile-time checks.
- Prohibit unsupported claims such as “looks correct” or “seems complete.”
- Require revalidation after a correction.

Generated output is not evidence of correctness.

## Escalation Requirements

A Skill MUST stop and request the appropriate Human Approval Gate when its work involves or discovers:

- A shared Foundation module or global platform change
- Authentication, authorization, identity, secrets, or security controls
- A template, data, index, or other schema change outside approved scope
- A production or shared-environment action
- An unrestricted serialization pull or push
- A new or materially changed architecture boundary
- Ambiguous ownership or incomplete critical context
- Publishing, index rebuilds, destructive operations, or irreversible effects

A Skill MAY identify and explain an escalated change but MUST NOT treat that explanation as permission to execute it.

## Completion Criteria

A Skill is complete only when:

- Preconditions and Required Context were satisfied.
- The bounded procedure was completed or stopped at a defined condition.
- Applicable Validation passed; any outstanding required manual Validation is explicit and prevents a Complete status.
- Evidence is recorded.
- Assumptions and unresolved blockers are declared.
- Required Human Approval Gates are complete.
- No prohibited workaround was used.

“Looks correct” and “seems complete” are not completion criteria.

## Expected Output Contract

A Skill SHOULD produce this completion summary:

### Skill Completion Summary

- **Skill:** Name and version
- **Work performed:** Bounded actions completed
- **Files or Sitecore items changed:** Exact affected scope
- **Validation executed:** Checks actually run
- **Validation results:** Status and evidence for each check
- **Assumptions:** Declared assumptions and supporting evidence
- **Unresolved blockers:** Items preventing completion
- **Manual checks required:** Runtime or human checks not performed
- **Completion status:** Complete, incomplete, blocked, or escalated

Unexecuted checks MUST NOT be reported as passed.

## Skill Versioning

Skill versions SHOULD evolve conservatively.

### Minor refinement

A backward-compatible clarification, example, additional supported pattern, or stronger explanation that does not change required inputs, safety boundaries, or completion.

### Breaking change

A change that materially affects consumers, including:

- Required inputs or Preconditions change
- Safety or escalation boundary change
- Completion Criteria change
- Materially different procedure or output contract
- Removed supported scenario

A breaking change MUST be identified clearly and SHOULD include migration guidance.

### Deprecated Skill

A Skill that remains discoverable temporarily but SHOULD no longer be selected. Deprecation MUST name the replacement or explain why no replacement exists and SHOULD define a removal plan.

## Skill Quality Checklist

A Skill is ready for review when:

- [ ] The name follows Verb + Object.
- [ ] Purpose and scope are clear.
- [ ] Use When and Do Not Use When are objective.
- [ ] Preconditions and Required Context are explicit.
- [ ] The procedure is bounded and repeatable.
- [ ] Repository Instructions are referenced rather than duplicated.
- [ ] Constraints and least-authority expectations are explicit.
- [ ] Validation levels and evidence are defined.
- [ ] Escalation and Human Approval Gates are defined.
- [ ] Completion Criteria are objective.
- [ ] The Expected Output follows the standard contract.
- [ ] Versioning impact is identified.
- [ ] Sitecore examples are accurate for the declared solution type.
- [ ] No unsupported Tool or platform capability is claimed.

## Relationship to Other Specifications

[Context Engineering](CONTEXT_ENGINEERING_SPECIFICATION.md) supplies the evidence a Skill requires. An [Agent](AGENT_SPECIFICATION.md) determines whether and when to select the Skill within its Decision Authority. The Skill defines how the bounded task is performed. Tools perform authorized actions. The [Validation Specification](VALIDATION_SPECIFICATION.md) determines whether completion evidence is acceptable. Humans remain accountable at high-impact boundaries.

```text
Context -> Agent selects Skill -> Skill performs procedure -> Tools act -> Validation provides evidence -> Human Approval
```
