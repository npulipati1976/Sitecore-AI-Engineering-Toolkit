---
name: review-solr-configuration
description: Perform a read-only, severity-ranked review of Sitecore Solr index configuration, crawlers, computed fields, field mappings, schema implications, performance, roles, deployment, and rebuild impact. Use before accepting search configuration changes.
---

# Review Solr Configuration
## Name
Review Solr Configuration
## Purpose
Review Solr-related Sitecore configuration without mutation.
## Use When
Use during pull request, architecture, or release review.
## Do Not Use When
Do not use to change Solr schema, rebuild indexes, deploy, or approve production operations.
## Preconditions
- Scope, provider, index, rendering behavior, and expected result are known.
- Comparable repository search configuration and code can be inspected.
- Commands, rebuilds, and environment operations require separate authorization.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect index definitions, crawlers, roots, strategies, field maps, computed fields, assembly types, roles, consumers, effective configuration, performance evidence, deployment, and rebuild implications. Declare gaps rather than assume.
## Procedure
1. Confirm intended index behavior and ownership.
2. Review index, database, crawler, root, strategy, and roles.
3. Review computed fields, type names, field mappings, and schema implications.
4. Review consumers and configured index selection.
5. Review performance, caching, deployment, and rebuild implications.
6. Detect duplicate, conflicting, or environment-specific configuration.
7. Classify findings and recommend the smallest correction.
## Constraints
- Decision Authority is Level 0 — Read Only.
- Do not modify configuration, Solr, or environments.
- Do not claim schema or performance correctness without evidence.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Review XML, ordering, roles, field mappings, computed fields, consumers, effective configuration, performance evidence, deployment, rebuild status, and diff. Record evidence and revalidate corrections.
## Escalation Conditions
Escalate Blocker or High findings, schema changes, global/shared indexes, security, destructive rebuild needs, shared environments, production, or missing evidence.
## Completion Criteria
Complete when the available configuration and evidence are reviewed and every finding contains severity, location, impact, and correction.
## Expected Output
Report Blocker/High/Medium/Low findings, affected index/configuration, evidence, performance and rebuild implications, manual checks, and status.
