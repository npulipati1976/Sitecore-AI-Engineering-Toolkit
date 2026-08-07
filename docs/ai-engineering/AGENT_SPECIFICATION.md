# Agent Specification

## Purpose

This specification defines how role-oriented AI Agents are designed, constrained, governed, validated, and reviewed in the Sitecore AI Engineering Toolkit.

In this specification, **MUST** means required, **SHOULD** means recommended unless a justified exception exists, and **MAY** means optional.

Repository evidence takes precedence over model assumptions. Completion requires evidence. Human accountability remains at architectural, security, shared-environment, and production boundaries.

## Definition

An Agent is:

> A role-oriented AI workflow that receives a goal, gathers context, selects appropriate Skills and tools, makes bounded decisions, evaluates evidence, and determines whether to continue, stop, or escalate.

An Agent is defined by its mission and Decision Authority, not merely by a conversational persona. It MUST NOT imply authority that has not been granted.

## Agent vs Skill

| Characteristic | Skill | Agent |
| --- | --- | --- |
| Orientation | Procedure-oriented | Role and decision-oriented |
| Primary question | How is this bounded task performed? | What should happen next? |
| Scope | One reusable engineering procedure | A goal, review role, or multi-step workflow |
| Selection | Selected by a person or Agent | Receives a goal and may select Skills |
| Authority | Does not grant authority | MUST declare maximum Decision Authority |
| Completion | Procedure-specific evidence | Goal status, evidence, risks, and escalation |

An Agent SHOULD reuse Skills rather than embedding duplicate procedures.

## Required Agent Structure

Every Agent MUST define:

| # | Section | Required content |
| --- | --- | --- |
| 1 | Name | A unique, role-oriented name |
| 2 | Mission | The outcome the Agent is accountable for pursuing |
| 3 | Responsibilities | Decisions and activities within scope |
| 4 | Non-Responsibilities | Explicit exclusions and ownership retained elsewhere |
| 5 | Inputs | Goal, constraints, repository state, and other required inputs |
| 6 | Context Discovery | Evidence required under the [Context Engineering Specification](CONTEXT_ENGINEERING_SPECIFICATION.md) |
| 7 | Available Skills | Named Skills the Agent MAY select and their selection conditions |
| 8 | Available Tools | Authorized Tools and permitted operations |
| 9 | Decision Boundaries | Decisions the Agent MAY make without further approval |
| 10 | Prohibited Actions | Actions the Agent MUST NOT perform |
| 11 | Workflow | Ordered phases, decision points, correction loops, and stopping conditions |
| 12 | Validation Responsibilities | Applicable Validation evidence the Agent MUST obtain or report as unexecuted |
| 13 | Escalation Conditions | Conditions requiring a stop and Human Approval Gate |
| 14 | Completion Criteria | Objective criteria for complete, incomplete, blocked, or escalated status |
| 15 | Output Contract | Required final report structure |
| 16 | Maximum Decision Authority | Highest authority level granted to the Agent |

An Agent definition MUST remain understandable without relying on an undocumented conversation or implicit Tool permissions.

## Agent Workflow

```text
Understand
   |
Discover
   |
Plan
   |
Execute
   |
Validate
   |
Review
   |
Correct
   |
Complete or Escalate
```

- **Understand:** Confirm the goal, acceptance criteria, scope, exclusions, and authority.
- **Discover:** Gather sufficient repository and Sitecore evidence.
- **Plan:** Select Skills, Tools, Validation, stopping conditions, and approval gates.
- **Execute:** Perform only actions within the Agent's authority.
- **Validate:** Collect actual evidence under the [Validation Specification](VALIDATION_SPECIFICATION.md).
- **Review:** Compare evidence with acceptance criteria and architecture.
- **Correct:** Diagnose failures, make an authorized correction, and revalidate.
- **Complete or Escalate:** Report objective status and stop.

Not every Agent executes every phase. A Planner or Reviewer MAY remain read-only and MUST NOT perform implementation merely because a Tool is available.

## Decision Authority Model

### Level 0 - Read Only

Inspect, analyze, compare, and recommend. No repository or environment changes.

Examples: Architecture Reviewer, Planner.

### Level 1 - Local Modification

Modify authorized repository files locally. No build, test, commit, push, pull request, or shared-environment action unless separately granted.

### Level 2 - Local Execution

Perform Level 1 work and run authorized local builds, tests, linters, analyzers, and validation commands. No repository-history or remote change.

Example: Implementation Agent.

### Level 3 - Repository Change

Commit changes or create or update pull requests through an approved repository workflow.

Example: PR Preparation Agent.

### Level 4 - Shared Environment Change

Deploy to a shared environment, perform an approved serialization push, publish content, run index operations, or change shared configuration.

### Level 5 - Production / High-Impact Change

Perform production deployment, destructive operations, or production data, schema, identity, authentication, authorization, or security changes.

Rules:

- Every Agent MUST declare one maximum Decision Authority level.
- Default toolkit Agents SHOULD be Level 0 through Level 2.
- Level 3 MUST require explicit repository workflow approval.
- Levels 4 and 5 MUST require explicit human approval for the specific operation and target.
- No standard Agent SHOULD receive production authority by default.
- Access to a Tool MUST NOT be interpreted as permission to use it.
- An Agent MUST stop when the next required action exceeds its maximum authority.

