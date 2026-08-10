---
name: review-test-coverage
description: Perform a read-only, severity-ranked review of Sitecore engineering test coverage for missing behavior, edge cases, regression gaps, Experience Editor, serialization interactions, and manual Validation. Use before accepting implementation evidence.
---
# Review Test Coverage
## Name
Review Test Coverage
## Purpose
Review whether test and manual evidence covers the changed behavior and risks.
## Use When
Use for a bounded Sitecore MVC change with known behavior, consumers, repository test conventions, and acceptance criteria.
## Do Not Use When
Do not use to replace runtime Validation, weaken acceptance criteria, or test unrelated domains.
## Preconditions
- Scope, expected behavior, comparable tests, commands, and authority are known.
- Required dependencies and implementation are available.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect affected behavior, closest tests, architecture, Sitecore relationships, failure history, runtime boundaries, and Validation plan.
## Procedure
1. Bound changed behavior and risks.
2. Map existing tests to acceptance criteria.
3. Identify missing normal, null, error, and edge scenarios.
4. Review serialization, template, configuration, search, and Experience Editor interactions where affected.
5. Review regression and manual checks.
6. Rank findings and recommend the smallest useful addition.
## Constraints
- Decision Authority is Level 0 — Read Only.
- Do not modify tests or equate line coverage with behavioral confidence.
- Do not invent execution evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Review test intent, assertions, execution evidence, interaction coverage, runtime gaps, and diff. Revalidate after correction and record evidence.
## Escalation Conditions
Escalate architecture or public-contract change, security, shared Foundation, schema, shared environments, production, destructive effects, or missing critical evidence.
## Completion Criteria
Complete only when the bounded procedure and applicable checks have evidence, failures and gaps are explicit, and required manual Validation and approvals are resolved.
## Expected Output
Report Blocker/High/Medium/Low findings with location, issue, impact, correction, evidence, and manual gaps.
