---
name: compare-sitecore-serialization
description: Compare two serialized states, branches, or diffs and classify meaningful Sitecore structural changes. Use for pull requests, branch comparisons, unexpected serialization investigation, or release preparation when a baseline and expected scope are known.
---

# Compare Sitecore Serialization

## Name

Compare Sitecore Serialization

## Purpose

Compare two serialization states and summarize structural change and risk without mutation.

## Use When

Use when reviewing a pull request, comparing branches, investigating unexpected changes, or preparing a release.

## Do Not Use When

Do not use without a reliable baseline, to mutate either state, or to claim runtime validity from a textual comparison.

## Preconditions

- The intended scope, owner, baseline, and expected outcome are known.
- Relevant serialization configuration, items, and consuming code can be inspected.
- Any operation or command execution is separately authorized.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather the comparison baseline, current serialized state, owning modules, expected change scope, relevant serialization configuration, and known consumers. Use only relevant repository evidence and declare gaps.

## Procedure

1. Identify the comparison boundary and evidence source.
2. Group changes by module and item type.
3. Identify added items.
4. Identify modified items and fields.
5. Identify deleted or moved items.
6. Identify ID, parent, path, or ownership changes.
7. Identify unrelated changes.
8. Identify content-like changes that may be accidental.
9. Summarize structural risk and expected impact.

## Constraints

- Typical Decision Authority is Level 0 — Read Only.
- Do not edit either state or execute pull, push, deployment, or restoration operations.
- Do not classify a change without evidence and an explicit comparison boundary.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate comparison completeness, module grouping, identity and parent changes, expected scope, accidental content, consumer implications, and reviewed diff. Revalidate affected checks after corrections and record attributable evidence.

## Escalation Conditions

Escalate missing baseline, destructive changes, unexplained ID or parent changes, broad cross-module changes, shared-environment implications, or unknown consumers.

## Completion Criteria

Complete when all in-scope changes are classified as Expected, Unexpected, Requires Review, or Potentially Destructive with supporting evidence.

## Expected Output

Report baseline and current state, grouped changes, classification, evidence, likely impact, unresolved questions, and required next review.
