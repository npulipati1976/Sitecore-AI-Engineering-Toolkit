---
name: prepare-pull-request
description: Prepare an evidence-based pull request title and description from completed engineering work by reviewing the Git diff, validation, risks, manual checks, and reviewer needs. Use after implementation is complete; never use it to fabricate evidence, merge, or exceed the invoking Agent's repository authority.
---

# Prepare Pull Request

## Name

Prepare Pull Request

## Purpose

Prepare a focused, accurate pull request package after engineering work and required validation are complete.

## Use When

Use when a bounded change is ready for review and current diff, issue context, and validation evidence are available.

## Do Not Use When

Do not use to conceal failed or missing Validation, combine unrelated work, merge a pull request, or claim readiness while required checks remain unresolved.

## Preconditions

- The intended base and current branch are known.
- The complete change set is available.
- Acceptance criteria and issue context are available.
- Validation evidence and manual checks are recorded.
- The invoking Agent's Decision Authority is known.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect:

- Complete Git status and diff
- Intended outcome and acceptance criteria
- Files and Sitecore items affected
- Validation plan, statuses, and evidence
- Architecture, security, serialization, deployment, and backward-compatibility impact
- Required manual checks and Human Approval Gates
- Repository pull request template and contribution rules

## Procedure

1. Inspect Git status and the complete diff against the intended base.
2. Identify unrelated, generated, secret, proprietary, or accidental changes.
3. Compare implementation with acceptance criteria and intended scope.
4. Summarize the implementation without overstating behavior.
5. Summarize Validation actually performed and its evidence.
6. List failed, blocked, not-run, and manual checks explicitly.
7. Identify architecture, security, Sitecore, deployment, and backward-compatibility implications.
8. Record unresolved risks, assumptions, and approval needs.
9. Draft a concise imperative pull request title.
10. Draft the pull request description using the repository template and reviewer-focused notes.
11. Commit or create/update a pull request only when separately requested and authorized at Decision Authority Level 3.

## Constraints

- Do not claim a test or check passed without evidence.
- Do not hide FAIL, BLOCKED, NOT RUN, or MANUAL VALIDATION REQUIRED statuses.
- Do not commit, push, or create/update a pull request unless the invoking Agent has explicit Level 3 authority and the user requested it.
- Never merge the pull request.
- Do not modify implementation merely to improve the narrative.
- Do not include credentials, client data, or proprietary material.

## Validation

Apply V7 and V8 of the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Confirm:

- Diff matches stated scope.
- No unrelated or prohibited files are present.
- Validation claims match evidence.
- Manual checks and approvals are explicit.
- Title and description match repository guidance.
- Unresolved Blocker or High findings prevent a ready-to-merge claim.

## Escalation Conditions

Escalate unrelated changes, missing evidence, unresolved Blocker or High findings, secrets or proprietary content, ambiguous base branch, architecture or security impact without review, insufficient Level 3 authority, or a request to merge.

## Completion Criteria

Complete when the proposed title and description accurately represent the reviewed diff, evidence, risks, manual checks, and reviewer needs. Pull request creation is complete only when separately authorized and confirmed; merging is always outside this Skill.

## Expected Output

Provide:

- **Suggested title**
- **Summary**
- **Scope**
- **Validation and evidence**
- **Risks and implications**
- **Manual checks**
- **Reviewer notes**
- **Unresolved blockers**
- **Authority and requested next action**
- **Completion status**
