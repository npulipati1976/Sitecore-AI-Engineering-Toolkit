---
name: architecture-impact-assessment
description: Perform a Level 0 read-only Sitecore architecture impact assessment before implementation, covering ownership, dependencies, shared modules, Sitecore structure, configuration, serialization, security, runtime concerns, deployment, and compatibility. Use during planning when a change may affect architectural boundaries or multiple solution concerns.
---

# Architecture Impact Assessment

## Name

Architecture Impact Assessment

## Purpose

Assess architectural impact before implementation and recommend the smallest safe ownership and implementation approach.

## Use When

Use during planning for a new capability, material change, cross-module concern, shared service, schema change, or change with uncertain Sitecore runtime impact.

## Do Not Use When

Do not use to implement changes, approve an architecture exception, or replace specialist security, data, infrastructure, or production review.

## Preconditions

- The requested outcome and allowed planning scope are explicit.
- Repository evidence can be inspected read-only.
- Sitecore solution type and relevant topology are known or can be discovered.
- Known architecture decisions are available.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather:

- Owning Helix layer and module
- Comparable implementations
- Direct and transitive dependencies
- Shared components and consumers
- Templates, fields, renderings, datasource rules, and placeholders
- Configuration and serialization ownership
- Security and data boundaries
- Caching, search, publishing, CM/CD, Experience Editor, Headless, or XM Cloud impact
- Deployment and backward-compatibility constraints
- Validation options and Human Approval Gates

## Procedure

1. Restate the outcome, scope, exclusions, and assumptions.
2. Identify proposed ownership and closest comparable patterns.
3. Map affected modules, dependencies, shared components, and consumers.
4. Assess Foundation and global-platform impact.
5. Assess templates, renderings, datasource configuration, serialization, and configuration patches.
6. Assess security, caching, search, publishing, CM/CD, Experience Editor, and deployment implications.
7. Assess backward compatibility and migration requirements.
8. Identify applicable Skills, Validation levels, and Decision Authority.
9. Classify architectural risks and approval requirements.
10. Recommend the smallest safe implementation approach or escalation.

## Constraints

- Decision Authority is Level 0 - Read Only.
- Do not modify files, Sitecore items, environments, or repository history.
- Do not invent ownership, dependencies, runtime behavior, or approval.
- Do not prescribe a broad Foundation abstraction without evidence of shared ownership.
- Do not treat the assessment as final human architecture approval.

## Validation

Use the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md) to verify the assessment against repository structure, project references, Sitecore items, configuration, serialization, and current decisions. Mark unavailable evidence as NOT RUN or BLOCKED rather than inferring it.

## Escalation Conditions

Escalate ambiguous ownership, new architecture boundaries, shared Foundation or global-platform impact, security or authentication, schema or data impact, shared environments, production, destructive operations, deployment changes, or incomplete critical context.

## Completion Criteria

Complete when affected areas, ownership, dependencies, risks, approval needs, applicable Validation, and a bounded recommendation are supported by repository evidence. Unresolved high-impact decisions must be escalated.

## Expected Output

Provide:

- Affected areas
- Proposed ownership
- Dependencies and shared consumers
- Sitecore structural and runtime implications
- Architectural risks and severity
- Approval requirements and Decision Authority
- Recommended Skills and Validation
- Implementation recommendation
- Assumptions, evidence gaps, and completion status
