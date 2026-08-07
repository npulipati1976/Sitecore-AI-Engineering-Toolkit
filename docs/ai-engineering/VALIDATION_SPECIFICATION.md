# Validation Specification

## Purpose

This specification defines the evidence required before AI-assisted engineering work can be considered complete. It applies to work performed by people, Agents, Skills, and Tools across Sitecore MVC, Headless, and XM Cloud repositories.

In this specification, **MUST** means required, **SHOULD** means recommended unless a justified exception exists, and **MAY** means optional.

## Core Principle

> Completion requires evidence.

> Generated code is not evidence of correctness.

Repository evidence takes precedence over model assumptions. Human accountability remains at architectural, security, shared-environment, and production boundaries.

Validation MUST distinguish automated checks, static review, manual runtime checks, assumptions, and Human Approval Gates. Compilation alone is not full Sitecore verification.

## Validation Levels

### V1 - Syntax and Structure

Confirm that affected artifacts are structurally valid.

Examples:

- C# syntax and compiler parsing
- Razor syntax
- XML and Sitecore configuration patch syntax
- YAML serialization structure
- JSON and module-file structure
- Schema or formatter checks where available

### V2 - Build

Confirm compile-time compatibility:

- Build each affected project.
- Build the full solution where practical.
- Record commands, targets, configurations, exit codes, and relevant output.

A successful build does not verify Sitecore item structure, runtime dependency injection, effective configuration, publishing, authoring, or rendering behavior.

### V3 - Automated Tests

Run applicable:

- Unit tests
- Integration tests
- Regression tests
- Contract or snapshot tests where relevant

The report MUST identify test scope, result, and skipped or unavailable tests. Tests MUST NOT be weakened to obtain PASS.

### V4 - Architecture

Review:

- Helix layer and dependency direction
- Module and capability ownership
- Project, Feature, and Foundation boundaries
- Shared-module consumers and impact
- Cross-module or cross-team contracts
- Architecture decisions and escalation boundaries

Shared Foundation or global-platform changes SHOULD receive independent architectural review.

### V5 - Sitecore Structural Validation

Verify applicable alignment among:

- Templates, fields, base templates, and code models
- Rendering definitions, controller, action, and view
- Datasource template and allowed datasource location
- Generated constants or mappings
- Serialization scopes, item IDs, parent relationships, and ownership
- Configuration patches, ordering, role applicability, and naming
- Search/index definitions and references
- Headless or XM Cloud component and schema contracts where applicable

Missing runtime access MUST be reported; it MUST NOT be replaced with an assumption.

### V6 - Runtime Validation

Observe applicable runtime behavior:

- CM behavior
- CD behavior
- Experience Editor or Page Builder usability
- Authoring and workflow behavior
- Publishing behavior
- Caching
- Personalization
- Rendering output and visual behavior
- Headless delivery or XM Cloud behavior

Runtime observations MUST identify the environment and scope. Shared and production environments require applicable Human Approval Gates.

### V7 - Change Review

Review the complete change set for:

- Intended versus unrelated modifications
- Generated binaries or build output
- Accidental editorial or unrelated serialization
- Configuration drift
- Unnecessary package or dependency changes
- Secrets, production data, or proprietary content
- Unexpected deletes, renames, item ID churn, or scope expansion
- Documentation and migration impacts

A Git diff review SHOULD be performed even when all automated checks pass.

### V8 - Human Approval

Explicit human approval is required at high-impact boundaries, including:

- Material architecture or ownership decisions
- Authentication, authorization, identity, secrets, or security changes
- Shared-environment deployment, serialization push, publishing, or index operations
- Production changes
- Destructive or irreversible data or schema operations
- Exceptions to governing safety or Validation standards

Approval MUST identify the approver or approval mechanism, scope, target, and decision. An Agent MUST NOT infer approval from access to a Tool.

## Validation Evidence

Acceptable evidence includes:

- Successful command exit code
- Compiler or build output
- Test report
- Analyzer or schema-validation result
- Reviewed Git diff
- Completed checklist with scope
- Runtime observation with environment and result
- Serialization or effective-configuration review
- Explicit human approval

Evidence MUST be attributable to the check performed and current change. Copied, stale, fabricated, or unrelated output is invalid.

“Looks good” is not evidence.

## Standard Validation Statuses

Use exactly these statuses:

- **PASS:** The check was executed or directly reviewed, its acceptance criteria were met, and evidence is recorded.
- **FAIL:** The check was executed or reviewed and one or more acceptance criteria were not met.
- **BLOCKED:** The check cannot proceed because a required dependency, permission, environment, decision, or critical context is unavailable.
- **NOT RUN:** The check was not executed. A reason SHOULD be recorded.
- **MANUAL VALIDATION REQUIRED:** Automated or static evidence is insufficient and an identified person must perform a defined manual check.

