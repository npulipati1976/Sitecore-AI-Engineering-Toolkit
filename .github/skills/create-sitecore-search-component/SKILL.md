---
name: create-sitecore-search-component
description: Create a Sitecore XM/XP 10.x search-driven MVC rendering using repository search abstractions, index configuration, computed fields, paging, sorting, filtering, datasource, performance, and Experience Editor conventions. Use for a bounded search component.
---

# Create Sitecore Search Component
## Name
Create Sitecore Search Component
## Purpose
Implement one repository-aligned search-driven component.
## Use When
Use when a rendering has defined query, result, paging, sorting, and filtering requirements.
## Do Not Use When
Do not use to create or rebuild a global index, bypass repository abstractions, or redesign search architecture without approval.
## Preconditions
- Scope, provider, index, rendering behavior, and expected result are known.
- Comparable repository search configuration and code can be inspected.
- Commands, rebuilds, and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Gather search provider, configured index, field mappings and computed fields, comparable service and rendering, datasource behavior, security, paging, sorting, filtering, caching, performance expectations, and tests. Declare gaps rather than assume.
## Procedure
1. Identify ownership and comparable search component.
2. Confirm provider, configured index, fields, and role availability.
3. Define bounded query, filters, sorting, paging, security, and empty behavior.
4. Use or add a search service abstraction only when justified.
5. Map results to an explicit View Model.
6. Implement a thin controller and presentation-only view.
7. Add computed fields or configuration only when required.
8. Add focused tests where supported.
9. Validate query, rendering, performance, and Experience Editor behavior.
10. Review rebuild implications and Git diff.
## Constraints
- Do not hard-code index names when configuration exists.
- Do not query in Razor or materialize unbounded results.
- Do not rebuild indexes or mutate shared environments by default.
- Preserve security filtering and do not fabricate performance evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate build, tests, query results, mappings, rendering, datasource, paging/filtering/sorting, security, performance, caching, Experience Editor, configuration, roles, and diff. Separate runtime checks. Record evidence and revalidate corrections.
## Escalation Conditions
Escalate global indexes, schema or computed-field impact, security, shared Foundation, material performance or caching risk, rebuilds, shared environments, or production.
## Completion Criteria
Complete only when code, configuration, index fields, rendering, and runtime expectations align with evidence and required approvals.
## Expected Output
Report changed code/configuration, query contract, index and fields, Validation evidence, performance and manual checks, rebuild requirement, risks, and status.