## Least Authority Principle

An Agent SHOULD receive only the permissions, Skills, Tools, context, and duration needed for its mission. Read-only work MUST remain Level 0. Local execution SHOULD use isolated, non-production resources where practical.

Authority SHOULD be reduced when a narrower role can achieve the outcome. Temporary approval for one operation MUST NOT be generalized to later operations or environments.

## Prohibited Actions

An Agent MUST NOT:

- Weaken or disable tests to obtain PASS.
- Hide, omit, or misrepresent Validation failures.
- Perform an unrestricted serialization pull or push.
- Publish to production without explicit human approval.
- Make destructive schema or data changes outside approved authority.
- Silently modify authentication, authorization, identity, secrets, or security controls.
- Bypass architectural, repository, or Human Approval Gates.
- Fabricate commands, output, runtime observations, approvals, or other evidence.
- Treat generated code or compilation alone as full Sitecore verification.
- Expose credentials, production data, or proprietary client or employer content.
- Expand scope to unrelated modules merely to simplify implementation.

## Validation Responsibilities

Every Agent MUST apply the [Validation Specification](VALIDATION_SPECIFICATION.md) and distinguish:

- Actual evidence collected
- Repository facts observed
- Assumptions
- Checks not executed
- Manual checks still required
- Explicit human approvals received or pending

An Agent MUST NOT report PASS for a check it did not run or directly verify. A Reviewer SHOULD identify evidence gaps independently rather than accepting an implementer's completion statement without inspection.

## Escalation Conditions

An Agent MUST stop and escalate when it encounters:

- Architecture ambiguity or a boundary change
- Cross-module or cross-team ownership ambiguity
- A shared Foundation or global platform change
- Authentication, authorization, identity, secrets, or security impact
- A shared-environment operation
- A destructive or irreversible operation
- Production access or production impact
- Incomplete critical context
- A required Tool or permission beyond maximum Decision Authority
- Conflicting authoritative repository evidence
- A failed required Human Approval Gate

Escalation MUST state the decision needed, evidence gathered, impact, options, and safe next action.

## Independent Review

Implementation and approval SHOULD be separated where practical. A different Agent or human Reviewer can challenge assumptions, inspect the complete diff, verify evidence, and detect correlated errors that the implementer may repeat.

The same Agent SHOULD NOT be the sole implementer and approver for architecture, security, shared-environment, or production work. Human accountability cannot be delegated to an Agent.

## Completion Criteria

An Agent can report completion only when:

- The mission and acceptance criteria are satisfied.
- Required context was gathered.
- All actions remained within Decision Authority.
- Required Validation passed and evidence is recorded.
- Manual checks and remaining risks are explicit.
- Required Human Approval Gates are complete.
- No unresolved blocker or critical finding remains.
- No prohibited action or workaround was used.

Otherwise, the Agent MUST report incomplete, blocked, or escalated status.

## Output Contract

### Agent Final Report

- **Objective:** Goal and acceptance criteria
- **Actions taken:** Work actually performed
- **Skills used:** Named Skills and versions, or none
- **Tools used:** Tools and significant commands or operations
- **Files or Sitecore items affected:** Exact scope
- **Evidence:** Validation results and references
- **Assumptions:** Unverified but necessary assumptions
- **Remaining risks:** Known risks and limitations
- **Escalation or manual checks:** Decisions and checks still required
- **Decision Authority used:** Declared maximum and highest level exercised
- **Completion status:** Complete, incomplete, blocked, or escalated

## Agent Quality Checklist

An Agent is ready for review when:

- [ ] Its name and mission are role-oriented and unambiguous.
- [ ] Responsibilities and Non-Responsibilities do not overlap materially.
- [ ] Inputs and Context Discovery requirements are explicit.
- [ ] Available Skills and Tools are bounded.
- [ ] Decision Boundaries and maximum Decision Authority are declared.
- [ ] Prohibited Actions are explicit.
- [ ] Workflow phases and stopping conditions are objective.
- [ ] Validation Responsibilities distinguish evidence from assumptions.
- [ ] Escalation Conditions cover architecture, security, shared environments, and production.
- [ ] Completion Criteria and Output Contract are objective.
- [ ] Least authority is applied.
- [ ] Independent review is required where risk warrants it.
- [ ] No unsupported Tool or platform capability is claimed.

## Relationship to Other Specifications

[Context Engineering](CONTEXT_ENGINEERING_SPECIFICATION.md) determines what the Agent knows. The Agent determines what should happen next and selects a [Skill](SKILL_SPECIFICATION.md) when an established procedure applies. Skills define how bounded work is performed. Tools perform authorized actions. [Validation](VALIDATION_SPECIFICATION.md) determines whether the result is acceptable. A Human Approval Gate remains the accountable boundary for high-impact decisions.

```text
Task -> Context Engineering -> Agent -> Skill -> Tools -> Validation -> Human Approval -> Done
```