A check MUST NOT be marked PASS when it was skipped, inferred, or only planned.

## Validation Plan

Before implementation, determine:

1. Which Validation levels apply.
2. Which checks are automated, static, or manual.
3. Which Tools and environments are authorized.
4. What evidence each check must produce.
5. Which failures stop the work.
6. Which Human Approval Gates apply.
7. Who owns unresolved manual Validation.

The plan SHOULD be proportional to risk and updated if the change scope expands.

## Failure Loop

```text
Execute
   |
Observe
   |
Diagnose
   |
Correct
   |
Revalidate
```

A correction MUST be followed by revalidation of the failed check and any downstream checks affected by the correction.

Failures MUST NOT be “fixed” by:

- Disabling tests
- Weakening acceptance criteria
- Suppressing legitimate warnings or errors
- Deleting failing checks
- Changing expected behavior without approval
- Hiding failures or reporting unexecuted checks as PASS
- Expanding scope without review

If a safe correction is unavailable, report FAIL or BLOCKED and escalate.

## Manual Sitecore Validation

Some behavior requires runtime and human evaluation. Examples include:

- Experience Editor or Page Builder usability
- Authoring experience and workflow
- Publishing
- CM and CD role behavior
- Visual rendering
- Personalization
- Caching effects
- Headless or XM Cloud delivery behavior

When code, static, and automated checks have passed but required runtime checks remain, use:

> Code verified — runtime validation pending.

The related V6 checks MUST be marked **MANUAL VALIDATION REQUIRED**, not PASS. The report MUST state the environment, steps, expected result, and responsible owner.

## Risk-Based Validation

Not every task requires every level. The Validation Plan MUST justify included and omitted levels.

Examples:

- A Markdown-only change usually requires V1 and V7, with link or rendering review where relevant.
- A Sitecore MVC component commonly requires V1 through V7 as applicable.
- An authentication change commonly requires V1 through V8 plus specialist security review and explicit human approval.

Higher risk, broader ownership, and less reversible changes require stronger evidence.

## Validation Matrix

| Change type | Typical Validation levels |
| --- | --- |
| Documentation | V1, V7 |
| Sitecore configuration patch | V1, V2 where compiled/deployed with code, V4, V5, V6 as applicable, V7 |
| MVC component | V1-V7 as applicable |
| Serialization change | V1, V4, V5, V6 when runtime behavior changes, V7, V8 for shared-environment push |
| Foundation change | V1-V7 as applicable, V8 for material shared architecture decisions |
| Security or authentication change | V1-V8, including specialist review and explicit human approval |

The matrix is guidance; repository evidence and risk determine the final plan.

## Definition of Done

A task is complete only when:

- Required Validation has passed.
- Evidence is recorded.
- No unresolved Blocker or critical finding remains.
- Manual checks are explicitly identified and either completed or reflected in an incomplete status.
- No prohibited workaround was used.
- Required Human Approval Gates are complete.
- Assumptions and omitted checks are disclosed.
- The reported completion status matches the evidence.

## Validation Report Template

### Validation Summary

- **V1 Syntax and Structure:** PASS
- **V2 Build:** PASS
- **V3 Automated Tests:** PASS
- **V4 Architecture:** PASS
- **V5 Sitecore Structure:** PASS
- **V6 Runtime:** MANUAL VALIDATION REQUIRED
- **V7 Change Review:** PASS
- **V8 Human Approval:** NOT RUN / Not Required

**Evidence:**

- Commands and exit codes:
- Reports or reviewed artifacts:
- Runtime environment and observations:
- Approval reference:

**Outstanding manual checks:**

- Owner:
- Steps:
- Expected result:

**Overall:**

Code verified — runtime validation pending.

The overall task is not complete when a required manual check or approval remains outstanding.

## Relationship to Other Specifications

An [Agent](AGENT_SPECIFICATION.md) MUST select and report applicable Validation levels within its Decision Authority. Every [Skill](SKILL_SPECIFICATION.md) MUST define the evidence required for completion. [Context Engineering](CONTEXT_ENGINEERING_SPECIFICATION.md) supplies current commands, architecture, Sitecore structure, and runtime feedback needed to choose and interpret checks.

Validation determines whether the result is acceptable; a Human Approval Gate determines whether high-impact work may proceed. Neither generated output nor an Agent's confidence replaces evidence.
