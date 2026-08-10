---
name: review-sitecore-serialization
description: Perform a read-only, severity-ranked review of serialized Sitecore changes for ownership, scope, identity, parent relationships, structural completeness, code alignment, unrelated content, and deployment impact. Use during pull request or architecture review.
---

# Review Sitecore Serialization

## Name

Review Sitecore Serialization

## Purpose

Perform an independent read-only review of serialized Sitecore changes.

## Use When

Use for changed serialization configuration or item files before acceptance or release.

## Do Not Use When

Do not use to modify serialized files or items, authorize environment mutation, or replace execution-based Validation.

## Preconditions

- The intended scope, owner, baseline, and expected outcome are known.
- Relevant serialization configuration, items, and consuming code can be inspected.
- Any operation or command execution is separately authorized.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect module ownership, include scope, item IDs and parents, templates, renderings, datasource and placeholder settings, accidental content, unrelated changes, consuming code, and deployment evidence. Use only relevant repository evidence and declare gaps.

## Procedure

1. Confirm intended change set and comparison boundary.
2. Review module ownership and include scope.
3. Review item IDs, parents, paths, additions, moves, and deletes.
4. Review templates, renderings, datasource, placeholder, and configuration alignment.
5. Detect accidental editorial or unrelated changes.
6. Review consuming-code and deployment impact.
7. Classify evidence-based findings and recommend the smallest safe correction.

## Constraints

- Typical Decision Authority is Level 0 — Read Only.
- Do not modify files or items by default.
- Do not infer correctness from valid YAML.
- Do not invent evidence or elevate personal preference into a defect.

## Validation

Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Review applicable V1, V4, V5, V6, V7, and V8 evidence and distinguish manual or unavailable checks. Revalidate affected checks after corrections and record attributable evidence.

## Escalation Conditions

Escalate Blocker or High findings, broad or overlapping scope, ID or parent changes, destructive changes, shared environments, push operations, deployment uncertainty, or missing critical evidence.

## Completion Criteria

Complete when the available scope is reviewed, gaps are explicit, and every finding includes severity, location, impact, and correction.

## Expected Output

For each finding report Severity (Blocker, High, Medium, or Low), File/item, Issue, Impact, and Recommended correction; conclude with evidence, manual checks, deployment risks, and status.
