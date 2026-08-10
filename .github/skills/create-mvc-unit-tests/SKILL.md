---
name: create-mvc-unit-tests
description: Create maintainable behavior-focused unit tests for Sitecore MVC controllers, services, mapping, and edge cases using repository test conventions. Use after a bounded MVC implementation or bug fix requires automated regression evidence.
---
# Create MVC Unit Tests
## Name
Create MVC Unit Tests
## Purpose
Create maintainable unit tests for a Sitecore MVC implementation.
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
1. Identify behavior and regression risks.
2. Inspect comparable tests and test infrastructure.
3. Select controller, service, mapping, null, and edge-case scenarios.
4. Arrange only necessary dependencies and Sitecore abstractions.
5. Write behavior-focused tests with clear names and assertions.
6. Run the affected test project and build.
7. Review readability, determinism, coverage gaps, and diff.
## Constraints
- Do not test private implementation details or generated constants alone.
- Do not weaken production behavior or assertions to pass.
- Do not claim runtime behavior from unit tests.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate syntax, build, execution, meaningful assertions, deterministic results, readability, and Git diff. Revalidate after correction and record evidence.
## Escalation Conditions
Escalate architecture or public-contract change, security, shared Foundation, schema, shared environments, production, destructive effects, or missing critical evidence.
## Completion Criteria
Complete only when the bounded procedure and applicable checks have evidence, failures and gaps are explicit, and required manual Validation and approvals are resolved.
## Expected Output
Report tests added, scenarios, commands, results, remaining gaps, manual runtime checks, assumptions, and status.
