---
name: serialize-sitecore-feature-module
description: Define and capture the structural Sitecore items owned by a Feature module using repository Sitecore Content Serialization conventions. Use for a bounded Feature whose required templates, renderings, datasource structures, placeholders, settings, consuming code, and environment boundaries are known.
---

# Serialize Sitecore Feature Module

## Name

Serialize Sitecore Feature Module

## Purpose

Define and capture the structural items owned by one Feature module with narrow, repository-aligned serialization.

## Use When

Use when a Feature implementation requires new or changed structural Sitecore items to be versioned with code.

## Do Not Use When

Do not use for editorial content capture, broad content roots, unrelated modules, or an unapproved shared-environment operation.

## Preconditions

- The intended scope, owner, baseline, and expected outcome are known.
- Relevant serialization configuration, items, and consuming code can be inspected.
- Any operation or command execution is separately authorized.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather Sitecore version, Feature ownership, existing serialization configuration, closest comparable module, required templates, renderings and settings, repository conventions, consuming code, and environment boundaries. Use only relevant repository evidence and declare gaps.

## Procedure

1. Identify module-owned structural items.
2. Inspect comparable serialization module and configuration.
3. Define narrow include paths.
4. Confirm item ownership and absence of overlap.
5. Confirm item IDs, parent IDs, paths, and database intent.
6. Capture only required structural items through the repository workflow.
7. Review generated changes.
8. Remove accidental unrelated or editorial items.
9. Validate consuming-code alignment.
10. Review deployment and rollback implications.
11. Review the complete Git diff.

## Constraints

- Do not capture broad content trees or editorial content unless explicitly required.
- Do not perform unrestricted pull or push operations.
- Do not mutate a shared environment without explicit approval.
- Do not regenerate IDs for existing items.
- Preserve narrow ownership and repository tooling conventions.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate format, module scope, ownership, IDs, parents, expected structural items, consuming code, configuration, unrelated content, deployment scope, and Git diff. Separate manual or shared-environment checks. Revalidate affected checks after corrections and record attributable evidence.

## Escalation Conditions

Escalate ambiguous or overlapping ownership, ID churn, item moves or deletes, broad scope, editorial content, shared environments, serialization push, destructive deployment, or missing critical context.

## Completion Criteria

Complete only when scope and identity are coherent, accidental changes are absent, consumers align, applicable Validation passes, and required approvals and manual checks are complete.

## Expected Output

Report module and includes, captured items, IDs and parents, removed accidental content, consumer alignment, deployment implications, Validation statuses and evidence, approvals, and remaining risks.
