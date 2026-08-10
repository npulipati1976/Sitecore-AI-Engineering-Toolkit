# Skills

A Skill is a reusable engineering procedure that teaches an AI agent how to perform a specific task consistently. Every Skill in this library follows the [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md) and requires repository evidence, explicit Validation, and Human Approval Gates at high-impact boundaries.

```text
Instructions -> define ongoing rules
Skills       -> define reusable procedures
Agents       -> select and orchestrate Skills
Validation   -> provides evidence of completion
```

## Version 0.3 Skills

| Skill | Domain | Purpose | Typical authority | Typical Validation |
| --- | --- | --- | --- | --- |
| [Create Sitecore MVC Component](../../.github/skills/create-sitecore-mvc-component/SKILL.md) | Sitecore MVC | Create a complete, repository-aligned MVC component | Level 1-2 | V1-V7; V8 when required |
| [Create Sitecore Configuration Patch](../../.github/skills/create-sitecore-configuration-patch/SKILL.md) | Configuration | Create the smallest safe include patch | Level 1-2 | V1, V2, V4-V8 as applicable |
| [Review Helix Dependencies](../../.github/skills/review-helix-dependencies/SKILL.md) | Architecture | Identify Helix ownership and dependency violations | Level 0 | V4 and V7 |
| [Validate Sitecore Serialization](../../.github/skills/validate-sitecore-serialization/SKILL.md) | Serialization | Review serialized items, scopes, ownership, and safety | Level 0 | V1, V4-V8 as applicable |
| [Prepare Pull Request](../../.github/skills/prepare-pull-request/SKILL.md) | Delivery | Prepare an evidence-based pull request package | Level 0; Level 3 only when separately authorized | V7 and V8 |
| [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md) | Architecture | Assess impact and ownership before implementation | Level 0 | V4-V8 as applicable |

Authority is granted by the invoking Agent or human workflow, not by the Skill itself. A listed typical authority is not permission to execute an operation.
## Version 0.4 Sprint 1 — MVC Engineering Skills

| Skill | Domain | Purpose | Typical authority | Typical Validation |
| --- | --- | --- | --- | --- |
| [Create Sitecore Controller Rendering](../../.github/skills/create-controller-rendering/SKILL.md) | Sitecore MVC | Create a controller-based rendering with end-to-end alignment | Level 1-2 | V1-V7; V8 when required |
| [Create Sitecore View Rendering](../../.github/skills/create-view-rendering/SKILL.md) | Sitecore MVC | Create a justified view-only rendering | Level 1-2 | V1-V7; V8 when required |
| [Create Sitecore MVC View Model](../../.github/skills/create-view-model/SKILL.md) | Sitecore MVC | Create a bounded presentation contract | Level 1-2 | V1-V7 as applicable |
| [Review Sitecore MVC Component](../../.github/skills/review-mvc-component/SKILL.md) | Sitecore MVC | Perform a read-only, severity-ranked component review | Level 0 | V4-V7 as applicable |
| [Refactor Sitecore MVC Component](../../.github/skills/refactor-mvc-component/SKILL.md) | Sitecore MVC | Improve a component while preserving behavior | Level 1-2 | V1-V8 as applicable |
## Version 0.4 Sprint 2 — Templates & Content Structure Skills

| Skill | Domain | Purpose | Typical authority | Typical Validation |
| --- | --- | --- | --- | --- |
| [Create Sitecore Template](../../.github/skills/create-sitecore-template/SKILL.md) | Templates | Create a semantic, repository-aligned Data Template | Level 1-2 | V1, V4-V8 as applicable |
| [Extend Sitecore Template](../../.github/skills/extend-sitecore-template/SKILL.md) | Templates | Safely evolve an existing template contract | Level 1-2 | V1-V8 as applicable |
| [Review Sitecore Template Design](../../.github/skills/review-sitecore-template-design/SKILL.md) | Templates | Perform a read-only, severity-ranked design review | Level 0 | V4, V5, and V7 |
| [Create Sitecore Datasource Structure](../../.github/skills/create-datasource-structure/SKILL.md) | Datasources | Design template and location around ownership and authoring | Level 1-2 | V1, V4-V8 as applicable |
| [Validate Sitecore Template Usage](../../.github/skills/validate-template-usage/SKILL.md) | Templates | Validate template-to-content-and-code alignment | Level 0 or Level 2 | V1-V8 as applicable |
## Version 0.4 Sprint 3 — Serialization Engineering Skills

| Skill | Domain | Purpose | Typical authority | Typical Validation |
| --- | --- | --- | --- | --- |
| [Serialize Sitecore Feature Module](../../.github/skills/serialize-sitecore-feature-module/SKILL.md) | Serialization | Capture Feature-owned structural items narrowly | Level 1-2 | V1, V4-V8 as applicable |
| [Review Sitecore Serialization](../../.github/skills/review-sitecore-serialization/SKILL.md) | Serialization | Perform a read-only, severity-ranked review | Level 0 | V1, V4-V8 as applicable |
| [Compare Sitecore Serialization](../../.github/skills/compare-sitecore-serialization/SKILL.md) | Serialization | Classify structural differences between states | Level 0 | V5 and V7 |
| [Detect Sitecore Serialization Issues](../../.github/skills/detect-serialization-issues/SKILL.md) | Serialization | Detect evidence-supported structural problems | Level 0 | V1, V5, and V7 |
| [Validate Sitecore Serialized Changes](../../.github/skills/validate-serialized-changes/SKILL.md) | Serialization | Produce a bounded readiness result | Level 0 or Level 2 | V1, V4-V8 as applicable |
## Version 0.4 Sprint 4 — Platform Engineering Skills

| Skill | Domain | Purpose | Typical authority |
| --- | --- | --- | --- |
| [Review Sitecore Configuration Patch](../../.github/skills/review-sitecore-configuration-patch/SKILL.md) | Configuration | Read-only patch review | Level 0 |
| [Validate Sitecore Configuration](../../.github/skills/validate-sitecore-configuration/SKILL.md) | Configuration | Validate configuration readiness | Level 0 or Level 2 |
| [Review Sitecore Role Configuration](../../.github/skills/review-sitecore-role-configuration/SKILL.md) | Configuration | Review topology applicability | Level 0 |
| [Create Sitecore Search Component](../../.github/skills/create-sitecore-search-component/SKILL.md) | Search | Implement a search-driven rendering | Level 1-2 |
| [Review Solr Configuration](../../.github/skills/review-solr-configuration/SKILL.md) | Search | Read-only Solr configuration review | Level 0 |
| [Validate Search Index Configuration](../../.github/skills/validate-search-index-configuration/SKILL.md) | Search | Validate index configuration | Level 0 or Level 2 |
## Version 0.4 Sprint 5 — Testing Skills

| Skill | Domain | Purpose | Typical authority |
| --- | --- | --- | --- |
| [Create MVC Unit Tests](../../.github/skills/create-mvc-unit-tests/SKILL.md) | Testing | Create behavior-focused MVC unit tests | Level 1-2 |
| [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md) | Testing | Review test and manual-evidence gaps | Level 0 |
| [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md) | Validation | Assess cross-domain regression risk | Level 0 or Level 2 |
