---
name: review-sitecore-role-configuration
description: Perform a read-only review of Sitecore configuration applicability across CM, CD, processing, reporting, and environment boundaries, detecting unexpected overlap or omissions. Use for topology-sensitive configuration review.
---

# Review Sitecore Role Configuration
## Name
Review Sitecore Role Configuration
## Purpose
Review role and environment boundaries without mutation.
## Use When
Use when configuration may behave differently across Sitecore roles.
## Do Not Use When
Do not use to redesign topology, deploy changes, or infer roles absent from repository evidence.
## Preconditions
- Scope, owner, target roles or index, and expected result are known.
- Comparable repository configuration and available evidence can be inspected.
- Commands and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather topology, role predicates, include order, comparable role patches, environment transformations, effective configuration, and deployment targets. Declare gaps rather than assume.
## Procedure
1. Identify intended roles and environments.
2. Map matching includes and predicates.
3. Review CM and CD applicability.
4. Review processing and reporting applicability where present.
5. Detect unexpected overlap, omission, or global activation.
6. Review environment separation and deployment packaging.
7. Report findings and required runtime checks.
## Constraints
- Decision Authority is Level 0 — Read Only.
- Do not modify role configuration or assume standard topology.
- Do not expose environment secrets.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate role matrix, predicates, order, environment isolation, packaging, effective configuration evidence, and diff. Record attributable evidence and revalidate corrections.
## Escalation Conditions
Escalate security, pipelines, shared-platform settings, uncertain topology, production, or unexpected multi-role impact.
## Completion Criteria
Complete when intended and actual applicability are mapped and all gaps and manual checks are explicit.
## Expected Output
Report a role/environment matrix, Blocker/High/Medium/Low findings, evidence, overlap or omission, deployment impact, and next checks.
